# 도형, 브러시, 패스, 이미지 및 아이콘

이 문서에서는 OsuXaml의 벡터 그래픽 도형(`Rectangle`, `Ellipse`, `Line`, `Polyline`, `Polygon`, `Path`), 브러시(`SolidColorBrush`, `LinearGradientBrush`, `RadialGradientBrush`), 그 밑바탕이 되는 기하학/셰이더 렌더링 엔진(`ShapeGeometry`, `ShapeLayer`), 그리고 `Image`와 `Icon` 컨트롤을 심도 있게 다룹니다.

---

## 1. 벡터 도형 컨트롤 (`Shape` 계층)

모든 도형은 `Shape`(`src/OsuXaml/Controls/Shapes.cs`)를 상속하며, 내부 영역을 칠하는 **`Fill`**(`Brush`)과 외곽선을 그리는 **`Stroke`**(`Brush`)를 가집니다.

### 1.1 도형 종류별 사용법

```xml
<!-- 1. 둥근 모서리 직사각형 (Rectangle) -->
<Rectangle Width="80" Height="60" Fill="#89b4fa" Stroke="White" StrokeThickness="2" RadiusX="10" RadiusY="10" />

<!-- 2. 타원 및 원 (Ellipse) -->
<Ellipse Width="80" Height="60" Fill="{Bind Tint}" Stroke="#cdd6f4" StrokeThickness="2" />

<!-- 3. 직선 (Line) -->
<Line X1="4" Y1="56" X2="76" Y2="4" Stroke="#a6e3a1" StrokeThickness="4" />

<!-- 4. 열린 다각선 (Polyline) -->
<Polyline Points="2,50 16,12 30,42 46,4 62,32 78,8" Stroke="#fab387" StrokeThickness="3" />

<!-- 5. 닫힌 다각형 (Polygon) + FillRule (EvenOdd / Nonzero) -->
<Polygon Points="40,2 63,58 3,22 77,22 17,58" Fill="#f9e2af" FillRule="EvenOdd" />
```

### 1.2 모든 도형에서 지원하는 스트로크(Pen) 속성

WPF와 동일한 기본값과 옵션을 지원합니다:

| 속성 | 타입 및 기본값 | 설명 |
| :--- | :--- | :--- |
| **`Stroke`** | `Brush` (`null`) | 외곽선 브러시. 지정하지 않으면 외곽선을 그리지 않습니다. |
| **`StrokeThickness`** | `float` (`1`) | 외곽선 두께 (픽셀). |
| **`StrokeStartLineCap`** / **`StrokeEndLineCap`** | `PenLineCap` (`Flat`) | 열린 선의 시작점과 끝점 모양: `Flat`(평평함), `Square`(두께 절반만큼 돌출된 사각), `Round`(반원), `Triangle`(삼각 뾰족점). |
| **`StrokeDashCap`** | `PenLineCap` (`Flat`) | 점선(Dash)의 각 조각 양 끝 모양 (`Flat`, `Square`, `Round`, `Triangle`). |
| **`StrokeLineJoin`** | `PenLineJoin` (`Miter`) | 꺾이는 모서리 바깥쪽 모양: `Miter`(뾰족한 모서리), `Bevel`(납작하게 잘린 모서리), `Round`(둥근 모서리). |
| **`StrokeMiterLimit`** | `float` (`10`) | `Miter` 모서리가 반 두께(`StrokeThickness / 2`)의 몇 배까지 뾰족하게 뻗을 수 있는지 제한합니다. 이 한계를 넘으면 비스듬히 잘라냅니다. |
| **`StrokeDashArray`** | `DoubleCollection` (`null`) | `StrokeThickness`의 배수로 적는 선과 빈칸의 길이 목록 (예: `StrokeDashArray="4 2"`). 홀수 개를 적으면 두 번 반복하여 짝수 패턴으로 만듭니다. **길이가 `0`인 점선과 `StrokeDashCap="Round"`를 조합하면(`StrokeDashArray="0 2"`) 동그란 점선(Dots)이 됩니다!** |
| **`StrokeDashOffset`** | `float` (`0`) | 점선 패턴이 시작되는 오프셋 (`StrokeThickness` 배수). |
| **`Stretch`** | `Stretch` | `Rectangle`과 `Ellipse`는 기본값이 `Fill`이고, `Line`/`Polyline`/`Polygon`/`Path`는 기본값이 `None`입니다 (`Uniform`, `UniformToFill` 지정 시 비율을 유지하며 스케일링). |

