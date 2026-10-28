# 텍스트, 리치 텍스트 및 입력 컨트롤

이 문서에서는 OsuXaml의 강력한 멀티라인/인라인 텍스트 렌더링 컨트롤(`TextBlock`, `Run`, `Span`, `Bold`, `Italic`, `Underline`, `LineBreak`, `Hyperlink`, `InlineUIContainer`, `Label`)과 사용자 입력 컨트롤(`TextBox`, `PasswordBox`, `Button`, `RepeatButton`, `ToggleButton`, `CheckBox`, `RadioButton`, `Slider`, `ProgressBar`, `Calendar`, `DatePicker`, `ColorPicker`)을 상세히 설명합니다.

---

## 1. `TextBlock`과 리치 인라인(`Inlines`) 시스템

osu!framework의 기본 `SpriteText`는 한 가지 폰트/색상만 지원하고 줄바꿈(`\n`)이나 인라인 서식을 지원하지 않습니다.
OsuXaml의 **`TextBlock`**(`src/OsuXaml/Controls/TextBlock.cs`, `Inlines.cs`)은 `SpriteText`를 확장하고 커스텀 `TextBlockTextBuilder`와 `TextBlockDrawNode`를 구현하여 **WPF 수준의 멀티라인·인라인 리치 텍스트**를 제공합니다.

### 1.1 기본 사용법과 인라인 조합

```xml
<TextBlock TextWrapping="Wrap" TextAlignment="Left" FontSize="16">
  Text mixes <Bold>bold</Bold>, <Italic>italic</Italic>, <Underline>underlined</Underline>
  and <Run Foreground="#f9e2af" FontSize="20">coloured</Run> runs,
  <LineBreak />
  and <Run Text="{Bind Name}" FontWeight="Bold" Foreground="#cba6f7" /> breaks onto a new line.
  Links like <Hyperlink NavigateUri="https://github.com/ppy/osu-framework">osu!framework</Hyperlink> wrap with the text,
  and so do drawables <InlineUIContainer><Icon Kind="Solid.Star" Size="14" Foreground="#f9e2af" /></InlineUIContainer> among it.
</TextBlock>
```

### 1.2 `TextBlock` 주요 속성

| 속성 | 타입 | 설명 |
| :--- | :--- | :--- |
| **`Text`** | `LocalisableString` | 표시할 텍스트. `\n` (XAML 속성 안에서는 `&#10;`)에서 줄을 바꿉니다. 인라인이 있으면 인라인들의 텍스트를 합친 값이 되며, `Text`를 새로 대입하면 인라인 대신 그 텍스트를 표시합니다. |
| **`FontSize`** | `float` | 글꼴 크기 (기본값 `16`). 한 줄에 서로 다른 크기의 인라인이 섞여 있으면 **그 줄에서 가장 큰 글꼴 높이**에 맞춰 줄 높이와 베이스라인(`Baseline`)이 자동 정렬됩니다. |
| **`FontWeight`** | `FontWeight` | `Regular` (기본), `Bold`. |
| **`FontStyle`** | `FontStyle` | `Normal` (기본), `Italic`. |
| **`FontFamily`** | `string` | `Roboto` (기본), `RobotoCondensed`, 또는 게임에 추가된 글꼴 이름. `"Segoe UI, Roboto"`처럼 쉼표 목록을 적으면 첫 번째 글꼴을 쓰고, 없는 글자는 같은 굵기의 폴백 글꼴로 그립니다. |
| **`Foreground`** | `Colour4` | 텍스트 색상 (기본값 `Theme.Text`). |
| **`TextDecorations`** | `TextDecorations` | `None`, `Underline`(밑줄), `Strikethrough`(취소선), 또는 `Underline\|Strikethrough`. |
| **`TextWrapping`** | `TextWrapping` | `NoWrap` (기본), `Wrap` (단어 단위로 줄바꿈하며, 한 줄보다 긴 단어는 경계에서 분할), `WrapWithOverflow`. |
| **`TextTrimming`** | `TextTrimming` | `None` (기본), `CharacterEllipsis`, `WordEllipsis`. `NoWrap`일 때 폭을 넘어가는 각 줄 끝에 말줄임표(`...`)를 붙이며 `IsTruncated`가 `true`가 됩니다. |
| **`TextAlignment`** | `TextAlignment` | `Left` (기본), `Center`, `Right`, `Justify` (줄바꿈된 줄들의 단어 사이 공백을 늘려 양쪽 끝을 맞추고 문단의 마지막 줄은 왼쪽 정렬로 둠). |

