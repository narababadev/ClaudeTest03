# URP 2D 설정 및 렌더링 구성

**버전:** 1.0
**최종 업데이트:** 2026-02-26

---

## 개요

이 문서는 Unity 6 (URP 17.3.0) 2D 프로젝트의 렌더링 설정, 카메라 구성, 라이팅, 스프라이트 import 규칙을 정의합니다.

---

## UniversalRP 에셋 설정

### 현재 프로젝트 설정 (UniversalRP-HighQuality.asset)

| 항목 | 값 | 설명 |
|------|-----|------|
| **Rendering Path** | Forward | 2D는 Forward 권장 |
| **Color Grading Mode** | Low Dynamic Range (LDR) | 2D 게임 표준 |
| **HDR** | Enabled | 포스트 프로세싱 품질 향상 |
| **MSAA** | Disabled | 2D는 불필요 (FXAA 사용 가능) |
| **Depth Priming Mode** | Disabled | 모바일 아님 |
| **SRP Batcher** | Enabled | 배치 최적화 |

### UniversalRP.asset 전체 JSON (참고용)

```json
{
    "m_ObjectHideFlags": 0,
    "m_CorrespondingSourceObject": null,
    "m_PrefabInstance": null,
    "m_PrefabAsset": null,
    "m_Name": "UniversalRP-HighQuality",
    "m_EditorClassIdentifier": "",
    "m_RenderingPathPerCamera": false,
    "m_RenderingPath": 0,
    "m_ColorGradingMode": 0,
    "m_ColorGradingLutSize": 32,
    "m_UseFastSRGBLinearConversion": 0,
    "m_ShadowType": 1,
    "m_ShadowAtlasResolution": 2048,
    "m_ShadowNearPlaneOffset": 1,
    "m_ShadowDistance": 50,
    "m_ShadowCascadeCount": 1,
    "m_Cascade2Split": 0.25,
    "m_Cascade3Split": {
        "x": 0.1,
        "y": 0.4
    },
    "m_Cascade4Split": {
        "x": 0.067,
        "y": 0.2,
        "z": 0.467
    },
    "m_ShadowDepthBias": 1,
    "m_ShadowNormalBias": 1,
    "m_SoftShadowsSupported": true,
    "m_ConservativeEnclosingSphere": false,
    "m_NumIterationsEnclosingSphere": 64,
    "m_SupportsHDR": true,
    "m_MSAA": 1,
    "m_RenderScale": 1,
    "m_UpscalingFilter": 0,
    "m_FSROverrideSharpness": false,
    "m_FSRSharpness": 0.92,
    "m_SupportedLitShaderMode": 0,
    "m_SupportsTerrainHoles": true,
    "m_SupportsMainLightShadows": true,
    "m_SupportsAdditionalLightShadows": false,
    "m_SupportsAdditionalLights": false,
    "m_SupportsVertexAttribute": false,
    "m_RequireDepthTexture": false,
    "m_RequireOpaqueTexture": false,
    "m_OpaqueDownsampling": 1,
    "m_SupportsHDROutput": false,
    "m_HDRColorBufferPrecision": 0,
    "m_PrefilteringMode": 1,
    "m_Textures": null,
    "m_ShaderVariantLogLevel": 0,
    "m_VolumeFrameworkUpdateMode": 0,
    "m_Renderers": [],
    "m_DefaultRendererIndex": 0
}
```

---

## Renderer2D.asset 설정

### 2D Renderer 기본 설정

| 항목 | 값 | 설명 |
|------|-----|------|
| **Transparency Sort Mode** | Default (Y-axis) | 카메라의 Y 좌표 기준 |
| **Light Blend Style** | Multiply | 2D 라이팅 블렌드 |
| **Use Native Render Pass** | Enabled | 성능 최적화 |
| **Sampling** | Linear | 스프라이트 필터링 |

### Renderer2D 구체적 설정

**Edit → Project Settings → Graphics**

1. **Rendering** 탭
   - Universal Render Pipeline Asset: UniversalRP-HighQuality
   - Renderer List: 2D Renderer 할당

2. **2D Renderer 설정**
   - Light Blend Style: Multiply
   - Transparency Sort Mode: Default (Y-axis)

---

## 스프라이트 Import 설정

### 기본 스프라이트 Import 규칙

| 설정 | 값 | 설명 |
|------|-----|------|
| **Texture Type** | Sprite (2D and UI) | 스프라이트 형식 |
| **Sprite Mode** | Single or Multiple | 싱글: 단일, 다중: 스프라이트 시트 |
| **Pixels Per Unit (PPU)** | 16 | 게임 아트 스케일 |
| **Compression** | Tight (for sprites) | 메모리 최적화 |
| **Filter Mode** | Point (no filter) | 픽셀 아트 선명도 |
| **Max Size** | 2048 | 일반적인 텍스처 크기 |

### Inspector 설정 순서

1. 스프라이트 이미지 선택
2. Inspector → **Texture Type** → **Sprite (2D and UI)**
3. **Sprite Mode** → Single (또는 Multiple)
4. **Pixels Per Unit** → 16
5. **Filter Mode** → Point (no filter)
6. **Apply** 클릭

