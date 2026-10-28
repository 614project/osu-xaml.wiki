# 전체 컨트롤 빠른 참조 치트시트 (Controls Quick Reference)

이 문서는 OsuXaml에서 제공하는 **모든 컨트롤, 주요 프로퍼티, 양방향 바인딩 가능한 `Bindable` 멤버, 이벤트**를 한눈에 찾아볼 수 있는 빠른 참조 사전(Cheat Sheet)입니다.

---

## 1. 목적별 컨트롤 선택 가이드

| 만들고 싶은 UI | 추천 컨트롤 |
| :--- | :--- |
| **앱의 메인 창 / 화면 루트** | `Window` (팝업/모달 레이어 및 OS 창 제목 지원), `UserControl` (재사용 가능한 뷰 조각) |
| **격자형 폼, 비율 분할 레이아웃** | `Grid` + `GridSplitter` (마우스 드래그로 열/행 크기 조절) |
| **상단 메뉴바 + 툴바 + 하단 상태바 + 본문** | `DockPanel` (`Menu`, `ToolBarTray`를 `Top`에, `StatusBar`를 `Bottom`에 도킹) |
| **가로/세로 일렬 배치 또는 자동 줄바꿈 태그** | `StackPanel`, `WrapPanel` |
| **비율 유지 확대/축소** | `Viewbox` (임의의 UI 스케일링), `Image` (텍스처/파일 이미지) |
| **뒤로/앞으로 기록이 남는 화면 이동** | `Frame` + `Page` (`NavigationService`) |
| **탭으로 나뉜 여러 페이지** | `TabControl` + `TabItem` (탭이 넘치면 휠/화살표 스크롤 자동 지원) |
| **접고 펼치는 상세 설정 구역** | `Expander` (부드러운 높이 애니메이션), `GroupBox` (제목이 있는 테두리 상자) |
| **다양한 서식·링크·아이콘이 섞인 문단** | `TextBlock` (`Run`, `Bold`, `Italic`, `Underline`, `LineBreak`, `Hyperlink`, `InlineUIContainer`) |
| **한 줄 또는 여러 줄 텍스트/비밀번호 입력** | `TextBox` (`AcceptsReturn="True"`, `TextWrapping="Wrap"`), `PasswordBox` |
| **대용량 선택 리스트 / 드롭다운** | `ListBox` (기본 가상화), `ComboBox` (`IsEditable` 지원) |
| **정렬·열 크기 조절이 되는 표** | `ListView` + `GridView` (읽기 중심), `DataGrid` (인플레이스 셀 편집 및 `AutoGenerateColumns` 지원) |
| **폴더/파일 등 트리 구조** | `TreeView` + `HierarchicalDataTemplate` |
| **모달 알림창 / 설정 대화상자** | `MessageBox.Show(...)`, `Dialog` (`ShowDialog()`, `IsDefault`, `IsCancel`) |
| **벡터 도형, 차트 선, 커스텀 아이콘** | `Rectangle`, `Ellipse`, `Line`, `Polyline`, `Polygon`, `Path` (`Geometry`), `Icon` |

---

## 2. 양방향(`TwoWay`) 바인딩 프로퍼티 총정리

아래 프로퍼티들은 컨트롤 내부에서 `Bindable<T>` 또는 `BindableList<T>`로 선언되어 있어, `{Bind Prop}`만 적으면 뷰모델의 `Bindable`과 **자동으로 양방향(`TwoWay`) 연결**됩니다.