---

## 2. `Path`와 WPF/SVG 패스 마크업 (`Geometry`)

복잡한 벡터 아이콘이나 곡선 도형은 `<Path Data="..." />`(`src/OsuXaml/Controls/Path.cs`)로 그립니다.
또한 `<Geometry x:Key="...">`로 리소스에 등록해 두고 여러 `Path`에서 `{StaticResource ...}`로 재사용할 수 있습니다!

```xml
<UserControl.Resources>
  <Geometry x:Key="Heart">M 40,70 C 0,42 0,12 20,6 C 31,3 38,10 40,18 C 42,10 49,3 60,6 C 80,12 80,42 40,70 Z</Geometry>
</UserControl.Resources>

<Path Data="{StaticResource Heart}" Fill="#f38ba8" Stretch="Uniform" Width="80" Height="60" />
```

### 지원하는 모든 Path 미니 언어 명령어 (`PathMarkupParser`)
대문자 명령어는 **절대 좌표**, 소문자 명령어는 현재 펜 위치 기준의 **상대 좌표**입니다.

| 명령어 | 매개변수 | 설명 |
| :--- | :--- | :--- |
| **`F0` / `F1`** | *(맨 앞에 위치)* | 채우기 규칙 설정: `F0`는 `EvenOdd` (기본값, 안쪽 도형이 구멍을 뚫음), `F1`은 `Nonzero`. |
| **`M` / `m`** | `x,y (x,y)+` | 새 Figure 시작점 이동 (Move). 뒤에 좌표 쌍이 계속 이어지면 직선(`L`/`l`)으로 처리됩니다. |
| **`L` / `l`** | `x,y` | 현재 점에서 `(x, y)`까지 직선 (Line). |
| **`H` / `h`** | `x` | 수평 직선 (Horizontal Line). |
| **`V` / `v`** | `y` | 수직 직선 (Vertical Line). |
| **`C` / `c`** | `x1,y1 x2,y2 x,y` | 3차 베지어 곡선 (Cubic Bézier). |
| **`S` / `s`** | `x2,y2 x,y` | 매끄러운 3차 베지어 곡선 (Smooth Cubic Bézier, 첫 제어점은 이전 곡선의 두 번째 제어점을 대칭 반사). |
| **`Q` / `q`** | `x1,y1 x,y` | 2차 베지어 곡선 (Quadratic Bézier). |
| **`T` / `t`** | `x,y` | 매끄러운 2차 베지어 곡선 (Smooth Quadratic Bézier). |
| **`A` / `a`** | `rx,ry angle isLargeArc isSweep x,y` | 타원 호 (Elliptical Arc, SVG 표준 엔드포인트-투-센터 변환 공식 완벽 구현). |
| **`Z` / `z`** | *(없음)* | 현재 Figure를 시작점과 이어 닫습니다 (Close). |

---

## 3. 브러시 (`SolidColorBrush`, `LinearGradientBrush`, `RadialGradientBrush`)

도형의 `Fill`과 `Stroke`에는 단순 색상(`#89b4fa`, `White`, `{Bind Tint}`)뿐 아니라 속성 요소나 리소스를 통해 **선형/방사형 그라디언트 브러시**(`src/OsuXaml/Controls/Brushes.cs`)를 지정할 수 있습니다.

```xml
<!-- 1. 선형 그라디언트 브러시 (LinearGradientBrush) + 색 바인딩 -->
<Rectangle Width="120" Height="80" RadiusX="10" RadiusY="10">
  <Rectangle.Fill>
    <LinearGradientBrush StartPoint="0,0" EndPoint="1,1" SpreadMethod="Pad" Opacity="0.9">
      <GradientStop Color="{Bind Tint}" Offset="0" />
      <GradientStop Color="#94e2d5" Offset="1" />
    </LinearGradientBrush>
  </Rectangle.Fill>
</Rectangle>

<!-- 2. 방사형 그라디언트 브러시 (RadialGradientBrush) - 하이라이트 오프셋 적용 -->
<Ellipse Width="80" Height="80">
  <Ellipse.Fill>
    <RadialGradientBrush Center="0.5,0.5" GradientOrigin="0.35,0.3" RadiusX="0.5" RadiusY="0.5">
      <GradientStop Color="White" Offset="0" />
      <GradientStop Color="#89b4fa" Offset="0.45" />
      <GradientStop Color="#1e1e2e" Offset="1" />
    </RadialGradientBrush>
  </Ellipse.Fill>
</Ellipse>
```

