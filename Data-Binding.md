# 데이터 바인딩 완벽 가이드

OsuXaml의 데이터 바인딩은 **100% 빌드 타임 검증**과 **리플렉션 제로(Zero-Reflection)**를 기반으로 동작합니다.
런타임에 문자열 경로를 파싱하거나 `INotifyPropertyChanged` 이벤트 이름을 비교하는 대신, Roslyn 컴파일러가 뷰모델의 `Bindable<T>`, `BindableList<T>`, 일반 프로퍼티/필드, 메서드를 분석해 직접 C# 람다와 `BindValueChanged` / `BindTo` 호출 코드를 생성합니다.

---

## 1. `{Bind}`와 `{Binding}` 기본 문법

OsuXaml에서는 짧은 **`{Bind ...}`** 표기와 WPF 표준인 **`{Binding ...}`** 표기를 완전히 동일하게 사용할 수 있습니다 (`Markup.cs`).

```xml
<!-- 아래 세 표기는 모두 완전히 동일합니다 -->
<TextBlock Text="{Bind Greeting}" />
<TextBlock Text="{Binding Greeting}" />
<TextBlock Text="{Bind Path=Greeting}" />
```

### 1.1 지원되는 모든 바인딩 옵션

| 옵션 키 | 값 예시 | 설명 |
| :--- | :--- | :--- |
| **`Path`** *(생략 가능)* | `Title`, `Player.Volume`, *(생략)* | 바인딩할 프로퍼티/필드/메서드 경로입니다. 첫 번째 인자로 키 없이 바로 적을 수 있으며, 점(`.`)으로 중첩 멤버에 접근합니다. 생략하면(`{Bind}`) 현재 데이터 컨텍스트 자체에 바인딩합니다. |
| **`Mode`** | `Default`, `OneWay`, `TwoWay`, `OneTime` | 바인딩 방향입니다. `Default`일 때 대상과 소스가 모두 `Bindable<T>`(또는 `BindableList<T>`)이면 자동으로 **양방향(`TwoWay`)**이 되고, 그 외에는 **단방향(`OneWay`)**이 됩니다. |
| **`Converter`** | `DoneToAlpha`, `Not`, `local:MyConv.Format` | 값을 변환할 단일 매개변수 메서드의 이름입니다. |
| **`StringFormat`** | `'{0:0}%'`, `'{0} items left'` | `string.Format(CultureInfo.CurrentCulture, ...)`으로 문자열을 포맷팅합니다. 쉼표가 들어가는 포맷 문자열은 작은따옴표(`'...'`)로 감쌉니다. |
| **`Animate`** | `250` | 밀리초(ms) 단위의 트랜스폼 지속 시간입니다. 초기값은 즉시 대입되고, 이후 값이 바뀔 때마다 osu!framework의 `TransformTo`로 부드럽게 애니메이션됩니다. |
| **`Easing`** | `OutQuint` *(기본값)*, `InOutSine`, `OutElastic` 등 | `Animate` 사용 시 적용할 `osu.Framework.Graphics.Easing` 열거형 값입니다. |
| **`Source`** | `Root` | 데이터 템플릿(`DataTemplate`) 안에서 현재 아이템 대신 **페이지 루트의 뷰모델(`dataContext`)**에 접근할 때 사용합니다. |
| **`ElementName`** | `volumeSlider` | 뷰모델 대신 같은 XAML 문서 내의 **`x:Name`이 지정된 다른 요소**에 바인딩합니다. |
| **`UpdateSourceTrigger`** | `PropertyChanged` 등 | WPF 호환 옵션으로 허용됩니다 (Bindable은 값이 바뀔 때 즉시 전파됩니다). |

---

## 2. 바인딩 소스(Source)와 경로 해석

### 2.1 기본 데이터 컨텍스트 (`x:DataType`)
루트 요소에 `x:DataType="local:TodoViewModel"`을 선언하면 문서 전체의 기본 데이터 컨텍스트는 `TodoViewModel`이 됩니다.
* 점(`.`)으로 연결된 경로(예: `{Bind CurrentUser.Profile.Name}`)도 각 단계의 타입을 빌드 시점에 추적하여 `dataContext.CurrentUser.Profile.Name`으로 컴파일합니다.
* 존재하지 않는 멤버를 적으면 **`OX0006` (`'Type' has no member named '...'`)** 빌드 오류가 발생합니다.

### 2.2 빈 경로 바인딩 (`{Bind}`)
`BindableList<string>`처럼 아이템 자체가 값인 컬렉션을 바인딩할 때 경로를 비워두면 아이템 자체(`item`)를 가리킵니다:
```xml
<WrapPanel ItemsSource="{Bind Tags}">
  <WrapPanel.ItemTemplate>
    <Button Content="{Bind}" Action="{Bind RemoveTag, Source=Root}" />
  </WrapPanel.ItemTemplate>
</WrapPanel>
```

