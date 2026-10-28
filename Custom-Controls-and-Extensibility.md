# 커스텀 컨트롤 제작 및 확장 가이드

OsuXaml은 내장 컨트롤에만 국한되지 않고, **개발자가 직접 만든 클래스, 컨트롤, 패널, 첨부 속성, 문자열 리터럴 타입이 빌드 타임 소스 생성기 및 IDE 자동완성 스키마(`OsuXaml.Schema`)와 100% 동일한 수준으로 통합**되도록 설계되어 있습니다.

이 문서에서는 OsuXaml을 확장하는 7가지 실전 패턴을 코드 예제와 함께 설명합니다.

---

## 1. `UserControl`로 복합 컴포넌트 분리하기

여러 컨트롤을 조합한 화면 구역이나 재사용 가능한 위젯을 만드는 가장 쉬운 방법은 `<UserControl>`을 루트로 하는 `.xaml` + `.xaml.cs` 쌍을 만드는 것입니다.

### `StatCard.xaml`
```xml
<UserControl
    xmlns="osu-xaml"
    xmlns:x="osu-xaml:x"
    xmlns:local="clr-namespace:MyApp.Controls"
    x:Class="MyApp.Controls.StatCard">

  <Border Background="#181825" CornerRadius="10" Padding="16" BorderThickness="1" BorderBrush="#313244">
    <StackPanel Spacing="6">
      <TextBlock x:Name="labelText" FontSize="13" Foreground="#a6adc8" FontWeight="Bold" />
      <TextBlock x:Name="valueText" FontSize="28" Foreground="#89b4fa" FontWeight="Bold" />
    </StackPanel>
  </Border>
</UserControl>
```

### `StatCard.xaml.cs`
```csharp
using osu.Framework.Bindables;
using OsuXaml.Controls;

namespace MyApp.Controls
{
    public partial class StatCard : UserControl
    {
        public Bindable<string> Label { get; } = new Bindable<string>();
        public Bindable<string> Value { get; } = new Bindable<string>();

        public StatCard()
        {
            // 뷰모델 없이 생성자에서 바로 트리를 만들고 Bindable 프로퍼티를 연결할 수 있습니다!
            InitializeComponent();

            Label.BindValueChanged(e => labelText.Text = e.NewValue ?? string.Empty, true);
            Value.BindValueChanged(e => valueText.Text = e.NewValue ?? string.Empty, true);
        }
    }
}
```

이제 다른 XAML 파일에서 `xmlns:controls="clr-namespace:MyApp.Controls"`를 선언하면 `<controls:StatCard Label="SCORE" Value="{Bind HighScore}" />`처럼 바로 사용할 수 있으며, 한 번 빌드하면 IDE 자동완성에도 `StatCard`와 `Label`, `Value` 속성이 자동으로 나타납니다!

---

## 2. `ContentControl` / `HeaderedContentControl`을 상속한 커스텀 컨트롤

자식 요소 1개(또는 텍스트/데이터 템플릿)를 감싸는 장식 컨테이너나 버튼류 컨트롤을 만들 때는 `ContentControl` 또는 `HeaderedContentControl`을 상속합니다.

```csharp
using osu.Framework.Graphics;
using osu.Framework.Localisation;
using OsuXaml.Controls;

namespace MyApp.Controls
{
    public partial class CalloutBox : HeaderedContentControl
    {
        public CalloutBox()
        {
            Background = Theme.Mantle;
            BorderBrush = Theme.Accent;
            BorderThickness = 2;
            CornerRadius = 8;
            HeaderPadding = new MarginPadding { Horizontal = 14, Top = 10, Bottom = 4 };
            Padding = new MarginPadding { Horizontal = 14, Top = 4, Bottom = 12 };
        }

        // 텍스트 Header가 주어졌을 때의 기본 폰트/색상 커스터마이징
        protected override Drawable CreateHeaderTextContent(LocalisableString text)
            => new TextBlock { Text = text, Colour = Theme.Accent, FontSize = 15, FontWeight = FontWeight.Bold };
    }
}
```
```xml
<local:CalloutBox Header="Tip">
  <TextBlock Text="ContentControl을 상속하면 Content, ContentTemplate, ControlTemplate을 모두 공짜로 얻습니다!" TextWrapping="Wrap" />
</local:CalloutBox>
```

