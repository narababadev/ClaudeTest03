# Unity 에셋 폴더 구조 및 네이밍 규칙

**버전:** 1.1
**최종 업데이트:** 2026-02-27

---

## 개요

이 문서는 Unity 6 (2D URP) 프로젝트의 에셋 폴더 구조와 네이밍 규칙을 정의합니다. 일관된 구조는 팀 협업, 에셋 검색, 빌드 성능을 크게 향상시킵니다.

---

## 핵심 원리

### `_Project/` 최상단 배치

- 모든 프로젝트 에셋은 `Assets/_Project/` 아래 구성
- `_` 접두어로 폴더 목록의 최상단에 배치 (대문자 정렬)
- 이유: Samples, Examples 등 외부 패키지와의 충돌 방지 및 시각적 구분

### 대소문자 정렬

- 폴더명은 **PascalCase** (첫 글자 대문자)
- 폴더 목록 정렬: 대문자 먼저, 그 다음 소문자 (또는 알파벳 순)
- 예: `_Project` → `Art` → `Audio` → `Data` (모두 대문자로 시작)

---

## 완전한 폴더 구조

```
Assets/
├── _Project/                          ← 메인 프로젝트 폴더
│   ├── Art/                           ← 모든 시각 에셋
│   │   ├── Animations/                ← .anim, controller
│   │   │   ├── Player/
│   │   │   ├── Enemy/
│   │   │   └── UI/
│   │   ├── Fonts/                     ← TextMeshPro 폰트
│   │   │   ├── FontAssets/
│   │   │   └── FontMaterials/
│   │   ├── Shaders/                   ← .shader, 커스텀 셰이더
│   │   │   ├── Unlit/
│   │   │   └── Lit/
│   │   ├── Sprites/                   ← 모든 스프라이트 (PNG, PSD)
│   │   │   ├── Characters/
│   │   │   │   ├── Player/
│   │   │   │   └── Enemy/
│   │   │   ├── Environment/
│   │   │   │   ├── Tiles/
│   │   │   │   └── Props/
│   │   │   ├── UI/
│   │   │   │   ├── Buttons/
│   │   │   │   ├── Icons/
│   │   │   │   └── Panels/
│   │   │   └── VFX/                   ← 파티클 스프라이트
│   │   │       ├── Explosions/
│   │   │       └── Impacts/
│   │   └── Tilemaps/                  ← 타일맵 관련
│   │       ├── Palettes/              ← Tile Palette (.prefab)
│   │       └── Tiles/                 ← 타일 에셋 (.asset)
│   │
│   ├── Audio/                         ← 모든 사운드 에셋
│   │   ├── BGM/                       ← 배경음
│   │   │   └── *.ogg, *.wav
│   │   ├── SFX/                       ← 효과음
│   │   │   ├── Player/
│   │   │   ├── Enemy/
│   │   │   └── UI/
│   │   └── Mixers/                    ← Audio Mixer
│   │
│   ├── Data/                          ← ScriptableObject 인스턴스 (설정값)
│   │   ├── Characters/                ← CharacterData SO
│   │   │   ├── Player.asset
│   │   │   └── Enemy/
│   │   ├── Events/                    ← GameEvent SO
│   │   ├── Items/                     ← ItemData SO
│   │   └── Settings/                  ← 게임 설정값
│   │       ├── GameConfig.asset
│   │       └── InputSettings.asset
│   │
│   ├── Prefabs/                       ← 프리팹 (Prefab)
│   │   ├── Characters/
│   │   │   ├── PlayerCharacter.prefab
│   │   │   └── Enemy/
│   │   ├── Items/
│   │   ├── UI/
│   │   └── Environment/
│   │
│   ├── Scenes/                        ← 모든 게임 씬
│   │   ├── Boot.unity
│   │   ├── Main.unity
│   │   ├── Game.unity
│   │   └── UI_HUD.unity
│   │
│   └── Scripts/                       ← 모든 C# 스크립트
│       ├── Core/                      ← 핵심 시스템
│       │   ├── Bootstrap/             ← Bootstrapper.cs
│       │   ├── Constants/             ← 전역 상수 (GameConstants.cs, [GlobalConstantsAndFlagsGuide](GlobalConstantsAndFlagsGuide.md) 참조)
│       │   ├── Editor/                ← 에디터 전용 (BuildSymbolSetup.cs 등)
│       │   ├── GameManager/           ← GameConfig.cs 등
│       │   ├── Pooling/               ← IPoolable.cs, PoolManager.cs
│       │   ├── SceneManagement/       ← SceneLoader.cs
│       │   ├── ServiceLocator/        ← IService.cs, ServiceLocator.cs
│       │   ├── GenericSingleton.cs   ← Core 루트
│       │   └── GameLogger.cs          ← Core 루트
│       ├── Input/                     ← 입력 처리
│       │   ├── IInputReader.cs
│       │   └── InputReader.cs
│       ├── Characters/                ← 캐릭터 관련
│       │   ├── Player/
│       │   └── Enemy/
│       ├── Combat/                    ← 전투 시스템
│       │   ├── Damage/
│       │   └── Stats/
│       ├── UI/                        ← UI 로직
│       │   ├── Panels/
│       │   └── Widgets/
│       ├── Audio/                     ← 오디오 매니저
│       ├── Utils/                     ← 유틸리티 함수
│       │   ├── Extensions/
│       │   └── Helpers/
│       └── ScriptableObjects/         ← SO 정의 (클래스)
│           ├── CharacterData.cs
│           ├── GameEvent.cs
│           └── IntVariableSO.cs
│
├── Scenes/                            ← 기본 씬 (Unity 템플릿)
│   └── SampleScene.unity
│
├── Settings/                          ← URP 설정 파일
│   ├── UniversalRP-HighQuality.asset
│   ├── UniversalRPGlobalSettings.asset
│   └── Renderer2D.asset
│
└── Tests/                             ← 테스트 코드
    ├── EditMode/                      ← Edit Mode 테스트
    │   ├── Core/
    │   ├── Combat/
    │   └── Utils/
    └── PlayMode/                      ← Play Mode 테스트
        ├── Characters/
        └── Scenes/
```

