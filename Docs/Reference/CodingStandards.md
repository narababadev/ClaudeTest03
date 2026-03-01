# C# 코딩 컨벤션 및 Unity 패턴

**버전:** 1.2
**최종 업데이트:** 2026-02-27

---

## 개요

이 문서는 Unity 6 (2D URP) 프로젝트의 C# 코딩 표준, MonoBehaviour 라이프사이클 패턴, 네임스페이스 구조를 정의합니다.

---

## 파일 구조 및 순서

C# 파일 내 요소는 다음 순서로 배열합니다:

```csharp
using UnityEngine;
using UnityEngine.Events;
using System;
using System.Collections;
using System.Collections.Generic;

namespace CurrentProject.Characters.Player
{
    /// <summary>
    /// 플레이어 캐릭터 컨트롤러.
    /// 입력 처리, 이동, 애니메이션을 담당합니다.
    /// </summary>
    public class PlayerCharacter : MonoBehaviour
    {
        // ===== Constants =====
        private const float MoveSpeed = 5f;
        private const float JumpForce = 10f;
        private const string IdleAnimation = "Idle";

        // ===== SerializeField (Inspector 노출) =====
        [Header("Movement")]
        [SerializeField] private float _moveSpeed = 5f;
        [SerializeField] private Rigidbody2D _rb;

        [Header("Animation")]
        [SerializeField] private Animator _animator;

        [Header("Events")]
        [SerializeField] private UnityEvent _onJump;

        // ===== Private Fields =====
        private float _horizontalInput;
        private bool _isGrounded;
        private Vector2 _moveDirection;
        private Coroutine _currentMovementCoroutine;

        // ===== Properties =====
        public bool IsMoving { get; private set; }
        public float CurrentSpeed => rb.velocity.magnitude;

        // ===== Public Events =====
        public event Action<float> OnHealthChanged;

        // ===== Unity Lifecycle =====
        private void Awake()
        {
            CacheComponents();
            InitializeVariables();
        }

        private void OnEnable()
        {
            RegisterEvents();
        }

        private void Start()
        {
            PlayIdleAnimation();
        }

        private void Update()
        {
            HandleInput();
        }

        private void FixedUpdate()
        {
            ApplyMovement();
        }

        private void OnDisable()
        {
            UnregisterEvents();
            StopAllCoroutines();
        }

        // ===== Input Handling =====
        private void HandleInput()
        {
            // 입력 처리 로직
        }

        // ===== Movement =====
        private void ApplyMovement()
        {
            // 이동 로직
        }

        // ===== Animation =====
        private void PlayIdleAnimation()
        {
            _animator.SetTrigger(IdleAnimation);
        }

        // ===== Helper Methods =====
        private void CacheComponents()
        {
            if (_rb == null)
                _rb = GetComponent<Rigidbody2D>();
            if (_animator == null)
                _animator = GetComponent<Animator>();
        }

        private void InitializeVariables()
        {
            _isGrounded = false;
            IsMoving = false;
        }

        private void RegisterEvents()
        {
            // 이벤트 구독
        }

        private void UnregisterEvents()
        {
            // 이벤트 구독 해제
        }
    }
}
```

### 섹션 순서 요약

