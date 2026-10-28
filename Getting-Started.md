# 시작하기 (Getting Started)

이 문서에서는 OsuXaml을 실행하기 위한 개발 환경 요구사항부터 샘플 프로젝트 실행, 새 프로젝트 구성, 그리고 첫 번째 XAML 화면과 뷰모델(ViewModel)을 만드는 전 과정을 단계별로 안내합니다.

---

## 1. 사전 요구사항

* **.NET SDK**: `.NET 10.0 SDK` 이상 (`TargetFramework: net10.0`)
  * `OsuXaml.Generator` 자체는 Roslyn 컴포넌트 호환성을 위해 `netstandard2.0`을 타겟팅하며, 런타임(`OsuXaml`)과 앱은 `net10.0`에서 실행됩니다.
* **osu!framework**: `ppy.osu.Framework` (`2026.1008.0` 버전 기준)
* **권장 IDE**:
  * **VS Code** + C# Dev Kit + [Red Hat XML 확장](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml) (`catalog.xml`을 통한 즉시 자동완성 지원)
  * **Visual Studio 2022+** 또는 **JetBrains Rider**

---

## 2. 샘플 앱 및 테스트 실행해보기

저장소를 클론한 뒤 터미널에서 바로 두 개의 샘플 앱과 테스트를 실행해 볼 수 있습니다.

```bash
# 1. 저장소 클론
git clone https://github.com/614project/osu-xaml.git
cd osu-xaml

# 2. 할 일(Todo) 샘플 앱 실행 (osu!framework 기본 컨트롤 활용)
dotnet run --project samples/TodoApp

# 3. 컨트롤 갤러리(Gallery) 샘플 앱 실행 (WPF 스타일 컨트롤 총집합)
dotnet run --project samples/Gallery

# 4. 전체 헤드리스 & 생성기 단위 테스트 실행
dotnet test tests/OsuXaml.Tests
```

> [!TIP]
> **생성된 C# 코드를 직접 눈으로 확인하고 싶다면?**
> 아래와 같이 `-p:EmitCompilerGeneratedFiles=true` 옵션을 주어 빌드하면 `obj/Debug/net10.0/generated/` 폴더 아래에 생성기가 출력한 `*.xaml.g.cs` 파일이 저장됩니다.
> ```bash
> dotnet build samples/TodoApp -p:EmitCompilerGeneratedFiles=true
> ```

---

## 3. 새 프로젝트에 OsuXaml 설정하기

새로운 osu!framework 프로젝트에서 OsuXaml을 사용하려면 `.csproj` 파일에 다음 3가지를 설정합니다:
1. `OsuXaml` 런타임 프로젝트(또는 패키지) 참조
2. `OsuXaml.Generator`를 **Roslyn Analyzer(`OutputItemType="Analyzer"`)**로 참조
3. 모든 `*.xaml` 파일을 **`<AdditionalFiles>`**로 등록 (선택적으로 IDE 자동완성을 위해 `OsuXaml.Schema.targets` 임포트)

### `MyApp.csproj` 예시

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <RootNamespace>MyApp</RootNamespace>
  </PropertyGroup>

  <ItemGroup>
    <!-- 1. OsuXaml 런타임 및 컨트롤 라이브러리 참조 -->
    <ProjectReference Include="..\..\src\OsuXaml\OsuXaml.csproj" />

    <!-- 2. OsuXaml 소스 생성기를 Analyzer로 등록 -->
    <ProjectReference Include="..\..\src\OsuXaml.Generator\OsuXaml.Generator.csproj"
                      OutputItemType="Analyzer"
                      ReferenceOutputAssembly="false" />
  </ItemGroup>

  <ItemGroup>
    <!-- 3. 모든 .xaml 파일을 소스 생성기 입력(AdditionalFiles)으로 전달 -->
    <AdditionalFiles Include="**\*.xaml" />
  </ItemGroup>

  <!-- 4. (권장) 빌드 후 obj/osu-xaml/에 IDE 자동완성용 XSD 스키마와 catalog.xml 생성 -->
  <Import Project="..\..\src\OsuXaml.Schema\OsuXaml.Schema.targets" />
