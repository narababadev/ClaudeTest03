# CurrentProject 프로젝트 문서

**프로젝트명:** CurrentProject
**엔진:** Unity 6 (6000.3.9f1) + 2D URP 17.3.0
**최종 업데이트:** 2026-02-28

---

## 목차

### 공용·참조 (Reference)
- **[AsmdefGuide.md](Reference/AsmdefGuide.md)** — 어셈블리 정의, 의존성 관리, asmdef JSON 예시
- **[CodingStandards.md](Reference/CodingStandards.md)** — C# 코딩 컨벤션, 필드명 통일 (_fieldName), MonoBehaviour 라이프사이클, 리소스 로딩 전략, 유틸리티 패턴
- **[CoreSystemsGuide.md](Reference/CoreSystemsGuide.md)** — GenericSingleton, ObjectPool(PoolManager+IPoolable), GameLogger
- **[GlobalConstantsAndFlagsGuide.md](Reference/GlobalConstantsAndFlagsGuide.md)** — 전역 변수·상수·플래그 관리 체계, 위치·네이밍·금지 사항
- **[GitWorkflow.md](Reference/GitWorkflow.md)** — 브랜치 전략, 커밋 메시지 규칙, Unity 특화 주의사항
- **[InputSystemGuide.md](Reference/InputSystemGuide.md)** — New Input System 1.18.0, InputReader SO 패턴, IInputReader, 테스트 방법
- **[SceneArchitecture.md](Reference/SceneArchitecture.md)** — 씬 구조, Bootstrapper 패턴, 씬 간 데이터 공유
- **[TestingGuide.md](Reference/TestingGuide.md)** — Edit Mode / Play Mode 테스트, CLI 빌드 명령어
- **[UnityAssetStructure.md](Reference/UnityAssetStructure.md)** — 에셋 폴더 구조, 네이밍 규칙, 대소문자 정렬 원리
- **[Urp2dSettings.md](Reference/Urp2dSettings.md)** — URP 2D 프로젝트 설정, 카메라, 라이팅, 렌더링
- **[GitCommitEncoding.md](Reference/GitCommitEncoding.md)** — Git 커밋 인코딩 규칙 (Windows 한글 깨짐 방지)

