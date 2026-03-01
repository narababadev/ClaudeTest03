# Assembly Definition (asmdef) 가이드

**버전:** 1.0
**최종 업데이트:** 2026-02-26

---

## 개요

Assembly Definition (`.asmdef`)은 Unity 프로젝트를 여러 컴파일 단위(어셈블리)로 분할합니다. 이를 통해:

- **컴파일 시간 단축** (변경된 어셈블리만 다시 컴파일)
- **의존성 명확화** (순환 참조 방지)
- **테스트 격리** (Edit Mode/Play Mode 테스트 독립화)
- **프로젝트 확장성** 향상

---

## Assembly 구조 및 의존성

### 의존성 다이어그램

```
[Assembly]  ←  의존 방향
  ↑
  └─── 아래 어셈블리 참조 가능 (의존성이 있음)

결과:
Core (기본)
 ↑
 ├─ Utils (Core 참조)
 ├─ Input (Core 참조)
 ├─ Audio (Core 참조)
 │
 ├─ Characters (Core, Utils, Input 참조)
 ├─ Combat (Core, Utils 참조)
 └─ UI (Core, Utils 참조)

테스트 (모든 어셈블리 참조)
 ├─ EditMode Tests
 └─ PlayMode Tests
```

### 의존성 규칙

1. **Core** ← 의존성 없음 (기본 시스템)
2. **Utils** ← Core만 참조
3. **Input** ← Core, Utils 참조
4. **Audio** ← Core, Utils 참조
5. **Characters** ← Core, Utils, Input 참조
6. **Combat** ← Core, Utils 참조
7. **UI** ← Core, Utils 참조
8. **Tests** ← 모든 어셈블리 참조 가능

### 순환 참조 금지

```csharp
// ❌ 금지: Combat이 Characters 참조, Characters가 Combat 참조
// Combat
public class DamageCalculator
{
    public void Damage(Character character, float damage) { }
}

// Characters
public class Character
{
    public void TakeDamage(DamageCalculator calc) { }  // 순환!
}

// ✅ 올바른 방법: Interface 사용
// Core
public interface IDamageable { void TakeDamage(float damage); }

// Combat
public class DamageCalculator
{
    public void Damage(IDamageable target, float damage) { }
}

// Characters
public class Character : IDamageable
{
    public void TakeDamage(float damage) { }
}
```

---

## asmdef 파일 생성 및 위치

### 생성 위치 및 순서

각 폴더 최상단에 `.asmdef` 파일 생성:

```
Assets/
├── _Project/
│   └── Scripts/
│       ├── Core.asmdef                   ← 1번
│       ├── Core/ (폴더)
│       │
│       ├── Utils.asmdef                  ← 2번
│       ├── Utils/ (폴더)
│       │
│       ├── Input.asmdef                  ← 3번
│       ├── Input/ (폴더)
│       │
│       ├── Audio.asmdef                  ← 4번
│       ├── Audio/ (폴더)
│       │
│       ├── Characters.asmdef             ← 5번
│       ├── Characters/ (폴더)
│       │
│       ├── Combat.asmdef                 ← 6번
│       ├── Combat/ (폴더)
│       │
│       ├── UI.asmdef                     ← 7번
│       ├── UI/ (폴더)
│       │
│       └── ScriptableObjects/ (폴더)    ← asmdef 불필요 (공유 정의)
│
└── Tests/
    ├── EditMode.asmdef
    ├── EditMode/ (폴더)
    ├── PlayMode.asmdef
    └── PlayMode/ (폴더)
```

### 생성 방법

1. 폴더 우클릭 → **Create** → **Assembly Definition**
2. 파일명: `FolderName.asmdef`
3. Inspector에서 설정 (아래 예시 참조)

---

## asmdef JSON 전체 예시

### 1. Core.asmdef

```json
{
    "name": "CurrentProject.Core",
    "rootNamespace": "CurrentProject.Core",
    "references": [],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "precompiledReferences": [],
    "autoReferenced": true,
    "defineConstraints": [],
    "versionDefines": [],
    "noEngineReferences": false
}
```

### 2. Utils.asmdef

```json
{
    "name": "CurrentProject.Utils",
    "rootNamespace": "CurrentProject.Utils",
    "references": [
        "GUID:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "precompiledReferences": [],
    "autoReferenced": true,
    "defineConstraints": [],
    "versionDefines": [],
    "noEngineReferences": false
}
```

여기서 `GUID:xxxx`는 Core.asmdef의 GUID입니다. (아래 GUID 찾기 방법 참조)

### 3. Input.asmdef

```json
{
    "name": "CurrentProject.Input",
    "rootNamespace": "CurrentProject.Input",
    "references": [
        "GUID:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
        "GUID:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "precompiledReferences": [],
    "autoReferenced": true,
    "defineConstraints": [],
    "versionDefines": [],
    "noEngineReferences": false
}
```

Core, Utils GUID 포함.

### 4. Audio.asmdef

```json
{
    "name": "CurrentProject.Audio",
    "rootNamespace": "CurrentProject.Audio",
    "references": [
        "GUID:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
        "GUID:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "precompiledReferences": [],
    "autoReferenced": true,
    "defineConstraints": [],
    "versionDefines": [],
    "noEngineReferences": false
}
```

Core, Utils GUID 포함.

### 5. Characters.asmdef

```json
{
    "name": "CurrentProject.Characters",
    "rootNamespace": "CurrentProject.Characters",
    "references": [
        "GUID:core_guid",
        "GUID:utils_guid",
        "GUID:input_guid"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "precompiledReferences": [],
    "autoReferenced": true,
    "defineConstraints": [],
    "versionDefines": [],
    "noEngineReferences": false
}
```

Core, Utils, Input GUID 포함.

