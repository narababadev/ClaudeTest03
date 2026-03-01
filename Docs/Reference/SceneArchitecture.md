# 씬 구조 및 아키텍처

**버전:** 1.2
**최종 업데이트:** 2026-02-27

---

## 개요

이 문서는 Unity 6 (2D URP) 프로젝트의 씬 구성, Bootstrapper 패턴, 씬 간 데이터 공유 방식을 정의합니다.

---

## 씬 목록 및 로드 순서

| Build Index | 씬명 | 경로 | 용도 | 로드 방식 |
|-------------|------|------|------|---------|
| 0 | **Boot** | `Assets/_Project/Scenes/Boot.unity` | 게임 초기화, 싱글턴 설정 | Single |
| 1 | **Main** | `Assets/_Project/Scenes/Main.unity` | 메인 메뉴, 타이틀 | Single (Boot에서 로드) |
| 2 | **Game** | `Assets/_Project/Scenes/Game.unity` | 게임 플레이 | Single (Main에서 로드) |
| 3 | **UI_HUD** | `Assets/_Project/Scenes/UI_HUD.unity` | HUD, UI 레이어 | Additive (Game과 함께) |

### 씬 로드 흐름

```
Boot (로드)
  ↓
  [GameManager, ServiceLocator 초기화]
  ↓
Main (Single Load)
  ↓
Game + UI_HUD (Additive Load)
  ↓
게임 진행 중 필요 시 씬 언로드
```

---

## Boot 씬 구조 및 Bootstrapper

### Boot 씬의 목적

- 게임 전역 싱글턴 초기화
- 서비스 등록 (ServiceLocator)
- 설정값 로드
- Main 씬으로 이동

### Boot 씬 Hierarchy 템플릿

```
Boot
├── [SYSTEMS]
│   ├── GameManager (Bootstrapper 스크립트 부착)
│   ├── AudioManager (AudioService 인스턴스 생성·등록용, 필요 시)
│   └── (InputReader는 ScriptableObject — Resources/Input/InputReader 로드 후 ServiceLocator에 등록, 별도 GameObject 불필요)
└── DontDestroyOnLoad (선택, DontDestroyOnLoad 오브젝트)
```

- **ServiceLocator**는 정적 클래스이므로 Hierarchy에 GameObject를 두지 않습니다.
- **InputReader**는 ScriptableObject이며 Bootstrapper에서 `Resources.Load<InputReader>("Input/InputReader")`로 로드한 뒤 `ServiceLocator.Register<IInputReader>(inputReader)`로 등록합니다.

### Bootstrapper.cs 구현

```csharp
// Assets/_Project/Scripts/Core/Bootstrap/Bootstrapper.cs
using UnityEngine;
using CurrentProject.Core.GameManager;
using CurrentProject.Core.ServiceLocator;
using CurrentProject.Core.SceneManagement;
using CurrentProject.Core;
using CurrentProject.Core.Constants;
using CurrentProject.Audio;
using CurrentProject.Input;

namespace CurrentProject.Core.Bootstrap
{
    /// <summary>
    /// 게임 초기 부트스트랩. Boot 씬에서 서비스를 등록하고 Main 씬을 로드합니다.
    /// </summary>
    public class Bootstrapper : MonoBehaviour
    {
        [SerializeField] private GameConfig _gameConfig;
        [SerializeField] private bool _skipBootScene;

        private void Awake()
        {
            if (FindObjectsByType<Bootstrapper>(FindObjectsSortMode.None).Length > 1)
            {
                Destroy(gameObject);
                return;
            }
            DontDestroyOnLoad(gameObject);
        }

        private void Start()
        {
            InitializeGame();
        }

        private void InitializeGame()
        {
            if (_gameConfig == null)
                _gameConfig = Resources.Load<GameConfig>("GameConfig");

            if (_gameConfig != null)
                GameLogger.Log("Bootstrapper", $"GameConfig loaded: {_gameConfig.name}");
            else
                GameLogger.Warning("Bootstrapper", "GameConfig not found in Resources.");

            RegisterServices();

            if (!_skipBootScene)
                SceneLoader.LoadScene(GameConstants.SceneMain, SceneLoader.LoadMode.Single);
            else
                GameLogger.Log("Bootstrapper", "Boot scene skipped (Editor test).");
        }

        private void RegisterServices()
        {
            var audioService = new AudioService();
            audioService.Initialize();
            ServiceLocator.ServiceLocator.Register<IAudioService>(audioService);

            var inputReader = Resources.Load<InputReader>("Input/InputReader");
            if (inputReader != null)
            {
                inputReader.Initialize();
                ServiceLocator.ServiceLocator.Register<IInputReader>(inputReader);
                GameLogger.Log("Bootstrapper", "InputReader registered.");
            }
            else
                GameLogger.Warning("Bootstrapper", "InputReader not found at Resources/Input/InputReader.");

            GameLogger.Log("Bootstrapper", "Services registered.");
        }
    }
}
```

