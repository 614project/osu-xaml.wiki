# 루트, 콘텐츠, 스크롤 및 네비게이션 컨트롤

이 문서에서는 화면의 기반이 되는 `Theme` 색상 팔레트, `ContentControl` / `HeaderedContentControl` 계층, 루트 컨테이너(`Window`, `UserControl`), 구획 컨트롤(`Border`, `GroupBox`, `Expander`, `TabControl`), 스크롤 컨트롤(`ScrollViewer`, `ScrollBar`, `Thumb`), 그리고 페이지 네비게이션(`Frame`, `Page`, `NavigationService`)을 상세히 다룹니다.

---

## 1. 기본 테마 팔레트 (`OsuXaml.Controls.Theme`)

모든 WPF 스타일 컨트롤은 `Theme` 정적 클래스(`src/OsuXaml/Controls/ContentControl.cs`)에 정의된 다크 테마(Catppuccin Mocha 기반) 색상을 기본값으로 사용하며, 각 요소마다 개별 속성이나 스타일로 덮어쓸 수 있습니다.

| 이름 | Hex 값 | 용도 |
| :--- | :--- | :--- |
| **`Theme.Base`** | `#1e1e2e` | `Window`, `Dialog`의 기본 배경색 |
| **`Theme.Mantle`** | `#181825` | 헤더, `StatusBar`, `Menu`, `ListBox`/`DataGrid`/`Calendar`, 드롭다운 팝업 배경색 |
| **`Theme.Crust`** | `#11111b` | `ToolBarTray` 등 가장 어두운 배경색 |
| **`Theme.Surface`** | `#313244` | `TextBox`, `CheckBox`, `Slider` 트랙, 비활성 버튼 등의 컨트롤 표면색 |
| **`Theme.Hover`** | `#3b3d52` | 컨트롤에 마우스를 올렸을 때의 표면색 |
| **`Theme.Border`** | `#45475a` | 테두리, 구분선(`Separator`), `GridSplitter` 기본색 |
| **`Theme.Overlay`** | `#6c7086` | 플레이스홀더, 스크롤바 Thumb, 비활성/보조 요소 색상 |
| **`Theme.Text`** | `#cdd6f4` | 기본 본문 텍스트 색상 |
| **`Theme.SubtleText`** | `#a6adc8` | 보조 텍스트, 그룹 헤더, 아이콘 기본 색상 |
| **`Theme.Accent`** | `#89b4fa` | 기본 `Button`, 선택 하이라이트, 포커스 테두리, 체크/진행률 강조색 |
| **`Theme.AccentText`** | `#1e1e2e` | `Accent` 배경 위에 놓이는 텍스트/아이콘 색상 |
| **`Theme.Success`** | `#a6e3a1` | 성공 상태 색상 (그린) |
| **`Theme.Warning`** | `#f9e2af` | 경고 아이콘/상태 색상 (옐로우) |
| **`Theme.Danger`** | `#f38ba8` | 오류/삭제 강조 색상 (레드/핑크) |

---

## 2. `ContentControl`과 루트 컨테이너 (`Window`, `UserControl`, `Border`)

### 2.1 `ContentControl` 공통 기능
단일 콘텐츠를 담는 모든 컨트롤(`Border`, `Button`, `CheckBox`, `RadioButton`, `Label`, `ToolTip`, `UserControl`, `Window`, `Page`, `Dialog`, `ListBoxItem` 등)의 기반 클래스입니다.

* **`Content`** (`object`) / **`Child`** (`Drawable`):
  * 문자열을 넣으면 자동으로 `CreateTextContent`(기본 `TextBlock`)로 변환해 표시합니다.
  * `Drawable`을 넣으면(XAML 자식 요소로 작성 포함) 그대로 `Slot`에 담아 표시합니다.
  * 일반 데이터 객체를 넣으면 **`ContentTemplate`**(`DataTemplate`)을 통해 빌드된 뷰를 표시합니다.
* **`Template`** (`ControlTemplate`): 컨트롤의 기본 외형을 교체합니다.
* **외형 및 여백 속성**: `Background`, `Foreground`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `Padding`, `HorizontalContentAlignment`, `VerticalContentAlignment`.

### 2.2 `Window`
애플리케이션 화면의 최상위 루트 컨트롤입니다 (`<Window x:Class="...">`).
* **`Title`**: OS 데스크톱 창의 제목(`host.Window.Title`)을 실시간으로 변경합니다.
* **`PopupLayer` 내장**: `IPopupLayerProvider`를 구현하여 내부에서 열리는 모든 `ComboBox` 드롭다운, `Menu`, `ContextMenu`, `ToolTip`, 모달 `Dialog`가 마스킹에 잘리지 않고 창 최상단에 렌더링되도록 관리합니다.

