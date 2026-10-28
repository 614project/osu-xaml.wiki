# 레이아웃 시스템과 패널 컨트롤

osu!framework의 기본 레이아웃은 `Anchor`, `Origin`, `RelativeSizeAxes`, `AutoSizeAxes`를 조합하는 방식이지만, 복잡한 폼이나 유동적인 데스크톱 UI를 구성할 때는 WPF의 **Measure(측정) $\rightarrow$ Arrange(배치) 2-패스 레이아웃**이 훨씬 직관적이고 강력합니다.

OsuXaml은 osu!framework 위에 WPF와 호환되는 정교한 2-패스 레이아웃 엔진과 7종의 패널/컨테이너(`Grid`, `GridSplitter`, `StackPanel`, `WrapPanel`, `DockPanel`, `Canvas`, `UniformGrid`, `Viewbox`)를 구현했습니다.

---

## 1. OsuXaml 레이아웃 엔진의 내부 원리

### 1.1 `ILayoutElement`와 `Measure` / `Arrange`

`src/OsuXaml/Controls/Layout.cs`에 정의된 **`ILayoutElement`** 인터페이스는 요소가 원하는 크기를 보고하는 규약입니다:

```csharp
public interface ILayoutElement
{
    Vector2 Measure(Vector2 availableSize);
    bool ReportsMeasureChanges => false;
}
```

* **`ILayoutElement`를 구현한 컨트롤** (`Panel`, `ContentControl`, `TextBlock`, `TextBox`, `ItemsControl`, `Shape`, `Image`, `Viewbox` 등): 부모 패널이 건네준 가용 크기(`availableSize`) 안에서 자신이 필요한 크기(`desiredSize`)를 직접 계산해 반환합니다.
* **일반 osu!framework `Drawable`** (`Box`, `SpriteText`, `BasicButton`, `FillFlowContainer` 등): `ILayoutElement`를 구현하지 않아도 패널 안에 그대로 넣을 수 있습니다! `Layout.Measure`가 자동으로 `AutoSizeAxes`(또는 `SpriteText`의 자체 크기)와 명시적 `Width`/`Height`를 읽어 크기를 계산합니다.

### 1.2 `Slot`: 정렬과 여백(Margin)을 담당하는 래퍼

패널에 자식 `Drawable`을 추가하면 패널은 자식을 **`Slot`**(`src/OsuXaml/Controls/Slot.cs`)이라는 내부 `Container`로 한 겹 감싸서 관리합니다.

1. **왜 `Margin`을 `Slot.Padding`으로 바꾸나요?**
   * osu!framework에서 `RelativeSizeAxes = Axes.Both`인 자식에게 `Margin`을 주면 부모 크기를 줄이지 않아 밖으로 삐져나갑니다.
   * `Slot`은 자식의 `Margin`을 가져와 자신의 `Padding`으로 설정하고 자식의 `Margin`은 `0`으로 비웁니다. 덕분에 자식이 `Stretch`될 때도 `Margin`만큼 정확히 안쪽으로 여백이 확보됩니다! (자식이 슬롯에서 분리될 때는 `Detach()`가 원래 `Margin`과 크기를 그대로 복원합니다.)
2. **정렬 (`HorizontalAlignment` / `VerticalAlignment`) 규칙**:
   * 기본값은 WPF와 동일하게 **`Stretch`**입니다.
   * **명시적 크기(`Width`/`Height`)도 없고 `AutoSizeAxes`도 없는 자식**: `Stretch`일 때 `RelativeSizeAxes`를 켜서 슬롯을 가득 채웁니다.
   * **명시적 크기가 있는 자식** (예: `Width="100"`): `Stretch`일 때 WPF와 동일하게 슬롯의 **가운데(`Anchor.x1` / `y1`)**에 놓입니다.
   * **내용 크기인 자식** (예: `TextBlock`, `AutoSizeAxes` 컨테이너): `Stretch`일 때 **시작 위치(좌측/상단, `Anchor.x0` / `y0`)**에 놓입니다.
   * `Left` / `Center` / `Right` 및 `Top` / `Center` / `Bottom`을 지정하면 해당 `Anchor`와 `Origin`으로 배치됩니다.

### 1.3 스마트 레이아웃 무효화 (`InvalidateMeasure` & 프레임 캐싱)

