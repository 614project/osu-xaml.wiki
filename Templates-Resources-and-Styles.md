# 템플릿, 리소스 및 스타일 시스템

OsuXaml에서 **리소스(`Resources`)**, **스타일(`Style`)**, 그리고 **템플릿(`DataTemplate`, `HierarchicalDataTemplate`, `ControlTemplate`)**은 모두 **빌드 시점에 해석되어 인라인 C# 코드로 컴파일**됩니다.

런타임에 리소스 사전을 뒤지거나 스타일 트리거를 매칭하는 오버헤드가 전혀 없으며, 존재하지 않는 리소스 키나 잘못된 스타일 타겟 타입은 즉시 빌드 오류(`OX0010`, `OX0012`)로 잡힙니다.

---

## 1. 리소스 (`Resources` & `{StaticResource}`)

### 1.1 요소별 `<X.Resources>` 선언과 참조

모든 요소는 `<요소이름.Resources>` 안에 `x:Key`가 붙은 리소스를 선언할 수 있으며, 해당 요소와 그 하위 트리에서 `{StaticResource Key}`(또는 WPF 호환 `{DynamicResource Key}`)로 참조할 수 있습니다.

```xml
<Window x:Class="Demo.MainWindow" xmlns="osu-xaml" xmlns:x="osu-xaml:x">
  <Window.Resources>
    <!-- 1. 리터럴 리소스 (색상, 숫자, 문자열, 지오메트리 등) -->
    <Colour4 x:Key="Warm">#fab387</Colour4>
    <x:Double x:Key="CardRadius">12</x:Double>
    <Geometry x:Key="Heart">M 40,70 C 0,42 0,12 20,6 C 31,3 38,10 40,18 C 42,10 49,3 60,6 C 80,12 80,42 40,70 Z</Geometry>

    <!-- 2. 객체 리소스 (브러시 등 - 참조할 때마다 새 인스턴스 생성 코드로 인라인됨) -->
    <LinearGradientBrush x:Key="Sunset" StartPoint="0,0" EndPoint="1,1">
      <GradientStop Color="#f9e2af" Offset="0" />
      <GradientStop Color="#f38ba8" Offset="1" />
    </LinearGradientBrush>
  </Window.Resources>

  <Border CornerRadius="{StaticResource CardRadius}" Background="#181825" Padding="16">
    <StackPanel Spacing="10">
      <TextBlock Text="Hello Resources" Foreground="{StaticResource Warm}" />
      <Path Data="{StaticResource Heart}" Fill="{StaticResource Sunset}" Width="60" Height="60" Stretch="Uniform" />
    </StackPanel>
  </Border>
</Window>
```

### 1.2 공유 `<ResourceDictionary>` 파일 (앱 전역 리소스)

프로젝트 내에 루트 요소가 `<ResourceDictionary>`이고 `x:Class`가 없는 `.xaml` 파일을 추가하면, WPF의 `App.xaml` 리소스처럼 **프로젝트의 모든 XAML 파일에서 별도의 병합 선언 없이 바로 `{StaticResource}`로 사용할 수 있습니다.**

```xml
<!-- Themes/SharedResources.xaml -->
<ResourceDictionary xmlns="osu-xaml" xmlns:x="osu-xaml:x">
  <Colour4 x:Key="BrandAccent">#89b4fa</Colour4>

  <Style x:Key="Card" TargetType="Border">
    <Setter Property="Background" Value="#181825" />
    <Setter Property="CornerRadius" Value="10" />
    <Setter Property="Padding" Value="16" />
  </Style>
</ResourceDictionary>
```

### 1.3 리소스 탐색 순서 및 컴파일 규칙
* **탐색 순서**: 현재 요소의 `Resources` $\rightarrow$ 부모 요소들의 `Resources` (가까운 순) $\rightarrow$ 공유 `<ResourceDictionary>` 파일들.
* **컴파일 방식**:
  * **리터럴 리소스** (자식 요소가 없고 일반 속성이 없는 `<Colour4 x:Key="Warm">#fab387</Colour4>` 형태): 사용되는 대상 프로퍼티의 타입에 맞는 리터럴 변환식(`Colour4.FromHex("fab387")`)으로 직접 인라인됩니다.
  * **템플릿 리소스** (`DataTemplate`, `ControlTemplate`): 참조되는 프로퍼티 자리에서 템플릿 람다로 컴파일됩니다.
  * **일반 요소 리소스** (`LinearGradientBrush`, `ContextMenu`, `Icon` 등): osu!framework에서 하나의 Drawable은 두 부모에 동시에 들어갈 수 없으므로, `{StaticResource}`로 참조될 때마다 새 인스턴스를 생성하는 코드로 확장됩니다.
* 리소스가 자기 자신을 참조하는 순환 참조는 빌드 시점에 감지되어 `OX0010` 오류를 보고합니다.

---

## 2. 스타일 (`Style`)

스타일은 여러 컨트롤에 반복되는 속성과 이벤트를 묶어 재사용하게 해줍니다.