### 2.3 `UserControl` & `Border`
* **`UserControl`**: 자체 배경이나 테두리가 없는 투명한 `ContentControl`로, 탭 페이지나 재사용 가능한 UI 컴포넌트를 별도의 `.xaml` 파일로 분리할 때 루트 요소로 사용합니다.
* **`Border`**: 하나의 자식 요소 주변에 `Background`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `Padding`을 그려주는 가장 기본적인 장식 컨테이너입니다.

---

## 3. 헤더가 있는 컨테이너 (`HeaderedContentControl`, `GroupBox`, `Expander`)

### 3.1 `HeaderedContentControl`
`Content` 위에 **`Header`**(`object`)와 **`HeaderTemplate`**(`DataTemplate`)을 추가로 가지는 기반 클래스입니다.

### 3.2 `GroupBox`
관련된 컨트롤들을 테두리 상자로 묶고 상단 테두리 바로 위에 굵은 제목(`Header`)을 표시합니다 (`headerAboveBorder: true`).

```xml
<GroupBox Header="AUDIO SETTINGS">
  <StackPanel Spacing="10">
    <CheckBox Content="Mute all sounds" IsChecked="{Bind IsMuted}" />
    <Slider Value="{Bind Volume}" Maximum="100" />
  </StackPanel>
</GroupBox>
```

### 3.3 `Expander`
클릭하면 접히고 펼쳐지는 아코디언 컨트롤입니다.
* **`IsExpanded`** (`Bindable<bool>`): 양방향 바인딩을 지원합니다.
* 값이 바뀔 때마다 왼쪽 화살표 아이콘(`ChevronRight`)이 90도 회전하고, `ContentFraction`이 250ms(`OutQuint`) 동안 `0`에서 `1`로 트랜스폼되면서 `Layout.InvalidateMeasure`를 호출해 **주변 패널 레이아웃 전체가 부드럽게 밀리고 당겨집니다!**
* 헤더에 포커스가 있을 때 `Space` 또는 `Enter` 키로도 토글할 수 있으며, `Expanded` / `Collapsed` 이벤트를 발생시킵니다.

---

## 4. `TabControl`과 `TabItem` (`src/OsuXaml/Controls/TabControl.cs`)

탭 스트립과 선택된 페이지를 보여주는 컨트롤입니다. `Selector`를 상속하므로 `SelectedIndex`와 `SelectedItem`이 양방향 바인딩됩니다.

### 4.1 두 가지 사용 방식

```xml
<!-- 방식 1: 정적 TabItem 선언 -->
<TabControl SelectedIndex="{Bind CurrentTab}" TabStripPlacement="Top">
  <TabItem Header="Layout">
    <local:LayoutPage />
  </TabItem>
  <TabItem Header="Inputs" IsEnabled="False">
    <local:InputsPage />
  </TabItem>
</TabControl>

<!-- 방식 2: ItemsSource + ItemTemplate(탭 헤더용) + ContentTemplate(페이지 본문용) -->
<TabControl ItemsSource="{Bind OpenDocuments}"
            SelectedItem="{Bind ActiveDocument}"
            DisplayMemberPath="Title">
  <TabControl.ContentTemplate>
    <DataTemplate>
      <TextBox Text="{Bind Body}" AcceptsReturn="True" />
    </DataTemplate>
  </TabControl.ContentTemplate>
</TabControl>
```

### 4.2 주요 특징
* **지연 페이지 생성 및 상태 유지**: 각 탭의 페이지(`ContentPresenter`)는 그 탭이 **처음 선택될 때** 생성되며, 다른 탭으로 이동했다가 돌아와도 파괴되지 않고 상태를 그대로 유지합니다.
* **`TabStripPlacement`**: 탭 표시줄 위치를 `Top`(기본), `Bottom`, `Left`, `Right` 중 하나로 지정할 수 있습니다. 선택된 탭 아래(또는 옆)의 액센트 인디케이터 바가 탭 이동 시 250ms 동안 부드럽게 슬라이드합니다.
* **오버플로우 탭 스크롤 (`TabStrip`)**: 탭이 많아져서 탭 표시줄 너비를 넘어가면 자동으로 양 끝에 화살표 스크롤 버튼(`TabStripScrollButton`, 클릭 시 반 페이지 이동 / 누르고 있으면 연속 스크롤)이 나타나고, 마우스 휠로도 탭 표시줄을 스크롤할 수 있으며, 선택된 탭이 항상 화면 안에 들어오도록 자동으로 스크롤(`reveal`)됩니다.
* **키보드 단축키**:
  * 컨트롤 내부 어디에 포커스가 있든 **`Ctrl+Tab`** / **`Ctrl+Shift+Tab`**으로 다음/이전 활성 탭으로 순환 이동할 수 있습니다.
  * 탭 컨트롤 자체에 포커스가 있을 때는 좌/우(측면 탭은 상/하) 화살표, `Home`, `End` 키로 이동합니다.