### 2.3 템플릿 안에서 루트 뷰모델 접근 (`Source=Root`)
`ItemTemplate` 안에서는 기본 데이터 컨텍스트가 리스트의 개별 아이템(예: `TodoItem`)으로 바뀝니다.
이때 루트 뷰모델(`TodoViewModel`)의 프로퍼티나 삭제 메서드(`RemoveItem`)를 호출하려면 **`Source=Root`**를 지정합니다:
```xml
<BasicButton Text="x" Action="{Bind RemoveItem, Source=Root}" />
```
> [!TIP]
> 템플릿 안에서 `Action="{Bind RemoveItem, Source=Root}"`처럼 바인딩한 뷰모델 메서드가 **현재 아이템 타입의 매개변수 1개(`void RemoveItem(TodoItem item)`)**를 받는다면, OsuXaml이 자동으로 현재 행의 아이템 변수를 인자로 넘겨주는 람다(`() => dataContext.RemoveItem(item8)`)를 생성합니다!

### 2.4 다른 UI 요소에 바인딩 (`ElementName`)
`x:Name`이 붙은 다른 컨트롤의 프로퍼티나 `Bindable`에 직접 바인딩할 수 있습니다:
```xml
<Slider x:Name="volumeSlider" Value="65" Maximum="100" />
<TextBlock Text="{Bind Value, ElementName=volumeSlider, StringFormat='{0:0}%'}" />

<!-- Label의 Target을 아래쪽 TextBox에 연결 -->
<Label Content="_Name" Target="{Binding ElementName=nameBox}" />
<TextBox x:Name="nameBox" />
```
`ElementName` 바인딩은 문서 순서에 구애받지 않도록 `InitializeComponent`의 맨 마지막(`deferred` 영역)에 배치됩니다.

---

## 3. 단방향, 양방향 및 특수 바인딩 동작 원리 (`XamlBinding`)

`src/OsuXaml/XamlBinding.cs`에는 소스와 타겟의 타입 조합에 따라 최적화된 바인딩 헬퍼들이 구현되어 있습니다.

### 3.1 일회성 대입 (일반 C# 프로퍼티/필드 소스)
소스가 `IBindable<T>`이 아닌 일반 C# 프로퍼티나 필드(예: `string Text { get; }`)인 경우, `InitializeComponent` 실행 시점에 값을 한 번 읽어 바로 대입합니다:
```csharp
e12.Text = item8.Text;
```

### 3.2 단방향 바인딩 (`XamlBinding.OneWay`)
소스가 `IBindable<T>`이고 대상이 일반 프로퍼티(또는 `Mode=OneWay`가 지정된 경우)일 때:
```csharp
global::OsuXaml.XamlBinding.OneWay(this.xamlBindings, dataContext.RemainingCount, (x, _) => e3.Text = x.ToString());
```
* 내부적으로 `source.GetBoundCopy()`를 만들어 `BindingScope`에 보관하고, `copy.BindValueChanged(..., true)`를 호출하여 즉시 초기값을 반영하고 이후 변경을 추적합니다.

### 3.3 기본 양방향 바인딩 (`XamlBinding.TwoWay`)
대상 컨트롤의 프로퍼티가 `Bindable<T>`(예: `TextBox.Text`, `CheckBox.Current`, `Slider.Value`, `Expander.IsExpanded`, `Popup.IsOpen`)이고 뷰모델의 소스도 동일한 `T`의 `Bindable<T>`인 경우:
```csharp
global::OsuXaml.XamlBinding.TwoWay(e5.Current, dataContext.NewText);
// 내부 구현: target.BindTo(source);
```
* osu!framework의 네이티브 `BindTo`로 직접 양방향 연결됩니다.

### 3.4 `Bindable<object>` <-> `Bindable<T>` 양방향 바인딩 (`XamlBinding.TwoWayObject`)
`ListBox.SelectedItem`, `ComboBox.SelectedItem`, `TreeView.SelectedItem` 등은 어떤 타입의 아이템이든 담을 수 있도록 `Bindable<object>`로 선언되어 있습니다.
하지만 뷰모델에서는 보통 `public Bindable<Person> SelectedPerson { get; }`처럼 강타입을 쓰고 싶을 것입니다.
OsuXaml은 이 경우 자동으로 **`XamlBinding.TwoWayObject`**를 생성하여 별도의 캐스팅이나 컨버터 없이 양방향으로 동기화해 줍니다!
```xml
<ListBox ItemsSource="{Bind People}" SelectedItem="{Bind SelectedPerson}" />
```
```csharp
global::OsuXaml.XamlBinding.TwoWayObject(this.xamlBindings, e0.SelectedItem, dataContext.SelectedPerson);
```

