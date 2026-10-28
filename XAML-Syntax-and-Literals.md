# XAML 문법, 디렉티브 및 리터럴 변환 가이드

이 문서에서는 OsuXaml이 지원하는 모든 XML 네임스페이스, `x:` 디렉티브, 제네릭 타입 표기법, 속성/컬렉션 문법, 그리고 문자열 리터럴이 C# 코드로 변환되는 규칙을 상세히 설명합니다.

---

## 1. XML 네임스페이스 선언

XAML 파일의 루트 요소에는 보통 다음과 같은 네임스페이스들을 선언합니다:

```xml
<Window
    xmlns="osu-xaml"
    xmlns:x="osu-xaml:x"
    xmlns:local="clr-namespace:MyApp"
    xmlns:controls="clr-namespace:MyApp.Controls;assembly=MyApp.Controls"
    x:Class="MyApp.MainWindow"
    x:DataType="local:MainViewModel">
```

| 선언 | 설명 |
| :--- | :--- |
| **`xmlns="osu-xaml"`** | 기본 네임스페이스입니다. `OsuXaml.Controls`, `OsuXaml`, 그리고 `osu.Framework.Graphics.*`의 주요 네임스페이스를 순서대로 검색합니다. |
| **`xmlns:x="osu-xaml:x"`** | XAML 디렉티브(`x:Class`, `x:Name` 등)와 기본형 타입(`x:String`, `x:Int32` 등)을 위한 네임스페이스입니다. WPF 호환을 위해 **`http://schemas.microsoft.com/winfx/2006/xaml`** URI도 동일하게 인식합니다. |
| **`xmlns:접두사="clr-namespace:네임스페이스"`** | 프로젝트 또는 참조된 어셈블리의 특정 C# 네임스페이스를 매핑합니다. 뒤에 `;assembly=...`가 붙어 있어도 정상적으로 처리합니다. |
| **`xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`** | IDE XML 편집기에 `xsi:schemaLocation`을 지정할 때 사용하며, 컴파일러는 `xsi:` 속성을 자동으로 무시합니다. |

---

## 2. `x:` 디렉티브 및 기본형 요소

### 2.1 `x:` 디렉티브 속성

| 디렉티브 | 적용 대상 | 역할 및 설명 |
| :--- | :--- | :--- |
| **`x:Class`** | 루트 요소 | 이 XAML 파일이 생성할 C# `partial class`의 전체 이름(네임스페이스 포함, 예: `MyApp.MainWindow`)을 지정합니다. 공유 `<ResourceDictionary>` 파일을 제외한 모든 XAML 파일의 루트에 필수입니다. |
| **`x:DataType`** | 루트 요소, `<DataTemplate>`, `<HierarchicalDataTemplate>` | `{Bind}` 표현식이 경로와 타입을 검사할 데이터 컨텍스트(뷰모델 또는 아이템)의 타입을 지정합니다. 루트에 지정하면 `InitializeComponent(T dataContext)`의 매개변수 타입이 됩니다. |
| **`x:Name`** | 템플릿/리소스 밖의 모든 요소 | 클래스에 `private <타입> <이름>;` 필드를 생성하고 생성된 인스턴스를 대입합니다. 코드비하인드나 `{Bind ..., ElementName=이름}`에서 참조할 수 있습니다. |
| **`x:Key`** | `<X.Resources>` 또는 `<ResourceDictionary>` 직계 자식 | 리소스의 고유 키를 지정합니다. `{StaticResource 키}`로 참조합니다. |
| **`x:TypeArguments`** | 제네릭 요소 | 제네릭 클래스를 요소로 생성할 때 타입 인자를 지정합니다 (예: `x:TypeArguments="x:String"`). |

### 2.2 `x:` 기본형(Primitive) 타입

`x:` 네임스페이스는 두 가지 위치에서 기본형 타입을 가리키는 데 사용됩니다.

1. **값 요소(Element)로 직접 생성할 수 있는 타입 (`directiveType`)**
   컬렉션이나 `ItemsControl`(`ComboBox`, `ListBox` 등) 안에 상수 값을 넣을 때 사용합니다:
   * `<x:String>Hello</x:String>`
   * `<x:Double>3.14</x:Double>`
   * `<x:Single>1.5</x:Single>`
   * `<x:Int32>42</x:Int32>`
   * `<x:Int64>1000</x:Int64>`
   * `<x:Boolean>True</x:Boolean>`

