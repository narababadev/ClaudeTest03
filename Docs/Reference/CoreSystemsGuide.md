# 핵심 시스템 가이드 (Core Systems)

**버전:** 1.1
**최종 업데이트:** 2026-02-27

---

## 개요

이 문서는 Unity 6 프로젝트의 세 가지 핵심 인프라 시스템을 정의합니다:

| 시스템 | 클래스 | 위치 |
|--------|--------|------|
| 싱글턴 패턴 | `GenericSingleton<T>` | `Scripts/Core/` |
| 오브젝트 풀링 | `IPoolable`, `PoolManager` | `Scripts/Core/Pooling/` |
| 로그/디버그 | `GameLogger` | `Scripts/Core/` |

---

## 1. 싱글턴 패턴

### 1.1 언제 싱글턴 vs ServiceLocator를 선택하는가

| 상황 | 선택 | 이유 | 예시 |
|------|------|------|------|
| 게임 전체 라이프사이클 (Boot 씬부터 유지) | **ServiceLocator 등록** | DontDestroyOnLoad 관리 자동화, 씬 언로드 안전, 테스트 Mock 교체 가능 | InputReader, AudioService |
| 씬 전환 후에도 유지되는 매니저 | **GenericSingleton** | DontDestroyOnLoad로 씬 전환 후에도 유지, 단일 인스턴스 보장 | PoolManager, GameplayManager |
| 순수 유틸리티 (상태 없음) | **정적 클래스** | 인스턴스 불필요, GC 최소화 | MathExtensions, StringExtensions, GameLogger |

### 1.2 GenericSingleton 구현

```csharp
// Assets/_Project/Scripts/Core/GenericSingleton.cs
using UnityEngine;

namespace CurrentProject.Core
{
    /// <summary>
    /// DontDestroyOnLoad 싱글턴 기본 클래스.
    /// 씬 전환 후에도 유지되는 매니저에 사용합니다. 게임 전역 서비스는 ServiceLocator를 사용하세요.
    /// </summary>
    /// <typeparam name="T">싱글턴으로 만들 MonoBehaviour 타입</typeparam>
    public class GenericSingleton<T> : MonoBehaviour where T : MonoBehaviour
    {
        // ===== Private Fields =====
        private static T _instance;

        // ===== Properties =====
        public static T Instance
        {
            get
            {
                // null 체크: 씬 언로드 후 접근 방지
                if (_instance == null)
                {
                    GameLogger.Warning(typeof(T).Name,
                        $"Singleton Instance accessed but not yet initialized. " +
                        $"Ensure {typeof(T).Name} exists in the scene.");
                }
                return _instance;
            }
        }

        /// <summary>싱글턴 인스턴스가 초기화되어 있는지 여부.</summary>
        public static bool IsInitialized => _instance != null;

        // ===== Unity Lifecycle =====
        protected virtual void Awake()
        {
            // 이중 초기화 방지 (씬 전환 후 중복 GameObject 감지)
            if (_instance != null && _instance != this)
            {
                GameLogger.Warning(typeof(T).Name,
                    $"Duplicate {typeof(T).Name} detected. Destroying duplicate.");
                Destroy(gameObject);
                return;
            }

            _instance = this as T;
            DontDestroyOnLoad(gameObject);

            GameLogger.Log(typeof(T).Name, "Singleton initialized.");
        }

        protected virtual void OnDestroy()
        {
            // 이 인스턴스가 실제 싱글턴인 경우에만 초기화
            if (_instance == this)
            {
                _instance = null;
                GameLogger.Log(typeof(T).Name, "Singleton destroyed.");
            }
        }
    }
}
```

### 1.3 사용 예시

