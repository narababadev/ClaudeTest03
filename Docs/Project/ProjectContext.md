# 프로젝트 맥락 (Unity·빌드·컨벤션 요약)

**최종 업데이트:** 2026-02-27

이 문서는 AI·개발자가 이 프로젝트를 다룰 때 참고하는 Unity 구조, 빌드, C#·아키텍처 요약입니다. 상세 규칙은 [Docs/Index.md](../Index.md) 목차의 Reference 문서를 참조하세요.

---

## Unity Project Structure

Unity Asset 폴더 구조는 프로젝트·컨벤션에 따라 자주 바뀌므로, **문서 루트 아래 해당 전용 문서를 참조**하세요. (문서 구조·경로는 [Docs/DocStructure.md](../DocStructure.md) 참조)

그 외 고정적인 항목:
- `Packages/` — Package Manager 패키지 (manifest.json)
- `ProjectSettings/` — Unity 프로젝트 설정 (버전 관리 포함)
- `UserSettings/` — 로컬 사용자 설정 (버전 관리 제외)

---

## 커맨드라인 빌드

```bash
# Unity 에디터 경로 (Windows 기본 설치)
UNITY="/c/Program Files/Unity/Hub/Editor/<version>/Editor/Unity.exe"

# 배치 모드 빌드 (Windows Standalone)
"$UNITY" -batchmode -quit -projectPath "$(pwd)" \
  -buildTarget StandaloneWindows64 \
  -executeMethod BuildScript.BuildGame \
  -logFile build.log

# 테스트 실행 (Edit Mode)
"$UNITY" -batchmode -quit -projectPath "$(pwd)" \
  -runTests -testPlatform EditMode \
  -testResults results.xml -logFile test.log

# 테스트 실행 (Play Mode)
"$UNITY" -batchmode -quit -projectPath "$(pwd)" \
  -runTests -testPlatform PlayMode \
  -testResults results.xml -logFile test.log
```

---

## C# / Unity 코딩 컨벤션

- **네임스페이스**: 프로젝트명 또는 기능별로 구성 (예: `ProjectName.Combat`)
- **MonoBehaviour**: `Awake` → `OnEnable` → `Start` 순서로 초기화, `Update` 계열은 최소화
- **SerializeField**: `public` 대신 `[SerializeField] private` 선호
- **이벤트**: UnityEvent 또는 C# Action/Func 사용, 직접 참조 최소화
- **ScriptableObject**: 설정값, 공유 데이터, 게임 이벤트 채널에 활용
- **비동기**: Coroutine 또는 UniTask(설치된 경우) 사용, async/await는 UniTask 병행 필요

상세: [Reference/CodingStandards.md](../Reference/CodingStandards.md)

---

## 아키텍처 패턴

### 씬 구조
- 씬 간 데이터 공유는 ScriptableObject 또는 싱글턴 GameManager로 처리
- Additive Scene Loading으로 UI / 게임플레이 씬 분리 가능

### 의존성 관리
- 직접 참조(GetComponent, Find) 대신 인스펙터 주입 또는 ServiceLocator 패턴 선호
- 외부 DI 프레임워크 사용 시: Zenject/VContainer 등 확인 후 기존 방식 유지

### 성능
- `Update()`에서 `GetComponent`, `Find`, LINQ, GC 유발 코드 금지
- 오브젝트 풀링(Object Pooling)은 반복 생성/제거 오브젝트에 적용
- `[SerializeField]` 캐싱: `Awake`에서 컴포넌트 참조 캐싱

상세: [Reference/SceneArchitecture.md](../Reference/SceneArchitecture.md), [Reference/CoreSystemsGuide.md](../Reference/CoreSystemsGuide.md)

---

## 버전 관리 주의사항

`.gitignore`에 반드시 포함해야 할 항목:
```
/[Ll]ibrary/
/[Tt]emp/
/[Oo]bj/
/[Bb]uild/
/[Bb]uilds/
/[Ll]ogs/
/[Uu]ser[Ss]ettings/
*.csproj
*.sln
```

`ProjectSettings/` 폴더는 버전 관리에 포함해야 팀 설정이 공유됨.

상세: [Reference/GitWorkflow.md](../Reference/GitWorkflow.md)

---

## 패키지 관리

- `Packages/manifest.json` 에서 패키지 버전 확인
- Package Manager 패키지 추가: `manifest.json` 직접 편집 또는 Unity 에디터 사용
- 자주 쓰이는 패키지: TextMeshPro, Cinemachine, Input System, Addressables, UniTask

---

## 테스트

- **Edit Mode 테스트**: `Assets/Tests/EditMode/` — 순수 C# 로직, MonoBehaviour 불필요
- **Play Mode 테스트**: `Assets/Tests/PlayMode/` — 씬 로딩, 코루틴, 물리 포함
- 테스트 어셈블리는 `.asmdef` 파일로 분리 관리

상세: [Reference/TestingGuide.md](../Reference/TestingGuide.md)
