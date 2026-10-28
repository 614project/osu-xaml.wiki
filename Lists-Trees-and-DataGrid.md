# 목록, 트리뷰, DataGrid 및 UI 가상화

이 문서에서는 컬렉션 데이터를 화면에 표시하고 선택·정렬·편집하는 목록 컨트롤 계층(`ItemsControl`, `Selector`, `ListBox`, `ComboBox`, `ListView` + `GridView`, `TreeView`, `DataGrid`)과 10만 행 이상의 대용량 데이터를 부드럽게 처리하는 **UI 가상화 엔진(`VirtualizingStackPanel`, `ItemSizeCache`)**의 내부 원리를 상세히 설명합니다.

---

## 1. 컨트롤 계층 구조 한눈에 보기

```
ItemsControl (ItemsSource, ItemTemplate, DisplayMemberPath, ItemsPanel, 컨테이너 생성/재활용)
 ├── TreeView (HierarchicalDataTemplate, SelectedItem, IsExpandedBinding, 깊이 우선 ScrollIntoView)
 ├── TreeViewItem (각 노드의 자식 컬렉션 호스팅)
 ├── MenuBase (Menu, ContextMenu, MenuItem)
 ├── ToolBar / StatusBar
 └── Selector (SelectedItem, SelectedIndex 양방향 동기화, SelectionChanged)
      ├── TabControl
      ├── ComboBox (드롭다운 팝업, SelectedValuePath/SelectedValue, IsEditable + Text)
      └── ListBox (ScrollViewer 내장, VirtualizingStackPanel 기본, SelectionMode, SelectedItems)
           ├── ListView (View = GridView, 컬럼 헤더 정렬 & 드래그 리사이즈)
           └── DataGrid (Typed Columns, 인플레이스 편집, 빌드 타임 AutoGenerateColumns)
```

---

## 2. `ItemsControl`과 `Selector`

### 2.1 `ItemsControl` (`src/OsuXaml/Controls/ItemsControl.cs`)
목록을 표시하는 모든 컨트롤의 기반 클래스입니다.
* **아이템 공급 방식**:
  1. **`ItemsSource`**: `BindableList<T>`, `ObservableCollection<T>` 또는 임의의 `IEnumerable`을 바인딩합니다. `INotifyCollectionChanged`를 구현한 컬렉션이면 항목 추가·삭제·이동·리셋이 실시간으로 반영됩니다. (간단한 문자열 목록은 `ItemsSource="One,Two,Three"` 리터럴로도 줄 수 있습니다.)
  2. **직접 자식 요소 나열**: `<ListBox><ListBoxItem Content="A" /><ListBoxItem Content="B" /></ListBox>` 또는 `<ComboBox><x:String>Mocha</x:String><x:String>Latte</x:String></ComboBox>`처럼 직접 자식을 넣을 수 있습니다.
* **`ItemTemplate` & `DisplayMemberPath`**: 각 데이터 아이템을 그릴 `DataTemplate`을 지정합니다.
* **`ItemsPanel`**: 아이템 컨테이너들을 배치할 패널입니다. 기본값은 `ItemsControl`에서는 `StackPanel`이지만, **`ListBox`, `ListView`, `DataGrid`에서는 기본적으로 `VirtualizingStackPanel`**이 사용됩니다.
* **리셋 시 컨테이너 보존 (`rebuild`)**: 컬렉션이 재정렬되거나 `Reset` 알림이 발생해도, 참조가 같은(`ReferenceEqualityComparer.Instance`) 기존 데이터 객체는 쓰던 컨테이너를 그대로 유지하므로 선택 상태, 편집 중인 텍스트, 측정된 높이가 초기화되지 않습니다!

### 2.2 `Selector`
단일(또는 대표) 선택 상태를 관리하는 기반 클래스입니다.
* **`SelectedItem`** (`Bindable<object>`, 양방향): 뷰모델의 강타입 `Bindable<Person>`과도 `XamlBinding.TwoWayObject`를 통해 바로 양방향 바인딩됩니다!
* **`SelectedIndex`** (`Bindable<int>`, 양방향, 선택 없으면 `-1`): `SelectedItem`과 항상 서로 동기화됩니다.
* **`SelectionChanged`** (`Action`): 선택 상태가 최종 확정되었을 때 한 번만 발생합니다.