---

## 5. 스크롤 컨트롤 (`ScrollViewer`, `ScrollBar`, `Thumb`)

### 5.1 `ScrollViewer` (`src/OsuXaml/Controls/ScrollViewer.cs`)
하나의 자식 요소를 감싸 가로·세로 스크롤을 제공합니다.

```xml
<ScrollViewer VerticalScrollBarVisibility="Auto"
              HorizontalScrollBarVisibility="Disabled">
  <StackPanel Spacing="12">
    ...
  </StackPanel>
</ScrollViewer>
```

* **`VerticalScrollBarVisibility`** (기본값 `Visible`) / **`HorizontalScrollBarVisibility`** (기본값 `Disabled`):
  * `Disabled`: 해당 축으로 스크롤하지 않으며, 자식에게 뷰포트 크기를 제한으로 전달합니다 (예: 가로가 `Disabled`이면 내부 `TextBlock(TextWrapping="Wrap")`이 뷰포트 너비에 맞춰 줄바꿈됨).
  * `Auto` / `Visible`: 해당 축으로 무한대(`PositiveInfinity`) 가용 공간을 주어 자식의 전체 크기를 측정하고, 내용이 넘치면 테마가 적용된 둥근 스크롤바를 표시합니다.
  * `Hidden`: 스크롤은 되지만 스크롤바는 숨깁니다.
* **마우스 휠 연동**: 일반 휠은 세로 스크롤을 움직이고, **`Shift + 휠`** 또는 가로 휠은 가로 스크롤을 움직입니다. 더 이상 스크롤할 여지가 없으면 바깥쪽 `ScrollViewer`로 이벤트를 넘깁니다.
* **프로그래매틱 제어 API**:
  * `ScrollIntoView(Drawable descendant, bool animated = true)`
  * `ScrollToTop`, `ScrollToBottom` (`ScrollToStart`, `ScrollToEnd`), `ScrollToLeftEnd`, `ScrollToRightEnd`, `ScrollToHome`
  * `ScrollToVerticalOffset(double offset)`, `ScrollToHorizontalOffset(double offset)`
  * `VerticalOffset`, `HorizontalOffset`, `ViewportWidth`/`Height`, `ExtentWidth`/`Height`, `ScrollableWidth`/`Height`, `ScrollChanged` 이벤트.

### 5.2 독립형 `ScrollBar`와 `Thumb`
`ScrollViewer` 없이 직접 값 범위를 스크롤하고 싶을 때 사용합니다.
* **`ScrollBar`**:
  * `Value`(`Bindable<double>`, 양방향), `Minimum`(기본 `0`), `Maximum`(기본 `100`), `ViewportSize`(보이는 영역 크기 단위, Thumb 길이를 결정), `SmallChange`(화살표 버튼 및 휠 단위, 기본 `1`), `LargeChange`(트랙 클릭 페이지 단위, 기본 `10`), `Orientation`(`Vertical` 기본 / `Horizontal`), `ShowArrows`(양 끝 화살표 표시 여부, 기본 `true`).
  * `Scroll` 이벤트(`ScrollEventArgs`): `ScrollEventType`(`SmallIncrement`, `LargeDecrement`, `ThumbTrack`, `ThumbPosition`, `EndScroll` 등)과 `NewValue`를 전달합니다. Thumb 드래그 중 `Escape`를 누르면 드래그 시작 위치로 복원됩니다.
* **`Thumb`**:
  * 사용자가 마우스로 잡고 드래그할 수 있는 핸들 컨트롤입니다.
  * `DragStarted`(`DragStartedEventArgs`), `DragDelta`(`DragDeltaEventArgs`: `HorizontalChange`, `VerticalChange`), `DragCompleted`(`DragCompletedEventArgs`: `Canceled` 포함) 이벤트와 `CancelDrag()` 메서드를 제공합니다.