```csharp
// Assets/_Project/Scripts/Core/GameManager/GameplayManager.cs
using UnityEngine;
using CurrentProject.Core;

namespace CurrentProject.Core.GameManager
{
    /// <summary>
    /// 게임플레이 상태 관리 싱글턴.
    /// Game 씬에서만 존재하며 씬 언로드 시 자동 정리됩니다.
    /// </summary>
    public class GameplayManager : GenericSingleton<GameplayManager>
    {
        // ===== SerializeField =====
        [Header("Game State")]
        [SerializeField] private float levelStartDelay = 2f;

        // ===== Private Fields =====
        private bool _isGameOver;
        private int _currentScore;

        // ===== Properties =====
        public bool IsGameOver => _isGameOver;
        public int CurrentScore => _currentScore;

        // ===== Unity Lifecycle =====
        protected override void Awake()
        {
            // 부모 Awake 먼저 호출 (싱글턴 등록)
            base.Awake();
            InitializeGame();
        }

        // ===== Public API =====
        public void StartGame()
        {
            _isGameOver = false;
            _currentScore = 0;
            GameLogger.Log("GameplayManager", "Game started.");
        }

        public void AddScore(int points)
        {
            _currentScore += points;
        }

        public void EndGame()
        {
            _isGameOver = true;
            GameLogger.Log("GameplayManager", $"Game over. Final score: {_currentScore}");
        }

        // ===== Private Methods =====
        private void InitializeGame()
        {
            _isGameOver = false;
            _currentScore = 0;
        }
    }
}

// 다른 스크립트에서 호출
// GameplayManager.Instance.StartGame();
// GameplayManager.Instance.AddScore(100);
```

### 1.4 금지 사항

```csharp
// ❌ 금지: 게임 오브젝트 자체가 싱글턴
public class PlayerCharacter : GenericSingleton<PlayerCharacter>
{
    // 멀티플레이어, 사망 후 재생성 시 Instance 충돌 발생
}

// ❌ 금지: 씬 의존 싱글턴 (씬 언로드 후 null 참조 위험)
// 씬마다 새로 만들어져야 하는 오브젝트에는 싱글턴 미사용

// ❌ 금지: 순환 참조 싱글턴
public class AudioManager : GenericSingleton<AudioManager>
{
    private void PlaySound()
    {
        // GameplayManager가 AudioManager를 참조하고,
        // AudioManager가 GameplayManager를 다시 참조하면 순환 발생
        GameplayManager.Instance.IsGameOver;  // 순환 참조
    }
}

// ✅ 올바른 패턴: 이벤트로 간접 소통
public class AudioManager : GenericSingleton<AudioManager>
{
    private void OnEnable()
    {
        // 직접 참조 없이 ScriptableObject 이벤트 구독
    }
}
```

---

## 2. 오브젝트 풀링 (Unity 6 ObjectPool API)

### 2.1 IPoolable 인터페이스

```csharp
// Assets/_Project/Scripts/Core/Pooling/IPoolable.cs
namespace CurrentProject.Core.Pooling
{
    /// <summary>
    /// 오브젝트 풀에서 관리되는 오브젝트가 구현해야 하는 인터페이스.
    /// 풀에서 꺼낼 때와 반환할 때 호출됩니다.
    /// </summary>
    public interface IPoolable
    {
        /// <summary>
        /// 풀에서 꺼낼 때 호출됩니다.
        /// 상태 초기화, 애니메이션 재시작, 이벤트 구독에 사용합니다.
        /// </summary>
        void OnSpawned();

        /// <summary>
        /// 풀로 반환될 때 호출됩니다.
        /// 이벤트 구독 해제, 타이머 정리, VFX 중단에 사용합니다.
        /// </summary>
        void OnDespawned();
    }
}
```

### 2.2 PoolManager 구현