| 컨트롤 | 프로퍼티 이름 | 컨트롤 측 타입 | 호환되는 뷰모델 바인딩 소스 타입 |
| :--- | :--- | :--- | :--- |
| **`TextBox`** | `Text` (`Current`) | `Bindable<string>` | `Bindable<string>` |
| **`PasswordBox`** | `Password` (`Current`) | `Bindable<string>` | `Bindable<string>` |
| **`CheckBox`** | `IsChecked` | `Bindable<bool?>` | `Bindable<bool?>` **및 `Bindable<bool>` (`BindableBool`)** |
| **`ToggleButton`** | `IsChecked` | `Bindable<bool>` | `Bindable<bool>` (`BindableBool`) |
| **`RadioButton`** | `IsChecked` | `Bindable<bool>` | `Bindable<bool>` (`BindableBool`) |
| **`Expander`** | `IsExpanded` | `Bindable<bool>` | `Bindable<bool>` (`BindableBool`) |
| **`Slider`** | `Value` | `Bindable<double>` | `Bindable<double>` (`BindableDouble`) |
| **`ScrollBar`** | `Value` | `Bindable<double>` | `Bindable<double>` (`BindableDouble`) |
| **`Selector`** (`ListBox`, `ListView`, `DataGrid`, `ComboBox`, `TabControl`) | `SelectedItem` | `Bindable<object>` | `Bindable<object>` **및 임의의 강타입 `Bindable<T>`** |
| **`Selector`** | `SelectedIndex` | `Bindable<int>` | `Bindable<int>` (`BindableInt`) |
| **`ListBox`** (`ListView`, `DataGrid`) | `SelectedItems` | `BindableList<object>` | `BindableList<object>` |
| **`ComboBox`** | `SelectedValue` | `Bindable<object>` | `Bindable<object>` **및 임의의 강타입 `Bindable<T>`** |
| **`ComboBox`** | `Text` | `Bindable<string>` | `Bindable<string>` |
| **`ComboBox`** | `IsDropDownOpen` | `Bindable<bool>` | `Bindable<bool>` |
| **`TreeView`** | `SelectedItem` | `Bindable<object>` | `Bindable<object>` **및 임의의 강타입 `Bindable<T>`** |
| **`TreeViewItem`** | `IsExpanded`, `IsSelected` | `Bindable<bool>` | `Bindable<bool>` (또는 `TreeView.IsExpandedBinding`) |
| **`Popup` / `ContextMenu`** | `IsOpen` | `Bindable<bool>` | `Bindable<bool>` |
| **`MenuItem`** | `IsChecked`, `IsSubmenuOpen` | `Bindable<bool>` | `Bindable<bool>` |
| **`Calendar`** | `SelectedDate` | `Bindable<DateTime?>` | `Bindable<DateTime?>` **및 `Bindable<DateTime>`** |
| **`Calendar`** | `SelectedDates` | `BindableList<DateTime>` | `BindableList<DateTime>` |
| **`Calendar` / `DatePicker`** | `DisplayDate` | `Bindable<DateTime>` | `Bindable<DateTime>` |
| **`DatePicker`** | `SelectedDate` | `Bindable<DateTime?>` | `Bindable<DateTime?>` **및 `Bindable<DateTime>`** |
| **`DatePicker`** | `IsDropDownOpen` | `Bindable<bool>` | `Bindable<bool>` |
| **`ColorPicker`** | `SelectedColor` (`Current`) | `Bindable<Colour4>` | `Bindable<Colour4>` |
| **`Frame`** | `CanGoBack`, `CanGoForward` | `Bindable<bool>` *(읽기 전용 강제)* | 단방향(`OneWay`) 또는 양방향 바인딩 시 항상 실제 히스토리 상태로 유지됨 |

---

## 3. 모든 요소 공통 전역 속성 & 첨부 속성 요약

어떤 `Drawable` 요소에든 작성할 수 있는 속성들입니다.

| 속성 표기 | 제공 클래스 | 타입 및 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| **`HorizontalAlignment`** | `Layout` | `HorizontalAlignment` (`Stretch`) | `Stretch`, `Left`, `Center`, `Right` |
| **`VerticalAlignment`** | `Layout` | `VerticalAlignment` (`Stretch`) | `Stretch`, `Top`, `Center`, `Bottom` |
| **`Visibility`** | `Layout` | `Visibility` (`Visible`) | `Visible`, `Hidden`(자리 차지), `Collapsed`(자리 없음) |
| **`ToolTip`** | `ToolTipService` | `string` / `LocalisableString` / `Drawable` | 마우스 호버 시 툴팁 표시 (`ToolTipService.InitialShowDelay`, `Placement`) |
| **`ContextMenu`** | `ContextMenuService` | `ContextMenu` | 우클릭 시 열리는 컨텍스트 메뉴 |
| **`Cursor`** | `CursorService` | `Cursor` (`Arrow`, `Hand`, `IBeam`, `Wait`...) | 포인터가 요소 위에 있을 때의 시스템 마우스 커서 |
| **`IsDefault` / `IsCancel`** | `DialogService` | `bool` (`false`) | `Dialog` 안의 버튼에서 `Enter` / `Escape` 키 응답 설정 |
| **`Grid.Row` / `Column` / `RowSpan` / `ColumnSpan`** | `Grid` | `int` (`0`, `0`, `1`, `1`) | `Grid` 내의 행/열 위치 및 스팬 범위 |
| **`DockPanel.Dock`** | `DockPanel` | `Dock` (`Left`) | `Left`, `Top`, `Right`, `Bottom` 도킹 위치 |
| **`Canvas.Left` / `Top` / `Right` / `Bottom`** | `Canvas` | `float` (`NaN`) | `Canvas` 내의 절대 좌표 오프셋 |
| **`VirtualizingPanel.IsVirtualizing`** | `VirtualizingPanel` | `bool` (`true`, `TreeView`는 `false`) | `ListBox`, `ListView`, `DataGrid`, `TreeView`의 UI 가상화 활성화 여부 |
| **`VirtualizingPanel.VirtualizationMode`** | `VirtualizingPanel` | `VirtualizationMode` (`Standard`) | `Standard`(해제 후 재생성) 또는 `Recycling`(컨테이너 재사용) |