---

## Scripts/ 내 네임스페이스 계층

각 스크립트 폴더는 대응하는 네임스페이스를 가집니다:

| 폴더 경로 | 네임스페이스 | 용도 |
|----------|------------|------|
| `Scripts/Core/` | `CurrentProject.Core` | 게임 매니저, 씬 로더, 부트스트래퍼 |
| `Scripts/Core/Constants/` | `CurrentProject.Core.Constants` | 전역 상수·플래그 (GameConstants 등) |
| `Scripts/Input/` | `CurrentProject.Input` | 입력 처리, 제어 이벤트 |
| `Scripts/Characters/Player/` | `CurrentProject.Characters.Player` | 플레이어 캐릭터 |
| `Scripts/Characters/Enemy/` | `CurrentProject.Characters.Enemy` | 적 AI, 행동 |
| `Scripts/Combat/` | `CurrentProject.Combat` | 전투, 데미지, 통계 |
| `Scripts/UI/` | `CurrentProject.UI` | UI 패널, 위젯 |
| `Scripts/Audio/` | `CurrentProject.Audio` | 오디오 재생, Mixer 제어 |
| `Scripts/Utils/` | `CurrentProject.Utils` | 확장 메소드, 헬퍼 함수 |
| `Scripts/ScriptableObjects/` | `CurrentProject.ScriptableObjects` | SO 정의 (기본 클래스) |

---

## 에셋 네이밍 규칙

### 파일명 형식

`[타입]_[용도]_[상세].확장자`

### 타입별 접두어 및 예시

| 타입 | 접두어 | 확장자 | 예시 |
|------|--------|--------|------|
| **스프라이트** | `SPR_` | `.png`, `.psd` | `SPR_PlayerIdle.png`, `SPR_EnemyWalk.png` |
| **애니메이션** | `ANI_` | `.anim` | `ANI_PlayerAttack.anim` |
| **애니메이터 컨트롤러** | `AC_` | `.controller` | `AC_Player.controller`, `AC_Enemy.controller` |
| **프리팹** | `PRE_` 또는 생략 | `.prefab` | `PlayerCharacter.prefab`, `PRE_Bullet.prefab` |
| **ScriptableObject** | `SO_` 또는 생략 | `.asset` | `SO_PlayerData.asset`, `GameConfig.asset` |
| **배경음** | `BGM_` | `.ogg`, `.wav` | `BGM_MainTheme.ogg`, `BGM_BossLevel.ogg` |
| **효과음** | `SFX_` | `.ogg`, `.wav` | `SFX_Jump.ogg`, `SFX_Impact.ogg` |
| **셰이더** | `S_` | `.shader` | `S_CustomUnlit.shader` |
| **머터리얼** | `M_` | `.mat` | `M_Player.mat`, `M_TileGrass.mat` |
| **타일** | `T_` | `.asset` | `T_Grass.asset`, `T_Wall.asset` |
| **폰트** | `Font_` | `.ttf`, `.otf` | `Font_Title.ttf`, `Font_UI.ttf` |
| **Audio Mixer** | `Mix_` | `.mixer` | `Mix_Master.mixer`, `Mix_GameAudio.mixer` |
| **TextMeshPro 설정** | `TMP_` | `.asset` | `TMP_FontAsset.asset` |