### 1.3 지원되는 모든 인라인 요소 (`Inlines`)
`TextBlock`과 `Span` 안에는 일반 텍스트와 아래 인라인 요소들을 자유롭게 중첩해 넣을 수 있습니다. 인라인에 지정하지 않은 스타일 속성(`FontSize`, `Foreground` 등)은 바깥 `Span`이나 `TextBlock`의 값을 상속합니다.

* **`<Run Text="..." />`** (또는 `<Run>...</Run>`): 단일 스타일의 텍스트 조각입니다. `Text="{Bind Name}"`처럼 바인딩도 가능합니다!
* **`<Span>`**: 여러 인라인을 묶어 스타일을 한꺼번에 적용합니다.
* **`<Bold>`**, **`<Italic>`**, **`<Underline>`**: 각각 `FontWeight="Bold"`, `FontStyle="Italic"`, `TextDecorations="Underline"`이 기본 설정된 `Span`입니다.
* **`<LineBreak />`**: 강제 줄바꿈을 삽입합니다. `[TrimSurroundingWhitespace]`가 붙어 있어 앞뒤에 적은 XAML 들여쓰기 공백이 다음 줄 첫머리에 남지 않습니다.
* **`<Hyperlink NavigateUri="...">`**: 텍스트 중간에 들어가는 클릭 가능한 링크입니다 (`HyperlinkInline`).
  * 주변 텍스트와 함께 자연스럽게 줄바꿈됩니다.
  * 마우스를 올리면 `HoverForeground`로 밝아지면서 밑줄이 생기고 마우스 커서가 손 모양(`Cursors.Hand`)으로 바뀝니다.
  * 링크가 없는 일반 글자 영역은 마우스 입력을 가로채지 않으므로(`HandlePositionalInput => hasLinks`), 버튼 안에 있는 `TextBlock`도 버튼 클릭을 방해하지 않습니다.
* **`<InlineUIContainer>`** (또는 `TextBlock` 안에 직접 적은 `<Icon>`, `<Button>` 등의 `Drawable`):
  * 텍스트 글자들 사이에 임의의 UI 컨트롤/아이콘을 끼워 넣습니다!
  * 내부적으로 `U+FFFC` 플레이스홀더 글리프(`ElementGlyph`)로 크기를 확보하여 베이스라인 위에 세우고, `TextBlock`과 같은 부모(`Container`)에 자동 추가되는 **`InlineUILayer`**를 통해 정확한 글자 위치에 렌더링합니다.

### 1.4 WPF 호환 공백 정규화 규칙과 `xml:space="preserve"`
* 기본적으로 XAML 태그 안의 연속된 공백, 탭, 줄바꿈은 **공백 하나(`' '`)**로 합쳐지고, 여는 태그 바로 뒤와 닫는 태그 바로 앞, 그리고 `<LineBreak />` 앞뒤의 공백은 제거됩니다.
* 만약 여러 칸의 띄어쓰기나 줄바꿈을 적은 그대로 유지하고 싶다면 요소(또는 상위 요소)에 **`xml:space="preserve"`**를 붙이면 됩니다.

---

## 2. `Label`과 단독 `Hyperlink`

### 2.1 `Label` (`src/OsuXaml/Controls/Label.cs`)
입력 컨트롤 옆에 붙이는 레이블입니다.
* **`Content="_Name"` (액세스 키 지원)**: 언더스코어(`_`) 다음 글자(`N`)가 단축키(`AccessKey`)로 등록되고 화면에는 `"Name"`으로 표시됩니다 (실제 `_`를 표시하려면 `"__"`로 작성).
* **`Target="{Binding ElementName=nameBox}"`**: 레이블을 마우스로 클릭하거나 키보드에서 **`Alt + N`**을 누르면 `Target`으로 지정된 컨트롤(`nameBox`)로 즉시 키보드 포커스가 이동합니다!