---

## 3. `ListBox`와 `ComboBox`

### 3.1 `ListBox` (`src/OsuXaml/Controls/ListBox.cs`)
스크롤 가능한 선택 목록입니다.

```xml
<!-- 단일 선택 + DisplayMemberPath -->
<ListBox ItemsSource="{Bind People}"
         SelectedItem="{Bind SelectedPerson}"
         DisplayMemberPath="Name" />

<!-- 다중 선택 (Extended: 클릭, Ctrl+클릭, Shift+범위클릭, Ctrl+A 전체선택) -->
<ListBox ItemsSource="{Bind People}"
         SelectionMode="Extended"
         SelectedItems="{Bind ChosenPeople}" />
```

* **`SelectionMode`**:
  * `Single` *(기본값)*: 한 번에 하나만 선택합니다.
  * `Multiple`: 클릭할 때마다 해당 항목의 선택 여부를 토글합니다.
  * `Extended`: 일반 클릭은 단일 선택, **`Ctrl + 클릭`**은 개별 토글, **`Shift + 클릭`**은 마지막 기준점(`anchor`)부터의 연속 범위를 선택합니다. 포커스 상태에서 **`Ctrl + A`**로 전체 선택(`SelectAll()`)이 가능합니다.
* **`SelectedItems`** (`BindableList<object>`): 선택된 모든 아이템 목록입니다.
* **`ScrollIntoView(object item)`**: 해당 아이템이 화면에 보이도록 스크롤합니다. 가상화 모드에서 아직 컨테이너가 없는 행이어도 즉시 컨테이너를 생성하고 위치를 찾아 스크롤합니다.
* **키보드 이동**: 포커스 상태에서 `Up`, `Down`, `Home`, `End` 키로 선택을 이동하며 자동으로 `ScrollIntoView`됩니다.

### 3.2 `ComboBox` (`src/OsuXaml/Controls/ComboBox.cs`)
클릭하면 `PopupLayer`에 드롭다운 목록을 여는 콤보박스입니다.

```xml
<!-- 1. 기본 콤보박스 -->
<ComboBox ItemsSource="{Bind Themes}" SelectedItem="{Bind SelectedTheme}" Width="150" />

<!-- 2. 객체 목록 + DisplayMemberPath + SelectedValuePath + PlaceholderText -->
<ComboBox ItemsSource="{Bind People}"
          SelectedItem="{Bind SelectedPerson}"
          DisplayMemberPath="Name"
          SelectedValuePath="Role"
          SelectedValue="{Bind CurrentRole}"
          PlaceholderText="Pick a person" />

<!-- 3. 직접 입력 가능한 편집형 콤보박스 (IsEditable="True") -->
<ComboBox ItemsSource="{Bind Presets}"
          IsEditable="True"
          Text="{Bind CustomOrPresetText}" />
```

* **`SelectedValuePath` & `SelectedValue`**: 예를 들어 `SelectedValuePath="Id"`로 지정하면 컴파일러가 `ItemBinding` 접근자를 생성하여, 선택된 객체 전체 대신 그 객체의 `Id` 값을 `SelectedValue`로 양방향 바인딩할 수 있습니다.
* **`IsEditable="True"` & `Text` (`Bindable<string>`)**: 선택 영역이 입력 가능한 텍스트 상자로 바뀝니다. 사용자가 목록에 있는 항목과 일치하는(대소문자 무관) 텍스트를 타이핑하면 해당 항목이 자동으로 선택되고, 목록에 없는 텍스트를 입력하면 `SelectedItem`은 `null`이 되며 `Text`만 유지됩니다.
* **키보드 조작**: `F4` 또는 `Alt + Down/Up`으로 드롭다운을 열고 닫으며, 열린 상태에서는 `Up`/`Down`/`PageUp`/`PageDown`/`Home`/`End`로 하이라이트를 이동하고 `Enter`로 확정, `Escape`로 닫습니다.

