# 테스트 가이드 (Edit Mode / Play Mode)

**버전:** 1.0
**최종 업데이트:** 2026-02-26

---

## 개요

이 문서는 Unity 6 Test Framework를 사용한 Edit Mode, Play Mode 테스트 작성 방법, CLI 빌드/테스트 명령어를 정의합니다.

---

## 테스트 폴더 구조

```
Assets/
└── Tests/
    ├── EditMode/
    │   ├── Core/
    │   │   ├── GameManagerTests.cs
    │   │   └── SceneLoaderTests.cs
    │   ├── Combat/
    │   │   ├── DamageCalculatorTests.cs
    │   │   └── StatsTests.cs
    │   ├── Utils/
    │   │   └── ExtensionTests.cs
    │   ├── EditMode.asmdef
    │   └── EditMode.asmdef.meta
    │
    └── PlayMode/
        ├── Characters/
        │   ├── PlayerMovementTests.cs
        │   └── CharacterAnimationTests.cs
        ├── Scenes/
        │   ├── GameSceneTests.cs
        │   └── TransitionTests.cs
        ├── PlayMode.asmdef
        └── PlayMode.asmdef.meta
```

---

## Edit Mode 테스트

### 특징

- MonoBehaviour 불필요 (순수 C# 로직)
- 빠른 실행 (물리 시뮬레이션 없음)
- 유틸 함수, 데이터 검증에 적합

### Edit Mode 테스트 예시 1: DamageCalculator

```csharp
// Assets/Tests/EditMode/Combat/DamageCalculatorTests.cs
using NUnit.Framework;
using CurrentProject.Combat.Damage;

namespace CurrentProject.Tests.EditMode.Combat
{
    public class DamageCalculatorTests
    {
        [Test]
        public void CalculateDamage_WithBaseDamageAndMultiplier_ReturnsCorrectValue()
        {
            // Arrange
            float baseDamage = 10f;
            float multiplier = 1.5f;

            // Act
            float result = DamageCalculator.CalculateDamage(baseDamage, multiplier);

            // Assert
            Assert.AreEqual(15f, result);
        }

        [Test]
        public void CalculateDamage_WithZeroDamage_ReturnsZero()
        {
            float result = DamageCalculator.CalculateDamage(0f, 2f);
            Assert.AreEqual(0f, result);
        }

        [Test]
        [TestCase(5f, 1f, 5f)]
        [TestCase(10f, 2f, 20f)]
        [TestCase(100f, 0.5f, 50f)]
        public void CalculateDamage_VariousCases_CalculatesCorrectly(float damage, float mult, float expected)
        {
            float result = DamageCalculator.CalculateDamage(damage, mult);
            Assert.AreEqual(expected, result);
        }

        [Test]
        public void CalculateDamage_NegativeDamage_ReturnsNegativeValue()
        {
            // 음수 데미지는 치유로 처리되어야 함
            float result = DamageCalculator.CalculateDamage(-10f, 1f);
            Assert.AreEqual(-10f, result);
        }
    }
}
```

### Edit Mode 테스트 예시 2: CharacterStats

```csharp
// Assets/Tests/EditMode/Combat/StatsTests.cs
using NUnit.Framework;
using CurrentProject.Combat.Stats;

namespace CurrentProject.Tests.EditMode.Combat
{
    public class CharacterStatsTests
    {
        private CharacterStats stats;

        [SetUp]
        public void Setup()
        {
            // 각 테스트 전 실행
            stats = new CharacterStats(100f, 10f, 5f);
        }

        [TearDown]
        public void Teardown()
        {
            // 각 테스트 후 정리
            stats = null;
        }

        [Test]
        public void CharacterStats_InitialHealth_EqualsMaxHealth()
        {
            Assert.AreEqual(100f, stats.CurrentHealth);
            Assert.AreEqual(100f, stats.MaxHealth);
        }

        [Test]
        public void TakeDamage_ReducesHealth()
        {
            stats.TakeDamage(20f);
            Assert.AreEqual(80f, stats.CurrentHealth);
        }

        [Test]
        public void TakeDamage_BelowZero_ClampsToZero()
        {
            stats.TakeDamage(150f);
            Assert.AreEqual(0f, stats.CurrentHealth);
        }

        [Test]
        public void Heal_IncreasesHealth()
        {
            stats.TakeDamage(30f);
            stats.Heal(20f);
            Assert.AreEqual(90f, stats.CurrentHealth);
        }

        [Test]
        public void Heal_AboveMaxHealth_ClampsToMax()
        {
            stats.TakeDamage(10f);
            stats.Heal(50f);
            Assert.AreEqual(100f, stats.CurrentHealth);
        }

        [Test]
        public void AddModifier_AffectsFinalStats()
        {
            stats.AddModifier(new StatModifier(5f, StatModifierType.Damage));
            Assert.AreEqual(15f, stats.Damage);  // 10 + 5
        }
    }
}
```

---

## Play Mode 테스트

### 특징

- MonoBehaviour, 씬 로딩 지원
- 물리 시뮬레이션 포함
- UI 상호작용, 애니메이션 테스트 가능

### Play Mode 테스트 예시 1: PlayerMovement

```csharp
// Assets/Tests/PlayMode/Characters/PlayerMovementTests.cs
using System.Collections;
using NUnit.Framework;
using UnityEngine;
using UnityEngine.TestTools;
using CurrentProject.Characters.Player;

namespace CurrentProject.Tests.PlayMode.Characters
{
    public class PlayerMovementTests
    {
        private GameObject playerPrefab;
        private GameObject playerInstance;
        private PlayerCharacter playerCharacter;
        private Rigidbody2D rb;

        [SetUp]
        public void Setup()
        {
            // PlayerCharacter 프리팹 로드
            playerPrefab = Resources.Load<GameObject>("Prefabs/PlayerCharacter");
            Assert.IsNotNull(playerPrefab, "PlayerCharacter prefab not found");

            playerInstance = Object.Instantiate(playerPrefab);
            playerCharacter = playerInstance.GetComponent<PlayerCharacter>();
            rb = playerInstance.GetComponent<Rigidbody2D>();

            Assert.IsNotNull(playerCharacter);
            Assert.IsNotNull(rb);
        }

        [TearDown]
        public void Teardown()
        {
            Object.Destroy(playerInstance);
        }

        [UnityTest]
        public IEnumerator PlayerMovement_MoveRight_UpdatesVelocity()
        {
            // Arrange
            Vector2 initialPosition = playerInstance.transform.position;

            // Act
            playerCharacter.Move(Vector2.right, duration: 0.5f);

            // 0.5초 대기
            yield return new WaitForSeconds(0.5f);

            // Assert
            Assert.Greater(playerInstance.transform.position.x, initialPosition.x,
                "Player should move to the right");
        }

        [UnityTest]
        public IEnumerator PlayerMovement_Jump_IncreasesYPosition()
        {
            yield return new WaitForSeconds(0.1f);  // 초기 상태 안정화

            float initialY = playerInstance.transform.position.y;

            playerCharacter.Jump(jumpForce: 10f);

            yield return new WaitForSeconds(0.1f);

            Assert.Greater(playerInstance.transform.position.y, initialY,
                "Player should jump upward");
        }

        [UnityTest]
        public IEnumerator PlayerMovement_MultipleCommands_ExecuteSequentially()
        {
            // 이동 → 점프 → 착지
            playerCharacter.Move(Vector2.right, 0.3f);
            yield return new WaitForSeconds(0.2f);

            playerCharacter.Jump(10f);
            yield return new WaitForSeconds(0.5f);

            // 착지 후 속도 확인
            Assert.LessOrEqual(rb.velocity.y, 0.1f, "Player should have landed");
        }
    }
}
```

### Play Mode 테스트 예시 2: 씬 로딩

```csharp
// Assets/Tests/PlayMode/Scenes/GameSceneTests.cs
using System.Collections;
using NUnit.Framework;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.TestTools;

namespace CurrentProject.Tests.PlayMode.Scenes
{
    public class GameSceneTests
    {
        [UnityTest]
        public IEnumerator GameScene_Load_HasRequiredSystems()
        {
            // Arrange & Act
            SceneManager.LoadScene("Game", LoadSceneMode.Single);
            yield return new WaitForSeconds(1f);

            // Assert
            Assert.IsNotNull(FindObjectOfType<GameManager>(), "GameManager should exist");
            Assert.IsNotNull(Camera.main, "Main Camera should exist");
        }

        [UnityTest]
        public IEnumerator GameScene_LoadHUDAdditively_BothSceneActive()
        {
            SceneManager.LoadScene("Game", LoadSceneMode.Single);
            yield return null;

            SceneManager.LoadScene("UI_HUD", LoadSceneMode.Additive);
            yield return new WaitForSeconds(0.5f);

            Scene gameScene = SceneManager.GetSceneByName("Game");
            Scene hudScene = SceneManager.GetSceneByName("UI_HUD");

            Assert.IsTrue(gameScene.isLoaded);
            Assert.IsTrue(hudScene.isLoaded);
        }

        [UnityTest]
        public IEnumerator GameScene_UnloadHUD_GameSceneRemains()
        {
            SceneManager.LoadScene("Game", LoadSceneMode.Single);
            SceneManager.LoadScene("UI_HUD", LoadSceneMode.Additive);
            yield return new WaitForSeconds(0.5f);

            SceneManager.UnloadSceneAsync("UI_HUD");
            yield return new WaitForSeconds(0.5f);

            Scene gameScene = SceneManager.GetSceneByName("Game");
            Scene hudScene = SceneManager.GetSceneByName("UI_HUD");

            Assert.IsTrue(gameScene.isLoaded);
            Assert.IsFalse(hudScene.isLoaded || hudScene.name == "");
        }
    }
}
```

---

## 테스트 작성 패턴 및 규칙

### AAA 패턴 (Arrange-Act-Assert)

```csharp
[Test]
public void SampleTest()
{
    // Arrange: 테스트 데이터 준비
    int inputValue = 10;
    int expected = 20;

    // Act: 테스트 함수 실행
    int result = Multiply(inputValue, 2);

    // Assert: 결과 검증
    Assert.AreEqual(expected, result);
}
```

### 격리 (Isolation)

```csharp
// 각 테스트는 독립적으로 실행되어야 함
[SetUp]
public void Setup()
{
    // 테스트별 고유 데이터 생성
    systemUnderTest = new MySystem();
}

[TearDown]
public void Teardown()
{
    // 테스트 후 리소스 정리
    Object.Destroy(systemUnderTest);
}
```

### 명명 규칙

```csharp
// [MethodName]_[Condition]_[ExpectedBehavior]
[Test]
public void TakeDamage_WithNegativeDamage_IncreasesHealth()
{
    // ...
}

[Test]
public void Jump_WhenGrounded_IncreasesVerticalVelocity()
{
    // ...
}
```

### Assert 종류

```csharp
// 기본 assertion
Assert.AreEqual(expected, actual);
Assert.AreNotEqual(notExpected, actual);
Assert.IsTrue(condition);
Assert.IsFalse(condition);
Assert.IsNull(nullObject);
Assert.IsNotNull(nonNullObject);

// 숫자 비교
Assert.Greater(actual, expected);
Assert.GreaterOrEqual(actual, expected);
Assert.Less(actual, expected);
Assert.LessOrEqual(actual, expected);

// 예외 테스트
Assert.Throws<ArgumentException>(() => MyMethod(invalidArg));
Assert.Throws<DivideByZeroException>(() => 1 / 0);
```

---

## Edit Mode / Play Mode 선택 기준

| 테스트 대상 | 권장 모드 | 이유 |
|-----------|---------|------|
| 순수 C# 함수 (계산, 유틸) | Edit Mode | 빠른 실행 |
| MonoBehaviour 라이프사이클 | Play Mode | 엔진 필요 |
| 물리 시뮬레이션 | Play Mode | 물리 엔진 필요 |
| 씬 로딩/전환 | Play Mode | 씬 매니저 필요 |
| 애니메이션 | Play Mode | 애니메이터 필요 |
| UI 상호작용 | Play Mode | EventSystem 필요 |
| 데이터 검증 | Edit Mode | 빠름 |
| 범위 유효성 (Clamp) | Edit Mode | 로직 테스트 |

---

## 테스트 실행

### Unity Editor에서

1. **Window → Testing → Test Runner** 열기
2. **Edit Mode / Play Mode** 탭 선택
3. 테스트 목록에서 선택 → **Run Selected** 클릭
4. 결과 확인

### CLI 명령어 (배치 모드)

#### Edit Mode 테스트

```bash
# Unity 경로 (Windows)
UNITY="/c/Program Files/Unity/Hub/Editor/6000.3.9f1/Editor/Unity.exe"

# Edit Mode 테스트 실행
"$UNITY" -batchmode -quit -projectPath "$(pwd)" \
  -runTests -testPlatform EditMode \
  -testResults "TestResults/editmode-results.xml" \
  -logFile "TestResults/editmode.log"

# 출력
# Running tests in EditMode...
# Test run completed
```

#### Play Mode 테스트

```bash
# Play Mode 테스트 실행
"$UNITY" -batchmode -quit -projectPath "$(pwd)" \
  -runTests -testPlatform PlayMode \
  -testResults "TestResults/playmode-results.xml" \
  -logFile "TestResults/playmode.log"
```

#### 특정 테스트 실행

```bash
# 특정 Assembly만 테스트
"$UNITY" -batchmode -quit -projectPath "$(pwd)" \
  -runTests -testPlatform EditMode \
  -testCategory "Combat" \
  -testResults "TestResults/combat-tests.xml"

# 특정 클래스만 테스트
"$UNITY" -batchmode -quit -projectPath "$(pwd)" \
  -runTests -testPlatform EditMode \
  -testFilter "DamageCalculatorTests" \
  -testResults "TestResults/damage-tests.xml"
```

---

## CI/CD 통합 (GitHub Actions 예시)

### .github/workflows/test.yml

```yaml
name: Unity Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - uses: game-ci/unity-test-runner@v4
        with:
          projectPath: ./
          testMode: EditMode

      - uses: game-ci/unity-test-runner@v4
        with:
          projectPath: ./
          testMode: PlayMode

      - uses: actions/upload-artifact@v3
        with:
          name: Test Results
          path: artifacts/
```

---

## 테스트 커버리지

### 권장 커버리지 목표

| 모듈 | 목표 | 우선순위 |
|------|------|---------|
| Combat / Damage | 80%+ | High |
| Stats / Health | 80%+ | High |
| Utils / Extensions | 70%+ | Medium |
| Characters / Input | 60%+ | Medium |
| UI / Display | 50%+ | Low |

### 커버리지 분석 (OpenCover)

```bash
# Unity 2023+에서 코드 커버리지 활성화
"$UNITY" -batchmode -quit -projectPath "$(pwd)" \
  -runTests -testPlatform EditMode \
  -enableCodeCoverage \
  -coverageResultsPath "coverage/"
```

---

## 테스트 디버깅

### Edit Mode 테스트 디버그

1. **Test Runner 창** → 테스트 선택
2. **Debug Selected** 클릭 (또는 우클릭 → Debug)
3. Visual Studio 또는 IDE에서 중단점 설정

### Play Mode 테스트 디버그

1. **Test Runner** → Play Mode
2. 테스트 선택 → **Run Selected**
3. Scene이 로드되고 테스트 실행
4. Console 탭에서 로그 확인

---

## 참조

- [CodingStandards.md](../Technical/CodingStandards.md) — 테스트 코드 네이밍
- [AsmdefGuide.md](../Technical/AsmdefGuide.md) — 테스트 어셈블리 설정
- [CLAUDE.md](../../CLAUDE.md) — 프로젝트 전체 지침
- [Unity Test Framework 문서](https://docs.unity3d.com/Packages/com.unity.test-framework@latest)

---

## 문서 이력

| 버전 | 날짜 | 변경사항 |
|------|------|---------|
| 1.0 | 2026-02-26 | 초기 작성 |