### 2.2 `Hyperlink` (`src/OsuXaml/Controls/Hyperlink.cs`)
패널 안에 독립된 컨트롤로 배치하는 하이퍼링크입니다 (`TextBlock` 안에서도 동일한 속성으로 작동합니다).
* **`NavigateUri`**: 클릭 시 시스템 기본 브라우저(`GameHost.OpenUrlExternally`)로 열 주소입니다.
* **`Click`** (`Action`), **`RequestNavigate`** (`Action<string>`): `RequestNavigate`에 핸들러를 연결하면 브라우저를 여는 대신 해당 핸들러가 URI를 받아 직접 처리합니다.
* **`HoverForeground`**: 마우스 호버 시 텍스트와 밑줄 색상입니다.

---

## 3. `TextBox`와 `PasswordBox`

### 3.1 `TextBox` (`src/OsuXaml/Controls/TextBox.cs`)
단일 줄 입력부터 자동 높이 조절·스크롤바를 갖춘 멀티라인 편집까지 모두 지원하는 텍스트 상자입니다.

```xml
<!-- 단일 줄 TextBox -->
<TextBox Text="{Bind UserName}" PlaceholderText="Your name" MaxLength="50" />

<!-- 멀티라인 TextBox (3줄에서 시작해 6줄까지 자동으로 커지고 그 이상은 스크롤) -->
<TextBox Text="{Bind Notes}"
         AcceptsReturn="True"
         TextWrapping="Wrap"
         MinLines="3"
         MaxLines="6"
         VerticalScrollBarVisibility="Auto" />
```

#### 주요 속성 및 이벤트
* **`Text`** (`Bindable<string>`): 양방향 바인딩됩니다. 줄바꿈은 항상 `'\n'`으로 정규화됩니다 (내부적으로는 osu!framework `TextBox`의 제어 문자 제약을 우회하기 위해 `U+2028 LINE SEPARATOR`로 유지하다가 외부 입출력 시 `'\n'`으로 변환합니다).
* **`PlaceholderText`** (`LocalisableString`): 비어 있을 때 보여줄 안내 문구.
* **`MaxLength`** (`int`): 최대 입력 글자 수 (`0`이면 무제한).
* **`IsReadOnly`** (`bool`): `true`이면 텍스트 선택과 복사는 가능하지만 수정할 수 없습니다.
* **`AcceptsReturn`** (`bool`): `true`이면 `Enter` 키로 줄을 바꾸고 클립보드에서 붙여넣은 여러 줄 텍스트의 줄바꿈도 보존합니다.
* **`TextWrapping`** (`TextWrapping`): `Wrap`이면 상자 너비에 맞춰 자동으로 줄을 바꿉니다.
* **`MinLines` / `MaxLines`** (`int`): 명시적 `Height`가 없을 때 `AcceptsReturn`이나 `TextWrapping`이 켜진 상자가 줄 수에 맞춰 자동으로 커지는 최소/최대 줄 수 범위입니다.
* **`VerticalScrollBarVisibility`** (기본 `Auto`) / **`HorizontalScrollBarVisibility`** (기본 `Hidden`): 멀티라인 모드에서 내용이 넘칠 때 여백 위에 나타나는 얇은 스크롤바의 표시 방식입니다.
* **`TextChanged`** (`Action<string>`): 텍스트가 변경될 때마다 호출됩니다.

#### 멀티라인 편집 조작 (WPF 호환)
* **상/하 화살표 (`Up`/`Down`)**: 처음 이동을 시작한 가로 열 좌표(`verticalX`)를 기억하며 위아래 줄로 캐럿을 옮깁니다.
* **`Home` / `End`**: 현재 줄의 처음 / 끝으로 이동 (`Shift`와 함께 누르면 줄 내 범위 선택).
* **`Ctrl+Home` / `Ctrl+End`**: 전체 문서의 맨 처음 / 맨 끝으로 이동.
* **`PageUp` / `PageDown`**: 현재 보이는 화면 줄 수만큼 위/아래로 이동.
* **마우스 클릭 & 드래그**:
  * **더블클릭 후 드래그**: 단어(`wordAt`) 단위로 선택 범위를 확장합니다.
  * **트리플클릭 (세 번 연속 클릭)**: 현재 줄 전체를 한 번에 선택합니다.
* **IME 조합 표시**: 한글 등 조합형 문자 입력 중일 때 조합 중인 글자(`imeCompositionDrawables`)에 밑줄을 긋고 OS IME 후보창 위치를 현재 줄의 캐럿 위치(`SetImeRectangle`)로 정확히 맞춥니다.