2. **타입 이름(`x:TypeArguments`, `x:DataType`, `{x:Type}` 등)에서 추가로 쓸 수 있는 타입 (`primitiveType`)**
   * 위 6가지 타입 모두 포함
   * `x:Object`, `x:Char`, `x:Byte`, `x:Int16`, `x:Decimal`, `x:TimeSpan`

---

## 3. 제네릭(Generic) 요소와 타입 표기법

osu!framework에는 `FillFlowContainer<T>`, `BasicDropdown<T>`, `Container<T>`처럼 제네릭 컨트롤이 많습니다. OsuXaml은 이를 완벽히 지원하며 **빌드 시점에 제네릭 타입 인자의 개수(Arity)와 제약 조건(`where T : ...`)까지 모두 검증**합니다.

### 3.1 요소 태그에서 `x:TypeArguments` 사용

```xml
<!-- 단일 타입 인자 -->
<FillFlowContainer x:TypeArguments="SpriteText" Direction="Vertical">
  <SpriteText Text="Line 1" />
  <SpriteText Text="Line 2" />
</FillFlowContainer>

<BasicDropdown x:TypeArguments="x:String" Width="200" />

<!-- 복수 타입 인자 (쉼표로 구분) -->
<local:KeyValueBox x:TypeArguments="x:String, x:Int32" />
```

### 3.2 속성 값 안에서의 중첩 제네릭 표기 (`Type(Arg1, Arg2)`)

`x:DataType`, `TargetType`, `x:TypeArguments` 등 타입 이름을 적는 모든 곳에서는 XAML 2009 스타일의 소괄호 표기법으로 중첩 제네릭을 표현할 수 있습니다:

```xml
<UserControl x:Class="MyApp.PairView"
             x:DataType="local:Pair(x:String, x:Int32)">
  ...
</UserControl>
```

### 3.3 컴파일 타임 제네릭 제약 조건 검사 (`OX0013`)

`XamlCompiler.Symbols.cs`의 `constraintViolation`은 생성할 제네릭 타입의 `TypeParameters`에 걸린 모든 C# 제약 조건을 검사합니다:
* `where T : class` (참조 타입 제약)
* `where T : struct` (Nullable이 아닌 값 타입 제약)
* `where T : unmanaged` (비관리형 타입 제약)
* `where T : new()` (`public` 매개변수 없는 생성자 존재 여부)
* `where T : BaseType, IInterface` (상속 및 암시적 참조/박싱 변환 가능 여부)

제약 조건을 위반하면 C# 컴파일러 단계까지 가기 전에 정확한 XAML 위치를 짚어주는 **`OX0013` (Invalid type argument)** 오류를 보고합니다.

---

## 4. 리터럴(Literal) 변환 규칙 총정리

XAML 속성에 문자열로 적은 값은 대상 프로퍼티(또는 `Bindable<T>`의 `T`, `Nullable<T>`의 `T`)의 타입에 따라 빌드 시점에 아래와 같은 C# 코드로 변환됩니다 (`XamlCompiler.Literals.cs`).

