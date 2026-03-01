# Unity 게임 개발 필수 시스템 제안

**버전:** 1.1  
**최종 업데이트:** 2026-02-27  
**최종 업데이트:** 2026-02-27
**이동 이력:** Reference/ → Project/ (이 프로젝트 전용 로드맵으로 재분류)

---

## 개요

이 문서는 Unity 게임 개발에 공통적으로 사용되는 필수 시스템 항목을 정의합니다. 각 시스템별로 목적, 주요 기능, 재사용성, 구현 우선순위, 기존 문서와의 관계를 정리합니다.

### 시스템 의존성 개요

```mermaid
flowchart TB
    subgraph core [핵심 인프라]
        ServiceLocator
        GameLogger
        GenericSingleton
    end

    subgraph p0 [P0 필수]
        InputSystem
        AudioSystem
        EventSystem
        SceneManager
        PoolManager
    end

    subgraph p1 [P1 보완]
        SaveSystem
        ResourceLoader
        Localization
        Utils
    end

    ServiceLocator --> InputSystem
    ServiceLocator --> AudioSystem
    ServiceLocator --> SaveSystem
    GenericSingleton --> PoolManager
    SceneManager --> ResourceLoader
    SaveSystem -.->|"선택"| Localization
```

---

## 시스템 요약표

| 시스템 | 구현 우선순위 | 기존 문서화 | 참조 문서 |
|--------|--------------|-------------|-----------|
| 싱글톤/매니저 | P0 | ✅ 완료 | CoreSystemsGuide.md |
| 오브젝트 풀링 | P0 | ✅ 완료 | CoreSystemsGuide.md |
| 로깅 | P0 | ✅ 완료 | CoreSystemsGuide.md |
| 입력 시스템 | P0 | ✅ 완료 | InputSystemGuide.md |
| 오디오 | P0 | ✅ 완료 | AudioService, IAudioService 구현 완료 |
| 이벤트 시스템 | P0 | ✅ 완료 | GameEvent, IntEventChannel 등 구현 완료 |
| 저장/로드 | P1 | ❌ 미작성 | — |
| 리소스 로딩 | P1 | ⚠️ 부분 | SceneArchitecture.md (Resources.Load) |
| 로컬라이제이션 | P1 | ❌ 미작성 | — |
| 공통 유틸리티 | P1 | ⚠️ 부분 | UnityAssetStructure.md (폴더 구조) |
| 씬 관리 | P0 | ✅ 완료 | SceneArchitecture.md |
| ServiceLocator | P0 | ✅ 완료 | SceneArchitecture.md |

---

## 1. 싱글톤/매니저

### 1.1 개요

| 항목 | 내용 |
|------|------|
| **목적** | 게임 전역 또는 씬 로컬에서 단일 인스턴스로 접근 가능한 매니저 제공 |
| **책임** | 인스턴스 보장, DontDestroyOnLoad 관리, 중복 생성 방지 |

### 1.2 주요 기능

- **GenericSingleton&lt;T&gt;**: 씬 로컬 매니저용 (씬 언로드 시 자동 정리)
- **ServiceLocator**: 게임 전역 서비스용 (Boot 씬부터 유지, DontDestroyOnLoad)
- 선택 기준: 게임 전체 라이프사이클 → ServiceLocator / 씬 단위 → GenericSingleton

### 1.3 프로젝트 간 재사용 가능성