### 3.2 `PasswordBox` (`src/OsuXaml/Controls/PasswordBox.cs`)
입력된 문자를 마스킹하여 보여주는 비밀번호 상자입니다. 클립보드 복사 및 단어 단위 이동이 차단되고 OS IME가 비활성화됩니다.
* **`Password`** (`Bindable<string>`): 양방향 바인딩됩니다.
* **`PasswordChar`** (`char`): 마스킹 문자 (기본값 `'•'`).
* **`PasswordChanged`** (`Action`): 비밀번호 변경 이벤트.

---

## 4. 버튼 및 선택 컨트롤 (`Button`, `RepeatButton`, `ToggleButton`, `CheckBox`, `RadioButton`)

| 컨트롤 | 주요 속성 및 이벤트 | 특징 및 동작 |
| :--- | :--- | :--- |
| **`Button`** | `Content`, `Click`, `Action`, `IsEnabled`, `IsDefault`, `IsCancel` | 마우스 호버 시 밝아지고 누를 때 `0.95`배로 살짝 줄어들었다가 떼면 탄성 있게(`OutElastic`) 돌아오는 트랜스폼 피드백이 내장되어 있습니다. |
| **`RepeatButton`** | `Delay` (기본 `400`ms), `Interval` (기본 `50`ms), `IsPressed` | 버튼을 누르는 즉시 `Click`이 한 번 발생하고, 계속 누르고 있으면 `Delay` 후 `Interval`마다 반복해서 `Click`을 발생시킵니다 (포인터가 버튼 밖으로 나가면 일시 중지). |
| **`ToggleButton`** | `IsChecked` (`Bindable<bool>`, 양방향), `Checked`, `Unchecked`, `CheckedBackground`, `CheckedForeground` | 클릭할 때마다 눌린 상태(`IsChecked`)가 토글됩니다. |
| **`CheckBox`** | `IsChecked` (`Bindable<bool?>`, 양방향), `IsThreeState`, `Checked`, `Unchecked`, `Indeterminate`, `Click` | 체크(`true`)/해제(`false`)/미정(`null`, 대시 `-` 아이콘) 3상태를 지원합니다. `IsThreeState="True"`이면 클릭 시 `Unchecked -> Checked -> Indeterminate -> Unchecked` 순으로 순환합니다. 포커스 시 `Space` 키로 토글됩니다. |
| **`RadioButton`** | `IsChecked` (`Bindable<bool>`, 양방향), `GroupName`, `Checked`, `Unchecked`, `Click` | 같은 그룹 내에서 하나를 체크하면 나머지가 자동으로 해제됩니다. `GroupName`을 지정하면 같은 창(루트) 내의 동일 `GroupName`끼리, 생략하면 **같은 부모 패널 안의 형제 `RadioButton`끼리** 한 그룹이 됩니다. |

---

## 5. 범위 컨트롤 (`Slider`, `ProgressBar`)

### 5.1 `Slider` (`src/OsuXaml/Controls/Controls.cs`)
`double` 범위의 값을 조절하는 슬라이더입니다.

```xml
<Slider Value="{Bind Volume}"
        Minimum="0" Maximum="100"
        TickFrequency="10"
        TickPlacement="BottomRight"
        IsSnapToTickEnabled="True" />
```

* **`Value`** (`Bindable<double>`, 양방향): 슬라이더의 `CurrentNumber`와 분리되어 동기화되므로, **뷰모델의 `Bindable<double>`에 `MinValue`/`MaxValue`가 설정되어 있지 않아도 슬라이더 자체의 `Minimum`/`Maximum` 범위가 덮어씌워지지 않습니다!**
* **`Orientation`**: `Horizontal` (기본) 또는 `Vertical` (아래쪽이 최소값, 위쪽이 최대값).
* **`TickPlacement`** (`None`, `TopLeft`, `BottomRight`, `Both`) & **`TickFrequency`**: 눈금선을 표시하며, `IsSnapToTickEnabled="True"`이면 드래그·클릭·키보드 이동이 `TickFrequency` 배수에 딱 맞춰 스냅됩니다.
* **조작 디테일**: 둥근 Thumb 핸들을 직접 잡으면 잡은 위치를 기준으로 부드럽게 상대 드래그되고, 트랙의 빈 곳을 클릭하면 그 위치로 200ms 동안 글라이드 이동합니다. 포커스 또는 호버 상태에서 화살표 키(`SmallChange`), `PageUp`/`PageDown`(`LargeChange`), `Home`/`End` 키를 지원합니다.

