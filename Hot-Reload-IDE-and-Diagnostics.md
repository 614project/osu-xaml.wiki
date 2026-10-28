# 핫 리로드, IDE 자동완성, 마우스 커서 및 빌드 오류(OX00xx) 레퍼런스

이 문서에서는 OsuXaml의 개발 생산성을 극대화하는 **.NET 핫 리로드(`XamlHotReload`)**, **IDE XML 스키마 자동완성(`OsuXaml.Schema`)**, **SDL3 시스템 마우스 커서(`CursorService`)**, 그리고 모든 **빌드 타임 진단 오류 코드(`OX0001` ~ `OX0013`)**의 원인과 해결법을 상세히 정리합니다.

---

## 1. .NET 핫 리로드 (`XamlHotReload`)

`dotnet watch` 또는 Visual Studio / JetBrains Rider의 **Hot Reload**로 앱을 실행한 상태에서 `.xaml` 파일을 수정하고 저장하면, 앱을 재시작하지 않아도 **현재 열려 있는 화면과 뷰모델 상태(입력한 텍스트, 선택한 탭, 체크 상태 등)를 그대로 유지한 채 UI만 즉시 다시 만들어집니다!**

```bash
dotnet watch --project samples/Gallery
```

### 1.1 내부 동작 원리 (`src/OsuXaml/XamlHotReload.cs`)
1. 어셈블리에 `[assembly: MetadataUpdateHandler(typeof(OsuXaml.XamlHotReload))]`가 등록되어 있습니다.
2. `.xaml`을 저장하면 Roslyn 소스 생성기가 새로운 `InitializeComponent` 코드를 다시 생성하고, .NET 런타임이 이를 실행 중인 프로세스에 패치한 뒤 `XamlHotReload.UpdateApplication(Type[] updatedTypes)`를 호출합니다.
3. 루트가 `Drawable`인 모든 생성된 뷰는 `IXamlHotReloadable`을 구현하며, `InitializeComponent` 마지막에 `XamlHotReload.Register(this, dataContext, ...)`로 자신의 뷰모델과 루트 자식들을 등록해 둡니다. (단, 핫 리로드 없이 일반 실행할 때는 `MetadataUpdater.IsSupported`가 `false`이므로 아무것도 기록하지 않고 `bool` 검사 한 번만 수행합니다.)
4. `ReloadXaml()`이 호출되면 뷰의 Update 스레드(`Schedule`)에서 `XamlHotReload.Rebuild`가 실행됩니다:
   * `IsTearingDown = true` 상태에서 `xamlBindings.UnbindAll()`을 호출해 이전 바인딩과 `XamlBinding.Items`가 만든 행들을 모두 끊고 정리합니다.
   * 이전 `InitializeComponent`가 루트에 추가했던 자식 Drawable들을 역순으로 제거 및 `Dispose`합니다.
   * `IsRebuilding = true` 상태에서 새 `InitializeComponent(dataContext)`를 동일한 뷰모델 인스턴스로 다시 실행합니다.

### 1.2 리로드 후 추가 작업 훅 (`OnXamlReloaded` & `ViewReloaded`)
코드비하인드에서 `InitializeComponent` 이후에 수행하는 초기화 코드가 있다면, 생성기가 선언해 둔 **`partial void OnXamlReloaded()`** 메서드를 구현하거나 정적 이벤트 **`XamlHotReload.ViewReloaded`**를 구독하여 리로드 직후에 다시 실행할 수 있습니다:

```csharp
public partial class MainView : CompositeDrawable
{
    [BackgroundDependencyLoader]
    private void load(TodoViewModel viewModel)
    {
        InitializeComponent(viewModel);
        SetupCustomLogic();
    }

    // XAML 핫 리로드로 화면이 다시 만들어진 직후에 자동 호출됩니다!
    partial void OnXamlReloaded()
    {
        SetupCustomLogic();
    }

    private void SetupCustomLogic() { ... }
}
```

