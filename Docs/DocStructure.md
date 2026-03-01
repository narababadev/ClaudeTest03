# 문서 구조 및 분류 지침

**최종 업데이트:** 2026-02-27 (EssentialSystemsProposal Project/로 이동, 매핑 보완)

---

## 두 부류 구분

문서는 다음 두 부류로 구분하여 관리합니다.

### 1. 공용·안정 (Reference)

- **의미:** 여러 프로젝트에 공용으로 적용되는, 잘 변하지 않는 규칙·설계·참조
- **예:** 코딩 표준, Git/테스트 워크플로우, 어셈블리 정의(asmdef) 가이드, 입력 시스템 패턴 등
- **변경 빈도:** 낮음. 새 프로젝트에 그대로 가져다 쓸 수 있는 내용

### 2. 프로젝트별·변동 (Project)

- **의미:** 이 프로젝트에 한정되고, 개발 진행에 따라 갱신되는 문서
- **예:** 에셋 폴더 구조, 씬 아키텍처, URP 설정, 필수 시스템 제안·로드맵 등
- **변경 빈도:** 높음. 이 프로젝트의 현재 상태·설계·일정을 반영

---

## 현재 폴더 구조

```
Docs/
├── DocStructure.md          ← 이 문서 (문서 구조·분류 지침)
├── Index.md                 ← 프로젝트 문서 진입점·목차
├── Reference/               ← 공용·안정 (여러 프로젝트에 복사해 쓸 규격)
│   ├── AsmdefGuide.md
│   ├── CodingStandards.md
│   ├── CoreSystemsGuide.md
│   ├── GlobalConstantsAndFlagsGuide.md
│   ├── GitWorkflow.md
│   ├── InputSystemGuide.md
│   ├── SceneArchitecture.md
│   ├── TestingGuide.md
│   ├── UnityAssetStructure.md
│   ├── Urp2dSettings.md
│   └── GitCommitEncoding.md
└── Project/                      ← 프로젝트별·변동 (이 프로젝트만 해당)
    ├── ProjectOverview.md         ← 프로젝트 환경 요약, 핵심 폴더 구조
    ├── ProjectContext.md          ← 프로젝트 맥락 요약 (Unity·빌드·컨벤션)
    └── EssentialSystemsProposal.md ← 필수 시스템 제안·로드맵 (이 프로젝트 전용)
```

구조를 바꿀 때는 **이 문서만 수정**하면 됩니다.

---

## 문서 유형별 배치 규칙

| 문서 유형 | 배치 |
|-----------|------|
| 팀/회사 공통 규칙, 코딩 표준, 워크플로우(Git·테스트), 기술 참조(asmdef·입력 패턴 등) | Reference/ |
| 에셋 구조·씬 구조·URP 설정·코어 시스템 가이드 등 **공용 규격** (다른 프로젝트에 복사해 쓸 것) | Reference/ |
| **이 프로젝트 전용** 기획·로드맵·일정·스케줄·필수 시스템 제안 | Project/ |

- **공용 표준/규격** (여러 프로젝트에 그대로 복사해 쓸 내용) → Reference/
- **이 프로젝트만 해당** (스케줄, 해당 게임 기획 등) → Project/ (필요 시 Project 하위에 design/, technical/ 등 세부 폴더 사용 가능)

---

## 문서-코드 동기화

코드·API·폴더 구조를 바꾼 뒤에는 아래 매핑을 보고 **해당 문서의 예시·표·경로**가 실제 구현과 맞는지 확인하고, 필요 시 문서를 갱신하세요.

### 문서 ↔ 코드 경로 매핑 (코드 예시 기준)

| 문서 | 코드 예시 기준 경로 (Assets/_Project/Scripts/) |
|------|-----------------------------------------------|
| [CodingStandards.md](Reference/CodingStandards.md) | ServiceLocator: Core/ServiceLocator/ServiceLocator.cs. 그 외 예시는 프로젝트 컨벤션 반영용. |
| [SceneArchitecture.md](Reference/SceneArchitecture.md) | Core/Bootstrap/Bootstrapper.cs, Core/ServiceLocator/ServiceLocator.cs, Core/SceneManagement/SceneLoader.cs |
| [CoreSystemsGuide.md](Reference/CoreSystemsGuide.md) | Core/GenericSingleton.cs, Core/Pooling/PoolManager.cs, Core/GameLogger.cs |
| [InputSystemGuide.md](Reference/InputSystemGuide.md) | Input/InputReader.cs, Input/IInputReader.cs |
| [UnityAssetStructure.md](Reference/UnityAssetStructure.md) | Scripts/ 폴더 구조 전체 (Core, Input, Audio, ScriptableObjects 등) |
| [ProjectOverview.md](Project/ProjectOverview.md) | 프로젝트 환경(Unity 버전, 패키지), Assets/ 폴더 구조 요약 |
| [EssentialSystemsProposal.md](Project/EssentialSystemsProposal.md) | Audio/AudioService.cs, Audio/IAudioService.cs, ScriptableObjects/GameEvent.cs, ScriptableObjects/IntEventChannel.cs |

### 갱신 시 체크리스트

- [ ] 변경한 코드가 위 표의 "코드 예시 기준 경로"에 포함되는가?
- [ ] 해당 문서에 **코드 블록·API 시그니처·필드명**이 있다면 현재 소스와 일치하는가?
- [ ] **폴더/파일 경로**가 바뀌었다면 UnityAssetStructure.md, ProjectOverview.md를 확인했는가?
- [ ] 수정한 문서에 **최종 수정일·문서 이력** 한 줄을 추가했는가?