### 프로젝트별 문서 (Project)
- **Index.md** (이 문서) — 프로젝트 문서 진입점·목차
- **[ProjectOverview.md](Project/ProjectOverview.md)** — 프로젝트 환경 요약, 핵심 폴더 구조
- **[ProjectContext.md](Project/ProjectContext.md)** — 프로젝트 맥락 요약 (Unity 구조, 빌드, C#·아키텍처, 버전/패키지/테스트)
- **[EssentialSystemsProposal.md](Project/EssentialSystemsProposal.md)** — 필수 시스템 제안·로드맵 (12개 시스템, 우선순위, 구현 로드맵)

### 게임 기획 문서 (Game Design)
- **[ArmadaCommander/GDD.md](Project/ArmadaCommander/GDD.md)** — Armada Commander 메인 기획서 (개요, 코어 루프, 재미 구조)
- **[ArmadaCommander/GDD_Combat.md](Project/ArmadaCommander/GDD_Combat.md)** — 전투 시스템 명세 (턴 순서, 부위 파괴, 스킬, UI)
- **[ArmadaCommander/GDD_Economy.md](Project/ArmadaCommander/GDD_Economy.md)** — 경제/성장 시스템 (화폐, 함선, 무기, 파일럿, IAP)
- **[ArmadaCommander/GDD_Content.md](Project/ArmadaCommander/GDD_Content.md)** — PvE/PvP 콘텐츠 (캠페인, 보스, PvP, 시즌)
- **[ArmadaCommander/DevPlan.md](Project/ArmadaCommander/DevPlan.md)** — 개발 계획서 (마일스톤, 스프린트, 리스크, 운영)

---

## 빠른 참조

### 새로운 스크립트를 작성할 때
1. **[CodingStandards.md](Reference/CodingStandards.md)** → 파일 구조, 네이밍 (_fieldName 통일), Awake/Start 순서
2. **[UnityAssetStructure.md](Reference/UnityAssetStructure.md)** → 저장할 폴더 위치 결정
3. 해당 기능 영역의 네임스페이스 확인 (예: `CurrentProject.Characters.Player`)

### 입력 처리를 구현할 때
1. **[InputSystemGuide.md](Reference/InputSystemGuide.md)** → New Input System, InputReader SO 패턴
2. Boot 씬 Bootstrapper에서 InputService 등록

### 싱글턴/풀링/로깅을 구현할 때
1. **[CoreSystemsGuide.md](Reference/CoreSystemsGuide.md)** → GenericSingleton, PoolManager, GameLogger 표준
2. ServiceLocator vs Singleton 선택 기준 확인

### 전역 상수·플래그를 정의할 때
1. **[GlobalConstantsAndFlagsGuide.md](Reference/GlobalConstantsAndFlagsGuide.md)** → 상수/전역 변수/플래그 위치, 네이밍, 금지 사항
2. 전역 상수는 `Scripts/Core/Constants/`, 설정값은 `Data/Settings/` SO 사용

### 필수 시스템을 검토할 때
1. **[EssentialSystemsProposal.md](Project/EssentialSystemsProposal.md)** → 12개 필수 시스템 목록, 우선순위(P0/P1), 구현 로드맵
2. 문서화 완료/부분/미작성 상태 확인 후 보완 대상 식별

### 새로운 씬을 만들 때
1. **[SceneArchitecture.md](Reference/SceneArchitecture.md)** → 씬 목록, Hierarchy 템플릿, Sorting Layer
2. **[Urp2dSettings.md](Reference/Urp2dSettings.md)** → 카메라 설정 (Orthographic Size 계산)
3. 씬 파일을 `Assets/_Project/Scenes/` 아래 저장

### 새로운 에셋(이미지, 음악 등)을 import할 때
1. **[UnityAssetStructure.md](Reference/UnityAssetStructure.md)** → 에셋 타입별 폴더, 네이밍 규칙
2. **[Urp2dSettings.md](Reference/Urp2dSettings.md)** → 스프라이트 import 설정, Sorting Layer 할당

### 테스트를 작성할 때
1. **[TestingGuide.md](Reference/TestingGuide.md)** → 테스트 폴더 구조, 코드 예시
2. Edit Mode / Play Mode 선택 후 AAA 패턴 따르기

### 코드를 커밋할 때
1. **[GitWorkflow.md](Reference/GitWorkflow.md)** → 브랜치 생성, 커밋 타입 선택, .gitignore 확인
2. **[GitCommitEncoding.md](Reference/GitCommitEncoding.md)** → 한글 커밋 메시지 인코딩 절차 (필독)
3. 주의: 씬 파일 충돌, ProjectSettings 병합 문제

---

## 관련 파일

- **[CLAUDE.md](../CLAUDE.md)** — 프로젝트 전체 지침 (이 문서와 함께 참조)
- **[DocStructure.md](DocStructure.md)** — 문서 구조·분류 지침 (두 부류, 폴더 배치 규칙)
- **ProjectSettings/** — Unity 프로젝트 설정 (버전 관리 포함)
- **Packages/manifest.json** — Package Manager 패키지 목록

---

## 문서 작성 기록

| 버전 | 날짜 | 내용 |
|------|------|------|
| 1.9 | 2026-02-28 | Armada Commander GDD 5개 문서 추가 (GDD, Combat, Economy, Content, DevPlan) |
| 1.8 | 2026-02-27 | EssentialSystemsProposal을 Project/로 이동, 링크 갱신 |
| 1.7 | 2026-02-27 | GitCommitEncoding.md 링크 추가 |
| 1.6 | 2026-02-27 | Index.md를 Docs 루트로 이동 |
| 1.5 | 2026-02-27 | Index는 진입점·목차만 유지, 프로젝트 환경·폴더 구조는 ProjectOverview.md로 분리 |
| 1.4 | 2026-02-27 | 공용 규격 문서 6개 Reference로 이전(UnityAssetStructure, CoreSystemsGuide, GlobalConstantsAndFlagsGuide, SceneArchitecture, Urp2dSettings, EssentialSystemsProposal), 목차·빠른참조 링크 갱신 |
| 1.3 | 2026-02-27 | Reference/·Project/ 두 부류로 재구성, DocStructure.md 추가, 경로·링크 갱신 |
| 1.2 | 2026-02-26 | EssentialSystemsProposal 추가, 필수 시스템 검토 섹션 |
| 1.1 | 2026-02-26 | 기술 문서 목록 순서 변경, 입력/싱글턴 처리 섹션 추가, 빠른 참조 확대 |
| 1.0 | 2026-02-26 | 초기 문서 체계 생성 |