### 1.3 핫 리로드 시의 제약사항 (`firstBuildOnly`)
* 뷰(루트 요소 `this`) 인스턴스 자체는 교체되지 않고 재사용됩니다.
* 따라서 **루트 요소(`this`) 자체에 직접 등록한 이벤트 핸들러(`+=`), 양방향 `BindTo` 연결, 루트의 읽기 전용 컬렉션 항목 추가(`Add`), 루트의 혼합 텍스트(`AddText`)**는 중복 등록을 막기 위해 `if (!XamlHotReload.IsRebuilding)` 가드로 감싸져 **최초 1회만 실행**됩니다.
* 루트 요소의 이 부분들을 수정한 경우에는 앱을 다시 시작해야 반영됩니다 (내부 자식 요소들의 모든 속성과 바인딩, 그리고 루트의 일반 속성 변경은 즉시 반영됩니다).

---

## 2. IDE 자동완성 (`OsuXaml.Schema`)

프로젝트 파일(`.csproj`)에 아래 한 줄을 임포트하면 빌드할 때마다 `obj/osu-xaml/` 폴더에 프로젝트 맞춤형 XML 스키마(`.xsd`)와 카탈로그(`catalog.xml`)가 자동으로 생성됩니다 (`src/OsuXaml.Schema/OsuXaml.Schema.targets`, `XamlSchema.cs`).

```xml
<Import Project="..\..\src\OsuXaml.Schema\OsuXaml.Schema.targets" />
```

### 2.1 생성되는 스키마 파일들과 제공 기능
* **`osu-xaml.xsd`**: `xmlns="osu-xaml"` 기본 네임스페이스의 모든 컨트롤, osu!framework Drawable, 상속된 프로퍼티/필드/이벤트, `<Button.Content>` 같은 속성 요소, `Grid.Row` 같은 첨부 속성, `HorizontalAlignment`/`ToolTip`/`Cursor` 같은 전역 속성, `bool` 및 모든 `enum` 값 목록(플래그 조합 포함), 그리고 `Style`/`DataTemplate`/`Setter` 키워드 태그 정의.
* **`osu-xaml-x.xsd`**: `xmlns:x="osu-xaml:x"` 디렉티브 속성(`x:Class`, `x:Name`, `x:Key`, `x:DataType`, `x:TypeArguments`)과 기본형 요소(`x:String`, `x:Int32` 등) 정의.
* **`clr-namespace.<Namespace>.xsd`**: 프로젝트의 `.xaml` 파일들이 선언한 각 `clr-namespace:` URI마다 생성되며, **프로젝트 내에 직접 만든 커스텀 컨트롤과 `internal` 타입까지 모두 자동완성에 포함**됩니다!
* **`catalog.xml`**: OASIS XML Catalog 표준 파일로, 각 XML 네임스페이스 URI를 해당 `.xsd` 파일에 매핑합니다.

### 2.2 에디터별 설정 방법

#### 1) VS Code ([Red Hat XML 확장](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml) 사용 시 — 권장)
`.vscode/settings.json`에 생성된 `catalog.xml` 경로를 등록하고 `.xaml`을 `xml`로 연결하면, XAML 파일을 전혀 수정하지 않아도 즉시 요소·속성·열거형 자동완성이 동작합니다!
```json
{
  "files.associations": { "*.xaml": "xml" },
  "xml.catalogs": [
    "obj/osu-xaml/catalog.xml"
  ]
}
```

#### 2) Visual Studio / JetBrains Rider (XML 편집기)
XML 카탈로그를 읽지 않는 편집기에서는 루트 요소에 `xsi:schemaLocation`을 적어 스키마 파일 경로(XAML 파일 기준 상대 경로)를 연결합니다. (`.xaml`을 WPF 전용 디자이너 대신 일반 **XML 편집기**로 여세요.)
```xml
<Window xmlns="osu-xaml"
        xmlns:x="osu-xaml:x"
        xmlns:local="clr-namespace:MyApp"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="osu-xaml obj/osu-xaml/osu-xaml.xsd clr-namespace:MyApp obj/osu-xaml/clr-namespace.MyApp.xsd"
        x:Class="MyApp.MainWindow">
```

#### 3) MSBuild 빌드 옵션
* 스키마 생성을 건너뛰려면: `dotnet build -p:OsuXamlSchema=false`
* 스키마 출력 폴더를 바꾸려면: `<OsuXamlSchemaDirectory>경로</OsuXamlSchemaDirectory>` 프로퍼티 지정.