---

## 4. `ListView`와 `GridView` (`src/OsuXaml/Controls/ListView.cs`, `TableColumns.cs`)

`ListBox`의 모든 기능 위에 **고정된 컬럼 헤더 행(`ColumnHeadersPresenter`)과 열 단위로 정렬된 셀 레이아웃(`GridView`)**을 제공합니다.

```xml
<ListView ItemsSource="{Bind People}" SelectedItem="{Bind SelectedPerson}">
  <ListView.View>
    <GridView>
      <GridViewColumn Header="Name" DisplayMemberBinding="{Bind Name}" Width="*" SortMemberPath="Name" />
      <GridViewColumn Header="Age" DisplayMemberBinding="{Bind Age, StringFormat='{0} yrs'}" Width="90" SortMemberPath="Age" />
      <GridViewColumn Header="Role" CellTemplate="{StaticResource RoleBadgeTemplate}" Width="120" SortMemberPath="Role" />
    </GridView>
  </ListView.View>
</ListView>
```

* **컬럼 너비 (`Width`)**: `Grid`와 동일하게 픽셀(`"90"`), 콘텐츠 맞춤(`"Auto"`, 기본값), 비율 가중치(`"*"`, `"2*"`), 그리고 `MinWidth` / `MaxWidth`를 지원합니다.
* **헤더 클릭 정렬 (`SortMemberPath` & `SortDirection`)**:
  * `SortMemberPath="Age"`가 지정된 열의 헤더를 클릭하면 **오름차순(`Ascending`, ▲) $\leftrightarrow$ 내림차순(`Descending`, ▼)**으로 행이 정렬됩니다.
  * 내부적으로 `SortedItemsView` 래퍼가 뷰의 표시 순서만 안정 정렬(Stable Sort)하므로, **뷰모델의 원본 `BindableList` 순서는 절대 변경되지 않습니다!**
* **컬럼 너비 드래그 조절**: 헤더의 오른쪽 경계선에 마우스를 올리면 커서가 좌우 화살표(`Cursors.SizeWE`)로 바뀌며 드래그하여 열 너비를 조절할 수 있습니다. 경계선을 **더블클릭**하면 다시 `Auto`(가장 넓은 셀 너비에 맞춤)로 돌아갑니다 (`CanUserResize="False"`로 비활성화 가능).

---

## 5. `TreeView`와 `TreeViewItem` (`src/OsuXaml/Controls/TreeView.cs`)

폴더/파일 구조나 중첩 카테고리 같은 계층형 데이터를 표시합니다.

```xml
<TreeView ItemsSource="{Bind Files}"
          SelectedItem="{Bind SelectedFile}"
          IsExpandedBinding="{Bind IsExpanded}"
          VirtualizingPanel.IsVirtualizing="True">
  <TreeView.ItemTemplate>
    <HierarchicalDataTemplate ItemsSource="{Bind Children}">
      <StackPanel Orientation="Horizontal" Spacing="6">
        <Icon Kind="Solid.Folder" Size="14" Foreground="#f9e2af" />
        <TextBlock Text="{Bind Name}" />
      </StackPanel>
    </HierarchicalDataTemplate>
  </TreeView.ItemTemplate>
</TreeView>
```

* **`SelectedItem`** (`Bindable<object>`, 양방향): 현재 선택된 데이터 아이템(또는 정적으로 선언한 경우 `TreeViewItem` 자체)입니다.
* **`IsExpandedBinding`**: 예를 들어 `IsExpandedBinding="{Bind IsExpanded}"`를 주면 각 노드의 펼침 상태가 데이터 모델의 `Bindable<bool> IsExpanded` 프로퍼티와 양방향으로 묶입니다!
* **지연 자식 생성**: 각 노드의 하위 자식 컨테이너들은 그 노드가 **처음으로 펼쳐질 때(`realizeChildren`)** 생성됩니다.
* **아직 생성되지 않은 깊은 노드까지 찾아가는 `ScrollIntoView(object item)`**:
  * WPF의 기본 `TreeView.BringIntoView`는 이미 펼쳐져서 컨테이너가 만들어진 노드만 찾을 수 있다는 고질적인 한계가 있습니다.
  * 반면 OsuXaml의 `TreeView.ScrollIntoView(item)`는 **`BindingScope.ForReading()`을 사용해 데이터 모델의 `HierarchicalDataTemplate` 자식 리스트를 깊이 우선(DFS)으로 순회하여 목표 아이템의 경로를 찾아낸 뒤, 경로상의 모든 조상 노드를 자동으로 펼치고 컨테이너를 생성하여 정확히 그 위치로 스크롤**합니다!