```xml
<UserControl.Resources>
  <!-- 1. 암시적 스타일 (x:Key 없음): 범위 내의 모든 Button에 자동 적용 -->
  <Style TargetType="Button">
    <Setter Property="CornerRadius" Value="8" />
    <Setter Property="Padding" Value="14,8" />
  </Style>

  <!-- 2. 명시적 스타일 (x:Key 있음) -->
  <Style x:Key="BaseCard" TargetType="Border">
    <Setter Property="Background" Value="#181825" />
    <Setter Property="CornerRadius" Value="10" />
    <Setter Property="Padding" Value="16" />
  </Style>

  <!-- 3. BasedOn 스타일 상속 + EventSetter + Setter.Value 요소 -->
  <Style x:Key="InteractiveCard" TargetType="Border" BasedOn="{StaticResource BaseCard}">
    <Setter Property="BorderThickness" Value="1" />
    <Setter Property="BorderBrush" Value="#45475a" />
    <Setter Property="Cursor" Value="Hand" />
    <EventSetter Event="OnUpdate" Handler="OnCardUpdate" />
    <Setter Property="ToolTip">
      <Setter.Value>
        <ToolTip Content="Click to inspect" />
      </Setter.Value>
    </Setter>
  </Style>
</UserControl.Resources>
```

### 스타일 적용 규칙
1. **우선순위**: `BasedOn` 기반 스타일의 세터 $\rightarrow$ 파생 스타일의 세터 $\rightarrow$ **요소에 직접 작성한 속성(항상 최우선 승리!)**.
2. **암시적 스타일 vs 명시적 스타일**:
   * 요소에 `Style="{StaticResource Key}"`를 적으면 해당 명시적 스타일이 적용됩니다.
   * `Style` 속성을 적지 않으면, 현재 범위에서 요소의 정확한 타입(`TargetType="Button"` 또는 `TargetType="{x:Type Button}"`)과 일치하는 키 없는 `<Style>`을 찾아 자동으로 적용합니다.
3. **타입 안전성**: `TargetType="Button"`인 스타일을 `TextBlock`에 적용하려고 하면 빌드 시점에 `OX0010` (`A Style for 'Button' can't be applied to 'TextBlock'`) 오류가 발생합니다.

---

## 3. 데이터 템플릿 (`DataTemplate` & `HierarchicalDataTemplate`)

데이터 객체를 화면에 어떻게 그릴지 정의합니다. 생성기는 `<DataTemplate>`을 `new DataTemplate<T>((item, scope) => { ... })` C# 람다로 컴파일합니다.

### 3.1 스마트 아이템 타입 자동 추론 (`templateHint`)

OsuXaml은 대부분의 경우 `<DataTemplate>`에 `x:DataType`을 일일이 적지 않아도 **주변 문맥에서 아이템 타입을 자동으로 추론**합니다:

1. **`ItemsSource` 기반 추론**:
   `<ListBox ItemsSource="{Bind People}">` 내부의 `<ListBox.ItemTemplate>`은 `People`(`BindableList<Person>`)에서 **`Person`** 타입을 자동으로 추론합니다.
2. **`Content` / `Header` 바인딩 기반 추론**:
   `<ContentControl Content="{Bind SelectedPerson}">`의 `<ContentControl.ContentTemplate>`(또는 `Header`와 `HeaderTemplate`)은 같은 요소의 `Content` 바인딩 타입에서 **`Person`**을 자동으로 추론합니다.
3. **리소스로 분리된 `DataTemplate`**:
   `<Window.Resources>` 안에 따로 선언한 `<DataTemplate x:Key="PersonCard" x:DataType="local:Person">`에는 `x:DataType`(또는 `DataType="{x:Type local:Person}"`)을 명시하면 됩니다.

```xml
<ListBox ItemsSource="{Bind People}">
  <ListBox.ItemTemplate>
    <!-- People이 BindableList<Person>이므로 x:DataType 없이도 Person 멤버를 바로 바인딩! -->
    <DataTemplate>
      <StackPanel Orientation="Horizontal" Spacing="8">
        <TextBlock Text="{Bind Name}" FontWeight="Bold" />
        <TextBlock Text="{Bind Role}" Foreground="#a6adc8" />
      </StackPanel>
    </DataTemplate>
  </ListBox.ItemTemplate>
</ListBox>
```

> [!TIP]
> `<ListBox.ItemTemplate>`이나 `<FillFlowContainer.ItemTemplate>` 안에 바로 단일 루트 요소(`<StackPanel>...</StackPanel>`)를 적으면 `<DataTemplate>` 래퍼 태그조차 생략할 수 있습니다!

### 3.2 암시적 데이터 템플릿 (Keyless `DataTemplate`)

`<X.Resources>`에 **`x:Key` 없이 `DataType`(또는 `x:DataType`)만 지정한 `<DataTemplate>`**을 등록해 두면, 같은 범위 안에서 해당 타입의 컬렉션을 바인딩한 모든 `ItemsControl`(`ListBox`, `ComboBox`, `ItemsControl` 등)이 별도의 `ItemTemplate` 지정 없이도 이 템플릿을 자동으로 사용합니다!