---

## 3. 시스템 마우스 커서 (`CursorService` & `SystemCursor`)

모든 요소에 전역 속성으로 **`Cursor`**를 지정하거나 바인딩할 수 있습니다 (`src/OsuXaml/Controls/Cursor.cs`, `SystemCursor.cs`).

```xml
<Border Cursor="Hand" Background="#313244" Padding="16">
  <TextBlock Text="Click this card" />
</Border>

<Button Content="Save" Cursor="{Bind SaveCursor}" />
```

### 3.1 지원되는 모든 `Cursor` 모양 (`Cursors` / `CursorType`)

XAML에 문자열 리터럴로 적으면 빌드 시점에 `Cursors`의 정적 프로퍼티 이름과 대조하므로 오타는 즉시 `OX0005` 빌드 오류가 됩니다.

| 이름 | 설명 |
| :--- | :--- |
| **`Arrow`** | 기본 화살표 커서 |
| **`Hand`** | 손가락 모양 포인터 (`Hyperlink` 기본 커서) |
| **`IBeam`** | 텍스트 입력 커서 (`TextBox`, `PasswordBox`, 편집 가능한 `ComboBox` 기본 커서) |
| **`Wait`** | 모래시계 / 회전 대기 커서 |
| **`AppStarting`** | 화살표 + 백그라운드 작업 중 표시 |
| **`Cross`** | 십자선 커서 |
| **`Help`** | 화살표 + 물음표 |
| **`No`** | 금지(원 안에 사선) 표시 |
| **`SizeWE`** | 좌우 양방향 크기 조절 화살표 (수직 `GridSplitter`, `ListView`/`DataGrid` 컬럼 헤더 경계 기본 커서) |
| **`SizeNS`** | 상하 양방향 크기 조절 화살표 (수평 `GridSplitter` 기본 커서) |
| **`SizeNWSE`** | 좌상 $\leftrightarrow$ 우하 대각선 화살표 |
| **`SizeNESW`** | 우상 $\leftrightarrow$ 좌하 대각선 화살표 |
| **`SizeAll`** | 4방향 이동 화살표 |
| **`ScrollAll`** | 모든 방향 스크롤 커서 |
| **`None`** | OS 마우스 포인터 숨김 (`CursorState.Hidden`) |

### 3.2 커서 결정 우선순위 및 C# API
* **가장 깊은 요소 우선**: 포인터 아래에서 가려지지 않은 가장 깊은 요소의 커서가 표시됩니다 (`TextBlock`, `Border`처럼 마우스 입력을 소비하지 않는 요소에 준 `Cursor`도 정상 작동합니다).
* **명시적 `Cursor` > 컨트롤 기본 커서(`IHasDefaultCursor`)**: 요소에 직접 지정한 `Cursor`가 컨트롤의 내장 기본 커서보다 우선합니다.
* **드래그 중 커서 고정**: 요소를 드래그하는 동안에는 포인터가 요소를 벗어나도 드래그가 끝날 때까지 그 요소의 커서를 유지합니다.
* **앱 전체 커서 오버라이드 (`CursorService.OverrideCursor`)**:
  ```csharp
  CursorService.OverrideCursor = Cursors.Wait; // 앱 전체를 대기 커서로 변경
  CursorService.OverrideCursor = null;         // 원래대로 복원
  ```
* **SDL3 네이티브 연동**: osu!framework의 `InputThread` 스케줄러를 통해 SDL3의 `SDL_CreateSystemCursor` / `SDL_SetCursor`를 호출하여 OS 커서를 직접 변경합니다.

---

## 4. 컴파일 타임 빌드 오류 (`OX0001` ~ `OX0013`) 완벽 레퍼런스

`src/OsuXaml.Generator/Diagnostics.cs`에 정의된 모든 진단 코드와 발생 원인, 해결 방법입니다. 모든 오류는 문제가 발생한 `.xaml` 파일과 정확한 줄/열 번호를 가리킵니다.