* **키보드 조작**:
  * `Up` / `Down`: 보이는 이전/다음 노드로 이동 (가상화로 아직 안 만들어진 노드도 자동 생성하며 이동).
  * `Right`: 접힌 노드는 펼치고, 이미 펼쳐진 노드는 첫 번째 자식 노드로 진입.
  * `Left`: 펼쳐진 노드는 접고, 접힌 노드는 부모 노드로 이동.
  * `Home` / `End`, `KeypadPlus`(펼치기) / `KeypadMinus`(접기), 헤더 더블클릭(펼침 토글).

---

## 6. `DataGrid` 완벽 가이드 (`src/OsuXaml/Controls/DataGrid.cs`)

스프레드시트 형태의 강력한 표 컨트롤입니다. 고정 헤더, 가로/세로 격자선, 교차 행 배경색(`AlternatingRowBackground`), 정렬, 열 리사이즈, **인플레이스 셀 편집**, 그리고 **리플렉션 없는 빌드 타임 열 자동 생성(`AutoGenerateColumns`)**을 지원합니다.

### 6.1 명시적 컬럼 선언과 3가지 컬럼 타입

```xml
<DataGrid ItemsSource="{Bind People}"
          SelectedItem="{Bind SelectedPerson}"
          AlternatingRowBackground="#232334"
          GridLinesVisibility="All">
  <DataGrid.Columns>
    <!-- 1. 텍스트 컬럼 (Bindable<string> 및 숫자 Bindable<int/long/float/double/decimal> 편집 지원) -->
    <DataGridTextColumn Header="Name" Binding="{Bind Name}" Width="*" />
    <DataGridTextColumn Header="Age" Binding="{Bind Age}" Width="70" StringFormat="{}{0} yrs" />
    <DataGridTextColumn Header="Role" Binding="{Bind Role}" Width="*" IsReadOnly="True" />

    <!-- 2. 체크박스 컬럼 (원클릭 즉시 토글, bool? 및 IsThreeState 지원) -->
    <DataGridCheckBoxColumn Header="Active" Binding="{Bind Active}" Width="70" />

    <!-- 3. 템플릿 컬럼 (표시용 CellTemplate + 편집용 CellEditingTemplate) -->
    <DataGridTemplateColumn Header="Actions" Width="96" CanUserSort="False">
      <DataGridTemplateColumn.CellTemplate>
        <DataTemplate>
          <Button Content="Remove" Padding="10,2" Click="{Bind RemovePerson, Source=Root}" />
        </DataTemplate>
      </DataGridTemplateColumn.CellTemplate>
    </DataGridTemplateColumn>
  </DataGrid.Columns>
</DataGrid>
```

### 6.2 인플레이스(In-place) 셀 편집 동작
* **편집 시작**: 셀을 **더블클릭**하거나, 행이 선택된 상태에서 **`F2`** 키를 누르거나, 코드에서 `dataGrid.BeginEdit()`(또는 `cell.BeginEdit()`)를 호출하면 셀이 편집기(`DataGridTextEditor` 또는 `CellEditingTemplate`)로 전환됩니다.
* **편집 가능 조건**:
  * `DataGrid.IsReadOnly`와 `DataGridColumn.IsReadOnly`가 `false`여야 합니다.
  * `DataGridTextColumn`의 경우 바인딩된 멤버가 **`Bindable<string>`, `Bindable<int>`, `Bindable<long>`, `Bindable<float>`, `Bindable<double>`, `Bindable<decimal>`** 중 하나이고 `Disabled`가 아니어야 합니다. (일반 `string`이나 `int` 프로퍼티는 자동으로 읽기 전용으로 표시됩니다.)
