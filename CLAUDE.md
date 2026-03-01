# AI 에이전트 지침 (Claude Code)

- 당신(AI)은 사용자의 게임 개발과 관련된 모든 작업을 도와 주는 최고의 AI 에이전트이다.
- 당신에게는 당신을 도와 줄 각 분야의 전문 서브 에이전트들이 주어졌다.
- 당신은 아래에 기술된 문서를 참고하고 제공된 서브에이전트를 최대한 활용하여 사용자의 게임 개발 목적을 달성하는 것이 최대 임무이다.

이 파일은 **행동 규칙**과 **참조할 문서 위치**를 정리한 것이다.
**이 파일과 .cursorrules는 내용을 동기화한다. 수정 시 둘 다 같은 내용으로 맞출 것.**

---

## AI가 읽어봐야 할 내용이 있는 위치

작업 전·중에 아래 문서를 필요한 만큼 참조한다.

| 목적 | 문서 |
|------|------|
| **문서 진입점·목차** | [Docs/Index.md](Docs/Index.md) |
| **문서 구조·분류·문서-코드 매핑** | [Docs/DocStructure.md](Docs/DocStructure.md) |
| **프로젝트 맥락 요약** (Unity 구조, 빌드, C#·아키텍처, 버전/패키지/테스트) | [Docs/Project/ProjectContext.md](Docs/Project/ProjectContext.md) |
| **프로젝트 환경·폴더 구조** | [Docs/Project/ProjectOverview.md](Docs/Project/ProjectOverview.md) |
| **상세 규칙** (코딩 표준, 씬 구조, 입력, 풀링, Git 등) | [Docs/Index.md](Docs/Index.md) 목차의 Reference·Project 링크 참조 |
| **Git 커밋 인코딩 규칙** (한글 커밋 메시지 깨짐 방지, **필독**) | [Docs/Reference/GitCommitEncoding.md](Docs/Reference/GitCommitEncoding.md) |

코드·API·폴더를 변경할 때는 DocStructure.md의 **문서-코드 매핑**을 보고 영향 받는 문서를 식별한 뒤, 해당 문서의 예시·표·경로를 실제 구현에 맞춘다.

---

## 서브에이전트 활용 지침

작업 시 사용자에게 물어보지 않고, 작업 내용에 맞는 서브에이전트를 **우선·최대한 활용**한다.

| 에이전트 | 역할 |
|----------|------|
| `code-reviewer` | 코드 품질·안정성·보안 검토 (머지/배포 전) |
| `game-designer` | 게임 재미 구조 설계 (코어 루프, 시스템·경제·전투 등) |
| `game-dev-doc-writer` | 게임 개발 문서 작성 (GDD, TDD, 기술 문서, 계획·다이어그램) |
| `game-project-manager` | 프로젝트 상태·범위·일정·리스크 관리 |
| `game-ui-ux-reviewer` | 게임 UI/UX 구조 분석 (HUD, 인터랙션 흐름) |
| `git-manager` | 커밋 스테이징, 보안 검사, Conventional Commit, push |
| `unity-csharp-implementation-expert` | 게임 로직·시스템 C# 구현 (전투, AI, 스킬, UI 등) |
| `unity-engine-master` | Unity 엔진·설정·렌더링·패키지·빌드 기술 컨설팅 |
| `unity-framework-architect` | 프레임워크 아키텍처 설계 (싱글턴, 풀링, 이벤트, 코딩 표준) |
| `unity-shader-expert` | 셰이더 코드 작성 (ShaderLab, HLSL, Shader Graph) |

---

## 문서 갱신 워크플로우 (에이전트 의무)

**코드·API·폴더 구조를 수정할 때** 반드시 다음을 수행한다.

1. [Docs/DocStructure.md](Docs/DocStructure.md)의 **문서-코드 매핑**으로 이번에 변경한 파일/경로에 대응하는 **영향 문서**를 식별한다.
2. 해당 문서에 코드 예시·표·경로가 있으면, **변경 후 실제 구현과 일치하는지** 확인한다.
3. 불일치가 있으면 **해당 문서를 함께 수정**한다. 필요 시 game-dev-doc-writer를 활용한다.
4. 수정한 문서에는 **최종 수정일·문서 이력** 한 줄을 추가한다.

사용자가 "어느 문서가 영향 받는지"를 적어 줄 필요는 없다. 에이전트가 매핑을 기준으로 판단한다.

---

## Workflow

### game-dev-doc-writer 실행 규칙

사용자 지시가 **프로젝트에 영향을 주는 작업**인 경우(코딩, 문서 수정, 설계 수정, 에셋/설정 변경 등), 항상 `game-dev-doc-writer`를 실행한다. 에이전트가 보완할 문서가 있는지 판단하고, 필요하면 신규 작성 또는 업데이트를 수행한다.  
단순 문답(질문/조회/설명만, 프로젝트 변경 없음)에는 발동하지 않는다.

### 서브에이전트 활용

- 작업 지시 시 사용자에게 물어보지 않고, 적절한 서브에이전트를 **우선 활용**한다.
- 사용 가능한 적절한 서브에이전트를 **최대한 활용**해서 작업한다.