### 네이밍 예시

**스프라이트:**
```
SPR_PlayerIdleFrame1.png
SPR_PlayerIdleFrame2.png
SPR_EnemyWalkCycle.png
SPR_HealthBarFill.png
SPR_ButtonNormal.png
SPR_ButtonHover.png
```

**프리팹:**
```
PlayerCharacter.prefab         ← 접두어 생략 가능 (중요 에셋)
Enemy_Slime.prefab
UI_HealthPanel.prefab
PRE_Projectile.prefab          ← 수량이 많으면 접두어 사용
```

**ScriptableObject:**
```
GameConfig.asset               ← 중요 설정값
SO_CharacterDatabase.asset
SO_LevelData.asset
Events_OnPlayerDeath.asset
```

---

## 폴더별 파일 타입

### `Art/Sprites/`
- PNG (스프라이트 시트, 단일 이미지)
- PSD (소스 파일, Aseprite 연동 시)

### `Art/Animations/`
- `.anim` (애니메이션 클립)
- `.controller` (애니메이터 컨트롤러)
- `.png` 스프라이트 시트 (참조용)

### `Audio/BGM/`, `Audio/SFX/`
- `.ogg` (권장: 압축률, 스트리밍)
- `.wav` (손실 없음, 짧은 음향용)
- `.mp3` (사용 가능하나 라이선스 확인)

### `Data/`
- `.asset` (ScriptableObject 인스턴스)
  - CharacterData
  - ItemData
  - GameConfig
  - 게임 이벤트 채널

### `Prefabs/`
- `.prefab` (Prefab)
  - 프리팹 내부의 스크립트, 스프라이트 참조는 `_Project/` 하위