- 입력 시스템 상세: [InputSystemGuide.md](./InputSystemGuide.md) 참조.

---

## 일반 게임 씬 (Game, Main) Hierarchy 템플릿

```
Game
├── --- Setup ---
│   ├── Camera (Main Camera, Orthographic)
│   ├── Canvas (UI Root)
│   └── Lighting (Global Light 2D, Normal Map)
│
├── --- Environment ---
│   ├── Tilemap Parent
│   │   ├── GridTilemap (Sorting Layer: Tilemap)
│   │   └── CollisionTilemap (Invisible, Physics)
│   └── Props (Static Props)
│
├── --- Characters ---
│   ├── Player
│   │   ├── Sprite (Sorting Layer: Characters)
│   │   ├── Animator
│   │   ├── Rigidbody2D
│   │   ├── Collider2D
│   │   └── PlayerCharacter (Script)
│   └── Enemies (Parent)
│       ├── Enemy_01
│       │   ├── Sprite
│       │   ├── Animator
│       │   ├── Rigidbody2D
│       │   └── EnemyCharacter (Script)
│       └── ...
│
├── --- Systems ---
│   ├── GameplayManager (Script)
│   ├── SpawnerManager (Script)
│   └── EventManager (Script)
│
└── --- Visual Effects ---
    └── VFX Parent
        └── Particle Systems (Sorting Layer: Particles)
```

### Hierarchy 섹션 규칙

- 구분선: `--- SectionName ---` (빈 GameObject)
- 목적:
  1. 시각적으로 Hierarchy 정리
  2. 대량의 오브젝트 관리 시 폴딩으로 가독성 향상
  3. 동료가 씬 구조를 빠르게 이해 가능

---

## 씬 간 데이터 공유 (IntVariableSO 패턴)

### 개요

씬 언로드 후에도 데이터를 유지해야 할 때, ScriptableObject 변수를 사용합니다.

### IntVariableSO 정의

```csharp
// Assets/_Project/Scripts/ScriptableObjects/IntVariableSO.cs
using UnityEngine;
using System;

namespace CurrentProject.ScriptableObjects
{
    /// <summary>
    /// Int 타입의 공유 변수.
    /// 씬 간에 데이터를 전달할 때 사용합니다.
    /// </summary>
    [CreateAssetMenu(fileName = "IntVariable", menuName = "Data/Variables/Int")]
    public class IntVariableSO : ScriptableObject
    {
        [SerializeField] private int value;
        [SerializeField] private int defaultValue;

        public int Value
        {
            get => value;
            set
            {
                this.value = value;
                OnValueChanged?.Invoke(value);
            }
        }

        public event Action<int> OnValueChanged;

        public void Reset()
        {
            value = defaultValue;
        }

        public void Add(int amount)
        {
            Value += amount;
        }
    }
}
```

### FloatVariableSO, BoolVariableSO 등 확장

```csharp
// Assets/_Project/Scripts/ScriptableObjects/FloatVariableSO.cs
[CreateAssetMenu(fileName = "FloatVariable", menuName = "Data/Variables/Float")]
public class FloatVariableSO : ScriptableObject
{
    [SerializeField] private float value;

    public float Value
    {
        get => value;
        set => this.value = value;
    }
}

// Assets/_Project/Scripts/ScriptableObjects/BoolVariableSO.cs
[CreateAssetMenu(fileName = "BoolVariable", menuName = "Data/Variables/Bool")]
public class BoolVariableSO : ScriptableObject
{
    [SerializeField] private bool value;

    public bool Value
    {
        get => value;
        set => this.value = value;
    }
}
```