1. **Using 선언** (System, Collections 순)
2. **Namespace**
3. **클래스 선언 및 요약 주석 (/// <summary>)**
4. **Constants** (const 정적 상수)
5. **SerializeField** (Inspector 노출, 필수 컴포넌트는 [Header]로 구분)
6. **Private Fields** (private 필드, _접두어 포함)
7. **Properties** (public get-only 또는 auto-property)
8. **Public Events** (C# event, Action/Func)
9. **Unity Lifecycle** (Awake → OnEnable → Start → Update → FixedUpdate → LateUpdate → OnDisable)
10. **나머지 메소드** (input, movement, animation, helpers)

---

## 전역 상수·전역 변수

프로젝트 전역에서 쓰는 **상수**, **전역 변수(런타임 공유 값)**, **플래그**는 여기저기 정의하지 않고, 지정된 위치와 형태만 사용합니다. 상세 규칙과 예시는 **[GlobalConstantsAndFlagsGuide.md](GlobalConstantsAndFlagsGuide.md)** 를 따르세요.

---

## 네임스페이스 계층

프로젝트의 네임스페이스는 폴더 구조를 반영합니다:

| 폴더 경로 | 네임스페이스 |
|----------|------------|
| `Scripts/Core/` | `CurrentProject.Core` |
| `Scripts/Core/Bootstrap/` | `CurrentProject.Core.Bootstrap` |
| `Scripts/Core/GameManager/` | `CurrentProject.Core.GameManager` |
| `Scripts/Input/` | `CurrentProject.Input` |
| `Scripts/Characters/` | `CurrentProject.Characters` |
| `Scripts/Characters/Player/` | `CurrentProject.Characters.Player` |
| `Scripts/Characters/Enemy/` | `CurrentProject.Characters.Enemy` |
| `Scripts/Combat/` | `CurrentProject.Combat` |
| `Scripts/Combat/Damage/` | `CurrentProject.Combat.Damage` |
| `Scripts/UI/` | `CurrentProject.UI` |
| `Scripts/Audio/` | `CurrentProject.Audio` |
| `Scripts/Utils/` | `CurrentProject.Utils` |
| `Scripts/Utils/Extensions/` | `CurrentProject.Utils.Extensions` |
| `Scripts/ScriptableObjects/` | `CurrentProject.ScriptableObjects` |

### 네임스페이스 사용 예시

```csharp
// Assets/Scripts/Characters/Player/PlayerCharacter.cs
namespace CurrentProject.Characters.Player
{
    public class PlayerCharacter : MonoBehaviour
    {
        // ...
    }
}

// Assets/Scripts/Combat/Damage/DamageCalculator.cs
namespace CurrentProject.Combat.Damage
{
    public static class DamageCalculator
    {
        public static float CalculateDamage(float baseDamage, float multiplier)
        {
            return baseDamage * multiplier;
        }
    }
}
```

---

## 네이밍 컨벤션

| 대상 | 규칙 | 예시 |
|-----|------|------|
| **클래스** | PascalCase | `PlayerCharacter`, `EnemySpawner`, `HealthSystem` |
| **인터페이스** | `I` 접두어 + PascalCase | `ICharacter`, `IDamageable`, `IService` |
| **Public 메소드** | PascalCase | `Jump()`, `TakeDamage()`, `PlaySound()` |
| **Private 메소드** | PascalCase | `HandleInput()`, `ApplyMovement()`, `CacheComponents()` |
| **Public 속성** | PascalCase | `CurrentHealth`, `IsGrounded`, `MoveSpeed` |
| **Private 필드** | `_camelCase` (언더스코어 포함) | `_moveSpeed`, `_rb`, `_animator`, `_isGrounded` |
| **Boolean 필드** | `is`, `has`, `can`, `should` 접두어 | `_isGrounded`, `_hasWeapon`, `_canJump`, `_shouldAttack` |
| **상수** | PascalCase (전역은 [GlobalConstantsAndFlagsGuide](GlobalConstantsAndFlagsGuide.md) 참조) | `MaxHealth`, `MoveSpeed`, `JumpForce` |
| **Enum** | PascalCase | `PlayerState`, `CharacterType` |
| **Enum 값** | PascalCase | `Idle`, `Moving`, `Attacking` |
| **파일명** | 클래스명과 동일 | `PlayerCharacter.cs`, `EnemySpawner.cs` |

### Boolean 네이밍 예시

```csharp
// 좋은 예
[SerializeField] private bool _isGrounded;
[SerializeField] private bool _hasWeapon;
public bool CanJump { get; private set; }
private bool _shouldAttack;

// 나쁜 예 (피할 것)
[SerializeField] private bool grounded;
[SerializeField] private bool weapon;
public bool jump { get; private set; }
private bool attack;
```

---

## SerializeField 규칙

### 필드 직렬화 원칙

1. **public 대신 [SerializeField] private 선호**
   ```csharp
   // 좋은 예
   [SerializeField] private Rigidbody2D _rb;
   [SerializeField] private float _moveSpeed = 5f;

   // 나쁜 예
   public Rigidbody2D rb;
   public float moveSpeed = 5f;
   ```

2. **[Header] 사용으로 Inspector 구성**
   ```csharp
   [Header("Movement")]
   [SerializeField] private float _moveSpeed = 5f;
   [SerializeField] private float _jumpForce = 10f;

   [Header("References")]
   [SerializeField] private Rigidbody2D _rb;
   [SerializeField] private Animator _animator;

   [Header("Events")]
   [SerializeField] private UnityEvent _onJump;
   ```

3. **[Range], [Tooltip] 활용**
   ```csharp
   [Range(0f, 100f)]
   [SerializeField] private float _health = 100f;

   [Tooltip("플레이어의 이동 속도 (단위: m/s)")]
   [SerializeField] private float _moveSpeed = 5f;
   ```

4. **필수 컴포넌트는 Awake에서 캐싱**
   ```csharp
   [SerializeField] private Rigidbody2D _rb;
   [SerializeField] private Animator _animator;

   private void Awake()
   {
       // GetComponent는 Awake에서만 호출
       if (_rb == null)
           _rb = GetComponent<Rigidbody2D>();
       if (_animator == null)
           _animator = GetComponent<Animator>();
   }
   ```

---

## MonoBehaviour 라이프사이클 패턴

### Awake → OnEnable → Start 순서

```csharp
private void Awake()
{
    // 1. 컴포넌트 캐싱 (GetComponent)
    // 2. 변수 초기화
    // 3. 다른 MonoBehaviour와의 의존성 설정 (이 시점에 모든 Awake 완료)

    CacheComponents();
    InitializeVariables();
}

private void OnEnable()
{
    // 4. 이벤트 구독 (활성화될 때마다)
    // 5. 리스너 등록

    RegisterEvents();
    _inputHandler.OnJumpPressed += HandleJump;
}

private void Start()
{
    // 6. 첫 Update 전에 추가 초기화
    // 7. 애니메이션 시작 등

    PlayIdleAnimation();
}

private void Update()
{
    // 매 프레임 입력 처리 (하지만 GetComponent, Find 금지)
    HandleInput();
}

private void FixedUpdate()
{
    // 물리 업데이트 (Rigidbody 접근)
    ApplyMovement();
}

private void LateUpdate()
{
    // Update 후 카메라 추적 등
    UpdateCameraPosition();
}

private void OnDisable()
{
    // 8. 이벤트 구독 해제 (비활성화될 때마다)
    // 9. 코루틴 정리

    UnregisterEvents();
    _inputHandler.OnJumpPressed -= HandleJump;
    StopAllCoroutines();
}
```

---

## 이벤트 패턴 3가지

### 1. C# Action (간단한 콜백)

```csharp
public class PlayerCharacter : MonoBehaviour
{
    // 이벤트 선언
    public event Action OnJump;
    public event Action<float> OnHealthChanged;

    private void Jump()
    {
        // 이벤트 발생
        OnJump?.Invoke();
    }

    private void TakeDamage(float damage)
    {
        currentHealth -= damage;
        OnHealthChanged?.Invoke(currentHealth);
    }
}

// 구독
public class HealthUI : MonoBehaviour
{
    private void OnEnable()
    {
        player.OnHealthChanged += UpdateHealthBar;
    }

    private void OnDisable()
    {
        player.OnHealthChanged -= UpdateHealthBar;
    }

    private void UpdateHealthBar(float newHealth)
    {
        healthBarFill.fillAmount = newHealth / maxHealth;
    }
}
```

### 2. ScriptableObject GameEvent 채널 (느슨한 결합)

```csharp
// Assets/_Project/Scripts/ScriptableObjects/GameEvent.cs (실제 구현 기준)
[CreateAssetMenu(fileName = "GameEvent", menuName = "Events/Game Event")]
public class GameEvent : ScriptableObject
{
    private readonly List<UnityAction> _listeners = new();

    public void Raise()
    {
        for (int i = _listeners.Count - 1; i >= 0; i--)
            _listeners[i]?.Invoke();
    }

    public void Subscribe(UnityAction action)
    {
        if (action != null && !_listeners.Contains(action))
            _listeners.Add(action);
    }

    public void Unsubscribe(UnityAction action)
    {
        _listeners.Remove(action);
    }
}

// 구독 (MonoBehaviour에서)
public class UIDeathScreen : MonoBehaviour
{
    [SerializeField] private GameEvent _onPlayerDeath;

    private void OnEnable()  => _onPlayerDeath.Subscribe(ShowDeathScreen);
    private void OnDisable() => _onPlayerDeath.Unsubscribe(ShowDeathScreen);

    private void ShowDeathScreen() { /* ... */ }
}

// 발행 (PlayerCharacter에서)
// _onPlayerDeath.Raise() → 모든 구독자에게 전파

// 사용: Assets/Data/Events/OnPlayerDeath.asset (GameEvent 인스턴스)
// int 페이로드가 필요한 경우 IntEventChannel 사용 (Scripts/ScriptableObjects/IntEventChannel.cs)
```

### 3. UnityEvent (Inspector 연결)

```csharp
public class PlayerCharacter : MonoBehaviour
{
    [Header("Events")]
    [SerializeField] private UnityEvent onJump;
    [SerializeField] private UnityEvent<float> onHealthChanged;

    private void Jump()
    {
        onJump.Invoke();
    }

    private void TakeDamage(float damage)
    {
        currentHealth -= damage;
        onHealthChanged.Invoke(currentHealth);
    }
}

// Inspector에서:
// onJump → HealthUI.UpdateHealthBar 등 직접 연결 가능
```

---

## Coroutine 패턴

### 코루틴 저장 및 정리

```csharp
public class PlayerCharacter : MonoBehaviour
{
    // 현재 실행 중인 코루틴 참조 저장
    private Coroutine currentMovementCoroutine;
    private Coroutine currentDashCoroutine;

    public void Move(Vector2 direction, float duration)
    {
        // 기존 코루틴이 있으면 정지
        if (currentMovementCoroutine != null)
            StopCoroutine(currentMovementCoroutine);

        // 새 코루틴 시작
        currentMovementCoroutine = StartCoroutine(MoveCoroutine(direction, duration));
    }

    private IEnumerator MoveCoroutine(Vector2 direction, float duration)
    {
        float elapsedTime = 0f;
        while (elapsedTime < duration)
        {
            elapsedTime += Time.deltaTime;
            rb.velocity = direction * moveSpeed;
            yield return null;
        }
        rb.velocity = Vector2.zero;
    }

    private void OnDisable()
    {
        // 모든 코루틴 정리
        StopAllCoroutines();
        currentMovementCoroutine = null;
        currentDashCoroutine = null;
    }
}
```

### 코루틴 명명 규칙

```csharp
// 접미어 "Coroutine" 사용
private IEnumerator JumpCoroutine(float jumpForce)
{
    // ...
}

private IEnumerator DashCoroutine(Vector2 direction, float duration)
{
    // ...
}

// 호출
StartCoroutine(JumpCoroutine(jumpForce));
```

---

## ScriptableObject 패턴

### 1. 설정값 ScriptableObject

```csharp
// Assets/Scripts/ScriptableObjects/GameConfig.cs
[CreateAssetMenu(fileName = "GameConfig", menuName = "Data/Game Config")]
public class GameConfig : ScriptableObject
{
    [Header("Difficulty")]
    [SerializeField] private float enemyDamageMultiplier = 1f;
    [SerializeField] private float playerHealthMultiplier = 1f;

    [Header("Gameplay")]
    [SerializeField] private float timeScale = 1f;

    public float EnemyDamageMultiplier => enemyDamageMultiplier;
    public float PlayerHealthMultiplier => playerHealthMultiplier;
    public float TimeScale => timeScale;
}

// 사용: Assets/Data/Settings/GameConfig.asset
// GameManager에서 로드:
// gameConfig = Resources.Load<GameConfig>("GameConfig");
```

### 2. 공유 변수 ScriptableObject (IntVariableSO)

```csharp
// Assets/Scripts/ScriptableObjects/IntVariableSO.cs
[CreateAssetMenu(fileName = "IntVariable", menuName = "Data/Variables/Int")]
public class IntVariableSO : ScriptableObject
{
    [SerializeField] private int value;

    public int Value => value;
    public void SetValue(int newValue) => value = newValue;
    public void AddValue(int amount) => value += amount;

    // 이벤트
    public event Action<int> OnValueChanged;

    public void RaiseValueChanged()
    {
        OnValueChanged?.Invoke(value);
    }
}

// 또는 제네릭 버전
public class VariableSO<T> : ScriptableObject
{
    [SerializeField] private T value;

    public T Value => value;
    public void SetValue(T newValue) => value = newValue;

    public event Action<T> OnValueChanged;
    public void RaiseValueChanged() => OnValueChanged?.Invoke(value);
}
```

### 3. 데이터베이스 ScriptableObject

```csharp
// Assets/Scripts/ScriptableObjects/CharacterDatabase.cs
[CreateAssetMenu(fileName = "CharacterDatabase", menuName = "Data/Character Database")]
public class CharacterDatabase : ScriptableObject
{
    [SerializeField] private List<CharacterData> characters = new();

    public CharacterData GetCharacterData(string characterId)
    {
        return characters.Find(c => c.Id == characterId);
    }

    public List<CharacterData> GetAllCharacters() => characters;
}

// 사용: Assets/Data/Characters/ 아래 개별 .asset 파일들을 Database에 등록
```

---

## Update에서 금지된 코드

### 하면 안 되는 것

```csharp
private void Update()
{
    // 1. GetComponent - Awake에서 캐싱하기
    Rigidbody2D rb = GetComponent<Rigidbody2D>();  // ❌ 금지

    // 2. GameObject.Find - 필드에 저장하기
    GameObject player = GameObject.Find("Player");  // ❌ 금지

    // 3. LINQ 사용 - 미리 계산된 값 사용
    var enemies = FindObjectsOfType<Enemy>().Where(e => !e.IsDead);  // ❌ 금지

    // 4. Vector 할당 중복 - 변수에 저장
    moveDirection = new Vector2(input.x, input.y);  // OK (할당은 가능)
    List<int> list = new List<int>();              // ❌ 금지 (메모리 할당)

    // 5. GetComponent 반복
    for (int i = 0; i < 10; i++)
    {
        GetComponent<Collider2D>();  // ❌ 금지
    }
}
```

### 올바른 패턴

```csharp
// 초기화
private void Awake()
{
    _rb = GetComponent<Rigidbody2D>();
    _enemies = FindObjectsOfType<Enemy>();
}

// Update에서는 입력과 로직만
private void Update()
{
    HandleInput();
    CheckCollisions();
}

private void FixedUpdate()
{
    ApplyMovement();
}

// 혹은 캐시된 배열 사용
private Enemy[] _cachedEnemies;

private void Awake()
{
    _cachedEnemies = FindObjectsOfType<Enemy>();
}

private void Update()
{
    foreach (var enemy in _cachedEnemies)
    {
        if (enemy != null)
            ProcessEnemy(enemy);
    }
}
```

---

## 인터페이스 패턴

### IDamageable 인터페이스

```csharp
// Assets/Scripts/Core/IDamageable.cs
namespace CurrentProject.Core
{
    public interface IDamageable
    {
        float CurrentHealth { get; }
        void TakeDamage(float damage);
    }
}

// 구현
public class PlayerCharacter : MonoBehaviour, IDamageable
{
    [SerializeField] private float _maxHealth = 100f;
    private float _currentHealth;

    public float CurrentHealth => _currentHealth;

    public void TakeDamage(float damage)
    {
        _currentHealth = Mathf.Max(0, _currentHealth - damage);

        if (_currentHealth <= 0)
            Die();
    }

    private void Die()
    {
        // 사망 처리
    }
}

// 사용
public class DamageDealer : MonoBehaviour
{
    public void DealDamage(GameObject target, float damage)
    {
        if (target.TryGetComponent<IDamageable>(out var damageable))
        {
            damageable.TakeDamage(damage);
        }
    }
}
```

### IService 패턴 (ServiceLocator)

```csharp
// Assets/Scripts/Core/ServiceLocator/IService.cs
public interface IService
{
    void Initialize();
    void Cleanup();
}

// AudioService 구현
public class AudioService : IService
{
    private AudioSource _audioSource;

    public void Initialize()
    {
        // 초기화
    }

    public void PlaySound(string soundId)
    {
        // 사운드 재생
    }

    public void Cleanup()
    {
        // 정리
    }
}

// ServiceLocator (실제 구현 기준)
public static class ServiceLocator
{
    private static readonly Dictionary<Type, object> _services = new();

    public static void Register<T>(T service) where T : class
    {
        _services[typeof(T)] = service;
    }

    public static T Get<T>() where T : class
    {
        if (_services.TryGetValue(typeof(T), out var service))
            return service as T;
        GameLogger.Error("ServiceLocator", $"Service {typeof(T).Name} not found.");
        return null;
    }

    public static void Clear()
    {
        foreach (var service in _services.Values)
        {
            if (service is IService disposable)
                disposable.Cleanup();
        }
        _services.Clear();
    }
}

// 사용
ServiceLocator.Register(audioService);
var audio = ServiceLocator.Get<AudioService>();
if (audio != null)
    audio.PlaySound("jump");
```

---

## 주석 작성 규칙

### XML 문서 주석 (/// )

```csharp
/// <summary>
/// 플레이어 캐릭터 컨트롤러.
/// 입력 처리, 이동, 애니메이션을 담당합니다.
/// </summary>
public class PlayerCharacter : MonoBehaviour
{
    /// <summary>
    /// 캐릭터가 이동 중인지 여부.
    /// </summary>
    public bool IsMoving { get; private set; }

    /// <summary>
    /// 지정한 방향으로 캐릭터를 이동시킵니다.
    /// </summary>
    /// <param name="direction">이동 방향 (정규화된 벡터)</param>
    /// <param name="duration">이동 지속 시간 (초)</param>
    public void Move(Vector2 direction, float duration)
    {
        // ...
    }
}
```

### 인라인 주석 (// )

```csharp
private void HandleInput()
{
    // 수평 입력만 읽기 (점프는 별도 처리)
    _horizontalInput = Input.GetAxis("Horizontal");

    // 공중에 있으면 입력 무시
    if (!_isGrounded)
        return;

    if (Input.GetKeyDown(KeyCode.Space))
        Jump();
}
```

### 사용하지 말 것

```csharp
// 나쁜 예
x = 5;  // x에 5를 대입

// 좋은 예
moveSpeed = 5;  // 이동 속도 설정 (m/s)
```

---

## 리소스 로딩 전략

프로젝트는 현재 `Resources.Load()` 방식을 사용합니다. 다음 조건에서 Addressables 도입을 검토하세요:

| 상황 | 선택 |
|------|------|
| 에셋 < 100MB, 앱 스토어 배포 미예정 | Resources.Load (현재) |
| 에셋 100-1000MB, 앱 스토어 배포 예정 | Addressables 도입 |
| DLC, 런타임 콘텐츠 업데이트 필요 | Addressables 필수 |

### Resources.Load 사용 (현재)

```csharp
// 위치: Assets/Resources/
var config = Resources.Load<GameConfig>("GameConfig");
var prefab = Resources.Load<GameObject>("Prefabs/Player");
```

### Addressables 도입 시

향후 도입 시 `Docs/Technical/AddressablesGuide.md` 문서 작성 예정.

---

## 공통 유틸리티 패턴

### WaitForSeconds 캐싱

```csharp
// ❌ 매 프레임 new WaitForSeconds 할당 (메모리 낭비)
private void SomeCoroutine()
{
    while (true)
    {
        yield return new WaitForSeconds(1f);  // GC 유발
    }
}

// ✅ 정적 캐시 사용
private static readonly WaitForSeconds WaitOne = new(1f);

private void SomeCoroutine()
{
    while (true)
    {
        yield return WaitOne;  // 재사용
    }
}
```

### Vector Extensions

```csharp
namespace CurrentProject.Utils.Extensions
{
    public static class VectorExtensions
    {
        /// <summary>
        /// 벡터의 크기를 제곱한 값. sqrt 연산 제거로 성능 향상.
        /// </summary>
        public static float SqrMagnitude(this Vector2 vector) =>
            vector.x * vector.x + vector.y * vector.y;

        /// <summary>
        /// 벡터를 정규화하되 영벡터인 경우 zero 반환.
        /// </summary>
        public static Vector2 SafeNormalize(this Vector2 vector)
        {
            float magnitude = vector.magnitude;
            return magnitude > 0.001f ? vector / magnitude : Vector2.zero;
        }
    }
}
```

### Component Extensions

```csharp
namespace CurrentProject.Utils.Extensions
{
    public static class ComponentExtensions
    {
        /// <summary>
        /// parent 또는 ancestor에서 컴포넌트 검색 (없으면 null).
        /// </summary>
        public static T TryGetComponentInParent<T>(this GameObject go) where T : Component
        {
            return go.GetComponentInParent<T>();
        }

        /// <summary>
        /// 자신을 포함해 자식에서 컴포넌트 검색.
        /// </summary>
        public static T GetOrAddComponent<T>(this GameObject go) where T : Component
        {
            return go.TryGetComponent<T>(out var component) ? component : go.AddComponent<T>();
        }
    }
}
```

---

## 참조

- [UnityAssetStructure.md](./UnityAssetStructure.md) — 폴더 구조, Scripts/ 레이아웃
- [SceneArchitecture.md](./SceneArchitecture.md) — 씬 구조, 데이터 공유
- [AsmdefGuide.md](./AsmdefGuide.md) — 어셈블리 정의, 의존성
- [CLAUDE.md](../../CLAUDE.md) — 프로젝트 전체 지침

---

## 문서 이력

| 버전 | 날짜 | 변경사항 |
|------|------|---------|
| 1.3 | 2026-02-27 | GameEvent 이벤트 패턴 예시를 실제 구현(UnityAction 구독 방식)으로 갱신 |
| 1.2 | 2026-02-27 | 문서 일관성 검토 반영: Private 메서드·상수 네이밍 표 PascalCase 통일, ServiceLocator 코드 예시 실제 구현 기준으로 갱신 |
| 1.1 | 2026-02-26 | Private 필드 명명 규칙 통일 (_fieldName), 리소스 로딩 전략 섹션 추가, 공통 유틸리티 패턴 섹션 추가 |
| 1.0 | 2026-02-26 | 초기 작성 |