```xml
<Window.Resources>
  <DataTemplate DataType="{x:Type local:Person}">
    <TextBlock Text="{Bind Name}" Foreground="#89b4fa" />
  </DataTemplate>
</Window.Resources>

<!-- ItemTemplate을 적지 않아도 위의 Person 템플릿이 자동 적용됨 -->
<ListBox ItemsSource="{Bind People}" />
```

### 3.3 `DisplayMemberPath`와 `DisplayMemberBinding`

단순히 객체의 특정 프로퍼티 하나만 텍스트로 보여주고 싶을 때는 전체 `DataTemplate`을 작성하는 대신 한 줄로 줄여 쓸 수 있습니다:

* **`DisplayMemberPath="Name"`** (`ItemsControl`, `ListBox`, `ComboBox`):
  빌드 시점에 `Name`을 바인딩하는 `TextBlock`을 반환하는 `DataTemplate<T>`로 컴파일됩니다.
* **`DisplayMemberBinding="{Bind Age, StringFormat='{0} yrs'}"`** (`GridViewColumn`):
  바인딩의 `Converter`나 `StringFormat`까지 그대로 지원하는 텍스트 `DataTemplate<T>`로 컴파일됩니다.

### 3.4 계층형 데이터 템플릿 (`HierarchicalDataTemplate`)

`TreeView`나 계층형 `Menu`처럼 각 노드가 하위 자식 목록(`Children`)을 가지는 경우에 사용합니다. `ItemsSource="{Bind Children}"` 속성으로 자식 컬렉션 경로를 지정합니다:

```xml
<TreeView ItemsSource="{Bind Files}" SelectedItem="{Bind SelectedFile}" IsExpandedBinding="{Bind IsExpanded}">
  <TreeView.ItemTemplate>
    <HierarchicalDataTemplate ItemsSource="{Bind Children}">
      <TextBlock Text="{Bind Name}" />
    </HierarchicalDataTemplate>
  </TreeView.ItemTemplate>
</TreeView>
```

---

## 4. 컨트롤 템플릿 (`ControlTemplate` & `{TemplateBinding}`)

`ContentControl`을 상속하는 모든 컨트롤(`Button`, `CheckBox`, `Border`, `UserControl`, `Window` 등)은 **`Template`** 프로퍼티에 `<ControlTemplate>`을 지정하여 기본 외형(Chrome)을 완전히 새롭게 교체할 수 있습니다.

```xml
<Button Content="Pill Button" Background="#cba6f7" Foreground="#1e1e2e" Padding="20,10">
  <Button.Template>
    <ControlTemplate TargetType="Button">
      <Border Background="{TemplateBinding Background}"
              Padding="{TemplateBinding Padding}"
              CornerRadius="999">
        <!-- 버튼의 원래 Content가 이 자리에 표시됩니다 -->
        <ContentPresenter HorizontalAlignment="Center" VerticalAlignment="Center" />
      </Border>
    </ControlTemplate>
  </Button.Template>
</Button>
```

* **`{TemplateBinding Property}`**: 템플릿이 씌워진 컨트롤(`TemplatedParent`)의 프로퍼티나 `Bindable` 값을 읽어옵니다.
* **`<ContentPresenter />`**: 템플릿 안에 `Content`가 없는 `<ContentPresenter />`를 배치하면, 생성기가 `templatedParent.AttachPresenter(presenter)`를 호출하여 컨트롤의 `Content`와 `ContentTemplate`이 그 자리에 그려지도록 연결합니다.

---

## 5. `ItemBinding<TItem, TValue>` (리플렉션 없는 멤버 접근자)

WPF에서는 `DataGridTextColumn.Binding`, `TableColumn.SortMemberPath`, `ComboBox.SelectedValuePath` 등이 런타임 리플렉션으로 동작하지만, OsuXaml은 이를 **`ItemBinding<TItem, TValue>`**(`src/OsuXaml/Templates.cs`)로 컴파일합니다.

예를 들어 `<DataGrid ItemsSource="{Bind People}">` 안에서:
```xml
<DataGridTextColumn Header="Name" Binding="{Bind Name}" />
```
를 작성하면 생성기는 다음과 같은 강타입 람다 접근자를 생성합니다:
```csharp
new global::OsuXaml.ItemBinding<global::Gallery.Person, string>(
    "Name",
    i0 => i0.Name,       // GetSource: 원본 Bindable<string> 반환 (인플레이스 편집에 사용!)
    i0 => i0.Name.Value  // GetValue: 현재 string 값 반환 (표시 및 정렬에 사용!)
)
```
덕분에 셀 표시, `Bindable` 값 변경 관찰(`Observe`), 더블클릭 편집 시 원본 `Bindable`에 값 쓰기, 그리고 컬럼 헤더 클릭 정렬까지 **단 한 번의 리플렉션도 없이** 네이티브 속도로 동작합니다.