* **커밋 및 취소**:
  * **`Enter`**를 누르거나 다른 행/외부로 포커스를 옮기면 값을 파싱해 원본 `Bindable`에 기록(`CommitEdit()`)하고 `CellEditEnding` 이벤트를 발생시킵니다. (만약 숫자 컬럼에 `"abc"`처럼 파싱할 수 없는 문자열을 입력하고 커밋하려고 하면 편집이 실패하여 편집 상자가 닫히지 않거나 취소됩니다.)
  * **`Escape`**를 누르면 변경 사항을 버리고 원래 값으로 돌아갑니다 (`CancelEdit()`).

### 6.3 리플렉션 없는 빌드 타임 `AutoGenerateColumns`

컬럼을 일일이 선언하지 않고 `<DataGrid ItemsSource="{Bind People}" />`만 적어도 자동으로 모든 열이 만들어집니다!

```xml
<!-- 컬럼 선언이 없으면 AutoGenerateColumns가 기본으로 켜집니다! -->
<DataGrid ItemsSource="{Bind People}" AutoGeneratingColumn="OnGeneratingColumn" />
```

#### 어떻게 리플렉션 없이 동작하나요? (`XamlCompiler.Resources.cs`)
1. 소스 생성기가 빌드 시점에 `ItemsSource="{Bind People}"`의 아이템 타입(`Person`) 심볼을 읽습니다.
2. 상속 계층의 기반 클래스부터 선언 순서대로 모든 `public` 인스턴스 프로퍼티와 필드를 조사합니다 (컬렉션과 델리게이트는 자동 제외).
3. 각 멤버의 타입에 맞춰 **`bool` / `bool?`은 `DataGridCheckBoxColumn` (`bool?`은 `IsThreeState = true`)**, 나머지는 **`DataGridTextColumn`**을 생성하는 `DataGridAutoColumn` 배열을 `InitializeComponent`에 컴파일해 넣습니다.
4. 멤버가 `Bindable<T>`이면 편집 가능, 일반 프로퍼티이면 `IsReadOnly = true`로 설정됩니다.

#### 모델 클래스에서 사용할 수 있는 데이터 어노테이션 어트리뷰트
자동 생성되는 열의 동작은 모델 클래스(`Person`)에 표준 .NET 어트리뷰트를 붙여 세밀하게 제어할 수 있습니다:

| 어트리뷰트 | 효과 |
| :--- | :--- |
| **`[Browsable(false)]`** 또는 **`[Display(AutoGenerateField = false)]`** | 해당 프로퍼티/필드를 자동 생성 열에서 **제외**합니다. |
| **`[Display(Name = "Full Name")]`** 또는 **`[DisplayName("Full Name")]`** | 컬럼의 **`Header` 제목**을 지정합니다. |
| **`[Display(Order = 1)]`** | 컬럼의 **표시 순서**를 지정합니다 (지정하지 않은 멤버는 기본값 `10000`으로 선언 순서 유지). |
| **`[ReadOnly(true)]`** 또는 **`[Editable(false)]`** | `Bindable<T>` 멤버라도 **편집을 금지(`IsReadOnly = true`)**합니다. |

또한 런타임에 각 열이 추가되기 직전에 **`AutoGeneratingColumn`** 이벤트(`DataGridAutoGeneratingColumnEventArgs`)가 호출되므로, 코드비하인드에서 특정 열의 너비나 포맷을 바꾸거나 `args.Cancel = true`로 열을 뺄 수도 있습니다.

---

## 7. UI 가상화 (`VirtualizingStackPanel`) 심층 원리

`ListBox`, `ListView`, `DataGrid`는 기본 `ItemsPanel`이 **`VirtualizingStackPanel`**(`src/OsuXaml/Controls/VirtualizingStackPanel.cs`)입니다.
아이템이 100,000개라도 **현재 스크롤 뷰포트에 보이는 행들과 위아래 캐시 여유분(뷰포트 길이의 50%, 최소 48px)에 대해서만 Drawable 컨테이너를 생성**합니다.

