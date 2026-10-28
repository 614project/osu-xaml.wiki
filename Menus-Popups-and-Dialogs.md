# 메뉴, 팝업, 툴팁 및 모달 대화상자

이 문서에서는 마스킹이나 스크롤 컨테이너에 가려지지 않고 화면 최상단에 열리는 오버레이 계층(`PopupLayer`)과 이를 활용하는 `Popup`, `Menu`, `ContextMenu`, `ToolBar`, `StatusBar`, `ToolTip`, 그리고 비동기 모달 대화상자(`Dialog`, `MessageBox`)를 상세히 설명합니다.

---

## 1. `PopupLayer` 아키텍처 (`src/OsuXaml/Controls/Popup.cs`)

osu!framework에서는 부모 컨테이너에 `Masking = true`가 켜져 있으면 그 안의 자식 Drawable이 부모 영역 밖으로 그려질 수 없습니다.
따라서 `ScrollViewer`나 작은 `Border` 안에 있는 `ComboBox`의 드롭다운, `ContextMenu`, `ToolTip`이 잘리지 않고 열리려면 최상위 레이어가 필요합니다.

* **`Window`의 기본 `PopupLayer`**: `<Window>` 루트 컨트롤은 생성 시 자동으로 최상단(`Depth = float.MinValue`)에 `PopupLayer`를 가집니다.
* **`Window`가 없는 앱에서의 자동 폴백**: `TodoApp`처럼 루트가 `Window`가 아닌 일반 `CompositeDrawable`이더라도, 팝업·툴팁·컨텍스트 메뉴·커서가 사용되면 `PopupLayer.Find(from)`가 자동으로 `Game` 인스턴스에 `PopupLayer`를 추가해 줍니다!
* **`PopupLayer` 내부의 레이어 순서 (아래에서 위 순서)**:
  1. `DismissArea`: 열려 있는 팝업(`StaysOpen == false`) 바깥을 클릭했을 때 팝업을 닫아주는 투명 감지 영역
  2. `contextMenus`: `ContextMenuService`로 등록된 컨텍스트 메뉴 호스트
  3. `roots`: 열려 있는 모든 `Popup`들의 콘텐츠(`PopupRoot`)
  4. `modals`: 열려 있는 모달 대화상자(`ModalHost`) 스택 (각 `ModalHost`는 자기 내부용 `PopupLayer`를 또 가짐!)
  5. `ModalCover`: 멀티 윈도우 환경에서 다른 창의 모달이 열렸을 때 현재 창을 어둡게 덮고 입력을 차단하는 커버
  6. `toolTips`: 항상 맨 위에 그려지는 `ToolTipHost`

---

## 2. `Popup`

임의의 콘텐츠를 기준 요소(`PlacementTarget`) 주변에 띄우는 컨트롤입니다. 선언된 위치에서는 레이아웃 공간을 전혀 차지하지 않습니다.

```xml
<Button x:Name="helpBtn" Content="Show Help" Click="OnTogglePopup" />
<Popup IsOpen="{Bind IsHelpOpen}"
       PlacementTarget="{Binding ElementName=helpBtn}"
       Placement="Bottom"
       VerticalOffset="4">
  <Border Background="#181825" BorderBrush="#45475a" BorderThickness="1" CornerRadius="8" Padding="12">
    <TextBlock Text="Click outside or press Escape to close!" />
  </Border>
</Popup>
```

* **`IsOpen`** (`Bindable<bool>`, 양방향): `true`가 되면 `PopupLayer`에 나타나며 `Opened` / `Closed` 이벤트가 발생합니다.
* **`Placement`** (`PlacementMode`):
  * `Bottom` *(기본값)*: 타겟 아래쪽에 배치 (아래쪽 공간이 부족하면 자동으로 타겟 위쪽으로 뒤집힘!).
  * `Top`: 타겟 위쪽에 배치 (위쪽 공간이 부족하면 아래쪽으로 뒤집힘).
  * `Right` / `Left`: 타겟 오른쪽 / 왼쪽에 배치 (공간 부족 시 반대편으로 뒤집힘).
  * `Mouse`: 팝업이 열릴 때의 마우스 포인터 위치에 배치.
  * `Center`: 타겟 정중앙에 배치.
* **`HorizontalOffset` / `VerticalOffset`**: 배치 위치에서 추가로 이동할 오프셋(픽셀). 화면 밖으로 나가지 않도록 항상 창 경계 안으로 클램핑됩니다.
* **`StaysOpen`** (`bool`, 기본값 `false`): `false`이면 팝업 바깥을 클릭하거나 **`Escape`** 키를 누를 때 자동으로 닫힙니다.
* **`MatchTargetWidth`** (`bool`): `true`이면 팝업 콘텐츠의 가로 너비를 `PlacementTarget`의 너비와 똑같이 맞춥니다 (`ComboBox` 드롭다운에서 사용).