패널은 **바뀐 것이 있을 때만** 자식을 다시 측정하고 배치합니다 (`Panel.cs`):
* 자식이 추가·제거되거나, 자식의 크기/존재 여부(`Invalidation.DrawSize | Invalidation.Presence`)가 바뀌거나, 첨부 속성(`Grid.Row`, `Visibility`, `HorizontalAlignment` 등) 또는 패널 속성(`Spacing`, `RowDefinitions` 등)이 바뀌면 **`Layout.InvalidateMeasure`**가 호출되어 해당 패널과 바깥 패널들의 `layoutVersion`을 올립니다.
* 아무것도 바뀌지 않은 프레임에서는 `UpdateAfterChildren`에서 이전 프레임의 측정/배치 결과를 그대로 재사용하므로 **레이아웃 비용이 0**입니다.
* **고정 크기 경계 최적화 (`Slot.HasFixedSize`)**: 가로·세로 크기가 모두 명시되어 있거나 `Visibility.Collapsed`인 자식 내부에서 일어난 크기 변화는 그 자식이 부모에게 요구하는 크기를 절대 바꾸지 못하므로, `Layout.InvalidateMeasure`가 그 슬롯에서 즉시 멈추고 바깥 패널까지 전파되지 않습니다!

### 1.4 `Visibility` (`Visible`, `Hidden`, `Collapsed`)

모든 요소에 전역 속성으로 `Visibility`를 지정할 수 있습니다:
* **`Visible`** *(기본값)*: 화면에 보이고 레이아웃 공간을 차지합니다 (`Alpha = 1`).
* **`Hidden`**: 화면에는 보이지 않지만(`Alpha = 0`), 패널 안에서 **원래 차지하던 공간은 그대로 유지**합니다.
* **`Collapsed`**: 화면에도 보이지 않고(`Alpha = 0`), `Layout.Measure`가 `(0, 0)`을 반환하며 `StackPanel`의 `Spacing` 계산에서도 제외되어 **공간을 전혀 차지하지 않습니다.**

---

## 2. `Grid`와 `GridSplitter`

### 2.1 `Grid` (`src/OsuXaml/Controls/Grid.cs`)

가장 활용도가 높은 표 형태의 레이아웃 패널입니다. 행(`RowDefinitions`)과 열(`ColumnDefinitions`)을 **픽셀(`120`)**, **콘텐츠 크기(`Auto`)**, **비율 가중치(`*`, `2*`)**로 정의합니다.

#### 축약 문자열 표기법 vs WPF 요소 표기법
```xml
<!-- 1. 간결한 문자열 속성 표기법 (빌드 시점에 문법 검증!) -->
<Grid ColumnDefinitions="110,*,2*,Auto"
      RowDefinitions="Auto,Auto,*"
      ColumnSpacing="12"
      RowSpacing="16"
      Padding="24">
  <TextBlock Text="Volume" VerticalAlignment="Center" />
  <Slider Grid.Column="1" Grid.ColumnSpan="2" Value="{Bind Volume}" />
  <TextBlock Grid.Column="3" Text="{Bind Volume, StringFormat='{0:0}%'}" />
</Grid>

<!-- 2. MinWidth / MaxWidth / MinHeight / MaxHeight 제약이 필요할 때는 WPF 요소 표기법 -->
<Grid>
  <Grid.ColumnDefinitions>
    <ColumnDefinition Width="3*" MinWidth="200" />
    <ColumnDefinition Width="Auto" />
    <ColumnDefinition Width="2*" MinWidth="150" MaxWidth="400" />
  </Grid.ColumnDefinitions>
</Grid>
```

#### `Grid`의 주요 속성 및 첨부 속성
| 속성 | 타입 | 설명 |
| :--- | :--- | :--- |
| **`RowDefinitions`** | `GridLengthCollection` | 행 높이 정의 목록. 비워두면 `*` 행 1개로 동작합니다. |
| **`ColumnDefinitions`** | `GridLengthCollection` | 열 너비 정의 목록. 비워두면 `*` 열 1개로 동작합니다. |
| **`RowSpacing` / `ColumnSpacing`** | `float` | 행 사이 / 열 사이의 간격(픽셀)입니다. |
| **`Grid.Row` / `Grid.Column`** | `int` (첨부 속성) | 자식이 놓일 행/열 번호 (0부터 시작, 범위를 벗어나면 양 끝으로 클램핑). |
| **`Grid.RowSpan` / `Grid.ColumnSpan`** | `int` (첨부 속성) | 자식이 가로질러 차지할 행/열 개수 (기본값 `1`). |