### 스프라이트 시트 (Multiple) 설정

1. **Sprite Mode** → **Multiple**
2. **Apply** 클릭
3. **Sprite Editor** 버튼 클릭
4. 각 셀 정의 (자동 슬라이싱 또는 수동)
5. **Apply** in Sprite Editor

### 접근성 (Accessibility) 설정

```csharp
// C# 코드에서 PPU 계산
const int PIXELS_PER_UNIT = 16;

// 화소 크기 계산
float worldSize = spriteSize / PIXELS_PER_UNIT;
```

---

## Sorting Layer 설정 (ProjectSettings/TagManager.asset)

### Sorting Layer 목록

아래 순서대로 생성하세요:

| 순번 | Sorting Layer | 렌더링 순서 | 용도 |
|------|---------------|----------|------|
| 0 | Background | 가장 뒤 | 먼 배경 (산, 하늘) |
| 1 | Tilemap | | 타일맵 (지면) |
| 2 | Shadow | | 그림자 |
| 3 | Characters | | 플레이어, 적 |
| 4 | Projectiles | | 투사체, 마법탄 |
| 5 | Particles | | 파티클 이펙트 |
| 6 | UI_World | 가장 앞 | 월드 공간 UI |

### Sorting Layer 생성 방법

1. **Edit → Project Settings → Tags and Layers**
2. **Sorting Layers** 섹션
3. **+** 버튼 클릭 → 위 순서대로 추가

### Sorting Order (Z Order)

각 Sorting Layer 내에서 추가 깊이 제어:

```csharp
// 스프라이트 렌더러에서
[SerializeField] private SpriteRenderer spriteRenderer;

private void SetSortingOrder(int order)
{
    spriteRenderer.sortingLayerName = "Characters";
    spriteRenderer.sortingOrder = order;  // 0, 1, 2, ...
}
```

### Y 좌표 기반 자동 정렬 (권장)

```csharp
// 2D 게임의 일반적 관례: Y가 낮을수록 앞에 렌더링
public class AutoSortingOrder : MonoBehaviour
{
    private SpriteRenderer spriteRenderer;
    [SerializeField] private float sortingScale = 100f;  // Y 좌표 스케일

    private void Awake()
    {
        spriteRenderer = GetComponent<SpriteRenderer>();
    }

    private void Update()
    {
        // Y 위치를 기반으로 Sorting Order 계산
        spriteRenderer.sortingOrder = Mathf.RoundToInt(-transform.position.y * sortingScale);
    }
}
```

---

## 카메라 설정

### Main Camera 기본 설정

| 항목 | 값 | 설명 |
|------|-----|------|
| **Projection** | Orthographic | 2D 게임 표준 |
| **Orthographic Size** | 계산식 참조 | 뷰포트 높이의 절반 |
| **Near Clip Plane** | 0.1 | 기본값 유지 |
| **Far Clip Plane** | 100 | 2D에는 깊이 불필요 |
| **Clear Flags** | Solid Color | 배경 색상 |
| **Background Color** | 검정색 (0, 0, 0, 1) | 게임 배경 |

### Orthographic Size 계산

2D 게임의 핵심: 화면에 보이는 월드 크기 결정

```
공식:
Orthographic Size = (뷰포트 높이 픽셀 / PPU) / 2

예시:
화면 해상도: 1920 x 1080 (16:9)
원하는 높이: 1080 픽셀
PPU: 16

Orthographic Size = (1080 / 16) / 2
                  = 67.5 / 2
                  = 33.75

검증:
월드 높이 = Orthographic Size * 2 = 67.5 유닛
픽셀 높이 = 월드 높이 * PPU = 67.5 * 16 = 1080 픽셀 ✓
```

### 카메라 스크립트 예시

```csharp
// Assets/_Project/Scripts/Core/CameraSetup.cs
using UnityEngine;

namespace CurrentProject.Core
{
    public class CameraSetup : MonoBehaviour
    {
        [SerializeField] private Camera mainCamera;
        [SerializeField] private float screenHeightPixels = 1080f;
        [SerializeField] private int pixelsPerUnit = 16;

        private void Awake()
        {
            if (mainCamera == null)
                mainCamera = Camera.main;

            CalculateOrthographicSize();
        }

        private void CalculateOrthographicSize()
        {
            float orthographicSize = (screenHeightPixels / pixelsPerUnit) / 2f;
            mainCamera.orthographicSize = orthographicSize;

            Debug.Log($"Camera Orthographic Size: {orthographicSize}");
        }
    }
}
```

---

## 라이팅 설정 (2D URP)

### Global Light 2D 설정

```csharp
// Hierarchy에 GameObject 생성: "Lighting"
// → Add Component → Light 2D
```

| 항목 | 값 | 설명 |
|------|-----|------|
| **Light Type** | Global | 씬 전체를 밝힘 |
| **Color** | White (1, 1, 1, 1) | 흰색 (기본) |
| **Intensity** | 1.0 | 밝기 100% |
| **Blend Style** | Multiply | 2D 라이팅 블렌드 |
| **Cast Shadows** | Disabled | 2D는 보통 필요 없음 |