### 3.5 `Bindable<T?>` <-> `Bindable<T>` 양방향 바인딩 (`XamlBinding.TwoWayNullable`)
`CheckBox.IsChecked`는 WPF처럼 3상태(체크 `true`, 해제 `false`, 미정 `null`)를 지원하기 위해 `Bindable<bool?>` 타입입니다.
이를 뷰모델의 `Bindable<bool>`(`BindableBool`)에 바인딩하면 자동으로 **`XamlBinding.TwoWayNullable`**로 연결됩니다:
* 뷰모델의 `bool` 값이 바뀌면 체크박스에 즉시 반영됩니다.
* 체크박스가 `true`나 `false`로 바뀌면 뷰모델의 `Bindable<bool>`에 기록됩니다.
* 체크박스가 미정(`null`) 상태가 되면 뷰모델의 값은 건드리지 않고 그대로 유지합니다.
* 뷰모델의 `Disabled` 상태도 체크박스에 그대로 전달됩니다.

### 3.6 양방향 리스트 바인딩 (`XamlBinding.TwoWayList`) & 리스트 복사 (`XamlBinding.ListCopy`)
* **양방향 리스트 (`TwoWayList`)**: `Calendar.SelectedDates`처럼 컨트롤 자체가 `BindableList<T>` 프로퍼티를 가지고 있고 뷰모델의 `BindableList<T>`와 바인딩하면 `target.BindTo(source)`로 양방향 동기화됩니다.
* **리스트 복사본 (`ListCopy`)**: `ItemsControl.ItemsSource`처럼 대상 프로퍼티가 `IEnumerable`이고 소스가 `IBindableList<T>`이면 `XamlBinding.ListCopy(scope, source)`를 통해 뷰 수명에 귀속된 바운드 카피 리스트를 전달합니다.

---

## 4. 값 변환기 (`Converter`)와 `StringFormat`

바인딩된 값은 다음 파이프라인 순서대로 타겟 타입에 맞게 변환됩니다 (`convertValue`):
1. **`Converter`** 메서드 호출 (지정된 경우)
2. **`StringFormat`** 적용 (`string.Format`, 지정된 경우 결과 타입은 `string`)
3. 타겟이 텍스트(`string` 또는 `LocalisableString`)이고 현재 타입이 텍스트가 아니면 자동으로 **`.ToString()`** (참조 타입은 `?.ToString()`) 추가
4. 최종 표현식이 타겟 타입으로 암시적 변환 가능한지 Roslyn으로 검사 (불가능하면 **`OX0007`** 빌드 오류)

### 4.1 컨버터 작성 및 사용법
WPF처럼 번거롭게 `IValueConverter` 클래스를 만들고 리소스에 등록할 필요가 없습니다! **매개변수 1개를 받는 일반 메서드**만 있으면 됩니다.

1. **현재 `x:Class`(코드비하인드)의 메서드 사용**:
   ```csharp
   // MainView.xaml.cs
   private static float DoneToAlpha(bool done) => done ? 0.35f : 1f;
   ```
   ```xml
   <SpriteText Alpha="{Bind Done, Converter=DoneToAlpha}" />
   ```

2. **외부 클래스의 정적 메서드 사용 (`접두사:타입.메서드`)**:
   ```xml
   <TextBlock Foreground="{Bind Score, Converter=local:ScoreConverters.ToColour}" />
   ```

3. **내장 기본 컨버터 (`OsuXaml.Converters`) 사용**:
   `x:Class`에 같은 이름의 메서드가 없으면 자동으로 `OsuXaml.Converters` 정적 클래스에서 찾습니다.

| 내장 컨버터 이름 | 시그니처 | 동작 설명 |
| :--- | :--- | :--- |
| **`Not`** | `bool -> bool` | `!value` (불리언 반전) |
| **`BoolToVisibility`** | `bool -> Visibility` | `true`면 `Visible`, `false`면 `Collapsed` |
| **`InverseBoolToVisibility`** | `bool -> Visibility` | `true`면 `Collapsed`, `false`면 `Visible` |
| **`IsNull`** | `object -> bool` | `value == null` |
| **`IsNotNull`** | `object -> bool` | `value != null` |
| **`NullToVisibility`** | `object -> Visibility` | `null`이면 `Collapsed`, 아니면 `Visible` |
| **`NotNullToVisibility`** | `object -> Visibility` | `null`이면 `Visible`, 아니면 `Collapsed` |
| **`ZeroToVisibility`** | `int -> Visibility` | `0`이면 `Visible`, 아니면 `Collapsed` |
| **`NonZeroToVisibility`** | `int -> Visibility` | `0`이 아니면 `Visible`, `0`이면 `Collapsed` |
| **`ToUpper`** | `string -> string` | `value?.ToUpperInvariant()` |
| **`ToLower`** | `string -> string` | `value?.ToLowerInvariant()` |