### 5.2 `ProgressBar`
* **`Value`**, **`Minimum`** (기본 `0`), **`Maximum`** (기본 `100`): 값 변경 시 300ms(`OutQuint`) 동안 채움 막대가 부드럽게 애니메이션됩니다.
* **`IsIndeterminate`** (`bool`): `true`이면 진행률을 알 수 없는 작업을 위해 막대 조각이 트랙을 따라 끝없이 왕복하는 루프 애니메이션을 보여줍니다.
* **`Orientation`**: `Horizontal` (기본) 또는 `Vertical` (아래에서 위로 채워짐).

---

## 6. 날짜 및 색상 선택 (`Calendar`, `DatePicker`, `ColorPicker`)

### 6.1 `Calendar` (`src/OsuXaml/Controls/Calendar.cs`)
날짜 또는 날짜 범위를 선택하는 달력 컨트롤입니다.

```xml
<!-- 단일 날짜 선택 -->
<Calendar SelectedDate="{Bind Birthday}" FirstDayOfWeek="Monday" />

<!-- 다중 범위 선택 + 뷰모델 BindableList<DateTime> 양방향 바인딩 -->
<Calendar SelectionMode="MultipleRange" SelectedDates="{Bind SelectedDays}" />
```

* **3단계 뷰 전환 (`DisplayMode`)**: 상단 제목 버튼(예: `"October 2026"`)을 클릭하면 **월 보기(`Month`) $\rightarrow$ 연도별 12개월 보기(`Year`) $\rightarrow$ 10년 단위 보기(`Decade`)**로 줌아웃되며, 셀을 클릭하면 다시 줌인됩니다 (`Ctrl+Up` / `Ctrl+Down` 단축키 지원).
* **`SelectionMode`** (`CalendarSelectionMode`):
  * `SingleDate` *(기본값)*: 날짜 하나만 선택 (`SelectedDate` 양방향 바인딩).
  * `SingleRange`: 마우스 드래그, `Shift+클릭`, 또는 `Shift+화살표`로 연속된 날짜 범위를 선택.
  * `MultipleRange`: `SingleRange` 기능에 더해 `Ctrl+클릭`으로 개별 날짜 토글 및 `Ctrl+드래그`로 기존 선택에 새 범위를 추가.
  * `None`: 사용자 클릭 선택 비활성화.
* **`SelectedDate`** (`Bindable<DateTime?>`) & **`SelectedDates`** (`BindableList<DateTime>`): 모두 양방향 바인딩을 지원합니다.
* **`DisplayDateStart` / `DisplayDateEnd`**: 선택 및 탐색 가능한 최소/최대 날짜 제한.

### 6.2 `DatePicker` (`src/OsuXaml/Controls/DatePicker.cs`)
텍스트 입력 상자와 드롭다운 `Calendar` 팝업을 결합한 날짜 선택기입니다.
* **`SelectedDate`** (`Bindable<DateTime?>`, 양방향), **`IsDropDownOpen`** (`Bindable<bool>`, 양방향).
* **`SelectedDateFormat`**: 현재 문화권의 `Short` (`"d"`, 기본값) 또는 `Long` (`"D"`) 날짜 형식.
* **`DateFormat`**: `"yyyy-MM-dd"` 같은 커스텀 .NET 날짜 포맷 문자열 지정.
* **직접 타이핑 & 검증**: 텍스트 상자에 날짜를 직접 입력하고 `Enter`를 누르거나 포커스를 옮기면 파싱하여 `SelectedDate`에 반영합니다. 잘못된 문자열이나 허용 범위 밖의 날짜를 입력하면 `DateValidationError` 이벤트에 입력 문자열을 전달하고 이전 날짜 텍스트로 되돌립니다.
* **단축키**: `F4` 또는 `Alt + Down/Up`으로 달력 팝업을 열고 닫을 수 있습니다.

### 6.3 `ColorPicker` (`src/OsuXaml/Controls/ColorPicker.cs`)
채도/명도 사각형, 색조(Hue) 슬라이더, Hex 색상 코드 입력란을 갖춘 컬러 피커입니다.
* **`SelectedColor`** (`Bindable<Colour4>`, 양방향): `<ColorPicker SelectedColor="{Bind Tint}" />` 또는 `SelectedColor="#89b4fa"`로 사용합니다.
* **`SelectedColorChanged`** (`Action<Colour4>`): 색상이 바뀔 때마다 호출됩니다.