---

## 3. `Panel`을 상속하여 커스텀 레이아웃 패널 만들기

자식들을 고유한 규칙으로 배치하는 새로운 레이아웃 패널을 만들려면 **`Panel`**(`src/OsuXaml/Controls/Panel.cs`)을 상속하고 **`MeasureOverride`**와 **`ArrangeOverride`** 두 메서드만 구현하면 됩니다!

* 각 자식은 `Slots` 리스트(`IReadOnlyList<Slot>`)에 들어 있습니다.
* 레이아웃에 영향을 주는 프로퍼티의 setter에서는 **`Layout.SetAffectsMeasure(this, ref field, value)`**를 호출하면 값이 바뀔 때만 자동으로 `InvalidateMeasure()`가 트리거됩니다.

### 예시: 자식들을 계단식(Cascade)으로 배치하는 `CascadePanel`
```csharp
using System;
using osuTK;
using OsuXaml.Controls;

namespace MyApp.Controls
{
    public partial class CascadePanel : Panel
    {
        private Vector2 step = new Vector2(24, 24);

        public Vector2 Step
        {
            get => step;
            set => Layout.SetAffectsMeasure(this, ref step, value);
        }

        protected override Vector2 MeasureOverride(Vector2 available)
        {
            Vector2 max = Vector2.Zero;
            int index = 0;

            foreach (var slot in Slots)
            {
                if (Layout.IsCollapsed(slot.Content))
                    continue;

                var desired = slot.Measure(available);
                max = Vector2.ComponentMax(max, desired + step * index);
                index++;
            }

            return max;
        }

        protected override void ArrangeOverride(Vector2 size)
        {
            int index = 0;

            foreach (var slot in Slots)
            {
                if (Layout.IsCollapsed(slot.Content))
                {
                    slot.Arrange(Vector2.Zero, Vector2.Zero);
                    continue;
                }

                var desired = slot.Measure(size);
                slot.Arrange(step * index, desired);
                index++;
            }
        }
    }
}
```

> [!TIP]
> `Panel`을 상속하면 `<local:CascadePanel ItemsSource="{Bind Cards}">`처럼 **`ItemsSource` + `ItemTemplate` 바인딩도 추가 코드 없이 자동으로 작동**합니다!

---

## 4. `ILayoutElement` 직접 구현하기

패널이 아닌 단일 커스텀 `Drawable`이 가용 공간(`availableSize`)에 따라 자신의 원하는 크기를 동적으로 계산해야 한다면 **`ILayoutElement`**를 구현합니다.

```csharp
using osu.Framework.Graphics.Containers;
using osuTK;
using OsuXaml.Controls;

public partial class AspectRatioBox : CompositeDrawable, ILayoutElement
{
    private float aspectRatio = 16f / 9f;

    public float AspectRatio
    {
        get => aspectRatio;
        // 프로퍼티가 바뀔 때 Layout.InvalidateMeasure(this)를 자동 호출!
        set => Layout.SetAffectsMeasure(this, ref aspectRatio, value);
    }

    // 크기가 변할 때 스스로 Layout.InvalidateMeasure를 호출하므로 true로 설정하여
    // 부모 패널이 매 프레임 다시 측정하지 않고 결과를 캐싱하도록 합니다!
    public bool ReportsMeasureChanges => true;

    public Vector2 Measure(Vector2 availableSize)
    {
        float width = float.IsFinite(availableSize.X) ? availableSize.X : 320;
        return new Vector2(width, width / aspectRatio);
    }
}
```

---

## 5. 커스텀 첨부 속성(Attached Property)과 전역 속성 만들기