* **공통 속성**:
  * **`Opacity`** (`float`, `0`~`1`): 브러시 전체 투명도 배율.
  * **`MappingMode`** (`BrushMappingMode`): `RelativeToBoundingBox` (기본값, `0..1` 비율 좌표) 또는 `Absolute` (도형 로컬 픽셀 좌표).
  * **`SpreadMethod`** (`GradientSpreadMethod`): 그라디언트 구간(`0..1`) 바깥을 칠하는 방식 — `Pad` (기본값, 양 끝 색상 연장), `Reflect` (거울처럼 대칭 반복), `Repeat` (처음부터 다시 반복).
* **프리멀티플라이드 알파 혼합 (`mix`)**: 그라디언트 스톱 사이의 색상을 보간할 때 투명한 스톱(`#00000000`)과 섞이면서 어두운 색이 배어 나오지 않도록 프리멀티플라이드 알파(Premultiplied Alpha) 방식으로 정교하게 보간합니다.
* **동적 변경 자동 감지**: `GradientStop.Color`에 뷰모델의 `Bindable<Colour4>`를 바인딩하면 값이 바뀔 때마다 브러시의 `Changed` 이벤트가 발생하여 해당 브러시를 쓰는 도형이 즉시 다시 그려집니다!

---

## 4. 도형 기하학 & 렌더링 엔진 내부 원리 (`ShapeGeometry` & `ShapeLayer`)

osu!framework는 기본적으로 임의의 오목 다각형(Concave Polygon)이나 자기 교차 다각형을 채우는 API가 없습니다. OsuXaml은 외부 네이티브 라이브러리 없이 순수 C#으로 고성능 테셀레이터와 안티앨리어싱 렌더러를 직접 구현했습니다.

### 4.1 스캔라인 슬랩 스위핑 다각형 채우기 (`ShapeGeometry.Fill`)
1. 모든 외곽선의 꼭짓점 Y 좌표와 선분들이 서로 교차하는 교점(`addCrossings`)의 Y 좌표를 모아 평면을 수평 **슬랩(Slab)**들로 나눕니다. (만약 가로로 넓고 납작한 차트 선처럼 수직 스위핑이 더 유리한 형상이면 `sweepsFasterAcross`가 자동으로 대각선 대칭 변환하여 좌우로 스위핑합니다!)
2. 슬랩 내부에서는 절대 선분들이 교차하지 않으므로, 선분들을 왼쪽에서 오른쪽 순서로 정렬(이전 슬랩의 순서를 삽입 정렬로 재활용)한 뒤 **감김 수(Winding Number)**를 누적하여 `FillRule.EvenOdd`(홀수일 때 내부) 또는 `FillRule.Nonzero`(0이 아닐 때 내부)에 따라 내부 구간(Span)을 찾습니다.
3. 위아래 슬랩에서 같은 두 모서리를 따라 이어지는 사다리꼴 구간들은 하나의 쿼드(`Quads`)로 합쳐 정점 수를 최소화합니다.
4. 동시에 채워진 영역의 바깥쪽 경계선과 외부 법선 벡터(`BoundaryEdge`)를 정확히 추출합니다.

### 4.2 스트로크의 합집합 처리 (`ShapeGeometry.Stroke`)
* 선분을 따라 이어지는 직사각형 밴드, 모서리 조인(`Miter`, `Bevel`, `Round`), 끝점 캡(`Flat`, `Square`, `Round`, `Triangle`)을 모두 동일한 방향(양의 면적 방향)으로 감긴 볼록 다각형 조각들로 만든 뒤, 이를 `Fill(..., FillRule.Nonzero)`에 통과시킵니다.
* 덕분에 반투명한 브러시(`Opacity="0.5"`)로 두꺼운 꺾인 선을 그려도 **선분과 모서리 조인이 겹치는 부분이 두 번 진하게 칠해지지 않고 한 번만 깔끔하게 칠해집니다!**