```csharp
// Assets/_Project/Scripts/Core/Pooling/PoolManager.cs
using System;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Pool;

namespace CurrentProject.Core.Pooling
{
    /// <summary>
    /// 프리팹별 ObjectPool을 관리하는 싱글턴 매니저.
    /// Unity 6의 UnityEngine.Pool.ObjectPool API를 래핑합니다.
    /// </summary>
    public class PoolManager : GenericSingleton<PoolManager>
    {
        // ===== SerializeField =====
        [Header("Pool Settings")]
        [Tooltip("풀의 기본 초기 크기")]
        [SerializeField] private int _defaultInitialSize = 10;

        [Tooltip("풀의 기본 최대 크기. 이를 초과하면 오브젝트를 Destroy합니다.")]
        [SerializeField] private int _defaultMaxSize = 50;

        // ===== Private Fields =====
        private readonly Dictionary<GameObject, ObjectPool<GameObject>> _pools = new();

        // 반환 시 어느 풀로 돌아가야 하는지 추적
        private readonly Dictionary<GameObject, GameObject> _instanceToPrefab = new();

        // ===== Public API =====

        /// <summary>
        /// 풀에서 오브젝트를 꺼냅니다. 풀이 없으면 자동 생성됩니다.
        /// </summary>
        /// <param name="prefab">스폰할 프리팹</param>
        /// <param name="position">스폰 위치</param>
        /// <param name="rotation">스폰 회전</param>
        /// <returns>활성화된 인스턴스</returns>
        public GameObject Get(GameObject prefab, Vector3 position, Quaternion rotation)
        {
            var pool = GetOrCreatePool(prefab);
            var instance = pool.Get();

            instance.transform.SetPositionAndRotation(position, rotation);
            _instanceToPrefab[instance] = prefab;

            // IPoolable 구현 시 OnSpawned 호출
            var poolable = instance.GetComponent<IPoolable>();
            poolable?.OnSpawned();

            return instance;
        }

        /// <summary>
        /// 오브젝트를 풀로 반환합니다.
        /// </summary>
        /// <param name="instance">반환할 인스턴스</param>
        public void Return(GameObject instance)
        {
            if (instance == null) return;

            // IPoolable 구현 시 OnDespawned 먼저 호출
            var poolable = instance.GetComponent<IPoolable>();
            poolable?.OnDespawned();

            if (_instanceToPrefab.TryGetValue(instance, out var prefab))
            {
                var pool = GetOrCreatePool(prefab);
                pool.Release(instance);
                _instanceToPrefab.Remove(instance);
            }
            else
            {
                // 풀에 등록되지 않은 오브젝트는 일반 Destroy
                GameLogger.Warning("PoolManager",
                    $"Instance '{instance.name}' was not spawned from pool. Destroying.");
                Destroy(instance);
            }
        }

        /// <summary>
        /// 특정 프리팹의 풀을 미리 워밍업합니다.
        /// 게임 시작 전 풀을 채워 스폰 시 딜레이를 방지합니다.
        /// </summary>
        /// <param name="prefab">워밍업할 프리팹</param>
        /// <param name="count">미리 생성할 인스턴스 수</param>
        public void Prewarm(GameObject prefab, int count)
        {
            var pool = GetOrCreatePool(prefab);
            var instances = new GameObject[count];

            for (int i = 0; i < count; i++)
                instances[i] = pool.Get();

            for (int i = 0; i < count; i++)
                pool.Release(instances[i]);

            GameLogger.Log("PoolManager", $"Prewarmed pool for '{prefab.name}' with {count} instances.");
        }

        /// <summary>
        /// 특정 프리팹의 풀을 지웁니다.
        /// </summary>
        public void ClearPool(GameObject prefab)
        {
            if (_pools.TryGetValue(prefab, out var pool))
            {
                pool.Clear();
                _pools.Remove(prefab);
                GameLogger.Log("PoolManager", $"Pool cleared for '{prefab.name}'.");
            }
        }

        /// <summary>
        /// 모든 풀을 지웁니다. 씬 전환 시 호출합니다.
        /// </summary>
        public void ClearAllPools()
        {
            foreach (var pool in _pools.Values)
                pool.Clear();

            _pools.Clear();
            _instanceToPrefab.Clear();
            GameLogger.Log("PoolManager", "All pools cleared.");
        }

        // ===== Private Methods =====
        private ObjectPool<GameObject> GetOrCreatePool(GameObject prefab)
        {
            if (!_pools.TryGetValue(prefab, out var pool))
            {
                pool = new ObjectPool<GameObject>(
                    createFunc: () => CreateInstance(prefab),
                    actionOnGet: OnGetFromPool,
                    actionOnRelease: OnReleaseToPool,
                    actionOnDestroy: OnDestroyPooledObject,
                    collectionCheck: true,
                    defaultCapacity: _defaultInitialSize,
                    maxSize: _defaultMaxSize
                );

                _pools[prefab] = pool;
                GameLogger.Log("PoolManager", $"Created new pool for '{prefab.name}'.");
            }

            return pool;
        }

        private GameObject CreateInstance(GameObject prefab)
        {
            var instance = Instantiate(prefab, transform);
            instance.SetActive(false);
            return instance;
        }

        private static void OnGetFromPool(GameObject instance)
        {
            instance.SetActive(true);
        }

        private static void OnReleaseToPool(GameObject instance)
        {
            instance.SetActive(false);
        }

        private static void OnDestroyPooledObject(GameObject instance)
        {
            Destroy(instance);
        }
    }
}
```