#### `Grid` 트랙 크기 해결 알고리즘 (`solveTracks`)
1. **열(Column) 먼저 해결 후 행(Row) 해결**:
   * 먼저 각 자식을 열 기준으로 측정하여 열 너비들을 확정한 뒤, **확정된 열 너비를 가용 너비로 삼아 다시 자식들을 측정**해 행 높이를 구합니다.
   * 덕분에 `*` 열 안에 있는 `TextBlock(TextWrapping="Wrap")`이 열 너비에 맞춰 몇 줄로 줄바꿈되는지 정확히 계산하여 `Auto` 행의 높이가 늘어납니다!
2. **여러 칸에 걸친 자식(Span) 분배 규칙 (`fitSpan`)**:
   * WPF의 `EnsureMinSizeInDefinitionRange` 규칙을 충실히 따릅니다.
   * 남은 공간을 나누는 `*` 트랙을 지나는 Span 자식은 트랙 확장 계산에 관여하지 않습니다.
   * 걸친 트랙들이 모두 `Auto`이면 부족한 크기를 똑같이 나누어 늘립니다.
   * `Auto`와 픽셀(또는 무한 공간에서의 `*`) 트랙이 섞여 있으면 **`Auto`가 아닌 트랙을 먼저 늘려서 `Auto` 트랙은 자기 콘텐츠에 딱 맞게 유지**합니다.
3. **가중치(`*`) 트랙과 `Min`/`Max` 한계 해결 (`shareStars`)**:
   * 남은 공간을 `*` 가중치 비율대로 나누되, 어떤 트랙이 `MinWidth`나 `MaxWidth`에 걸리면 그 트랙을 한계값에 고정하고 남은 공간을 나머지 `*` 트랙들끼리 다시 분배합니다.

---

### 2.2 `GridSplitter` (`src/OsuXaml/Controls/GridSplitter.cs`)

`Grid` 안에 배치하여 사용자가 마우스로 드래그하거나 키보드 화살표로 양옆 열(또는 위아래 행)의 크기를 실시간으로 조절할 수 있게 해주는 분할 바입니다.

```xml
<Grid>
  <Grid.ColumnDefinitions>
    <ColumnDefinition Width="3*" MinWidth="200" />
    <ColumnDefinition Width="Auto" />
    <ColumnDefinition Width="2*" MinWidth="160" />
  </Grid.ColumnDefinitions>

  <Border Grid.Column="0" Background="#181825" />
  <!-- 1번 열에 독자적으로 배치되어 0번 열과 2번 열의 크기를 조절 -->
  <GridSplitter Grid.Column="1" Width="6" ToolTip="Drag to resize" />
  <Border Grid.Column="2" Background="#181825" />
</Grid>
```

* **기본 정렬의 편리함**: WPF의 `GridSplitter`는 기본 정렬이 `Right`여서 별도 설정이 필요하지만, OsuXaml의 `GridSplitter`는 기본 정렬이 `Stretch`(`PreviousAndNext`)이므로 자기 전용 열(`Grid.Column="1"`)에 두기만 하면 즉시 양옆 열(`0`번과 `2`번)을 조절합니다!
* **가로 분할 바(행 크기 조절)**: `Height="6"`을 주거나 `ResizeDirection="Rows"`를 설정하면 자동으로 수평 바가 되어 위아래 행 높이를 조절하며 마우스 커서도 `SizeNS`(상하 화살표)로 바뀝니다.
* **주요 속성**:
  * `ResizeDirection`: `Auto`(기본), `Columns`, `Rows`
  * `ResizeBehavior`: `BasedOnAlignment`(기본), `PreviousAndNext`, `PreviousAndCurrent`, `CurrentAndNext`
  * `ShowsPreview`: `true`로 설정하면 드래그하는 동안 반투명 프리뷰 바만 움직이고 마우스를 놓을 때 실제 레이아웃을 변경합니다 (`Escape`를 누르면 드래그 취소).
  * `DragIncrement` (기본 `1`px), `KeyboardIncrement` (기본 `10`px: 클릭/포커스 또는 호버 상태에서 화살표 키로 조절).

