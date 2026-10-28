# OsuXaml 공식 위키에 오신 것을 환영합니다!

**OsuXaml**은 **[osu!framework](https://github.com/ppy/osu-framework)** 위에서 동작하는 **컴파일형(Compiled), 리플렉션 제로(Zero-Reflection) XAML 소스 생성기**이자, **WPF 스타일의 풍부한 UI 컨트롤 라이브러리**입니다.

XAML의 선언적이고 직관적인 UI 작성 생산성과, osu!framework 특유의 강력한 그래픽스/트랜스폼/바인딩(`Bindable<T>`) 성능을 **런타임 오버헤드 없이** 하나로 결합합니다.

---

## ✨ 왜 OsuXaml인가요? (핵심 설계 철학)

기존의 많은 XAML 프레임워크들은 런타임에 XML을 파싱하거나 리플렉션(`Type.GetProperty`)과 무거운 의존성 프로퍼티 사전을 조회하느라 성능 비용과 런타임 오류 위험을 안고 있습니다. **OsuXaml은 모든 무거운 작업을 빌드 시점(Compile-Time)으로 옮겼습니다.**

1. **100% 빌드 타임 C# 코드 생성 (Roslyn Incremental Source Generator)**
   * 프로젝트의 `*.xaml` 파일을 읽어 `InitializeComponent()` 메서드를 가진 C# `partial class`로 변환합니다.
   * 생성된 코드는 개발자가 직접 손으로 작성한 osu!framework C# 코드(`new Box()`, `AddInternal()`, `BindValueChanged()`)와 완전히 동일합니다.
2. **리플렉션 제로 (Zero-Reflection) & 강타입 검증**
   * 요소 이름, 프로퍼티, 이벤트, `{Bind}` 경로, 컨버터 시그니처, 심지어 `DataGrid`의 `AutoGenerateColumns`까지 모두 빌드 시점에 Roslyn 심볼로 검증합니다.
   * 오타나 타입 불일치가 있으면 런타임 예외 대신 **정확한 XAML 줄 번호를 가리키는 빌드 오류(`OX0001` ~ `OX0013`)**가 발생합니다.
3. **osu!framework 네이티브 + WPF 스타일 컨트롤의 완벽한 조화**
   * `FillFlowContainer`, `SpriteText`, `BasicButton` 같은 **osu!framework 기본 Drawable**을 이름 그대로 XAML에서 쓸 수 있습니다.
   * 동시에 `Grid`, `StackPanel`, `DockPanel`, `ListBox`, `ListView`, `DataGrid`, `TreeView`, `TabControl`, `Menu`, `Dialog`, `Calendar`, `Path` 등 **40종 이상의 WPF식 컨트롤**을 기본 제공합니다.
4. **안전한 수명 관리 (`BindingScope`)**
   * 뷰모델은 바운드 카피(`GetBoundCopy()`)를 약한 참조로만 들고, 생성된 뷰는 `IUnbindable`을 구현한 `BindingScope` 필드에 모든 바인딩을 모읍니다.
   * 뷰나 리스트의 행(Row)이 화면에서 제거(`Dispose`)되면 osu!framework가 자동으로 모든 바인딩을 끊어 메모리 누수와 해제된 객체 접근 버그를 원천 차단합니다.
5. **대용량 데이터를 위한 UI 가상화 (`VirtualizingStackPanel`)**
   * `ListBox`, `ListView`, `DataGrid`는 기본적으로 화면에 보이는 행만 생성하며, **펜윅 트리(Fenwick Tree)** 기반의 $O(\log^2 n)$ 오프셋 캐시를 통해 10만 개 이상의 행도 프레임 드롭 없이 스크롤합니다.
6. **.NET 핫 리로드(`dotnet watch`) & IDE XML 스키마(XSD) 자동완성**
   * 앱을 켜둔 채로 `.xaml`을 수정하고 저장하면 뷰모델 상태와 입력값을 그대로 유지한 채 화면만 즉시 다시 그려집니다.
   * 빌드할 때마다 프로젝트의 커스텀 컨트롤까지 포함된 XSD 스키마를 `obj/osu-xaml/`에 생성하여 VS Code, Visual Studio, Rider에서 완벽한 자동완성을 제공합니다.

---

## 🏗️ 전체 아키텍처 한눈에 보기

```
┌────────────────────────────────────────────────────────────────────────────┐
│                              빌드 시점 (Compile Time)                       │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  [ *.xaml 파일 ] ──(AdditionalFiles)──▶ ┌──────────────────────────────┐   │
│                                         │     OsuXaml.Generator        │   │
│  [ C# 코드 / 참조 어셈블리 ] ─────────▶ │ (Roslyn Incremental Generator)│   │
│                                         └──────────────┬───────────────┘   │
│                                                        │                   │
│                         ┌──────────────────────────────┴──────────────┐    │
│                         ▼                                             ▼    │
│          ┌─────────────────────────────┐               ┌─────────────────┐ │
│          │   *.xaml.g.cs (생성된 C#)    │               │ 빌드 오류 진단   │ │
│          │  - partial class            │               │ OX0001 ~ OX0013 │ │
│          │  - x:Name 필드              │               │ (XAML 줄 번호)  │ │
│          │  - InitializeComponent()    │               └─────────────────┘ │
│          └──────────────┬──────────────┘                                   │
│                         │                                                  │
│                         ▼ (빌드 완료 후 MSBuild Target)                     │
│          ┌─────────────────────────────┐                                   │
│          │       OsuXaml.Schema        │ ──▶ obj/osu-xaml/*.xsd, catalog   │
│          └─────────────────────────────┘     (IDE 자동완성 스키마 생성)     │
└─────────────────────────┼──────────────────────────────────────────────────┘
                          │
                          ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                               런타임 (Run Time)                             │
├────────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                           OsuXaml 런타임 코어                         │  │
│  │  • XamlBinding (OneWay, TwoWay, TwoWayObject, TwoWayNullable, Items) │  │
│  │  • BindingScope (IUnbindable 기반 자동 바인딩 해제)                   │  │
│  │  • Templates (DataTemplate<T>, ControlTemplate<T>, ItemBinding<T,V>) │  │
│  │  • XamlHotReload (MetadataUpdateHandler 기반 실시간 뷰 리빌드)        │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                      OsuXaml.Controls (WPF 스타일 UI)                │  │
│  │  • 레이아웃/패널: Layout, Slot, Panel, Grid, Stack/Wrap/Dock/Canvas   │  │
│  │  • 콘텐츠/네비게이션: Window, Page, Frame, TabControl, ScrollViewer   │  │
│  │  • 텍스트/입력: TextBlock(Inlines), TextBox(멀티라인), Button, Slider │  │
│  │  • 데이터/목록: ItemsControl, ListBox, ListView, DataGrid, TreeView   │  │
│  │  • 팝업/모달: PopupLayer, Popup, Menu, ContextMenu, ToolTip, Dialog  │  │
│  │  • 도형/그래픽: Shape, Path, ShapeGeometry, Brush, Image, Icon       │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 📂 저장소 구성

| 경로 | 역할 및 설명 |
| :--- | :--- |
| **`src/OsuXaml.Generator`** | Roslyn 증분 소스 생성기(`IIncrementalGenerator`). 모든 `*.xaml`을 분석하여 강타입 C# `InitializeComponent()` 코드를 생성합니다. |
| **`src/OsuXaml`** | 생성된 코드가 호출하는 경량 런타임(`XamlBinding`, `BindingScope`, `Converters`, `Templates`, `XamlHotReload`). |
| **`src/OsuXaml/Controls`** | osu!framework 위에 구현된 WPF 스타일 레이아웃 엔진, 컨트롤, 도형 렌더러 및 SDL3 시스템 커서 연동 모듈. |
| **`src/OsuXaml.Schema`** | 빌드 직후 프로젝트의 실제 타입들을 읽어 IDE 자동완성용 XSD 스키마와 카탈로그를 `obj/osu-xaml/`에 생성하는 도구. |
| **`samples/TodoApp`** | osu!framework 기본 컨트롤(`FillFlowContainer`, `BasicCheckbox`, `SpriteText`)과 뷰모델로 작성한 할 일(Todo) 샘플 앱. |
| **`samples/Gallery`** | 모든 WPF식 컨트롤(메뉴, 툴바, 상태바, 레이아웃, 리스트/데이터그리드, 입력, 도형/브러시, 모달 대화상자, 프레임 네비게이션)을 시연하는 종합 갤러리 앱. |
| **`tests/OsuXaml.Tests`** | 소스 생성기, 레이아웃 기하, 헤드리스 컨트롤 동작 및 핫 리로드를 검증하는 540개 이상의 단위/통합 테스트 스위트. |

---

## 📖 위키 문서 가이드맵

처음 오셨다면 순서대로 읽으시거나, 필요한 주제를 바로 클릭해 확인해 보세요!

### 1. 입문 및 핵심 원리
* 🚀 **[시작하기 (Getting Started)](Getting-Started)**
  * 샘플 실행, 새 프로젝트 `.csproj` 설정, 첫 번째 XAML 뷰 & 뷰모델 작성법, 생성된 코드 확인법
* 🧠 **[아키텍처 및 XAML 컴파일러 심층 분석](Architecture-and-Compiler)**
  * `XamlGenerator`와 `XamlCompiler`의 내부 동작, XAML이 C#으로 변환되는 과정 비교, 네임스페이스 해석, `BindingScope` 수명 관리
* 📝 **[XAML 문법, 디렉티브 및 리터럴 변환 가이드](XAML-Syntax-and-Literals)**
  * `x:Class`, `x:DataType`, `x:Name`, `x:TypeArguments` 제네릭 문법, 모든 타입별 문자열 리터럴 변환 규칙, 커스텀 `Parse(string)` 규약, 첨부/전역 속성
* 🔗 **[데이터 바인딩 완벽 가이드](Data-Binding)**
  * `{Bind}` / `{Binding}`의 모든 옵션, 단방향/양방향/리스트 바인딩, `Source=Root`, `ElementName`, 컨버터(`Converter`), `StringFormat`, 애니메이션 바인딩(`Animate`/`Easing`), 이벤트/메서드 바인딩
* 🎨 **[템플릿, 리소스 및 스타일 시스템](Templates-Resources-and-Styles)**
  * 빌드 타임 `{StaticResource}`, 공유 `<ResourceDictionary>`, `DataTemplate` 타입 추론, `HierarchicalDataTemplate`, `ControlTemplate` & `{TemplateBinding}`, `Style`(`BasedOn`, `Setter`, `EventSetter`)

### 2. 레이아웃 및 컨트롤 레퍼런스
* 📐 **[레이아웃 시스템과 패널 컨트롤](Layout-System-and-Panels)**
  * `ILayoutElement`와 `Slot` 기반 2-패스 레이아웃 엔진, 스마트 무효화 최적화, `Grid`(Span 분배 알고리즘), `GridSplitter`, `StackPanel`, `WrapPanel`, `DockPanel`, `Canvas`, `UniformGrid`, `Viewbox`
* 🪟 **[루트, 콘텐츠, 스크롤 및 네비게이션 컨트롤](Root-Content-and-Navigation-Controls)**
  * `Theme` 기본 색상표, `ContentControl`, `Window`, `UserControl`, `Border`, `GroupBox`, `Expander`, `TabControl`(스크롤 탭 스트립), `ScrollViewer`, `ScrollBar`, `Thumb`, `Frame` & `Page` 네비게이션
* ✍️ **[텍스트, 리치 텍스트 및 입력 컨트롤](Text-and-Input-Controls)**
  * `TextBlock`(줄바꿈, 말줄임, 정렬, `Run`/`Bold`/`Italic`/`Underline`/`LineBreak`, 인라인 `Hyperlink` & `InlineUIContainer`), `Label`(액세스 키), 멀티라인 `TextBox` & `PasswordBox`, `Button`/`ToggleButton`/`RepeatButton`/`CheckBox`/`RadioButton`, `Slider`, `ProgressBar`, `Calendar`, `DatePicker`, `ColorPicker`
* 📋 **[목록, 트리뷰, DataGrid 및 UI 가상화](Lists-Trees-and-DataGrid)**
  * `ItemsControl`, `Selector`, `ListBox`, `ComboBox`, `ListView` + `GridView`(정렬/리사이즈), `TreeView`(깊이 우선 `ScrollIntoView`), `DataGrid`(인플레이스 편집, 리플렉션 없는 빌드 타임 `AutoGenerateColumns`), `VirtualizingStackPanel`과 Fenwick Tree 기반 가상화 엔진
* 💬 **[메뉴, 팝업, 툴팁 및 모달 대화상자](Menus-Popups-and-Dialogs)**
  * `PopupLayer` 아키텍처, `Popup`, `Menu` & `ContextMenu`, `ToolBar` & `ToolBarTray`, `StatusBar`, `ToolTip`, 비동기 모달 `Dialog` & `MessageBox` (`IsDefault`/`IsCancel`, 멀티 윈도우 모달 제어)
* 🔷 **[도형, 브러시, 패스, 이미지 및 아이콘](Shapes-Brushes-Images-and-Icons)**
  * `ShapeGeometry` 스캔라인 슬랩 스위핑 렌더러와 안티앨리어싱(`ShapeLayer`), `Rectangle`, `Ellipse`, `Line`, `Polyline`, `Polygon`, SVG/WPF 호환 `Path`(`Geometry`), `SolidColorBrush` / `LinearGradientBrush` / `RadialGradientBrush`, `Image`, `Icon`

### 3. 확장, 개발 도구 및 문제 해결
* ⚡ **[전체 컨트롤 빠른 참조 치트시트 (Controls Quick Reference)](Controls-Quick-Reference)**
  * 목적별 컨트롤 선택 가이드, 양방향(`TwoWay`) 바인딩 프로퍼티 총정리, 모든 요소 공통 전역/첨부 속성 요약표
* 🔌 **[커스텀 컨트롤 제작 및 확장 가이드](Custom-Controls-and-Extensibility)**
  * `UserControl` 복합 컴포넌트, `ContentControl`/`Panel`/`ILayoutElement` 커스텀 구현, 커스텀 첨부 속성 및 `[assembly: XamlGlobalProperties]`, `Parse(string)` 리터럴 파서, 커스텀 `DataGridColumn` 제작법
* 🔥 **[핫 리로드, IDE 자동완성, 마우스 커서 및 빌드 오류(OX00xx) 레퍼런스](Hot-Reload-IDE-and-Diagnostics)**
  * `dotnet watch` 핫 리로드 원리와 `OnXamlReloaded()`, VS Code / Visual Studio / Rider용 XSD 자동완성 설정, SDL3 네이티브 마우스 커서(`CursorService`), `OX0001`~`OX0013` 빌드 오류 완벽 해결 가이드