| 항목 | 평가 |
|------|------|
| **재사용성** | 매우 높음 — 패턴 자체가 프로젝트 독립적 |
| **의존성** | GameLogger (정적 클래스) |
| **패키지** | 없음 (순수 C#) |

### 1.4 구현 우선순위

**P0** — 모든 프로젝트의 기반 인프라

### 1.5 기존 문서와의 관계

| 상태 | 문서 | 섹션 |
|------|------|------|
| ✅ **문서화 완료** | [CoreSystemsGuide.md](../Reference/CoreSystemsGuide.md) | §1 싱글턴 패턴 |
| ✅ **문서화 완료** | [SceneArchitecture.md](../Reference/SceneArchitecture.md) | ServiceLocator 구현 |

---

## 2. 오브젝트 풀링

### 2.1 개요

| 항목 | 내용 |
|------|------|
| **목적** | 반복 생성/제거되는 오브젝트의 GC 부담 감소 및 스폰 성능 향상 |
| **책임** | 프리팹별 풀 관리, Get/Return API, IPoolable 라이프사이클 호출 |

### 2.2 주요 기능

- **IPoolable**: OnSpawned / OnDespawned 콜백
- **PoolManager**: Get, Return, Prewarm, ClearPool, ClearAllPools
- Unity 6 `ObjectPool&lt;T&gt;` API 래핑
- OnDisable 자동 반환 패턴 지원

### 2.3 프로젝트 간 재사용 가능성

| 항목 | 평가 |
|------|------|
| **재사용성** | 매우 높음 — 적, 투사체, 파티클 등 공통 패턴 |
| **의존성** | GenericSingleton, GameLogger |
| **패키지** | UnityEngine.Pool (Unity 6 내장) |

### 2.4 구현 우선순위

**P0** — 적/투사체가 있는 대부분의 게임에 필수

### 2.5 기존 문서와의 관계

| 상태 | 문서 | 섹션 |
|------|------|------|
| ✅ **문서화 완료** | [CoreSystemsGuide.md](../Reference/CoreSystemsGuide.md) | §2 오브젝트 풀링 |

---

## 3. 로깅

### 3.1 개요

| 항목 | 내용 |
|------|------|
| **목적** | 빌드 설정 기반 조건부 로그, Release 빌드에서 불필요한 로그 제거 |
| **책임** | Log/Warning/Error/Assert/Exception API, 태그 기반 분류 |

### 3.2 주요 기능

- **GameLogger**: 정적 클래스, `[Conditional("DEVELOPMENT_BUILD")]` 적용
- Log, Warning → Development Build에서만 출력
- Error, Exception → 모든 빌드에서 출력 (치명적 오류용)
- Assert → 조건 검증
- 태그 네이밍 규칙 (예: `Module:ClassName`)

### 3.3 프로젝트 간 재사용 가능성

| 항목 | 평가 |
|------|------|
| **재사용성** | 매우 높음 — 모든 프로젝트 공통 |
| **의존성** | 없음 |
| **패키지** | 없음 |

### 3.4 구현 우선순위

**P0** — 디버깅 및 운영 추적의 기반

### 3.5 기존 문서와의 관계

| 상태 | 문서 | 섹션 |
|------|------|------|
| ✅ **문서화 완료** | [CoreSystemsGuide.md](../Reference/CoreSystemsGuide.md) | §3 로그/디버그 표준 |

---

## 4. 입력 시스템

### 4.1 개요

| 항목 | 내용 |
|------|------|
| **목적** | New Input System과 게임 로직의 느슨한 결합, 테스트 용이성 확보 |
| **책임** | 입력 이벤트 변환, IInputReader 인터페이스 제공, ServiceLocator 등록 |

### 4.2 주요 기능

- **IInputReader**: OnMoveInput, OnJumpPressed, OnAttackPressed 등 이벤트
- **InputReader**: ScriptableObject, InputActionAsset 바인딩
- Initialize / Cleanup / EnableInput / DisableInput
- Mock InputReader로 유닛 테스트 지원

### 4.3 프로젝트 간 재사용 가능성

| 항목 | 평가 |
|------|------|
| **재사용성** | 높음 — 인터페이스 확장으로 프로젝트별 커스터마이즈 |
| **의존성** | ServiceLocator |
| **패키지** | Input System (com.unity.inputsystem) |

### 4.4 구현 우선순위

**P0** — 플레이어 입력이 있는 모든 게임에 필수

### 4.5 기존 문서와의 관계

| 상태 | 문서 | 섹션 |
|------|------|------|
| ✅ **문서화 완료** | [InputSystemGuide.md](../Reference/InputSystemGuide.md) | 전체 |

---

## 5. 오디오 시스템

### 5.1 개요

| 항목 | 내용 |
|------|------|
| **목적** | BGM/SFX 재생, 볼륨 제어, Audio Mixer 연동의 일관된 API 제공 |
| **책임** | 오디오 클립 재생, 채널별 볼륨, 일시정지/재개, 페이드 인/아웃 |

### 5.2 주요 기능

- **AudioManager / IAudioService**: PlayBGM, PlaySFX, StopBGM, SetMasterVolume
- Audio Mixer 그룹 참조 (Master, BGM, SFX, UI)
- 오디오 풀링 (효과음 동시 재생 제한)
- DontDestroyOnLoad로 씬 전환 시 유지

### 5.3 프로젝트 간 재사용 가능성

| 항목 | 평가 |
|------|------|
| **재사용성** | 매우 높음 — 거의 모든 게임에 필요 |
| **의존성** | ServiceLocator |
| **패키지** | 없음 (Unity Audio 기본) |

### 5.4 구현 우선순위

**P0** — 게임 경험의 기본 요소

### 5.5 기존 문서와의 관계

| 상태 | 문서 | 섹션 |
|------|------|------|
| ✅ **구현·문서화 완료** | 프로젝트 코드 | AudioService.cs, IAudioService.cs 구현 완료. Bootstrapper에서 ServiceLocator 등록. |
| ⚠️ **선택 문서화** | — | Mixer 설정, 채널별 볼륨 상세는 필요 시 별도 가이드 추가 |

---

## 6. 이벤트 시스템

### 6.1 개요

| 항목 | 내용 |
|------|------|
| **목적** | 시스템 간 느슨한 결합, ScriptableObject 기반 이벤트 채널 |
| **책임** | 이벤트 발행/구독, 씬 간 데이터 전달, 순환 참조 방지 |

### 6.2 주요 기능

- **GameEvent SO**: Raise(), Subscribe(UnityAction), Unsubscribe
- **VoidEventChannel**, **IntEventChannel** 등 제네릭 이벤트 채널
- IntVariableSO / FloatVariableSO 등 변수형 SO (OnValueChanged)
- MonoBehaviour 간 직접 참조 대신 이벤트로 소통

### 6.3 프로젝트 간 재사용 가능성

| 항목 | 평가 |
|------|------|
| **재사용성** | 매우 높음 — 아키텍처 패턴의 핵심 |
| **의존성** | 없음 (ScriptableObject) |
| **패키지** | 없음 |

### 6.4 구현 우선순위

**P0** — 확장 가능한 아키텍처의 기반

### 6.5 기존 문서와의 관계

| 상태 | 문서 | 섹션 |
|------|------|------|
| ✅ **구현·문서화 완료** | 프로젝트 코드·SceneArchitecture | GameEvent.cs, IntEventChannel.cs 등 구현 완료. IntVariableSO 등 [SceneArchitecture.md](../Reference/SceneArchitecture.md) 참조. |
| ⚠️ **선택** | — | 이벤트 채널 패턴·구독/해제 규칙 상세는 필요 시 별도 가이드 추가 |

---

## 7. 저장/로드 시스템

### 7.1 개요

| 항목 | 내용 |
|------|------|
| **목적** | 게임 진행 상태, 설정값, 유저 데이터의 영구 저장 및 복원 |
| **책임** | 직렬화/역직렬화, 저장 경로 관리, 암호화(선택), 버전 호환 |

### 7.2 주요 기능

- **SaveManager / ISaveService**: Save(slot), Load(slot), Delete(slot)
- JSON 또는 Binary 직렬화
- `Application.persistentDataPath` 기반 저장 경로
- SaveData 스키마 버전 관리
- 자동 저장 / 수동 저장 옵션

### 7.3 프로젝트 간 재사용 가능성

| 항목 | 평가 |
|------|------|
| **재사용성** | 높음 — 인터페이스와 저장 포맷만 프로젝트별 정의 |
| **의존성** | ServiceLocator (선택) |
| **패키지** | 없음 (Newtonsoft.Json 선택 시) |

### 7.4 구현 우선순위

**P1** — 진행형 게임, 설정 저장이 필요한 경우

### 7.5 기존 문서와의 관계

| 상태 | 문서 | 섹션 |
|------|------|------|
| ❌ **미작성** | — | SaveManager, SaveData 구조, 직렬화 전략 |

---

## 8. 리소스 로딩

### 8.1 개요

| 항목 | 내용 |
|------|------|
| **목적** | 에셋 동적 로드, 메모리 사용 최적화, 씬 로드 분산 |
| **책임** | Resources.Load, Addressables, 에셋 번들 관리 |

### 8.2 주요 기능

- **ResourceLoader**: 동기/비동기 로드 래퍼
- **Resources 폴더**: Bootstrapper용 초기 에셋 (InputReader, GameConfig)
- **Addressables**: 대규모 에셋, 씬 분할 로드
- 로딩 진행률 노출 (LoadSceneAsync 연동)

### 8.3 프로젝트 간 재사용 가능성

| 항목 | 평가 |
|------|------|
| **재사용성** | 높음 — Addressables는 프로젝트별 그룹 설정 필요 |
| **의존성** | SceneLoader, GameLogger |
| **패키지** | Addressables (선택) |

### 8.4 구현 우선순위

**P1** — 대용량 에셋, 다국어 리소스, DLC가 있는 경우

### 8.5 기존 문서와의 관계

| 상태 | 문서 | 섹션 |
|------|------|------|
| ⚠️ **부분 문서화** | [SceneArchitecture.md](../Reference/SceneArchitecture.md) | Bootstrapper에서 Resources.Load |
| ❌ **미작성** | — | ResourceLoader 유틸, Addressables 가이드 |

---

## 9. 로컬라이제이션

### 9.1 개요

| 항목 | 내용 |
|------|------|
| **목적** | 다국어 지원, UI 텍스트 및 에셋 교체 |
| **책임** | 로케일 전환, 문자열 테이블 조회, 폰트/스프라이트 교체 |

### 9.2 주요 기능

- **LocalizationManager**: SetLocale(localeCode), GetString(key)
- **LocalizationTable SO**: key → { ko, en, ja, ... } 매핑
- TextMeshPro / uGUI 연동
- Unity Localization Package (com.unity.localization) 활용

### 9.3 프로젝트 간 재사용 가능성

| 항목 | 평가 |
|------|------|
| **재사용성** | 높음 — 테이블 구조만 프로젝트별 정의 |
| **의존성** | 저장/로드 (선택, 로케일 저장) |
| **패키지** | Localization Package (권장) |

### 9.4 구현 우선순위

**P1** — 다국어 출시가 필요한 경우

### 9.5 기존 문서와의 관계

| 상태 | 문서 | 섹션 |
|------|------|------|
| ❌ **미작성** | — | LocalizationManager, LocalizationTable, Unity Localization 연동 |

---

## 10. 공통 유틸리티

### 10.1 개요

| 항목 | 내용 |
|------|------|
| **목적** | 반복 사용되는 확장 메서드, 헬퍼 함수의 중앙 관리 |
| **책임** | Vector/Transform/Component 확장, 수학/타이머 헬퍼 |

### 10.2 주요 기능

- **VectorExtensions**: Clamp, RandomInRange, Distance2D
- **ComponentExtensions**: GetOrAddComponent, FindInChildren
- **MathHelper**: Remap, LerpUnclamped, EaseInOut
- **TimerHelper**: 코루틴 기반 딜레이, 카운트다운

### 10.3 프로젝트 간 재사용 가능성

| 항목 | 평가 |
|------|------|
| **재사용성** | 매우 높음 — 순수 유틸리티 |
| **의존성** | 없음 |
| **패키지** | 없음 |

### 10.4 구현 우선순위

**P1** — 개발 효율 향상, 점진적 확장

### 10.5 기존 문서와의 관계

| 상태 | 문서 | 섹션 |
|------|------|------|
| ⚠️ **부분 문서화** | [UnityAssetStructure.md](../Reference/UnityAssetStructure.md) | Scripts/Utils/ 폴더 구조 |
| ❌ **미작성** | — | 확장 메서드/헬퍼 API 상세, 사용 예시 |

---

## 11. 씬 관리

### 11.1 개요

| 항목 | 내용 |
|------|------|
| **목적** | Single/Additive 씬 로드, 비동기 로딩, 씬 전환 흐름 관리 |
| **책임** | SceneLoader API, 로딩 화면 연동, 씬 간 데이터 전달 |

### 11.2 주요 기능

- **SceneLoader**: LoadScene, LoadSceneAsync, UnloadScene
- Boot → Main → Game + UI_HUD 로드 순서
- LoadSceneMode.Single / Additive

### 11.3 프로젝트 간 재사용 가능성

| 항목 | 평가 |
|------|------|
| **재사용성** | 높음 — 씬 구성은 프로젝트별 |
| **의존성** | UnityEngine.SceneManagement |
| **패키지** | 없음 |

### 11.4 구현 우선순위

**P0** — 멀티 씬 구조의 기반

### 11.5 기존 문서와의 관계

| 상태 | 문서 | 섹션 |
|------|------|------|
| ✅ **문서화 완료** | [SceneArchitecture.md](../Reference/SceneArchitecture.md) | 씬 목록, SceneLoader 구현 |

---

## 12. ServiceLocator

### 12.1 개요

| 항목 | 내용 |
|------|------|
| **목적** | 게임 전역 서비스의 등록/조회, DontDestroyOnLoad 관리 |
| **책임** | Register, Get, Contains, Clear |

### 12.2 주요 기능

- **ServiceLocator**: 정적 클래스, Dictionary&lt;Type, object&gt;
- Bootstrapper에서 서비스 등록
- IService 인터페이스 (Initialize, Cleanup)

### 12.3 프로젝트 간 재사용 가능성

| 항목 | 평가 |
|------|------|
| **재사용성** | 매우 높음 — DI 패턴의 경량 대안 |
| **의존성** | 없음 |
| **패키지** | 없음 |

### 12.4 구현 우선순위

**P0** — Boot 씬 아키텍처의 핵심

### 12.5 기존 문서와의 관계

| 상태 | 문서 | 섹션 |
|------|------|------|
| ✅ **문서화 완료** | [SceneArchitecture.md](../Reference/SceneArchitecture.md) | ServiceLocator 구현, Bootstrapper |
| ✅ **문서화 완료** | [CoreSystemsGuide.md](../Reference/CoreSystemsGuide.md) | 싱글턴 vs ServiceLocator 선택 기준 |

---

## 구현 로드맵 제안

### Phase 0 (이미 완료)

- 싱글톤/매니저, 오브젝트 풀링, 로깅, 입력 시스템, 씬 관리, ServiceLocator

### Phase 1 (완료)

- ~~오디오 시스템 상세 문서화 및 구현~~ → ✅ AudioService.cs, IAudioService.cs 구현 완료
- ~~이벤트 시스템 (GameEvent SO, 이벤트 채널) 문서화 및 구현~~ → ✅ GameEvent.cs, IntEventChannel.cs 등 구현 완료

### Phase 2 (P1)

- 저장/로드 시스템
- 리소스 로딩 (ResourceLoader, Addressables)
- 공통 유틸리티 확장 및 문서화

### Phase 3 (P1, 필요 시)

- 로컬라이제이션

---

## 참조 문서

| 문서 | 용도 |
|------|------|
| [CoreSystemsGuide.md](../Reference/CoreSystemsGuide.md) | 싱글턴, 풀링, 로깅 |
| [InputSystemGuide.md](../Reference/InputSystemGuide.md) | New Input System |
| [SceneArchitecture.md](../Reference/SceneArchitecture.md) | Boot 씬, ServiceLocator, SceneLoader |
| [UnityAssetStructure.md](../Reference/UnityAssetStructure.md) | 폴더 구조, Utils |
| [CodingStandards.md](../Reference/CodingStandards.md) | MonoBehaviour, 이벤트 패턴 |

---

## 문서 이력

| 버전 | 날짜 | 변경사항 |
|------|------|---------|
| 1.2 | 2026-02-27 | Phase 1 로드맵 항목을 완료 상태로 갱신 (오디오·이벤트 구현 완료 명시) |
| 1.1 | 2026-02-27 | 문서 일관성 검토 반영: 오디오·이벤트 시스템 구현 완료(✅)로 표기 갱신 |
| 1.0 | 2026-02-26 | 초기 작성 — 필수 시스템 제안 |