---

## 3. `Menu`, `ContextMenu`, `MenuItem`

### 3.1 상단 메뉴바 (`Menu`)

```xml
<Menu DockPanel.Dock="Top">
  <MenuItem Header="_File">
    <MenuItem Header="_New" InputGestureText="Ctrl+N" Click="{Bind NewFile}">
      <MenuItem.Icon><Icon Kind="Solid.File" Size="14" /></MenuItem.Icon>
    </MenuItem>
    <MenuItem Header="_Open..." InputGestureText="Ctrl+O" Click="{Bind OpenFile}" />
    <Separator />
    <MenuItem Header="_Recent files">
      <MenuItem Header="MainWindow.xaml" Click="{Bind OpenFile}" />
      <MenuItem Header="ListsPage.xaml" Click="{Bind OpenFile}" />
    </MenuItem>
  </MenuItem>
  <MenuItem Header="_View">
    <MenuItem Header="_Word wrap" IsCheckable="True" IsChecked="{Bind WordWrap}" />
    <MenuItem Header="_Status bar" IsCheckable="True" IsChecked="{Bind ShowStatusBar}" />
  </MenuItem>
</Menu>
```

### 3.2 우클릭 컨텍스트 메뉴 (`ContextMenu`)

모든 `Drawable` 요소에 `<요소.ContextMenu>`(또는 `<ContextMenuService.ContextMenu>`, `ContextMenu="{StaticResource ...}"`)로 부착할 수 있으며, 해당 요소를 **마우스 오른쪽 클릭**하면 마우스 위치에 열립니다.

```xml
<DataGrid ItemsSource="{Bind People}">
  <DataGrid.ContextMenu>
    <ContextMenu>
      <MenuItem Header="_Add person" Click="{Bind AddPerson}" />
      <MenuItem Header="_Remove selected" Click="{Bind RemoveSelected}" />
    </ContextMenu>
  </DataGrid.ContextMenu>
</DataGrid>
```

### 3.3 `MenuItem` 주요 기능 및 키보드 탐색
* **액세스 키 (`_`)**: `Header="_File"`처럼 `_`를 적으면 화면에는 `"File"`로 표시되고, **`Alt + F`**로 상단 메뉴를 열거나 메뉴가 열린 상태에서 **`N`**, **`O`** 등의 글자 키만 눌러 해당 항목을 즉시 실행할 수 있습니다!
* **체크 가능 메뉴 (`IsCheckable="True"`)**: 클릭할 때마다 `IsChecked`(`Bindable<bool>`, 양방향)가 토글되고 왼쪽에 체크 아이콘이 표시됩니다.
* **`StaysOpenOnClick="True"`**: 항목을 클릭해도 메뉴가 닫히지 않고 열린 채로 유지됩니다.
* **`Click` 이벤트 / `Command` / `Action` 프로퍼티**: 클릭 시 실행할 동작을 지정합니다. 메뉴를 클릭해도 기존 컨트롤의 키보드 포커스를 빼앗지 않으므로(`ChangeFocusOnClick => false`), 현재 포커스된 편집 컨트롤에 대한 명령을 안전하게 수행할 수 있습니다.
* **`HierarchicalDataTemplate` 지원**: `Menu`나 `ContextMenu`에도 `ItemsSource`와 `HierarchicalDataTemplate`을 바인딩하여 동적 메뉴 트리를 생성할 수 있습니다.

---

## 4. `ToolBar`, `ToolBarTray`, `StatusBar`, `Separator`

### 4.1 `ToolBar` & `ToolBarTray` (`src/OsuXaml/Controls/ToolBar.cs`)
명령 버튼들과 토글, 콤보박스 등을 한 줄로 깔끔하게 배치하는 도구 모음입니다.

```xml
<ToolBarTray DockPanel.Dock="Top">
  <ToolBar Band="0" BandIndex="0" Header="File">
    <Button Content="New" Click="{Bind NewFile}" ToolTip="New file (Ctrl+N)" />
    <Button Content="Save" Click="{Bind SaveFile}" ToolTip="Save (Ctrl+S)" />
    <Separator />
    <ToggleButton Content="Wrap" IsChecked="{Bind WordWrap}" />
    <ComboBox ItemsSource="{Bind Themes}" SelectedItem="{Bind SelectedTheme}" Width="150" />
  </ToolBar>
</ToolBarTray>
```