---

## 3. 기타 패널 컨트롤 (`StackPanel`, `WrapPanel`, `DockPanel`, `Canvas`, `UniformGrid`, `Viewbox`)

### 3.1 `StackPanel`
자식들을 한 줄(세로 또는 가로)로 나열합니다.
* **`Orientation`**: `Vertical`(기본값) 또는 `Horizontal`
* **`Spacing`**: 보이는 자식들 사이의 간격 (`Collapsed` 자식은 간격을 만들지 않음)

```xml
<StackPanel Orientation="Horizontal" Spacing="10">
  <Button Content="Cancel" />
  <Button Content="Save" />
</StackPanel>
```

### 3.2 `WrapPanel`
자식들을 한 줄로 배치하다가 패널 끝에 도달하면 다음 줄로 줄바꿈합니다.
* **`Orientation`**: `Horizontal`(기본값, 가로로 흐르다 아래로 줄바꿈) 또는 `Vertical`(세로로 흐르다 오른쪽으로 줄바꿈)
* **`Spacing`**: 아이템 사이 및 줄 사이의 간격

### 3.3 `DockPanel`
자식들을 순서대로 상/하/좌/우 가장자리에 도킹시키고, 마지막 자식으로 남은 중앙 공간을 채웁니다.
* **`LastChildFill`**: 기본값 `true`. 마지막 자식이 남은 영역 전체를 채웁니다.
* **`DockPanel.Dock`** (첨부 속성): `Left`(기본값), `Top`, `Right`, `Bottom`

```xml
<DockPanel>
  <Menu DockPanel.Dock="Top" />
  <StatusBar DockPanel.Dock="Bottom" />
  <TreeView DockPanel.Dock="Left" Width="220" />
  <Frame /> <!-- 마지막 자식이 남은 영역을 가득 채움 -->
</DockPanel>
```

### 3.4 `Canvas`
절대 좌표로 자식들을 배치합니다. 각 자식은 자신이 원하는 자연 크기(`Measure(∞)`)를 가집니다.
* **`Canvas.Left`**, **`Canvas.Top`**, **`Canvas.Right`**, **`Canvas.Bottom`** (첨부 속성, `float`)
* `Left`가 없으면 `Right` 기준으로 우측에서 띄우고, `Top`이 없으면 `Bottom` 기준으로 하단에서 띄웁니다.

### 3.5 `UniformGrid`
모든 칸의 크기가 동일한 격자에 자식들을 순서대로 배치합니다.
* **`Rows`**, **`Columns`** (`int`): 둘 중 하나만 지정하면 다른 하나는 자식 개수에 맞춰 자동 계산되며, 둘 다 생략하면 정사각형에 가장 가까운 격자($\lceil\sqrt{N}\rceil$)를 자동으로 만듭니다.

### 3.6 `Viewbox`
단일 자식을 자연 크기로 측정·배치한 뒤, 비율을 유지하면서 주어진 공간에 맞게 전체 스케일(`Scale`)을 확대/축소합니다.
* **`Stretch`**: `Uniform`(기본값), `Fill`, `UniformToFill`, `None`
* **`StretchDirection`**: `Both`(기본값), `UpOnly`(확대만 허용), `DownOnly`(축소만 허용)

---

## 4. 패널에 직접 `ItemsSource` + `ItemTemplate` 바인딩하기

`ListBox` 같은 선택/스크롤 기능이 필요 없고 단순히 컬렉션의 각 항목을 패널 안에 나열하고 싶다면, **모든 `Panel`(`StackPanel`, `WrapPanel`, `UniformGrid` 등)과 osu!framework 컨테이너(`FillFlowContainer`, `Container` 등)에 직접 `ItemsSource`와 `ItemTemplate`을 쓸 수 있습니다!**

```xml
<WrapPanel Spacing="8" ItemsSource="{Bind Tags}">
  <WrapPanel.ItemTemplate>
    <Button Content="{Bind}"
            Background="#313244"
            Foreground="#cdd6f4"
            Action="{Bind RemoveTag, Source=Root}" />
  </WrapPanel.ItemTemplate>
</WrapPanel>
```
리스트에 항목이 추가되거나 제거되면 `XamlBinding.Items`가 해당 인덱스의 자식 Drawable만 정확히 삽입/제거하고 바인딩 스코프를 정리합니다.