### 2.3 IPoolable 구현 예시 (Enemy)

```csharp
// Assets/_Project/Scripts/Characters/Enemy/EnemyCharacter.cs
using UnityEngine;
using CurrentProject.Core.Pooling;

namespace CurrentProject.Characters.Enemy
{
    /// <summary>
    /// 풀링 가능한 적 캐릭터.
    /// OnSpawned/OnDespawned에서 상태를 초기화하고 이벤트를 관리합니다.
    /// </summary>
    public class EnemyCharacter : MonoBehaviour, IPoolable
    {
        // ===== SerializeField =====
        [Header("Stats")]
        [SerializeField] private float maxHealth = 100f;

        [Header("References")]
        [SerializeField] private Animator animator;

        // ===== Private Fields =====
        private float _currentHealth;
        private bool _isDead;

        // ===== IPoolable 구현 =====
        public void OnSpawned()
        {
            // 풀에서 꺼낼 때: 상태 초기화
            _currentHealth = maxHealth;
            _isDead = false;
            animator.Rebind();
            animator.Update(0f);

            GameLogger.Log("EnemyCharacter", $"{gameObject.name} spawned.");
        }

        public void OnDespawned()
        {
            // 풀로 반환될 때: 정리
            StopAllCoroutines();
            GameLogger.Log("EnemyCharacter", $"{gameObject.name} despawned.");
        }

        // ===== 자동 반환 패턴 =====
        private void Die()
        {
            if (_isDead) return;
            _isDead = true;

            // 사망 로직 처리 후 풀에 반환
            // OnDisable에서 자동 반환하거나 여기서 직접 반환
            PoolManager.Instance.Return(gameObject);
        }

        public void TakeDamage(float damage)
        {
            if (_isDead) return;
            _currentHealth -= damage;
            if (_currentHealth <= 0f)
                Die();
        }
    }
}
```

### 2.4 OnDisable 자동 반환 패턴

```csharp
// 자동 반환이 필요한 풀링 오브젝트 (예: Projectile)
public class Projectile : MonoBehaviour, IPoolable
{
    [SerializeField] private float lifetime = 3f;
    private Coroutine _lifetimeCoroutine;

    public void OnSpawned()
    {
        _lifetimeCoroutine = StartCoroutine(LifetimeCoroutine());
    }

    public void OnDespawned()
    {
        if (_lifetimeCoroutine != null)
        {
            StopCoroutine(_lifetimeCoroutine);
            _lifetimeCoroutine = null;
        }
    }

    private void OnDisable()
    {
        // GameObject가 비활성화될 때 자동으로 풀에 반환
        // 단, 이미 풀 반환 과정 중(OnReleaseToPool)에서 SetActive(false)되는 경우는
        // PoolManager.Return()이 재귀 호출되지 않도록 주의
        if (gameObject.activeInHierarchy == false && PoolManager.IsInitialized)
            PoolManager.Instance.Return(gameObject);
    }

    private IEnumerator LifetimeCoroutine()
    {
        yield return new WaitForSeconds(lifetime);
        PoolManager.Instance.Return(gameObject);
    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        // 충돌 시 반환
        PoolManager.Instance.Return(gameObject);
    }
}
```

### 2.5 스폰 예시 (SpawnerManager에서 사용)