| 코드 | 제목 | 메시지 형식 및 발생 원인 | 해결 방법 |
| :--- | :--- | :--- | :--- |
| **`OX0001`** | **Invalid XAML** | `XAML could not be parsed: {0}`<br>XML 문법(닫히지 않은 태그, 잘못된 따옴표 등)이 깨졌을 때 발생합니다. | 오류 메시지가 가리키는 줄의 XML 태그 쌍과 따옴표를 수정하세요. |
| **`OX0002`** | **Missing x:Class** | • 루트 요소에 `x:Class`가 없을 때 (공유 `<ResourceDictionary>` 제외)<br>• `x:Class`로 지정한 C# `partial class`를 찾을 수 없을 때<br>• C# 클래스가 XAML 루트 요소 타입을 상속하지 않았을 때 | 1. 루트에 `x:Class="Namespace.TypeName"`을 추가하세요.<br>2. C#에 동일한 네임스페이스와 이름의 `public partial class`를 선언하고 루트 태그 타입(예: `Window`, `UserControl`)을 상속받으세요. |
| **`OX0003`** | **Unknown type** | `Type '{0}' was not found{1}`<br>• 알 수 없는 요소 태그 이름이나 타입 이름을 적었을 때<br>• 추상 클래스이거나 `public` 기본 생성자가 없는 타입을 자식 요소로 생성하려 할 때<br>• 제네릭 타입인데 `x:TypeArguments`를 빠뜨렸거나 인자 개수가 다를 때 | 1. 커스텀 타입이면 `xmlns:local="clr-namespace:..."`를 선언하고 `local:TypeName`으로 작성하세요.<br>2. 제네릭 요소에는 `x:TypeArguments="x:String"` 등을 추가하세요.<br>3. 컴포넌트가 `public` 기본 생성자를 가지는지 확인하세요. |
| **`OX0004`** | **Unknown member** | `'{0}' has no settable property, field or event named '{1}'`<br>해당 타입에 존재하지 않거나 접근할 수 없는(또는 읽기 전용인) 프로퍼티/필드/이벤트/첨부 속성을 적었을 때 발생합니다. | 프로퍼티 이름의 대소문자와 오타를 확인하세요. 첨부 속성은 소유 타입에 `public static void SetName(Drawable, value)` 메서드가 있어야 합니다. |
| **`OX0005`** | **Invalid value** | `Cannot convert "{0}" to {1}{2}`<br>• 숫자, 불리언, `Vector2`, `MarginPadding`, `Colour4`, `GridLengthCollection` 등의 리터럴 형식이 잘못되었을 때<br>• 잘못된 `enum` 값이나 `Cursor` 이름을 적었을 때<br>• `Icon.Kind`에 없는 FontAwesome 아이콘 이름을 적었을 때<br>• 값 타입(Value Type) 프로퍼티에 `{x:Null}`을 넣었을 때 | 오류 메시지 끝에 붙는 힌트(예: 가능한 enum 값 목록, `(did you mean Solid.Check?)`, `(expected #rgb, #rgba, ...)`)를 참고해 리터럴 값을 수정하세요. |
| **`OX0006`** | **Unknown binding path** | `'{0}' has no member named '{1}'`<br>`{Bind Path}` 또는 `{x:Static Type.Member}`에서 데이터 컨텍스트(또는 대상 타입)에 해당 이름의 프로퍼티/필드/메서드가 없을 때 발생합니다. | 1. 루트 또는 `<DataTemplate>`에 올바른 `x:DataType`이 지정되었는지 확인하세요.<br>2. 뷰모델의 멤버 이름이 `public`인지 확인하세요. |
| **`OX0007`** | **Binding type mismatch** | `Cannot bind {0} to '{1}' of type {2}{3}`<br>• 바인딩 소스 타입이 타겟 프로퍼티 타입으로 암시적 변환되지 않을 때<br>• `Mode=TwoWay`인데 타겟이나 소스가 `Bindable<T>`가 아닐 때<br>• 자식 요소나 컬렉션 항목의 타입이 부모 컨테이너/컬렉션의 `Add` 매개변수 타입과 맞지 않을 때<br>• 메서드를 이벤트/델리게이트가 아닌 일반 프로퍼티에 바인딩했을 때 | 1. 타입 변환이 필요하면 `{Bind ..., Converter=MethodName}` 또는 `StringFormat`을 추가하세요.<br>2. 양방향 바인딩을 쓰려면 뷰모델 프로퍼티를 `Bindable<T>`로 선언하세요. |
| **`OX0008`** | **Children not supported** | `'{0}' cannot contain child elements`<br>`Container<T>`, `Add` 메서드, `Child` 프로퍼티가 없는 요소 안에 자식 요소를 넣었거나, `Text`/`Content` 프로퍼티가 없는 요소 안에 텍스트를 넣었을 때 발생합니다. | 자식 요소를 담을 수 있는 패널(`StackPanel`, `Grid`, `Border` 등)을 사용하거나 알맞은 속성 요소(`<Type.Property>`)로 감싸세요. |
| **`OX0009`** | **Invalid template** | • 템플릿 내부에서 `x:Name`을 사용했을 때<br>• `<DataTemplate>`이나 `<ItemTemplate>` 안에 루트 요소가 1개가 아닐 때<br>• `<ControlTemplate>` 자리에 `<DataTemplate>`을 넣었거나 그 반대일 때<br>• `<HierarchicalDataTemplate>`에 `ItemsSource="{Bind ...}"`가 없을 때<br>• `ItemsSource`가 비제네릭이거나 바인딩이 아니어서 `DisplayMemberPath`, `ItemBinding`, `AutoGenerateColumns`의 아이템 타입을 알 수 없을 때 | 1. 템플릿 내부의 `x:Name`을 제거하세요.<br>2. 템플릿 루트 요소는 하나(예: `<StackPanel>...</StackPanel>`)로 묶으세요.<br>3. `ItemsSource`에 `BindableList<T>` 같은 제네릭 컬렉션을 바인딩하거나 템플릿에 `x:DataType`을 명시하세요. |
| **`OX0010`** | **Invalid markup extension** | • 중괄호(`}`)가 닫히지 않았거나 알 수 없는 마크업 확장(`{Foo}`), 알 수 없는 `{Bind}` 옵션을 적었을 때<br>• 루트에 `x:DataType` 없이 `{Bind}`를 사용했을 때<br>• 템플릿 안에서 `ElementName`을 사용했거나 존재하지 않는 `x:Name`을 가리켰을 때<br>• `<ControlTemplate>` 밖에서 `{TemplateBinding}`을 사용했을 때<br>• `<Style>`의 `TargetType` 불일치, `BasedOn` 순환 참조, 리소스 자기 참조 시 | 오류 설명에 따라 마크업 확장 문법을 수정하거나 루트에 `x:DataType`을 추가하세요. 템플릿 안에서 페이지 뷰모델에 접근할 때는 `ElementName` 대신 `Source=Root`를 사용하세요. |
| **`OX0011`** | **Unknown method** | • 이벤트나 델리게이트에 지정한 메서드가 `x:Class`(또는 뷰모델)에 없을 때<br>• 메서드의 매개변수 개수가 이벤트 시그니처(또는 0개, 템플릿 아이템 1개)와 맞지 않을 때<br>• `Converter`로 지정한 메서드를 `x:Class`, 지정한 타입, 또는 `OsuXaml.Converters`에서 찾을 수 없거나 입력 타입 1개를 받지 않을 때 | 코드비하인드나 뷰모델에 해당 메서드가 있는지, 그리고 매개변수 타입과 개수가 맞는지 확인하세요. |
| **`OX0012`** | **Unknown resource** | `No resource with key '{0}' is in scope ...`<br>`{StaticResource Key}`로 참조한 키가 현재 요소 및 부모 요소의 `<X.Resources>`나 공유 `<ResourceDictionary>` 파일 어디에도 없을 때 발생합니다. | 리소스의 `x:Key` 이름이 정확한지, 그리고 사용하는 요소의 상위 `<X.Resources>` 또는 공유 `<ResourceDictionary>`에 선언되어 있는지 확인하세요. |
| **`OX0013`** | **Invalid type argument** | 제네릭 타입(`x:TypeArguments` 또는 `Type(Arg)`)의 타입 인자가 제네릭 클래스의 제약 조건(`where T : class`, `struct`, `unmanaged`, `new()`, 기반 타입/인터페이스)을 만족하지 못할 때 발생합니다. | 제네릭 타입 정의의 `where` 제약 조건을 확인하고 이를 만족하는 타입 인자를 전달하세요. |