### 6. Combat.asmdef

```json
{
    "name": "CurrentProject.Combat",
    "rootNamespace": "CurrentProject.Combat",
    "references": [
        "GUID:core_guid",
        "GUID:utils_guid"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "precompiledReferences": [],
    "autoReferenced": true,
    "defineConstraints": [],
    "versionDefines": [],
    "noEngineReferences": false
}
```

Core, Utils GUID 포함.

### 7. UI.asmdef

```json
{
    "name": "CurrentProject.UI",
    "rootNamespace": "CurrentProject.UI",
    "references": [
        "GUID:core_guid",
        "GUID:utils_guid"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "precompiledReferences": [],
    "autoReferenced": true,
    "defineConstraints": [],
    "versionDefines": [],
    "noEngineReferences": false
}
```

Core, Utils GUID 포함.

### 8. EditMode.asmdef (테스트)

```json
{
    "name": "CurrentProject.Tests.EditMode",
    "rootNamespace": "CurrentProject.Tests.EditMode",
    "references": [
        "GUID:core_guid",
        "GUID:utils_guid",
        "GUID:input_guid",
        "GUID:audio_guid",
        "GUID:characters_guid",
        "GUID:combat_guid",
        "GUID:ui_guid",
        "GUID:000000000000000001000000000000000"
    ],
    "includePlatforms": [
        "Editor"
    ],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "precompiledReferences": [],
    "autoReferenced": false,
    "defineConstraints": [
        "UNITY_INCLUDE_TESTS"
    ],
    "versionDefines": [],
    "noEngineReferences": false
}
```

마지막 GUID (`000...`)는 Unity Test Framework.

### 9. PlayMode.asmdef (테스트)

```json
{
    "name": "CurrentProject.Tests.PlayMode",
    "rootNamespace": "CurrentProject.Tests.PlayMode",
    "references": [
        "GUID:core_guid",
        "GUID:utils_guid",
        "GUID:input_guid",
        "GUID:audio_guid",
        "GUID:characters_guid",
        "GUID:combat_guid",
        "GUID:ui_guid",
        "GUID:000000000000000001000000000000000"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "precompiledReferences": [],
    "autoReferenced": false,
    "defineConstraints": [
        "UNITY_INCLUDE_TESTS"
    ],
    "versionDefines": [],
    "noEngineReferences": false
}
```

---

## GUID 찾기 및 수동 수정

### Unity Inspector에서 GUID 확인

1. `.asmdef` 파일 선택
2. Inspector에서 **Copy Reference**
3. 결과: `GUID:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

### YAML 편집 방법

`.asmdef`를 텍스트 에디터로 열면 `guid` 필드 존재:

```json
"guid": "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"
```

### 자동 참조 추가 (Unity Inspector)

1. `.asmdef` 파일 선택
2. Inspector → **References** 섹션
3. **+** 버튼 클릭 → 다른 `.asmdef` 파일 드래그

---

## autoReferenced 필드 설명

| 값 | 동작 | 사용처 |
|-----|------|--------|
| `true` | 모든 스크립트에서 자동 참조 | Core, Utils, Input, Audio, Characters, Combat, UI (기본) |
| `false` | 명시적으로 참조한 asmdef만 사용 | 테스트 (Edit/PlayMode) |

### autoReferenced = false 예시

```csharp
// EditMode.asmdef에서 autoReferenced = false로 설정
// → EditMode.asmdef에서 다른 어셈블리 참조하려면 명시 필요

// EditMode.asmdef의 references에 "GUID:characters_guid" 추가 필수
```

---

## 의존성 설정 체크리스트

asmdef 구성 시 다음을 확인하세요:

- [ ] Core.asmdef — references: 비어있음
- [ ] Utils.asmdef — references: Core만
- [ ] Input.asmdef — references: Core, Utils
- [ ] Audio.asmdef — references: Core, Utils
- [ ] Characters.asmdef — references: Core, Utils, Input
- [ ] Combat.asmdef — references: Core, Utils
- [ ] UI.asmdef — references: Core, Utils
- [ ] EditMode.asmdef — references: 모든 게임 asmdef + Unity Test Framework
- [ ] PlayMode.asmdef — references: 모든 게임 asmdef + Unity Test Framework
- [ ] 순환 참조 없음 (A → B → A 패턴 없음)

---

## 순환 참조 감지

### 컴파일 에러 예시

```
error CS0006: Metadata file Assembly-CSharp' could not be found
```

또는 Inspector에서 asmdef 설정 불가능한 경우:

```
Assembly 'Characters' has circular dependency: Characters → Combat → Characters
```

### 해결 방법

1. **Interface 사용**: 두 어셈블리가 모두 필요한 타입을 Core에서 정의
2. **어셈블리 재구성**: 더 작은 단위로 분할
3. **ServiceLocator 패턴**: 느슨한 결합

---

## 성능 영향

### 컴파일 시간 비교

| 구성 | 컴파일 시간 | 특징 |
|------|----------|------|
| asmdef 없음 | 30-60초 | 모든 스크립트 한 번에 컴파일 |
| asmdef 7개 | 5-15초 | 변경된 어셈블리만 컴파일 |

### 메모리 영향

- 어셈블리 증가 시 메모리 약간 증가
- 2D URP 프로젝트는 영향 미미

---

## 참조

- [CodingStandards.md](./CodingStandards.md) — 네임스페이스, 폴더 구조
- [UnityAssetStructure.md](./UnityAssetStructure.md) — Scripts/ 레이아웃
- [TestingGuide.md](../Workflow/TestingGuide.md) — 테스트 어셈블리

---

## 문서 이력

| 버전 | 날짜 | 변경사항 |
|------|------|---------|
| 1.0 | 2026-02-26 | 초기 작성 |