### 사용 예시 (Main → Game 데이터 전달)

```csharp
// Assets/_Project/Data/Events/SelectedCharacter.asset (StringVariableSO)
// Main 씬에서 선택된 캐릭터 ID를 저장

// Assets/_Project/Scripts/UI/CharacterSelector.cs
public class CharacterSelector : MonoBehaviour
{
    [SerializeField] private StringVariableSO selectedCharacterId;

    public void OnCharacterSelected(string characterId)
    {
        selectedCharacterId.Value = characterId;  // 데이터 저장
        SceneManager.LoadScene("Game", LoadSceneMode.Single);
    }
}

// Assets/_Project/Scripts/Characters/Player/PlayerInitializer.cs
public class PlayerInitializer : MonoBehaviour
{
    [SerializeField] private StringVariableSO selectedCharacterId;
    [SerializeField] private CharacterDatabase characterDatabase;

    private void Start()
    {
        string characterId = selectedCharacterId.Value;
        CharacterData data = characterDatabase.GetCharacterData(characterId);

        // 캐릭터 초기화
        GetComponent<PlayerCharacter>().Initialize(data);
    }
}
```

---

## SceneLoader 구현

```csharp
// Assets/_Project/Scripts/Core/SceneManagement/SceneLoader.cs
using System.Collections;
using UnityEngine;
using UnityEngine.SceneManagement;
using CurrentProject.Core;

namespace CurrentProject.Core.SceneManagement
{
    /// <summary>
    /// 씬 로드/언로드 관리.
    /// Single Load와 Additive Load를 지원합니다.
    /// </summary>
    public static class SceneLoader
    {
        public enum LoadMode
        {
            Single,
            Additive
        }

        /// <summary>
        /// 씬을 로드합니다.
        /// </summary>
        public static void LoadScene(string sceneName, LoadMode mode = LoadMode.Single)
        {
            SceneManager.LoadScene(sceneName,
                mode == LoadMode.Single ? LoadSceneMode.Single : LoadSceneMode.Additive);
        }

        /// <summary>
        /// 씬을 비동기로 로드합니다 (로딩 화면용).
        /// </summary>
        public static IEnumerator LoadSceneAsync(string sceneName, LoadMode mode = LoadMode.Single)
        {
            var operation = SceneManager.LoadSceneAsync(sceneName,
                mode == LoadMode.Single ? LoadSceneMode.Single : LoadSceneMode.Additive);

            if (operation == null)
            {
                GameLogger.Error("SceneLoader", $"Failed to load scene '{sceneName}'. Check Build Settings.");
                yield break;
            }

            while (!operation.isDone)
            {
                GameLogger.Log("SceneLoader", $"Loading {sceneName}: {operation.progress * 100f:F1}%");
                yield return null;
            }

            GameLogger.Log("SceneLoader", $"Scene {sceneName} loaded.");
        }

        /// <summary>
        /// 씬을 언로드합니다.
        /// </summary>
        public static void UnloadScene(string sceneName)
        {
            SceneManager.UnloadSceneAsync(sceneName);
        }
    }
}

// 사용 예시
public class GameMenuButton : MonoBehaviour
{
    public void OnPlayButtonClicked()
    {
        // Game + UI_HUD 함께 로드 (Main 유지)
        SceneLoader.LoadScene("Game", SceneLoader.LoadMode.Single);
    }

    public void OnQuitButtonClicked()
    {
        Application.Quit();
    }
}

// Coroutine으로 사용
public class GameManager : MonoBehaviour
{
    public void LoadGameScene()
    {
        StartCoroutine(SceneLoader.LoadSceneAsync("Game", SceneLoader.LoadMode.Single));
    }
}
```

---

## ServiceLocator 구현