```csharp
// Assets/_Project/Scripts/Core/SpawnerManager.cs
using UnityEngine;
using CurrentProject.Core.Pooling;

namespace CurrentProject.Core
{
    /// <summary>
    /// 적 스폰 매니저. PoolManager를 통해 오브젝트를 재사용합니다.
    /// </summary>
    public class SpawnerManager : MonoBehaviour
    {
        // ===== SerializeField =====
        [Header("Spawn Settings")]
        [SerializeField] private GameObject enemyPrefab;
        [SerializeField] private Transform[] spawnPoints;
        [SerializeField] private int prewarmCount = 5;

        // ===== Unity Lifecycle =====
        private void Start()
        {
            // 씬 시작 시 풀 워밍업 (첫 스폰 지연 방지)
            PoolManager.Instance.Prewarm(enemyPrefab, prewarmCount);
        }

        // ===== Public API =====
        public void SpawnEnemy(int spawnPointIndex)
        {
            if (spawnPointIndex >= spawnPoints.Length)
            {
                GameLogger.Warning("SpawnerManager", "Invalid spawn point index.");
                return;
            }

            var point = spawnPoints[spawnPointIndex];
            var enemy = PoolManager.Instance.Get(enemyPrefab, point.position, point.rotation);

            GameLogger.Log("SpawnerManager", $"Enemy spawned at {point.name}.");
        }
    }
}
```

---

## 3. 로그/디버그 표준 (GameLogger)

### 3.1 GameLogger 구현

```csharp
// Assets/_Project/Scripts/Core/GameLogger.cs
using System.Diagnostics;
using UnityEngine;

namespace CurrentProject.Core
{
    /// <summary>
    /// 빌드 설정 기반 조건부 로거.
    /// DEVELOPMENT_BUILD 심볼이 없으면 컴파일 시점에 로그 코드가 완전히 제거됩니다.
    /// </summary>
    /// <remarks>
    /// 사용법:
    ///   GameLogger.Log("ClassName", "message");
    ///   GameLogger.Warning("Module:ClassName", "message");
    ///   GameLogger.Error("ClassName", "message");
    ///
    /// 빌드 설정:
    ///   - Editor / Development Build: DEVELOPMENT_BUILD 심볼 → 로그 출력
    ///   - Release Build: 심볼 없음 → 로그 코드 컴파일 제외
    /// </remarks>
    public static class GameLogger
    {
        // ===== Log (정보) =====

        /// <summary>일반 정보 로그. Development Build에서만 출력됩니다.</summary>
        /// <param name="tag">로그 태그 (예: "Bootstrapper", "Input:PlayerCharacter")</param>
        /// <param name="message">로그 메시지</param>
        [Conditional("DEVELOPMENT_BUILD")]
        public static void Log(string tag, string message)
        {
            UnityEngine.Debug.Log($"[{tag}] {message}");
        }

        /// <summary>오브젝트 컨텍스트와 함께 로그 출력. Inspector에서 해당 오브젝트 하이라이트.</summary>
        [Conditional("DEVELOPMENT_BUILD")]
        public static void Log(string tag, string message, Object context)
        {
            UnityEngine.Debug.Log($"[{tag}] {message}", context);
        }

        // ===== Warning (경고) =====

        /// <summary>경고 로그. Development Build에서만 출력됩니다.</summary>
        [Conditional("DEVELOPMENT_BUILD")]
        public static void Warning(string tag, string message)
        {
            UnityEngine.Debug.LogWarning($"[{tag}] {message}");
        }

        [Conditional("DEVELOPMENT_BUILD")]
        public static void Warning(string tag, string message, Object context)
        {
            UnityEngine.Debug.LogWarning($"[{tag}] {message}", context);
        }

        // ===== Error (오류) =====

        /// <summary>
        /// 오류 로그. [Conditional] 없이 모든 빌드에서 출력됩니다.
        /// 치명적인 오류만 Error로 기록하세요.
        /// </summary>
        public static void Error(string tag, string message)
        {
            UnityEngine.Debug.LogError($"[{tag}] {message}");
        }

        public static void Error(string tag, string message, Object context)
        {
            UnityEngine.Debug.LogError($"[{tag}] {message}", context);
        }

        // ===== Assert (검증) =====

        /// <summary>
        /// 조건이 false일 때 오류 로그. Development Build에서만 검사합니다.
        /// 런타임 계약 조건 검증에 사용합니다.
        /// </summary>
        [Conditional("DEVELOPMENT_BUILD")]
        public static void Assert(bool condition, string tag, string message)
        {
            if (!condition)
                UnityEngine.Debug.LogError($"[ASSERT FAILED] [{tag}] {message}");
        }

        // ===== Exception =====

        /// <summary>
        /// 예외 로그. 모든 빌드에서 출력됩니다.
        /// catch 블록에서 예외를 Unity 콘솔에 기록할 때 사용합니다.
        /// </summary>
        public static void Exception(string tag, System.Exception exception)
        {
            UnityEngine.Debug.LogException(exception);
            UnityEngine.Debug.LogError($"[{tag}] Exception: {exception.Message}");
        }
    }
}
```