</Project>
```

> [!NOTE]
> Roslyn 소스 생성기는 C# 소스 파일(`*.cs`) 외의 파일을 읽을 때 MSBuild의 `<AdditionalFiles>` 항목을 통해 전달받습니다. 만약 `.xaml` 파일을 만들었는데 `InitializeComponent`가 생성되지 않는다면 `<AdditionalFiles Include="**\*.xaml" />`이 포함되어 있는지 확인하세요!

---

## 4. 첫 번째 앱 만들기 (Step-by-Step)

카운터와 인사말 입력 상자가 있는 간단한 앱을 직접 만들어 보겠습니다.

### Step 1: ViewModel 작성하기 (`CounterViewModel.cs`)

OsuXaml의 뷰모델은 `INotifyPropertyChanged`나 복잡한 보일러플레이트를 구현할 필요가 없습니다. osu!framework의 **`Bindable<T>`**(또는 `BindableInt`, `BindableBool`, `BindableList<T>`)를 그대로 프로퍼티로 선언하면 됩니다.

```csharp
using osu.Framework.Bindables;

namespace MyApp
{
    public class CounterViewModel
    {
        // 양방향 및 단방향 바인딩에 사용되는 Bindable 프로퍼티들
        public Bindable<string> UserName { get; } = new Bindable<string>("osu!player");
        public BindableInt Count { get; } = new BindableInt(0);

        // 버튼 Click이나 Action에 바인딩할 일반 메서드
        public void Increment() => Count.Value++;

        public void Reset() => Count.Value = 0;
    }
}
```

### Step 2: XAML 뷰 작성하기 (`MainWindow.xaml`)

이제 WPF 스타일 컨트롤(`Window`, `DockPanel`, `StackPanel`, `TextBlock`, `TextBox`, `Button`)을 사용하여 화면을 구성합니다.

* 루트 요소에 **`x:Class="MyApp.MainWindow"`**를 적어 생성될 C# `partial class`의 전체 이름을 지정합니다.
* **`x:DataType="local:CounterViewModel"`**을 적어 `{Bind}` 경로가 어떤 타입을 기준으로 컴파일 타임 검사를 받을지 알려줍니다.

```xml
<Window
    xmlns="osu-xaml"
    xmlns:x="osu-xaml:x"
    xmlns:local="clr-namespace:MyApp"
    x:Class="MyApp.MainWindow"
    x:DataType="local:CounterViewModel"
    Title="My First OsuXaml App">

  <StackPanel Padding="24" Spacing="16">
    <!-- 단방향 바인딩 + StringFormat -->
    <TextBlock Text="{Bind UserName, StringFormat='Welcome, {0}!'}"
               FontSize="26"
               FontWeight="Bold" />

    <!-- 양방향 바인딩: TextBox에 타이핑하면 즉시 UserName.Value가 바뀜 -->
    <StackPanel Spacing="6">
      <Label Content="_Your Name" Target="{Binding ElementName=nameInput}" />
      <TextBox x:Name="nameInput"
               Text="{Bind UserName}"
               PlaceholderText="Enter your name..." />
    </StackPanel>

    <Separator />

    <!-- 카운터 표시 및 버튼 액션 바인딩 -->
    <TextBlock Text="{Bind Count, StringFormat='Clicked {0} times'}"
               FontSize="20" />

    <StackPanel Orientation="Horizontal" Spacing="10">
      <Button Content="+1 Increment" Click="{Bind Increment}" />
      <Button Content="Reset" Click="{Bind Reset}" Background="#45475a" Foreground="#cdd6f4" />
    </StackPanel>
  </StackPanel>
</Window>
```

### Step 3: 코드비하인드 작성하기 (`MainWindow.xaml.cs`)

XAML의 루트 태그가 `<Window>`이고 `x:Class="MyApp.MainWindow"`이므로, C# 파일에서도 `Window`를 상속하는 **`partial class MainWindow`**를 만듭니다.

osu!framework의 의존성 주입(`BackgroundDependencyLoader`)을 통해 `CounterViewModel`을 받아 **`InitializeComponent(viewModel)`**을 호출해주면 끝입니다!

```csharp
using osu.Framework.Allocation;
using OsuXaml.Controls;