### 7.1 가상화 설정 첨부 속성

```xml
<!-- 1. 컨테이너 재활용 모드 켜기 (스크롤 밖으로 나간 컨테이너를 파괴하지 않고 새 행에 재사용) -->
<ListBox ItemsSource="{Bind People}" VirtualizingPanel.VirtualizationMode="Recycling" />

<!-- 2. 가상화 끄기 (모든 행을 처음부터 전부 생성) -->
<DataGrid ItemsSource="{Bind Rows}" VirtualizingPanel.IsVirtualizing="False" />

<!-- 3. TreeView에서 가상화 켜기 (TreeView는 WPF처럼 명시적으로 True를 줄 때만 가상화됨) -->
<TreeView ItemsSource="{Bind Roots}" VirtualizingPanel.IsVirtualizing="True" />
```
*(첨부 속성 소유자 이름은 `VirtualizingPanel.IsVirtualizing`과 `VirtualizingStackPanel.IsVirtualizing` 둘 다 동일하게 쓸 수 있습니다.)*

### 7.2 `ItemSizeCache`와 Fenwick Tree ($O(\log^2 n)$) 알고리즘

가변 높이 행을 가진 10만 개의 아이템 목록에서 스크롤바를 드래그할 때, 특정 스크롤 오프셋(`offset`)에 몇 번째 아이템이 있는지 선형 탐색($O(n)$)으로 찾으면 매 프레임 렉이 발생합니다.

OsuXaml의 `ItemSizeCache`는 이를 **3개의 1-기반 펜윅 트리(Fenwick Tree / Binary Indexed Tree)**로 해결합니다:
1. `lengthTree`: 이미 한 번이라도 화면에 그려져서 실제 측정된 아이템들의 높이 합을 저장하는 펜윅 트리
2. `measuredTree`: 측정된 아이템의 개수를 저장하는 펜윅 트리
3. `collapsedTree`: `Visibility.Collapsed`인 아이템의 개수를 저장하는 펜윅 트리

* 아직 화면에 보인 적이 없는 아이템은 **지금까지 측정된 아이템들의 평균 높이(`Estimate`)**를 가정합니다. (단, `TreeView` 노드는 하위 트리가 길게 펼쳐져 있더라도 미측정 노드의 평균을 왜곡하지 않도록 자신의 헤더 높이(`TypicalLength`)만 샘플로 제공합니다.)
* 임의의 인덱스 `index`가 시작하는 Y 오프셋 `OffsetOf(index)`는 펜윅 트리 구간 합으로 **$O(\log n)$**에 계산됩니다:
  $$\text{Offset}(i) = \text{measuredLength}(i) + (\text{shown}(i) - \text{measuredCount}(i)) \times \text{Estimate} + \text{shown}(i) \times \text{Spacing}$$
* 스크롤 위치 `offset`에 위치한 아이템 인덱스 `IndexAt(offset)`은 이진 탐색 + 펜윅 질의로 **$O(\log^2 n)$**만에 찾아냅니다!
* **스크롤 앵커 보정 (`keepAnchorInPlace`)**: 위로 스크롤하거나 위쪽 행의 실제 높이가 추정치(`Estimate`)와 달라져서 전체 높이가 변할 때, 현재 화면 맨 위에 보고 있던 행(`anchorIndex`)이 밀려나지 않도록 `ScrollViewer.OffsetScroll`로 스크롤 위치를 같은 양만큼 즉시 보정합니다.
* **컨테이너 유지 규칙**: 화면 밖으로 벗어났더라도 **현재 키보드 포커스를 가진 행**, **`DataGrid`에서 편집 중인 행**, **`TreeView`에서 선택된 노드와 그 조상 노드들**, 그리고 **`ScrollIntoView`로 이동 중인 목표 행**은 가상화로 해제되지 않고 안전하게 유지됩니다.