### Global Light 코드 예시

```csharp
// Assets/_Project/Scripts/Core/LightingManager.cs
using UnityEngine;
using UnityEngine.Rendering.Universal;

namespace CurrentProject.Core
{
    public class LightingManager : MonoBehaviour
    {
        [SerializeField] private Light2D globalLight;
        [SerializeField] private Color dayColor = Color.white;
        [SerializeField] private Color nightColor = new Color(0.3f, 0.3f, 0.5f);
        [SerializeField] private float transitionSpeed = 1f;

        private float timeOfDay = 0f;  // 0-1 (0=낮, 0.5=밤, 1=낮)

        private void Update()
        {
            // 시간에 따른 라이팅 변화 (선택사항)
            timeOfDay += Time.deltaTime * transitionSpeed;
            if (timeOfDay > 1f) timeOfDay -= 1f;

            Color currentColor = Color.Lerp(dayColor, nightColor, Mathf.Sin(timeOfDay * Mathf.PI) * 0.5f + 0.5f);
            globalLight.color = currentColor;
        }
    }
}
```

### Normal Map 사용 (선택사항)

```csharp
// 2D Normal Map은 URP에서 지원
// 스프라이트 렌더러의 Material에 Normal Map 할당

// 1. 스프라이트 선택 → Inspector → Material → Default-Sprite
// 2. Normal Map 텍스처 할당
// 3. Light 2D와 함께 작동 (조명 반응)
```

---

## 포스트 프로세싱 (선택사항)

### Volume 설정

```csharp
// 1. Scene에 GameObject 생성: "PostProcessing"
// 2. Add Component → Volume

// Inspector 설정:
// - Is Global: Enabled
// - Profile: 기본 또는 커스텀 생성

// 3. Profile 추가:
//    - Bloom (광채)
//    - Vignette (비네트)
//    - Tonemapping (색감)
```

### Bloom 설정 (권장)

| 항목 | 값 |
|------|-----|
| Active | Enabled |
| Intensity | 0.5 |
| Threshold | 1.0 |
| Soft Knee | 0.5 |

### Vignette 설정 (선택)

| 항목 | 값 |
|------|-----|
| Active | Disabled (기본) |
| Intensity | 0.3 |
| Smoothness | 0.5 |

---

## 화질 설정 (Edit → Project Settings → Quality)

### 현재 프로젝트 권장 설정

| 항목 | 값 | 설명 |
|------|-----|------|
| **VSync Count** | Don't Sync | 60 FPS 고정 또는 무제한 |
| **Target Frame Rate** | 60 | 모바일 60 FPS |
| **Anti Aliasing** | Disabled | MSAA 대신 FXAA |
| **Texture Quality** | Full Res | 텍스처 품질 최대 |
| **LOD Bias** | 1.0 | Mipmap 기본값 |
| **Max Queued Frames** | 2 | 기본값 유지 |

---

## 2D 권장 체크리스트

프로젝트 시작 시 다음을 확인하세요:

- [ ] UniversalRP.asset 할당 (Project Settings → Graphics)
- [ ] Renderer2D.asset 할당
- [ ] Sorting Layer 7개 생성 (Background부터 UI_World까지)
- [ ] Main Camera → Projection: Orthographic
- [ ] Main Camera → Orthographic Size 계산 및 설정
- [ ] Global Light 2D 생성 및 설정
- [ ] 스프라이트 Texture Type: Sprite (2D and UI)
- [ ] 스프라이트 PPU: 16 (또는 프로젝트 기준값)
- [ ] 스프라이트 Filter Mode: Point (no filter)
- [ ] Canvas → Render Mode: Screen Space - Overlay (UI용)

---

## 성능 최적화 팁

### 렌더링 성능

```csharp
// 1. GetComponent 캐싱 (Update에서 금지)
private SpriteRenderer spriteRenderer;

private void Awake()
{
    spriteRenderer = GetComponent<SpriteRenderer>();
}

// 2. 비활성 객체 Disable (SetActive(false))
gameObject.SetActive(false);  // 렌더링 스킵

// 3. 스프라이트 아틀라스 사용
// → 여러 스프라이트를 하나의 텍스처로 통합
```

### 메모리 최적화

```csharp
// 1. 스프라이트 압축
// → Inspector → Compression: Tight (for sprites)

// 2. Max Size 제한
// → 2048x2048 또는 1024x1024

// 3. Mipmaps 비활성화
// → Generate Mip Maps: Disabled (2D는 불필요)
```

---

## 참조

- [CodingStandards.md](./CodingStandards.md) — 카메라 스크립트 패턴
- [SceneArchitecture.md](./SceneArchitecture.md) — 씬 구조, 카메라 설정
- [UnityAssetStructure.md](./UnityAssetStructure.md) — 스프라이트 저장 위치
- [CLAUDE.md](../../CLAUDE.md) — 프로젝트 전체 지침

---

## 문서 이력

| 버전 | 날짜 | 변경사항 |
|------|------|---------|
| 1.0 | 2026-02-26 | 초기 작성 |