namespace MyApp
{
    public partial class MainWindow : Window
    {
        [BackgroundDependencyLoader]
        private void load(CounterViewModel viewModel)
        {
            InitializeComponent(viewModel);
        }
    }
}
```

> [!TIP]
> 만약 뷰모델 없이 정적인 UI나 코드비하인드 이벤트만 사용하는 뷰라면, XAML 루트에서 `x:DataType`을 생략하고 코드비하인드에서 인자 없는 **`InitializeComponent()`**를 호출하면 됩니다.

### Step 4: `Game` 및 진입점(`Program.cs`) 연결하기

마지막으로 osu!framework의 `Game` 클래스에서 뷰모델을 `[Cached]`로 등록하고 `MainWindow`를 추가합니다.

```csharp
using osu.Framework;
using osu.Framework.Allocation;
using osu.Framework.Platform;

namespace MyApp
{
    public partial class MyGame : Game
    {
        [Cached]
        private readonly CounterViewModel viewModel = new CounterViewModel();

        [BackgroundDependencyLoader]
        private void load()
        {
            Add(new MainWindow());
        }
    }

    public static class Program
    {
        public static void Main()
        {
            using GameHost host = Host.GetSuitableDesktopHost("MyOsuXamlApp");
            host.Run(new MyGame());
        }
    }
}
```

---

## 5. osu!framework 기본 컨트롤 vs WPF 스타일 컨트롤 선택하기

OsuXaml에서는 두 가지 스타일의 컨트롤을 자유롭게 혼용할 수 있습니다.

1. **WPF 스타일 컨트롤 (`OsuXaml.Controls`)**
   * `Window`, `UserControl`, `Page`, `Frame`, `Dialog`, `Grid`, `StackPanel`, `DockPanel`, `WrapPanel`, `Canvas`, `UniformGrid`, `TextBlock`, `TextBox`, `Button`, `CheckBox`, `RadioButton`, `Slider`, `ProgressBar`, `ListBox`, `ListView`, `DataGrid`, `TreeView`, `ComboBox`, `TabControl`, `Menu`, `ToolBar`, `StatusBar`, `Calendar`, `DatePicker`, `ColorPicker`, `Rectangle`, `Ellipse`, `Path` 등
   * `ILayoutElement`와 `Slot`을 통해 자식들의 크기를 자동으로 측정(`Measure`)하고 배치(`Arrange`)하므로, 복잡한 데스크톱/유틸리티 UI나 게임 내 설정/편집기 화면을 매우 빠르게 구축할 수 있습니다.
2. **osu!framework 네이티브 컨트롤 (`osu.Framework.Graphics.*`)**
   * `CompositeDrawable`, `Container`, `FillFlowContainer`, `ScrollContainer`, `Box`, `Circle`, `SpriteText`, `BasicButton`, `BasicCheckbox`, `BasicTextBox`, `BasicSliderBar`, `BasicDropdown` 등
   * 기본 네임스페이스(`xmlns="osu-xaml"`)에서 `OsuXaml.Controls` 다음으로 자동 검색되므로 별도의 접두사 없이 바로 사용할 수 있습니다.
   * 심지어 `<FillFlowContainer ItemsSource="{Bind Items}">`처럼 osu!framework 기본 컨테이너에도 OsuXaml의 템플릿 리스트 바인딩을 그대로 사용할 수 있습니다!

---

## 다음 단계

* XAML이 내부적으로 어떻게 C# 코드로 컴파일되는지 궁금하다면 👉 **[아키텍처 및 XAML 컴파일러](Architecture-and-Compiler)**
* 사용 가능한 모든 XAML 문법과 리터럴 표기법을 보려면 👉 **[XAML 문법 및 리터럴 변환](XAML-Syntax-and-Literals)**
* `{Bind}`의 다양한 기능과 애니메이션 바인딩을 배우려면 👉 **[데이터 바인딩 완벽 가이드](Data-Binding)**