| 대상 C# 타입 | XAML 작성 예시 | 생성되는 C# 코드 |
| :--- | :--- | :--- |
| **`string`, `object`, `LocalisableString`** | `Text="Hello"` | `"Hello"` |
| **`bool`, `bool?`** | `Masking="true"` 또는 `"True"` | `true` |
| **`int`, `long`, `float`, `double`** | `Width="120"`, `Value="3.5"` | `120`, `120L`, `3.5f`, `3.5` |
| **`DateTime`, `DateTime?`** | `DisplayDate="2026-10-28"` | `new global::System.DateTime(2026, 10, 28, 0, 0, 0)` |
| **`TimeSpan`** | `Duration="00:01:30"` | `global::System.TimeSpan.FromTicks(...)` |
| **`IEnumerable` (비제네릭)** | `ItemsSource="Red,Green,Blue"` | `new string[] { "Red", "Green", "Blue" }` |
| **모든 `enum` (단일 및 플래그)** | `Anchor="TopCentre"`<br>`RelativeSizeAxes="X\|Y"`<br>`TextDecorations="Underline, Strikethrough"` | `Anchor.TopCentre`<br>`Axes.X \| Axes.Y`<br>`TextDecorations.Underline \| TextDecorations.Strikethrough`<br>*(잘못된 이름 작성 시 가능한 값 목록을 힌트로 보여줌)* |
| **`osuTK.Vector2`** | `Size="28"` *(1개 값)*<br>`Spacing="0,14"` 또는 `"0 14"` *(2개 값)* | `new Vector2(28f)`<br>`new Vector2(0f, 14f)` |
| **`MarginPadding`** | `Padding="12"` *(전체)*<br>`Padding="16,8"` *(가로,세로)*<br>`Margin="0,48,0,0"` *(좌,상,우,하)* | `new MarginPadding(12f)`<br>`new MarginPadding { Horizontal = 16f, Vertical = 8f }`<br>`new MarginPadding { Left = 0f, Top = 48f, Right = 0f, Bottom = 0f }` |
| **`Colour4`, `ColourInfo`, `Color4`, `Brush`, `SolidColorBrush`** | `Colour="#1e1e2e"` (`#rgb`, `#rgba`, `#rrggbb`, `#rrggbbaa`)<br>`Foreground="White"` (`Colour4` 정적 멤버 이름) | `Colour4.FromHex("1e1e2e")`<br>`Colour4.White` |
| **`FontUsage`** | `Font="24"`<br>`Font="Bold,44"`<br>`Font="RobotoCondensed,18,Italic"` | `FrameworkFont.Regular.With(size: 24f)`<br>`FrameworkFont.Regular.With(size: 44f, weight: "Bold")`<br>`FrameworkFont.Regular.With(family: "RobotoCondensed", size: 18f, italics: true)`<br>*(숫자는 크기, `Italic`은 기울임, `Thin`/`Light`/`Regular`/`Medium`/`SemiBold`/`Bold`/`Black`은 굵기, 나머지는 패밀리 이름)* |
| **`GridLengthCollection`** | `ColumnDefinitions="110,*,2*,Auto"` | 빌드 시점에 문법 검증 후 `GridLengthCollection.Parse("110,*,2*,Auto")` |
| **`Cursor`** | `Cursor="Hand"` | 빌드 시점에 `Cursors` 정적 프로퍼티 이름과 대조 후 `Cursors.Hand` |
| **`[IconName]` (`Icon.Kind`)** | `Kind="Solid.Check"` 또는 `"check-circle"` | 빌드 시점에 `FontAwesome.Solid`/`Regular`/`Brands`에 존재하는지 검증 후 문자열 전달 (오타 시 가장 비슷한 아이콘 제안) |
| **`static T Parse(string)`이 있는 모든 타입** | `Width="Auto"` (`GridLength`)<br>`Points="0,0 10,20"` (`PointCollection`)<br>`StrokeDashArray="4 2"` (`DoubleCollection`)<br>`Data="M 0,0 L 10,10"` (`Geometry`) | `T.Parse("...")` |

### 4.1 중괄호 이스케이프 (`{}`)

속성 값이 `{`로 시작하면 OsuXaml은 이를 `{Bind ...}` 같은 마크업 확장으로 인식합니다.
만약 `{`로 시작하는 일반 문자열(예: `DataGridTextColumn.StringFormat`에 `{0:0.00} kg`을 넣고 싶을 때)을 리터럴로 전달하려면 WPF처럼 앞에 **`{}`**를 붙이면 됩니다:

```xml
<DataGridTextColumn Header="Weight" Binding="{Bind Weight}" StringFormat="{}{0:0.00} kg" />
```

### 4.2 사용자 정의 타입에 문자열 변환 추가하기 (`Parse` 규약)

직접 만든 구조체나 클래스에 **`public static T Parse(string text)`** 정적 메서드만 정의해 두면, 별도의 TypeConverter 등록 없이 즉시 XAML 속성에서 문자열 리터럴로 쓸 수 있습니다!

```csharp
public readonly struct Range
{
    public readonly int Min;
    public readonly int Max;

    public Range(int min, int max) { Min = min; Max = max; }

    // 이 메서드만 있으면 XAML에서 Range="10..50"처럼 바로 쓸 수 있습니다!
    public static Range Parse(string text)
    {
        var parts = text.Split("..");
        return new Range(int.Parse(parts[0]), int.Parse(parts[1]));
    }
}
```

---

## 5. 속성 요소, 컬렉션, 첨부 속성 및 전역 속성

### 5.1 속성 요소 (`<Type.Property>`)

문자열 리터럴로 표현하기 어려운 복잡한 객체(브러시, 템플릿, 커스텀 Drawable 등)는 `<요소이름.속성이름>` 자식 태그로 설정합니다:

```xml
<Button Width="120">
  <Button.Content>
    <StackPanel Orientation="Horizontal" Spacing="6">
      <Icon Kind="Solid.Save" />
      <TextBlock Text="Save" />
    </StackPanel>
  </Button.Content>
</Button>
```

### 5.2 컬렉션 프로퍼티 채우기 (`Add` 자동 호출)

프로퍼티가 읽기 전용(get-only)이더라도 그 타입에 `Add(T)` 메서드가 있다면, 속성 요소 안에 여러 자식 요소를 나열하여 컬렉션을 채울 수 있습니다:

```xml
<Grid>
  <Grid.ColumnDefinitions>
    <ColumnDefinition Width="Auto" />
    <ColumnDefinition Width="*" MinWidth="100" />
  </Grid.ColumnDefinitions>
</Grid>

<local:Bag>
  <local:Bag.Tags>
    <x:String>Action</x:String>
    <x:String>Rhythm</x:String>
  </local:Bag.Tags>
</local:Bag>
```

또한 `<ItemsControl.ItemsPanel>`의 경우 WPF 호환을 위해 `<ItemsPanelTemplate>` 래퍼를 감싸도 되고 생략해도 동일하게 동작합니다:
```xml
<!-- 두 표기 모두 동일하게 동작합니다 -->
<ListBox.ItemsPanel>
  <ItemsPanelTemplate><WrapPanel /></ItemsPanelTemplate>
</ListBox.ItemsPanel>

<ListBox.ItemsPanel>
  <WrapPanel />
</ListBox.ItemsPanel>
```

### 5.3 첨부 속성 (Attached Properties)

`Grid.Row="1"`, `DockPanel.Dock="Top"`, `Canvas.Left="20"`, `VirtualizingPanel.IsVirtualizing="True"` 같은 첨부 속성은 소유자 클래스(또는 그 기반 클래스)의 **`public static void Set이름(대상타입, 값타입)`** 정적 메서드 호출로 컴파일됩니다.

직접 첨부 속성을 만들고 싶다면 정적 `SetX` 메서드만 작성하면 됩니다:

```csharp
public static class Badge
{
    public static void SetCount(Drawable element, int count) { ... }
}
```
```xml
<Button local:Badge.Count="5" Content="Inbox" />
<!-- 생성 코드: global::MyApp.Badge.SetCount(e0, 5); -->
```

### 5.4 전역 속성 (`[assembly: XamlGlobalProperties]`)

WPF에서는 `HorizontalAlignment`, `VerticalAlignment`, `Visibility`, `ToolTip`, `ContextMenu`, `Cursor` 등이 최상위 `FrameworkElement`에 정의되어 있지만, osu!framework의 `Drawable`에는 이 프로퍼티들이 없습니다.

OsuXaml은 어셈블리 특성에 등록된 정적 프로퍼티 제공자(`XamlGlobalPropertiesAttribute`)를 통해 **모든 `Drawable` 요소에서 접두사 없이 이 속성들을 바로 쓸 수 있게** 해줍니다:

```csharp
[assembly: OsuXaml.XamlGlobalProperties(typeof(OsuXaml.Controls.Layout))]
[assembly: OsuXaml.XamlGlobalProperties(typeof(OsuXaml.Controls.ToolTipService))]
[assembly: OsuXaml.XamlGlobalProperties(typeof(OsuXaml.Controls.ContextMenuService))]
[assembly: OsuXaml.XamlGlobalProperties(typeof(OsuXaml.Controls.CursorService))]
[assembly: OsuXaml.XamlGlobalProperties(typeof(OsuXaml.Controls.DialogService))]
```

덕분에 어떤 요소에든 아래와 같이 자연스럽게 작성할 수 있습니다:
* `HorizontalAlignment="Center"`, `VerticalAlignment="Bottom"`, `Visibility="Collapsed"` (`Layout.Set...`)
* `ToolTip="저장하기"` 또는 `<Button.ToolTip><ToolTip>...</ToolTip></Button.ToolTip>` (`ToolTipService.SetToolTip`)
* `<Border.ContextMenu><ContextMenu>...</ContextMenu></Border.ContextMenu>` (`ContextMenuService.SetContextMenu`)
* `Cursor="Hand"` (`CursorService.SetCursor`)
* `IsDefault="True"`, `IsCancel="True"` (`DialogService.SetIsDefault` / `SetIsCancel`)