```csharp
// Assets/_Project/Scripts/Core/ServiceLocator/ServiceLocator.cs
using System;
using System.Collections.Generic;
using CurrentProject.Core;

namespace CurrentProject.Core.ServiceLocator
{
    /// <summary>
    /// 게임 전역 서비스 레지스트리.
    /// Bootstrapper에서 서비스를 등록하고, 다른 코드에서는 Get으로 조회합니다.
    /// </summary>
    public static class ServiceLocator
    {
        private static readonly Dictionary<Type, object> _services = new();

        public static void Register<T>(T service) where T : class
        {
            var serviceType = typeof(T);
            if (_services.ContainsKey(serviceType))
            {
                GameLogger.Warning("ServiceLocator", $"Service {serviceType.Name} is already registered.");
                return;
            }
            _services[serviceType] = service;
            GameLogger.Log("ServiceLocator", $"Registered {serviceType.Name}.");
        }

        public static T Get<T>() where T : class
        {
            if (_services.TryGetValue(typeof(T), out var service))
                return service as T;
            GameLogger.Error("ServiceLocator", $"Service {typeof(T).Name} not found.");
            return null;
        }

        public static bool Contains<T>() where T : class
        {
            return _services.ContainsKey(typeof(T));
        }

        /// <summary>등록된 IService에 Cleanup을 호출한 뒤 모든 서비스를 제거합니다.</summary>
        public static void Clear()
        {
            foreach (var service in _services.Values)
            {
                if (service is IService disposable)
                {
                    try { disposable.Cleanup(); }
                    catch (Exception ex)
                    {
                        GameLogger.Error("ServiceLocator",
                            $"Cleanup failed for {service.GetType().Name}: {ex.Message}");
                    }
                }
            }
            _services.Clear();
            GameLogger.Log("ServiceLocator", "All services cleared.");
        }
    }
}

// IService 인터페이스 (Assets/_Project/Scripts/Core/ServiceLocator/IService.cs)
public interface IService
{
    void Initialize();
    void Cleanup();
}

// 사용 예시
public class AudioService : IService
{
    public void Initialize() { }
    public void Cleanup() { }
    public void PlaySound(string soundId) { /* ... */ }
}

public class PlayerCharacter : MonoBehaviour
{
    private IAudioService _audioService;

    private void Start()
    {
        _audioService = ServiceLocator.ServiceLocator.Get<IAudioService>();
        if (_audioService != null)
            _audioService.PlaySound("jump");
    }
}
```

---

## Sorting Layer 설정

### Sorting Layer 목록

다음 Sorting Layer를 `ProjectSettings/TagManager.asset`에 생성합니다:

| 순번 | Sorting Layer | 용도 | Z Order 권장값 |
|------|---------------|------|---------------|
| 0 | `Background` | 먼 배경 (산, 하늘) | 0-10 |
| 1 | `Tilemap` | 타일맵 (지면) | 0-5 |
| 2 | `Shadow` | 그림자 | 0-1 |
| 3 | `Characters` | 캐릭터, 적 | 0-100 |
| 4 | `Projectiles` | 투사체, 마법탄 | 0-50 |
| 5 | `Particles` | 파티클 시스템 | 0-50 |
| 6 | `UI_World` | 월드 공간 UI (HUD, 데미지 텍스트) | 0-10 |

### 설정 방법

**Edit → Project Settings → Tags and Layers**

1. Sorting Layers 아래 "+" 버튼 클릭
2. 위 순서대로 추가
3. 스프라이트의 Inspector에서 "Sorting Layer" 할당

### 스프라이트에서 Sorting Order 사용

```csharp
// Hierarchy에서 여러 캐릭터의 Sorting Order를 자동 설정
public class SortingOrderUpdater : MonoBehaviour
{
    // y 좌표가 낮을수록 앞에 렌더링 (2D 게임 관례)
    private SpriteRenderer spriteRenderer;

    private void Awake()
    {
        spriteRenderer = GetComponent<SpriteRenderer>();
    }

    private void Update()
    {
        // Y 위치를 Sorting Order로 변환 (scale에 따라 조정)
        spriteRenderer.sortingOrder = Mathf.RoundToInt(-transform.position.y * 100);
    }
}
```

