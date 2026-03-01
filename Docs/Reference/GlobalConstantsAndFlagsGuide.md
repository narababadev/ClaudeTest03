# 전역 변수·상수·플래그 관리 가이드

**버전:** 1.0  
**최종 업데이트:** 2026-02-26

---

## 개요

이 문서는 프로젝트 전역에서 사용하는 **상수(Constants)**, **전역 변수(런타임 공유 값)**, **플래그(Flags)** 를 어디에 두고 어떻게 쓰는지 정의합니다. 큰 프로젝트에서 여기저기 `public static` 을 막 만들지 않고, 한 곳에서 일관되게 관리하기 위한 체계입니다.

---

## 1. 상수 (Constants)

### 1.1 정의

컴파일 시점에 고정되는 값. 숫자, 문자열, 열거형 등 프로젝트 전역에서 참조하는 불변 값.

### 1.2 위치 및 형태

| 용도 | 위치 | 형태 | 예시 |
|------|------|------|------|
| **프로젝트 전역 상수** | `Scripts/Core/Constants/` | 정적 클래스 (`public static class` + `public const` / `static readonly`) | `GameConstants.cs`, `SceneNames.cs` |
| **모듈/클래스 내부 상수** | 해당 스크립트 내부 | `private const` | 한 클래스에서만 쓰는 값 |
| **설정값(에디터에서 수정)** | `Data/Settings/` | ScriptableObject 인스턴스 | [UnityAssetStructure](UnityAssetStructure.md) 참조 |

### 1.3 네이밍

- **전역 상수:** UPPER_SNAKE_CASE 또는 PascalCase (프로젝트에서 하나로 통일). 본 프로젝트는 **PascalCase** 권장 (예: `MaxHealth`, `DefaultMoveSpeed`). C# 관례상 `const` 필드는 PascalCase도 허용.
- **열거형(Enum):** PascalCase. Enum 값도 PascalCase.

### 1.4 금지

- 여러 스크립트에 흩어진 `public const` / `public static readonly` — 전역으로 쓸 상수는 `Scripts/Core/Constants/` 아래 정적 클래스에 모을 것.

### 1.5 예시

```csharp
// Assets/_Project/Scripts/Core/Constants/GameConstants.cs
namespace CurrentProject.Core.Constants
{
    /// <summary>
    /// 게임 전역 상수. 프로젝트 공통 숫자/문자열을 여기에 모읍니다.
    /// </summary>
    public static class GameConstants
    {
        // 씬 이름 (Build Settings 순서와 일치)
        public const string SceneBoot = "Boot";
        public const string SceneMain = "Main";
        public const string SceneGame = "Game";

        // 기본값 (설정 SO가 없을 때 폴백)
        public const float DefaultMoveSpeed = 5f;
        public const int DefaultMaxHealth = 100;
    }
}
```

---

## 2. 전역 변수 (런타임 공유 값)

### 2.1 정의

씬이나 모듈을 넘나들며 공유되는 **런타임에 바뀌는** 값. (상수와 구분: 상수는 불변, 전역 변수는 상태.)

### 2.2 허용되는 형태

| 형태 | 위치 | 용도 |
|------|------|------|
| **ScriptableObject 변수** | `Data/` + SO 클래스 (예: `IntVariableSO`, `FloatVariableSO`) | 런타임 값 공유, Inspector 노출, 이벤트 연동 |
| **싱글턴/ServiceLocator 프로퍼티** | 해당 매니저 클래스 | 매니저가 소유한 상태 (예: `GameplayManager.CurrentScore`) |

### 2.3 금지

- **여기저기 `public static int/float/bool` 필드** — 사용 금지. 전역 상태는 ScriptableObject 또는 싱글턴/서비스 프로퍼티로만 관리.

### 2.4 참조

- 이벤트/변수형 SO: [EssentialSystemsProposal](EssentialSystemsProposal.md) §6 이벤트 시스템, SceneArchitecture의 IntVariableSO 등.
- 설정 SO: `Data/Settings/GameConfig.asset` — [SceneArchitecture](SceneArchitecture.md), [UnityAssetStructure](UnityAssetStructure.md).

---

## 3. 플래그 (Flags)

### 3.1 빌드 플래그 (Scripting Define Symbols)

- **용도:** 컴파일 조건 분기 (예: 개발 시에만 로그 출력).
- **관리:** Unity **Player Settings → Script Compilation → Scripting Define Symbols**.
- **예:** `DEVELOPMENT_BUILD` — [CoreSystemsGuide](CoreSystemsGuide.md) §3 GameLogger에서 사용.
- **규칙:** 새 빌드 플래그 추가 시 팀 합의 후 한 곳(문서 또는 에디터 스크립트)에 명시.

### 3.2 게임 내 플래그 (치트, 디버그 모드 등)

- **용도:** 런타임에 켜/끄는 기능 플래그.
- **위치:** ScriptableObject(BoolVariableSO 등) 또는 **정적 클래스** 한 곳 (예: `Scripts/Core/Constants/GameFlags.cs`).
- **금지:** 여러 스크립트에 흩어진 `public static bool` — 한 모듈에 모을 것.

### 3.3 예시

```csharp
// 게임 내 플래그를 정적 클래스로 둘 경우
namespace CurrentProject.Core.Constants
{
    /// <summary>
    /// 게임 내 전역 플래그 (치트, 디버그 모드 등). 런타임에 변경 가능.
    /// </summary>
    public static class GameFlags
    {
        public static bool DebugMode { get; set; }
        public static bool GodMode { get; set; }
    }
}
```

---

## 4. 설정값 (Settings)

- **위치:** `Assets/_Project/Data/Settings/` — ScriptableObject 인스턴스.
- **예:** `GameConfig.asset`, `InputSettings.asset`.
- **용도:** 에디터에서 수정 가능한 설정, Bootstrapper 등에서 로드.
- 상세: [UnityAssetStructure](UnityAssetStructure.md) Data/Settings.

---

## 5. 요약 표

| 구분 | 허용 위치/형태 | 금지 |
|------|----------------|------|
| **상수** | `Scripts/Core/Constants/` 정적 클래스, 클래스 내부 `private const` | 전역 상수를 여러 파일에 흩어서 정의 |
| **전역 변수(런타임)** | ScriptableObject 변수, 싱글턴/서비스 프로퍼티 | `public static` 필드 여기저기 생성 |
| **빌드 플래그** | Player Settings Scripting Define Symbols | 문서 없이 심볼만 추가 |
| **게임 플래그** | SO 또는 `Constants/GameFlags.cs` 등 한 곳 | 여러 스크립트에 흩어진 `public static bool` |
| **설정값** | `Data/Settings/` + SO | 코드 하드코딩 (설정으로 뺄 수 있는 값) |

---

## 6. 문서 이력

| 버전 | 날짜 | 변경사항 |
|------|------|----------|
| 1.0 | 2026-02-26 | 초기 작성 — 전역 변수·상수·플래그 관리 체계 정의 |