### `Scripts/`
- `.cs` (C# 스크립트)
- `.asmdef` (Assembly Definition, 어셈블리당 1개)

---

## Scripts/ 폴더 구조 상세

### Core 폴더
```
Scripts/Core/
├── Bootstrap/
│   └── Bootstrapper.cs          ← 게임 초기화, 서비스 등록
├── Constants/
│   └── GameConstants.cs         ← 전역 상수 (씬 이름 등)
├── Editor/
│   └── BuildSymbolSetup.cs      ← DEVELOPMENT_BUILD 심볼 자동 설정
├── GameManager/
│   └── GameConfig.cs            ← 게임 설정 ScriptableObject
├── Pooling/
│   ├── IPoolable.cs             ← 풀링 라이프사이클 인터페이스
│   └── PoolManager.cs           ← ObjectPool<T> 래퍼 싱글턴
├── SceneManagement/
│   └── SceneLoader.cs           ← 씬 로드/언로드 (비동기)
├── ServiceLocator/
│   ├── ServiceLocator.cs        ← 의존성 주입 (정적 클래스)
│   └── IService.cs              ← Initialize/Cleanup 인터페이스
├── GenericSingleton.cs          ← MonoBehaviour 싱글턴 베이스
└── GameLogger.cs                ← 조건부 로그 (DEVELOPMENT_BUILD)
```

### Combat 폴더
```
Scripts/Combat/
├── Damage/
│   ├── DamageCalculator.cs      ← 데미지 계산
│   └── HitEffect.cs
├── Stats/
│   ├── CharacterStats.cs        ← 캐릭터 통계
│   └── StatModifier.cs
└── Combat.asmdef
```

### Characters 폴더
```
Scripts/Characters/
├── Player/
│   ├── PlayerCharacter.cs
│   ├── PlayerMovement.cs
│   └── PlayerController.cs
├── Enemy/
│   ├── EnemyCharacter.cs
│   ├── EnemyAI.cs
│   └── EnemyBehavior.cs
├── Common/
│   ├── CharacterBase.cs         ← 기본 캐릭터 클래스
│   └── Health.cs
└── Characters.asmdef
```

### Utils 폴더
```
Scripts/Utils/
├── Extensions/
│   ├── VectorExtensions.cs
│   └── ComponentExtensions.cs
├── Helpers/
│   ├── MathHelper.cs
│   └── TimerHelper.cs
└── Utils.asmdef
```

---

## Scripts/ vs ScriptableObjects/ vs Data/ 분리

### `Scripts/ScriptableObjects/`
- **목적:** ScriptableObject 클래스 정의만 포함
- **예시:**
  ```csharp
  // Scripts/ScriptableObjects/CharacterData.cs
  public class CharacterData : ScriptableObject
  {
      public string characterName;
      public float maxHealth;
      public float moveSpeed;
  }
  ```
- **특징:** 로직이 없음, 순수 데이터 구조

### `Data/`
- **목적:** ScriptableObject 인스턴스 (`.asset` 파일) 저장
- **예시:** `Data/Characters/Player.asset` (CharacterData 타입)
- **특징:** 게임 내에서 실제 사용되는 데이터

### `Scripts/Core/GameManager/` 등 다른 폴더
- **목적:** 로직을 포함하는 MonoBehaviour, 유틸 클래스
- **예시:** `GameManager.cs` (씬 관리, 초기화)

---

## 금지 사항

### 절대 하면 안 되는 것

1. **`Assets/` 최상단에 폴더 생성 금지**
   - 모든 프로젝트 에셋은 `Assets/_Project/` 아래만 사용
   - 예외: `Scenes/`, `Settings/`, `Tests/` (Unity 템플릿)

2. **폴더명에 공백 또는 특수문자 금지**
   - 나쁜 예: `My Assets`, `Art-2024`, `Sprites_v2`
   - 좋은 예: `MyAssets`, `Art2024`, `SpritesV2`

3. **파일명에 한글 금지**
   - 나쁜 예: `플레이어_애니메이션.anim`
   - 좋은 예: `SPR_PlayerWalk.anim`

4. **대문자/소문자 혼용 불일치**
   - 나쁜 예: `Sprites/` vs `sprites/`
   - 좋은 예: 항상 `Sprites/` (PascalCase)

5. **같은 이름 에셋 중복**
   - 폴더 경로로 구분하기: `Sprites/Characters/Player/Idle.png`
   - 파일명으로 구분하기: `SPR_PlayerIdle.png`

6. **여러 프리팹에서 같은 에셋 직접 참조 금지**
   - 대신 ScriptableObject 참조 사용: `SO_CharacterData`

---

## Sorting Layer 및 렌더링 순서

Sorting Layer는 다음과 같이 생성하고 (`ProjectSettings/TagManager.asset`), 씬에서 참조합니다:

| 순번 | Sorting Layer | 용도 | Z Order 범위 |
|------|---------------|------|-------------|
| 0 | `Background` | 먼 배경 | 0-10 |
| 1 | `Tilemap` | 타일맵 | 0-5 |
| 2 | `Shadow` | 그림자 | 0-1 |
| 3 | `Characters` | 캐릭터 | 0-100 |
| 4 | `Projectiles` | 투사체, 이펙트 | 0-50 |
| 5 | `Particles` | 파티클 시스템 | 0-50 |
| 6 | `UI_World` | 월드 UI (HUD) | 0-10 |

---

## 초기 setup 체크리스트

프로젝트 시작 시 다음을 확인하세요:

- [ ] `Assets/_Project/` 폴더 생성
- [ ] `Art/`, `Audio/`, `Data/`, `Prefabs/`, `Scenes/`, `Scripts/` 생성
- [ ] Scripts 하위 폴더 생성 (Core, Input, Characters, Combat, UI, Audio, Utils, ScriptableObjects)
- [ ] `.asmdef` 파일 생성 (상세: [AsmdefGuide.md](./AsmdefGuide.md))
- [ ] Sorting Layer 설정 (상세: [Urp2dSettings.md](./Urp2dSettings.md))
- [ ] `.gitignore` 설정 (상세: [../Workflow/GitWorkflow.md](../Workflow/GitWorkflow.md))

---

## 참조

- [CodingStandards.md](./CodingStandards.md) — 스크립트 파일 구조, 네임스페이스
- [AsmdefGuide.md](./AsmdefGuide.md) — 어셈블리 의존성 설정
- [Urp2dSettings.md](./Urp2dSettings.md) — 스프라이트 import, Sorting Layer 설정
- [CLAUDE.md](../../CLAUDE.md) — 프로젝트 전체 지침

---

## 문서 이력

| 버전 | 날짜 | 변경사항 |
|------|------|---------|
| 1.2 | 2026-02-27 | Scripts/Core 상세 서브트리를 실제 파일 구조와 일치하도록 수정 (GameInitializer·GameState·SceneConfig·Core.asmdef 제거, Constants·Editor·Pooling·GenericSingleton·GameLogger 추가) |
| 1.1 | 2026-02-27 | 문서 일관성 검토 반영: Scripts/Core(Editor, Pooling, GenericSingleton, GameLogger), Scripts/Input(IInputReader, InputReader) 실제 구조 반영 |
| 1.0 | 2026-02-26 | 초기 작성 |