---

## 6. 페이지 네비게이션 (`Frame`, `Page`, `NavigationService`)

웹 브라우저나 WPF의 탐색 앱처럼 여러 화면(`Page`)을 앞/뒤 기록(`BackStack` / `ForwardStack`)과 함께 전환할 때 사용합니다 (`src/OsuXaml/Controls/Frame.cs`, `Page.cs`).

### 6.1 `Page` 작성하기

각 화면은 루트가 `<Page>`인 XAML로 작성하며, 페이지 내부 코드비하인드에서는 **`NavigationService`** 프로퍼티를 통해 자신을 호스팅하는 `Frame`을 제어할 수 있습니다.

```xml
<!-- WelcomePage.xaml -->
<Page x:Class="Gallery.WelcomePage"
      x:DataType="local:GalleryViewModel"
      xmlns="osu-xaml" xmlns:x="osu-xaml:x" xmlns:local="clr-namespace:Gallery"
      Title="Welcome">
  <StackPanel Padding="20" Spacing="12">
    <TextBlock Text="{Bind Greeting}" FontSize="26" FontWeight="Bold" />
    <Button Content="Go to People" Click="OnPeople" HorizontalAlignment="Left" />
  </StackPanel>
</Page>
```
```csharp
// WelcomePage.xaml.cs
public partial class WelcomePage : Page
{
    [BackgroundDependencyLoader]
    private void load(GalleryViewModel viewModel) => InitializeComponent(viewModel);

    private void OnPeople() => NavigationService.Navigate(new PeoplePage());
}
```

### 6.2 `Frame` 배치 및 사용법

```xml
<!-- 내장 네비게이션 바(뒤로/앞으로 버튼 + 현재 Page.Title 표시)를 켜고 첫 페이지를 자식으로 배치 -->
<Frame NavigationUIVisibility="Visible">
  <local:WelcomePage />
</Frame>

<!-- 또는 커스텀 뒤로/앞으로 버튼을 Frame의 CanGoBack / CanGoForward에 바인딩 -->
<DockPanel>
  <StackPanel DockPanel.Dock="Top" Orientation="Horizontal" Spacing="8">
    <Button Content="Back" Click="{Bind GoBack, ElementName=mainFrame}"
            IsEnabled="{Bind CanGoBack, ElementName=mainFrame}" />
    <Button Content="Forward" Click="{Bind GoForward, ElementName=mainFrame}"
            IsEnabled="{Bind CanGoForward, ElementName=mainFrame}" />
  </StackPanel>
  <Frame x:Name="mainFrame" />
</DockPanel>
```

### 6.3 `Frame`의 핵심 동작과 단축키
* **인스턴스 보존 히스토리**: `Navigate(newPage)`로 이동하면 이전 페이지는 파괴되지 않고 `BackStack`에 살아남습니다. 따라서 `GoBack()`으로 돌아오면 이전에 선택해 두었던 리스트 항목이나 스크롤 위치, 입력값이 그대로 유지됩니다! (새로운 페이지로 `Navigate`할 때 잘려 나가는 `ForwardStack`의 페이지들이나 `RemoveBackEntry()`로 제거된 페이지는 자동으로 `Dispose`됩니다.)
* **전환 애니메이션**: 새 페이지로 이동할 때는 오른쪽에서 왼쪽으로, 뒤로 갈 때는 왼쪽에서 오른쪽으로 250ms 동안 슬라이드 & 페이드 전환됩니다.
* **단축키 및 마우스 버튼**:
  * 마우스의 **측면 뒤로/앞으로 버튼 (`MouseButton.Button1` / `Button2`)** 지원
  * 키보드 **`Alt + Left`** (뒤로) / **`Alt + Right`** (앞으로) 지원
* **이벤트**:
  * `Navigating` (`NavigatingCancelEventArgs`): 이동 전에 호출되며 `args.Cancel = true`로 이동을 취소할 수 있습니다.
  * `Navigated` (`NavigationEventArgs`): 이동이 완료된 후 호출됩니다 (`NavigationMode.New`, `Back`, `Forward`).
* **`NavigationUIVisibility`**: `Hidden`(기본값), `Automatic`(히스토리가 있을 때만 상단 네비게이션 바 표시), `Visible`(항상 상단 바 표시).
* 페이지 하위 깊숙한 곳에 있는 컨트롤에서도 `NavigationService.GetNavigationService(drawable)` 정적 메서드로 언제든 소속 `Frame`의 `NavigationService`를 찾을 수 있습니다.