### 3.2 빌드 심볼 설정

#### Development Build에서 로그 활성화

**방법 1: Player Settings (권장)**

1. **Edit → Project Settings → Player**
2. **Other Settings → Script Compilation**
3. **Scripting Define Symbols** → `DEVELOPMENT_BUILD` 추가
4. **Apply** 클릭

또는 Build Settings에서 **Development Build** 체크박스 활성화 시 Unity가 자동으로 심볼 추가.

**방법 2: 에디터 전용 스크립트로 자동화**

```csharp
// Assets/_Project/Scripts/Core/Editor/BuildSymbolSetup.cs
// 에디터에서 자동으로 DEVELOPMENT_BUILD 심볼을 관리합니다.
#if UNITY_EDITOR
using UnityEditor;
using UnityEditor.Build;
using UnityEngine;

namespace CurrentProject.Core.Editor
{
    /// <summary>
    /// 에디터 환경에서 DEVELOPMENT_BUILD 심볼을 자동 활성화합니다.
    /// </summary>
    [InitializeOnLoad]
    public static class BuildSymbolSetup
    {
        static BuildSymbolSetup()
        {
            EnsureDevelopmentBuildSymbol();
        }

        private static void EnsureDevelopmentBuildSymbol()
        {
            var buildTarget = EditorUserBuildSettings.selectedBuildTargetGroup;
            var symbols = PlayerSettings.GetScriptingDefineSymbols(
                NamedBuildTarget.FromBuildTargetGroup(buildTarget));

            if (!symbols.Contains("DEVELOPMENT_BUILD"))
            {
                symbols += ";DEVELOPMENT_BUILD";
                PlayerSettings.SetScriptingDefineSymbols(
                    NamedBuildTarget.FromBuildTargetGroup(buildTarget), symbols);

                Debug.Log("[BuildSymbolSetup] Added DEVELOPMENT_BUILD symbol for Editor.");
            }
        }
    }
}
#endif
```

#### Release Build에서 로그 제외

Release 빌드 시:
- Build Settings → **Development Build** 체크 해제
- `DEVELOPMENT_BUILD` 심볼 없음
- `[Conditional("DEVELOPMENT_BUILD")]` 메서드 호출이 컴파일러에 의해 완전히 제거됨
- `Error()`, `Exception()`은 항상 포함 (치명적 오류 추적용)

### 3.3 태그 네이밍 규칙

```csharp
// 단순 클래스명
GameLogger.Log("Bootstrapper", "Services registered.");
GameLogger.Log("PoolManager", "Pool created for Enemy.");

// 모듈:클래스명 (같은 이름의 클래스가 여러 모듈에 있을 때)
GameLogger.Log("Input:PlayerCharacter", "Jump event received.");
GameLogger.Log("Combat:PlayerCharacter", "Taking damage.");

// 타입명 자동 사용 (반복 작성 방지 패턴)
private static readonly string TAG = nameof(GameplayManager);

GameLogger.Log(TAG, "Game started.");
GameLogger.Warning(TAG, "Level not configured.");
```

### 3.4 사용 예시 전체

```csharp
// Assets/_Project/Scripts/Core/Bootstrap/Bootstrapper.cs 에서

private void InitializeServices()
{
    // 정보 로그 (Development Build에서만)
    GameLogger.Log("Bootstrapper", "Starting service initialization.");

    if (inputReader == null)
    {
        // 경고: 복구 가능한 상황
        GameLogger.Warning("Bootstrapper",
            "InputReader not assigned in Inspector. Falling back to Resources.Load.");
        inputReader = Resources.Load<InputReader>("InputReader");
    }

    if (inputReader == null)
    {
        // 오류: 치명적 실패 (모든 빌드에서 출력)
        GameLogger.Error("Bootstrapper",
            "InputReader could not be loaded. Game may not function correctly.");
        return;
    }

    ServiceLocator.Register<IInputReader>(inputReader);

    // Assert: 등록 후 반드시 존재해야 함
    GameLogger.Assert(
        ServiceLocator.Contains<IInputReader>(),
        "Bootstrapper",
        "IInputReader registration failed.");

    GameLogger.Log("Bootstrapper", "All services registered successfully.");
}
```