---

## 카메라 설정

### 카메라 기본 설정

**Main Camera에 적용할 설정:**

| 항목 | 값 | 설명 |
|------|-----|------|
| **Projection** | Orthographic | 2D 게임용 |
| **Orthographic Size** | 계산식 참조 | 뷰 높이의 절반 |
| **Near Clip Plane** | 0.1 | 기본값 유지 |
| **Far Clip Plane** | 100 | 2D에는 깊이 불필요 |
| **Background Type** | Solid Color | 배경색 지정 |

### Orthographic Size 계산

```
원하는 뷰 높이(화소) = 1080 픽셀
PPU (Pixels Per Unit) = 16 (일반적)

Orthographic Size = 뷰 높이 / (PPU * 2)
                  = 1080 / (16 * 2)
                  = 33.75
```

### 카메라 스크립트 예시

```csharp
// Assets/_Project/Scripts/Core/CameraManager.cs
using UnityEngine;

namespace CurrentProject.Core
{
    public class CameraManager : MonoBehaviour
    {
        [SerializeField] private Camera mainCamera;
        [SerializeField] private Transform followTarget;  // Player
        [SerializeField] private float smoothSpeed = 5f;
        [SerializeField] private Vector2 cameraOffset = new(0, 1);
        [SerializeField] private float minX = -10f;
        [SerializeField] private float maxX = 50f;
        [SerializeField] private float minY = -5f;
        [SerializeField] private float maxY = 20f;

        private Vector3 targetPosition;

        private void Update()
        {
            if (followTarget == null) return;

            // 타겟 위치 계산
            targetPosition = new Vector3(
                followTarget.position.x + cameraOffset.x,
                followTarget.position.y + cameraOffset.y,
                -10f  // 2D 스프라이트보다 뒤에
            );

            // 범위 제한
            targetPosition.x = Mathf.Clamp(targetPosition.x, minX, maxX);
            targetPosition.y = Mathf.Clamp(targetPosition.y, minY, maxY);

            // 부드럽게 움직이기
            transform.position = Vector3.Lerp(transform.position, targetPosition, Time.deltaTime * smoothSpeed);
        }
    }
}
```

---

## 조명 설정 (2D URP)

### Global Light 2D 설정

1. Hierarchy에서 빈 GameObject 생성: "Lighting"
2. Add Component → **2D Renderer → Light 2D**
3. 설정:
   - **Type:** Global
   - **Intensity:** 1.0
   - **Color:** White (255, 255, 255)
   - **Blend Style:** Multiply (기본)

### Normal Map 사용 (선택)

```csharp
// 스프라이트에 Normal Map 할당
public class SpriteRenderer spriteRenderer;

// Inspector에서:
// 1. Sprite Renderer → Material → Default-Sprite
// 2. Normal Map 텍스처 할당
```

---

## 참조

- [UnityAssetStructure.md](./UnityAssetStructure.md) — 씬 경로, 프리팹 저장
- [CodingStandards.md](./CodingStandards.md) — MonoBehaviour 라이프사이클
- [InputSystemGuide.md](./InputSystemGuide.md) — Input System 아키텍처, InputReader SO 패턴
- [CoreSystemsGuide.md](./CoreSystemsGuide.md) — ServiceLocator, 싱글턴 vs 서비스 로케이터 선택 기준
- [Urp2dSettings.md](./Urp2dSettings.md) — 카메라, Sorting Layer 설정
- [CLAUDE.md](../../CLAUDE.md) — 프로젝트 전체 지침

---

## 문서 이력

| 버전 | 날짜 | 변경사항 |
|------|------|---------|
| 1.2 | 2026-02-27 | 문서 일관성 검토 반영: Bootstrapper/ServiceLocator/SceneLoader 코드 예시·Boot 씬 Hierarchy 실제 구현 기준으로 갱신, GameLogger 사용 |
| 1.1 | 2026-02-26 | InputSystemGuide 및 CoreSystemsGuide 참조 링크 추가 |
| 1.0 | 2026-02-26 | 초기 작성 |