### 5.1 커스텀 첨부 속성 (`Owner.Property="..."`)
클래스에 **`public static void Set이름(Drawable element, T value)`** 정적 메서드를 만들면 즉시 XAML에서 첨부 속성으로 쓸 수 있습니다.
요소별 데이터를 저장할 때는 메모리 누수가 없도록 `ConditionalWeakTable<Drawable, T>`를 사용하는 것이 좋습니다.

```csharp
using System.Runtime.CompilerServices;
using osu.Framework.Graphics;

namespace MyApp
{
    public static class Elevation
    {
        private static readonly ConditionalWeakTable<Drawable, StrongBox<float>> values = new();

        public static void SetDepthOffset(Drawable element, float value)
        {
            values.GetOrCreateValue(element).Value = value;
        }

        public static float GetDepthOffset(Drawable element)
            => values.TryGetValue(element, out var box) ? box.Value : 0f;
    }
}
```
```xml
<Border local:Elevation.DepthOffset="4" />
```

### 5.2 모든 요소에서 접두사 없이 쓰는 전역 속성 (`[assembly: XamlGlobalProperties]`)
위 `Elevation` 클래스를 어셈블리 특성으로 등록하면 `local:Elevation.` 접두사 없이 모든 요소에서 바로 `DepthOffset="4"`로 쓸 수 있습니다!

```csharp
[assembly: OsuXaml.XamlGlobalProperties(typeof(MyApp.Elevation))]
```
```xml
<Border DepthOffset="4" />
```

---

## 6. 커스텀 문자열 리터럴 변환 (`public static T Parse(string)`)

OsuXaml 컴파일러는 대상 프로퍼티의 타입에 **`public static T Parse(string text)`** 메서드가 있으면 자동으로 `T.Parse("...")` 호출 코드를 생성합니다.

```csharp
namespace MyApp
{
    public readonly struct Hotkey
    {
        public readonly string Modifiers;
        public readonly string Key;

        public Hotkey(string modifiers, string key)
        {
            Modifiers = modifiers;
            Key = key;
        }

        public static Hotkey Parse(string text)
        {
            int plus = text.LastIndexOf('+');
            return plus < 0
                ? new Hotkey("", text.Trim())
                : new Hotkey(text.Substring(0, plus).Trim(), text.Substring(plus + 1).Trim());
        }
    }
}
```
이제 `public Hotkey Shortcut { get; set; }` 프로퍼티가 있는 컨트롤에 XAML에서 `Shortcut="Ctrl+Shift+S"`라고 적으면 `global::MyApp.Hotkey.Parse("Ctrl+Shift+S")`로 컴파일됩니다!

---

## 7. 커스텀 `DataGridColumn` 만들기

`DataGrid`에 슬라이더 열, 컬러 피커 열, 배지 열 등 새로운 종류의 컬럼을 추가하려면 **`DataGridColumn`**(` 또는 `DataGridBoundColumn`)을 상속합니다.

```csharp
using osu.Framework.Bindables;
using osu.Framework.Graphics;
using OsuXaml;
using OsuXaml.Controls;

namespace MyApp.Controls
{
    public class DataGridSliderColumn : DataGridBoundColumn
    {
        public double Minimum { get; set; } = 0;
        public double Maximum { get; set; } = 100;

        protected internal override Drawable GenerateElement(DataGridCell cell, object item, BindingScope scope)
        {
            var slider = new Slider { Minimum = Minimum, Maximum = Maximum };

            if (Binding?.GetSource(item) is Bindable<double> bindable && !cell.IsReadOnly)
            {
                // 양방향 바인딩
                slider.Value.BindTo(bindable);
            }
            else
            {
                slider.Value.Disabled = true;
                Binding?.Observe(item, scope, val =>
                {
                    if (val is double d) slider.Value.Value = d;
                });
            }

            return slider;
        }
    }
}
```
```xml
<DataGrid ItemsSource="{Bind Tracks}">
  <DataGrid.Columns>
    <DataGridTextColumn Header="Title" Binding="{Bind Title}" Width="*" />
    <local:DataGridSliderColumn Header="Volume" Binding="{Bind Volume}" Minimum="0" Maximum="100" Width="160" />
  </DataGrid.Columns>
</DataGrid>
```