* **자동 평탄화 (`flatten`)**: `ToolBar` 안에 일반 `<Button>`이나 `<ToggleButton>`을 넣으면, 별도의 스타일을 지정하지 않아도 자동으로 배경이 투명한 평평한(Flat) 툴바 버튼 스타일로 바뀌고 `<Separator />`는 세로 구분선으로 바뀝니다! (배경색을 직접 지정한 버튼은 그 색상을 그대로 유지합니다.)
* **`ToolBarTray`**: 여러 개의 `ToolBar`를 `Band`(행 번호)와 `BandIndex`(행 내 순서)에 따라 여러 줄(또는 열)로 배치합니다.

### 4.2 `StatusBar` & `StatusBarItem` (`src/OsuXaml/Controls/StatusBar.cs`)
창 하단에 상태 정보를 표시하는 상태 표시줄입니다. 내부적으로 `DockPanel`을 기본 패널로 사용합니다.

```xml
<StatusBar DockPanel.Dock="Bottom">
  <StatusBarItem DockPanel.Dock="Right" Content="{Bind Clicks, StringFormat='{0} clicks'}" />
  <Separator DockPanel.Dock="Right" />
  <StatusBarItem DockPanel.Dock="Right" Content="{Bind SelectedTheme}" />
  <StatusBarItem Content="{Bind Status}" /> <!-- 마지막 항목이 남은 왼쪽~중앙 공간을 채움 -->
</StatusBar>
```

---

## 5. `ToolTip`과 `ToolTipService` (`src/OsuXaml/Controls/ToolTip.cs`)

모든 요소에 간단한 문자열이나 풍부한 UI를 담은 툴팁을 달 수 있습니다.

```xml
<!-- 1. 간단한 문자열(또는 바인딩) 툴팁 -->
<Button Content="Save"
        ToolTip="Save the current document (Ctrl+S)"
        ToolTipService.InitialShowDelay="400"
        ToolTipService.Placement="Bottom" />

<!-- 2. 리치 UI 툴팁 -->
<Border Background="#313244" Padding="12">
  <Border.ToolTip>
    <ToolTip>
      <StackPanel Spacing="4">
        <TextBlock Text="Detailed Card Info" FontWeight="Bold" />
        <TextBlock Text="Tooltips can contain any OsuXaml layout and bindings." Foreground="#a6adc8" />
      </StackPanel>
    </ToolTip>
  </Border.ToolTip>
  <TextBlock Text="Hover over me" />
</Border>
```

* **비입력 요소에서도 완벽 작동 (`ToolTipHost`)**: `TextBlock`이나 `Border`처럼 마우스 이벤트를 직접 소비하지 않는 요소에 `ToolTip`을 달아도, `PopupLayer`의 `ToolTipHost`가 마우스 위치를 폴링하여 가장 깊은 가시 요소를 찾아 툴팁을 띄워줍니다.
* **지연 시간 (`InitialShowDelay` & `BetweenShowDelay`)**: 기본 `500`ms 동안 마우스를 올려두면 부드럽게 페이드인되며, 툴팁이 닫힌 직후 `100`ms(`BetweenShowDelay`) 이내에 다른 툴팁 요소로 마우스를 옮기면 대기 시간 없이 즉시 다음 툴팁이 나타납니다.

---

## 6. 모달 대화상자 (`Dialog` & `MessageBox`)

### 6.1 왜 `await`를 사용하나요? (비동기 모달 설계)
WPF의 `window.ShowDialog()`나 `MessageBox.Show()`는 사용자가 창을 닫을 때까지 호출 스레드를 블로킹(중첩 메시지 루프 구동)합니다. 하지만 osu!framework의 단일 Update 스레드를 블로킹하면 게임 전체의 렌더링과 입력이 멈추게 됩니다.

따라서 OsuXaml의 **`Dialog.ShowDialog(owner)`**와 **`MessageBox.Show(owner, ...)`**는 **`Task<bool?>`** 및 **`Task<MessageBoxResult>`**를 반환하며, 코드비하인드에서 **`async / await`**로 간결하게 작성합니다!

### 6.2 `MessageBox` 사용법 (`src/OsuXaml/Controls/MessageBox.cs`)

```csharp
private async void OnDeleteClicked()
{
    MessageBoxResult result = await MessageBox.Show(
        owner: this,
        messageBoxText: "Delete 3 selected files?\nThis action cannot be undone.",
        caption: "Confirm Delete",
        button: MessageBoxButton.YesNoCancel,
        icon: MessageBoxImage.Warning,
        defaultResult: MessageBoxResult.No);

    if (result == MessageBoxResult.Yes)
    {
        viewModel.DeleteSelected();
    }
}
```