### 4.3 0.5px 프린지 안티앨리어싱과 텍스처 캐시 (`ShapeLayer`)
* `ShapeLayerDrawNode`는 내부 쿼드들을 그린 뒤, 추출된 모든 외곽선(`BoundaryEdge`) 바깥쪽으로 화면 픽셀 기준 **0.5픽셀(`fringe_width`) 두께의 반투명 테두리 쿼드(알파가 `0.5`에서 `0`으로 감쇠)**를 덧붙여 어떤 배율로 확대/회전해도 계단 현상 없이 매끄러운 가장자리를 만듭니다.
* 그라디언트 브러시는 `GradientTextures` 캐시를 통해 렌더러별로 동일한 그라디언트 텍스처를 참조 카운팅(`Lease`)으로 공유하며, 정점마다 아핀 텍스처 좌표(`U`, `V`)를 계산해 단일 드로우 배칭(`IVertexBatch<TexturedVertex2D>`)으로 고속 렌더링합니다.

---

## 5. `Image`와 `Icon`

### 5.1 `Image` (`src/OsuXaml/Controls/Image.cs`)
파일 경로 또는 osu!framework의 `TextureStore`에서 이미지를 로드해 표시합니다.

```xml
<Image Source="Assets/logo.png" Width="96" Height="96" Stretch="Uniform" />
<Image Source="Textures/banner" Width="200" Height="80" Stretch="UniformToFill" />
```

* **`Source` 해석 순서 (`resolve`)**:
  1. 로컬 파일 경로(절대 경로, `file://` URI, 또는 `AppContext.BaseDirectory` 기준 상대 경로)가 존재하면 파일 스트림에서 직접 텍스처를 로드합니다.
  2. 파일이 없으면 osu!framework의 `LargeTextureStore` 및 `TextureStore`에서 해당 이름(및 `"Textures/"` 접두사를 뗀 이름)을 찾습니다.
* **초기 동기 로드 & 런타임 백그라운드 로드**: 처음 페이지가 로드될 때는 화면과 함께 바로 나타나도록 즉시 로드하고, 이후 런타임에 `Source`가 바뀌면 `Task.Run` 백그라운드에서 비동기로 로드하여 프레임 끊김을 방지합니다.
* **`Stretch`** (`Uniform` 기본값, `Fill`, `UniformToFill`, `None`) & **`StretchDirection`** (`Both`, `UpOnly`, `DownOnly`).
* **`ImageOpened`** (`Action`) / **`ImageFailed`** (`Action<string>`): 로드 성공 또는 실패 시 Update 스레드에서 발생하는 이벤트입니다.

### 5.2 `Icon` (`src/OsuXaml/Controls/Icon.cs`)
osu!framework에 내장된 FontAwesome 5 아이콘을 표시합니다.

```xml
<Icon Kind="Solid.Check" Size="24" Foreground="#a6e3a1" />
<Icon Kind="Regular.Bell" Size="24" Foreground="#cba6f7" />
<Icon Kind="Brands.Github" Size="24" Foreground="#cdd6f4" />
<Icon Kind="fa-check-circle" Size="20" />
```

* **`Kind` 표기법**:
  * 스타일 지정: `Solid.Check`, `Regular.Bell`, `Brands.Github` (또는 `FontAwesome.Solid.Check`)
  * 스타일 생략: `Check` (`Solid` $\rightarrow$ `Regular` $\rightarrow$ `Brands` 순서로 자동 탐색)
  * CSS 케밥 케이스 표기: `check-circle` 또는 `fa-check-circle` (자동으로 `CheckCircle` 파스칼 케이스로 변환)
* **컴파일 타임 오타 검사 (`[IconName]`)**: XAML에 리터럴로 적은 아이콘 이름이 `FontAwesome`에 없으면 **빌드 오류(`OX0005`)가 발생하며, 레벤슈타인 편집 거리를 계산해 가장 비슷한 아이콘 이름(예: `(did you mean Solid.Check?)`)을 알려줍니다!** (바인딩으로 런타임에 들어온 잘못된 이름은 물음표 `?` 아이콘으로 표시됩니다.)