### 3.5 성능 고려사항

```
[Conditional("DEVELOPMENT_BUILD")] 동작 원리:

1. DEVELOPMENT_BUILD 심볼 없음 (Release):
   GameLogger.Log("Bootstrapper", "message");
   → 컴파일러가 이 줄을 완전히 제거
   → 런타임 비용: 0 (메서드 호출 자체가 없음)
   → 문자열 인터폴레이션($"... {variable} ...")도 평가되지 않음

2. DEVELOPMENT_BUILD 심볼 있음 (Development):
   GameLogger.Log("Bootstrapper", "message");
   → 정상 실행, Debug.Log 호출
```

주의: 문자열 인터폴레이션은 심볼이 없어도 인자 평가가 일어날 수 있습니다.
성능 민감 구간에서는 `#if DEVELOPMENT_BUILD` 가드를 추가하세요.

```csharp
// 반복 호출이 많은 경우 명시적 가드 사용
private void Update()
{
#if DEVELOPMENT_BUILD
    GameLogger.Log("Player", $"Speed: {rb.velocity.magnitude:F2}");
#endif
}
```

---

## 4. 의존성 다이어그램

```
[GameLogger]          ← 정적 클래스, 의존성 없음
     ↑
[GenericSingleton<T>] ← GameLogger 사용
     ↑
[PoolManager]         ← GenericSingleton 상속
     ↑
[IPoolable]           ← PoolManager에서 호출
     ↑
[EnemyCharacter, Projectile, ...] ← IPoolable 구현
```

---

## 5. 통합 체크리스트

### GenericSingleton
- [ ] `GenericSingleton<T>` → `Assets/_Project/Scripts/Core/` 위치 확인
- [ ] `Core.asmdef`에 포함 확인
- [ ] 씬 로컬 매니저에만 사용 (게임 전역 서비스는 ServiceLocator 사용)
- [ ] `OnDestroy` 오버라이드 시 `base.OnDestroy()` 호출

### PoolManager
- [ ] `IPoolable.cs` → `Assets/_Project/Scripts/Core/Pooling/`
- [ ] `PoolManager.cs` → `Assets/_Project/Scripts/Core/Pooling/`
- [ ] Boot 씬의 `[SYSTEMS]` 아래 PoolManager GameObject 배치
- [ ] 풀에서 꺼낸 오브젝트는 반드시 `PoolManager.Instance.Return()` 호출
- [ ] `OnDisable` 자동 반환 시 재귀 호출 방지 로직 확인

### GameLogger
- [ ] `GameLogger.cs` → `Assets/_Project/Scripts/Core/`
- [ ] Editor에서 `DEVELOPMENT_BUILD` 심볼 활성화 확인
- [ ] Release 빌드 설정에서 심볼 미포함 확인
- [ ] `Error()`, `Exception()`은 치명적 상황에만 사용

---

## 6. 참조

- [SceneArchitecture.md](./SceneArchitecture.md) — Boot 씬 구조, ServiceLocator
- [CodingStandards.md](./CodingStandards.md) — MonoBehaviour 라이프사이클
- [InputSystemGuide.md](./InputSystemGuide.md) — InputReader, IInputReader
- [AsmdefGuide.md](./AsmdefGuide.md) — Core 어셈블리 의존성

---

## 문서 이력

| 버전 | 날짜 | 변경사항 |
|------|------|---------|
| 1.1 | 2026-02-27 | 문서 일관성 검토 반영: GenericSingleton(_lock 제거, 주석 수정), PoolManager(필드명·딕셔너리 타입·Clear 호출 방식 실제 구현 기준) |
| 1.0 | 2026-02-26 | 초기 작성 (GenericSingleton, PoolManager, GameLogger) |