* **`MessageBoxButton`**: `OK`, `OKCancel`, `YesNo`, `YesNoCancel`
* **`MessageBoxImage`**: `None`, `Information` (`Asterisk`), `Question`, `Warning` (`Exclamation`), `Error` (`Hand`, `Stop`) — 각 종류에 맞는 FontAwesome 아이콘과 테마 강조색(`Accent`, `Warning`, `Danger`)으로 표시됩니다.
* **`MessageBoxResult`**: `None`, `OK`, `Cancel`, `Yes`, `No`
* `Enter` 키는 기본 버튼(`defaultResult`)을 누르고, `Escape` 키나 우측 상단 닫기(`X`) 버튼은 `Cancel`(`YesNo` 박스는 `No`, `OK` 박스는 `OK`)을 반환합니다.

### 6.3 커스텀 `<Dialog>` 만들기 (`src/OsuXaml/Controls/Dialog.cs`)

복잡한 입력 폼을 가진 모달 대화상자는 루트가 `<Dialog>`인 XAML 파일로 만듭니다.

```xml
<!-- SettingsDialog.xaml -->
<Dialog
    xmlns="osu-xaml"
    xmlns:x="osu-xaml:x"
    xmlns:local="clr-namespace:Gallery"
    x:Class="Gallery.SettingsDialog"
    x:DataType="local:GalleryViewModel"
    Title="Settings"
    MinWidth="420"
    MaxWidth="460">

  <StackPanel Spacing="14">
    <Grid ColumnDefinitions="Auto,*" RowDefinitions="Auto,Auto" ColumnSpacing="12" RowSpacing="12">
      <Label Content="_Name" Target="{Binding ElementName=nameBox}" VerticalAlignment="Center" />
      <TextBox x:Name="nameBox" Grid.Column="1" Text="{Bind Name}" />
      <TextBlock Grid.Row="1" Text="Volume" VerticalAlignment="Center" />
      <Slider Grid.Row="1" Grid.Column="1" Value="{Bind Volume}" Maximum="100" />
    </Grid>
    <CheckBox Content="Enable notifications" IsChecked="{Bind Notifications}" />

    <StackPanel Orientation="Horizontal" Spacing="8" HorizontalAlignment="Right" Margin="0,6,0,0">
      <!-- IsDefault="True": 다이얼로그 어디서나(텍스트박스 안에서도!) Enter를 누르면 클릭됨 -->
      <Button Content="Save" IsDefault="True" Click="OnSave" />
      <!-- IsCancel="True": Escape를 누르거나 이 버튼을 클릭하면 자동으로 DialogResult = false로 닫힘 -->
      <Button Content="Cancel" IsCancel="True" Background="#45475a" Foreground="#cdd6f4" />
    </StackPanel>
  </StackPanel>
</Dialog>
```

```csharp
// SettingsDialog.xaml.cs
public partial class SettingsDialog : Dialog
{
    [BackgroundDependencyLoader]
    private void load(GalleryViewModel viewModel) => InitializeComponent(viewModel);

    // DialogResult에 값을 설정하면 즉시 다이얼로그가 닫히고 ShowDialog()의 Task가 그 값으로 완료됩니다!
    private void OnSave() => DialogResult = true;
}

// 호출하는 쪽 (예: MainWindow.xaml.cs)
private async void OnOpenSettings()
{
    bool? saved = await new SettingsDialog().ShowDialog(this);
    if (saved == true)
    {
        // 저장 완료 처리
    }
}
```

### 6.4 `Dialog`와 `ModalHost`의 세심한 동작들
* **타이틀바 드래그 이동**: 상단 제목 표시줄(`TitleBar`)을 마우스로 잡고 창 안에서 자유롭게 드래그해 옮길 수 있습니다 (`ShowCloseButton="False"`와 빈 `Title`을 주면 타이틀바를 숨길 수도 있습니다).
* **`IsDefault`와 `TextBox` 연동**: 다이얼로그 안의 일반 `TextBox`나 `PasswordBox`에서 텍스트를 입력하고 `Enter`를 쳐서 커밋하면, 다이얼로그가 이를 감지해 자동으로 `IsDefault="True"` 버튼을 클릭해 줍니다!
* **`Closing` 이벤트로 닫기 취소**: `dialog.Closing += args => { if (!IsValid) args.Cancel = true; };`처럼 닫기를 취소하면 설정하려던 `DialogResult`가 초기화되고 창이 열린 채로 유지됩니다.
* **앱 전체(멀티 윈도우) 모달 및 중첩 모달 지원**:
  * 한 게임 안에 여러 개의 `Window`가 있을 때 한 창에서 모달 대화상자를 열면, 다른 `Window`들도 `ModalCover`로 함께 어두워지며 클릭·호버·휠·키보드·메뉴·툴팁 입력이 모두 차단됩니다.
  * 다이얼로그 안에서 또 다른 다이얼로그(`MessageBox` 등)를 열면 위에 쌓이며, 항상 가장 나중에 열린 최상단 다이얼로그만 입력을 받고 닫힐 때 이전 포커스를 정확히 복원합니다.
