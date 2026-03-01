# New Input System 가이드

**버전:** 1.1
**최종 업데이트:** 2026-02-27

---

## 개요

이 문서는 Unity 6 (2D URP) 프로젝트의 **New Input System** (v1.18.0) 통합 방식을 정의합니다.
InputReader ScriptableObject 패턴을 사용하여 느슨한 결합과 테스트 용이성을 확보합니다.

---

## 아키텍처 개요

### 핵심 컴포넌트

```
Input System (Package)
    ↓
PlayerInput (MonoBehaviour)
    ↓
InputReader SO (Config)
    ↓
IInputReader (Interface) ← MonoBehaviour/Systems에서 구독
```

### 특징

- **느슨한 결합**: 입력 데이터 구독자가 PlayerInput과 독립적
- **ScriptableObject 기반**: 런타임 설정 변경 가능
- **이벤트 기반**: Action/UnityEvent 패턴 활용
- **테스트 가능**: Mock InputReader로 유닛 테스트 작성 가능

---

## IInputReader 인터페이스

```csharp
// Assets/_Project/Scripts/Input/IInputReader.cs
namespace CurrentProject.Input
{
    using System;
    using UnityEngine;

    /// <summary>
    /// 입력 시스템 인터페이스.
    /// MonoBehaviour, 게임 시스템에서 이를 구독합니다.
    /// </summary>
    public interface IInputReader
    {
        // ===== Movement Events =====
        event Action<Vector2> OnMoveInput;
        event Action OnJumpPressed;
        event Action OnJumpReleased;

        // ===== Attack Events =====
        event Action OnAttackPressed;
        event Action OnAttackReleased;

        // ===== Menu Events =====
        event Action OnPausePressed;
        event Action OnInteractPressed;

        // ===== Properties =====
        Vector2 MoveInput { get; }
        bool IsMoving { get; }
    }
}
```

---

## InputReader ScriptableObject 구현

```csharp
// Assets/_Project/Scripts/Input/InputReader.cs
using System;
using UnityEngine;
using UnityEngine.InputSystem;
using CurrentProject.Core;

namespace CurrentProject.Input
{
    /// <summary>
    /// New Input System 입력을 이벤트로 변환하는 ScriptableObject.
    /// Resources에서 로드하여 Initialize 후 ServiceLocator에 IInputReader로 등록합니다.
    /// </summary>
    [CreateAssetMenu(fileName = "InputReader", menuName = "Input/Input Reader")]
    public class InputReader : ScriptableObject, IInputReader
    {
        [SerializeField] private InputActionAsset _inputActionAsset;

        private InputActionMap _playerMap;
        private InputAction _moveAction;
        private InputAction _jumpAction;
        private InputAction _attackAction;
        private InputAction _pauseAction;
        private InputAction _interactAction;
        private Vector2 _moveInput;

        public event Action<Vector2> OnMoveInput;
        public event Action OnJumpPressed;
        public event Action OnJumpReleased;
        public event Action OnAttackPressed;
        public event Action OnAttackReleased;
        public event Action OnPausePressed;
        public event Action OnInteractPressed;

        public Vector2 MoveInput => _moveInput;
        public bool IsMoving => _moveInput.sqrMagnitude > 0.0001f;

        public void Initialize()
        {
            if (_inputActionAsset == null)
            {
                GameLogger.Error("InputReader", "InputActionAsset not assigned.");
                return;
            }

            _playerMap = _inputActionAsset.FindActionMap("Player");
            if (_playerMap == null)
            {
                GameLogger.Error("InputReader", "'Player' action map not found.");
                return;
            }

            _moveAction = _playerMap.FindAction("Move");
            _jumpAction = _playerMap.FindAction("Jump");
            _attackAction = _playerMap.FindAction("Attack");
            _pauseAction = _playerMap.FindAction("Pause");
            _interactAction = _playerMap.FindAction("Interact");

            SubscribeToInputActions();
            _playerMap.Enable();
            GameLogger.Log("InputReader", "Input system initialized.");
        }

        private void SubscribeToInputActions()
        {
            if (_moveAction != null)
            {
                _moveAction.performed += OnMove;
                _moveAction.canceled += OnMove;
            }
            if (_jumpAction != null)
            {
                _jumpAction.started += OnJumpStarted;
                _jumpAction.canceled += OnJumpCanceled;
            }
            if (_attackAction != null)
            {
                _attackAction.started += OnAttackStarted;
                _attackAction.canceled += OnAttackCanceled;
            }
            if (_pauseAction != null)
                _pauseAction.started += OnPauseStarted;
            if (_interactAction != null)
                _interactAction.started += OnInteractStarted;
        }

        private void UnsubscribeFromInputActions()
        {
            if (_moveAction != null)
            {
                _moveAction.performed -= OnMove;
                _moveAction.canceled -= OnMove;
            }
            if (_jumpAction != null)
            {
                _jumpAction.started -= OnJumpStarted;
                _jumpAction.canceled -= OnJumpCanceled;
            }
            if (_attackAction != null)
            {
                _attackAction.started -= OnAttackStarted;
                _attackAction.canceled -= OnAttackCanceled;
            }
            if (_pauseAction != null)
                _pauseAction.started -= OnPauseStarted;
            if (_interactAction != null)
                _interactAction.started -= OnInteractStarted;
        }

        private void OnMove(InputAction.CallbackContext context)
        {
            _moveInput = context.ReadValue<Vector2>();
            OnMoveInput?.Invoke(_moveInput);
        }

        private void OnJumpStarted(InputAction.CallbackContext _) => OnJumpPressed?.Invoke();
        private void OnJumpCanceled(InputAction.CallbackContext _) => OnJumpReleased?.Invoke();
        private void OnAttackStarted(InputAction.CallbackContext _) => OnAttackPressed?.Invoke();
        private void OnAttackCanceled(InputAction.CallbackContext _) => OnAttackReleased?.Invoke();
        private void OnPauseStarted(InputAction.CallbackContext _) => OnPausePressed?.Invoke();
        private void OnInteractStarted(InputAction.CallbackContext _) => OnInteractPressed?.Invoke();

        public void Cleanup()
        {
            UnsubscribeFromInputActions();
            if (_playerMap != null)
                _playerMap.Disable();
            GameLogger.Log("InputReader", "Input system cleaned up.");
        }

        public void EnableInput() => _playerMap?.Enable();
        public void DisableInput() => _playerMap?.Disable();
    }
}
```