---

## 5. 애니메이션 바인딩 (`Animate` & `Easing`)

osu!framework의 가장 큰 매력 중 하나는 부드러운 트랜스폼 애니메이션입니다.
OsuXaml에서는 `{Bind}`에 **`Animate=밀리초`**(및 선택적 **`Easing=이징이름`**)만 추가하면 값 변경이 자동으로 트랜스폼 애니메이션으로 바뀝니다!

```xml
<!-- 완료 여부에 따라 투명도를 250ms 동안 OutQuint(기본값)로 부드럽게 변경 -->
<SpriteText Text="{Bind Text}"
            Alpha="{Bind Done, Converter=DoneToAlpha, Animate=250}" />

<!-- 색상을 400ms 동안 OutElastic으로 부드럽게 변경 -->
<Rectangle Width="80" Height="60"
           Fill="{Bind Tint, Animate=400, Easing=OutElastic}" />
```

* **동작 특징**: 뷰가 처음 로드될 때(`initial == true`)는 깜빡임 없이 초기값이 즉시 대입되고, 이후 런타임에 값이 바뀔 때만 `TransformableExtensions.TransformTo`가 실행됩니다.
* 도형의 `Fill`이나 `Stroke` 같은 `Brush` 프로퍼티도 `Brush`가 `IInterpolable<Brush>`를 구현하고 있어 `Colour4`나 `SolidColorBrush` 간에 자연스럽게 색상/투명도가 보간됩니다.

---

## 6. 이벤트 및 액션/메서드 바인딩

버튼의 `Click` 이벤트나 `Action` / `Command` 델리게이트 프로퍼티에는 **뷰모델의 메서드(`{Bind 메서드}`)**와 **코드비하인드의 메서드(`"메서드이름"`)**를 모두 연결할 수 있습니다.

```xml
<!-- 1. 뷰모델 메서드 바인딩 -->
<Button Content="Save" Click="{Bind Save}" />

<!-- 2. 템플릿 안에서 루트 뷰모델 메서드에 현재 행 아이템 전달 -->
<Button Content="Delete" Click="{Bind RemovePerson, Source=Root}" />

<!-- 3. 코드비하인드(x:Class) 메서드 직접 연결 -->
<Button Content="Settings..." Click="OnSettings" />
```

### 메서드 매개변수 매칭 규칙 (`lambda`)
생성기는 대상 이벤트/델리게이트의 시그니처와 바인딩된 메서드의 매개변수를 비교하여 다음 3가지 형태를 모두 허용합니다:
1. **동일한 매개변수 개수**: 델리게이트의 인자를 그대로 전달합니다 (예: `DateValidationError="OnDateError"` -> `(a0) => this.OnDateError(a0)`).
2. **매개변수 1개 (템플릿 내부)**: 데이터 템플릿 안이고 메서드가 현재 아이템 타입 1개를 받으면 현재 아이템을 전달합니다 (예: `() => dataContext.RemovePerson(item4)`).
3. **매개변수 0개**: 델리게이트 인자를 무시하고 호출합니다 (예: `OnCommit="{Bind AddItem}"` -> `(a0, a1) => dataContext.AddItem()`).

---

## 7. 기타 마크업 확장 (`{x:Static}`, `{x:Null}`, `{TemplateBinding}`)

* **`{x:Static prefix:Type.Member}`**: 정적 필드, 정적 프로퍼티 또는 상수를 참조합니다.
  ```xml
  <TextBlock Foreground="{x:Static local:Palette.Pink}" />
  ```
* **`{x:Null}`**: 참조 타입 또는 Nullable 값 타입 프로퍼티에 `null`을 할당합니다 (일반 값 타입에 사용하면 `OX0005` 빌드 오류가 발생합니다).
  ```xml
  <ContentControl Content="{x:Null}" />
  ```
* **`{TemplateBinding Property}`**: `<ControlTemplate>` 내부에서 템플릿이 적용되는 대상 컨트롤(`TemplatedParent`)의 프로퍼티나 `Bindable`에 바인딩합니다. 자세한 내용은 **[템플릿, 리소스 및 스타일](Templates-Resources-and-Styles)** 문서를 참고하세요.