---

## Boot 씬에서 ServiceLocator 등록

```csharp
private void RegisterServices()
{
    var inputReader = Resources.Load<InputReader>("Input/InputReader");
    if (inputReader != null)
    {
        inputReader.Initialize();
        ServiceLocator.Register<IInputReader>(inputReader);
        Debug.Log("[Bootstrapper] InputReader registered");
    }
}
```

---

## 게임 씬에서 사용

```csharp
private void Start()
{
    _inputReader = ServiceLocator.Get<IInputReader>();

    if (_inputReader != null)
    {
        _inputReader.OnMoveInput += OnMoveInput;
        _inputReader.OnJumpPressed += OnJumpPressed;
    }
}

private void OnMoveInput(Vector2 input)
{
    _moveInput = input;
}

private void OnJumpPressed()
{
    _rb.velocity = new Vector2(_rb.velocity.x, 10f);
}
```

---

## Input Actions 설정

### 생성 방법

1. **Assets/_Project/Resources/Input/** 폴더 생성
2. **우클릭 → Create → Input Actions**
3. 파일명: **PlayerInputActions.inputactions**

### 구성 예시

```
PlayerInputActions
├── Player (Action Map)
│   ├── Move (Value | Vector2)
│   ├── Jump (Button)
│   ├── Attack (Button)
│   ├── Pause (Button)
│   └── Interact (Button)
└── UI (Action Map)
    ├── Navigate (Value | Vector2)
    └── Submit (Button)
```

---

## 테스트 방법

### Mock InputReader 구현

```csharp
public class MockInputReader : IInputReader
{
    public event Action<Vector2> OnMoveInput;
    public event Action OnJumpPressed;
    public event Action OnJumpReleased;
    public event Action OnAttackPressed;
    public event Action OnAttackReleased;
    public event Action OnPausePressed;
    public event Action OnInteractPressed;

    public Vector2 MoveInput { get; private set; }
    public bool IsMoving => MoveInput.magnitude > 0.01f;

    public void SimulateMoveInput(Vector2 input)
    {
        MoveInput = input;
        OnMoveInput?.Invoke(input);
    }

    public void SimulateJumpPress()
    {
        OnJumpPressed?.Invoke();
    }
}
```

---

## 주의사항

| 항목 | 설명 |
|------|------|
| **Enable/Disable 순서** | 씬 로드 후 PlayerInput 초기화 전에 InputReader가 준비되어야 함 |
| **메모리 누수** | OnDisable에서 반드시 이벤트 구독 해제 |
| **액션 맵 다중 활성화** | 동시에 여러 액션 맵 활성화 시 충돌 가능 |

---

## 참조

- [CodingStandards.md](./CodingStandards.md) — 이벤트 패턴, 인터페이스
- [SceneArchitecture.md](./SceneArchitecture.md) — Boot 씬, ServiceLocator
- [CoreSystemsGuide.md](./CoreSystemsGuide.md) — ServiceLocator 구현

---

## 문서 이력

| 버전 | 날짜 | 변경사항 |
|------|------|---------|
| 1.1 | 2026-02-27 | 문서 일관성 검토 반영: InputReader 예시(named 메서드 구독, sqrMagnitude, UnsubscribeFromInputActions, GameLogger) |
| 1.0 | 2026-02-26 | 초기 작성 |
