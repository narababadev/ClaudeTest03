# CurrentProject 프로젝트 개요

**프로젝트명:** CurrentProject  
**엔진:** Unity 6 (6000.3.9f1) + 2D URP 17.3.0  
**최종 업데이트:** 2026-02-27

이 문서는 이 프로젝트의 기술 환경·폴더 구조 등 **프로젝트별 기술 정보**를 정리합니다. 문서 진입점·목차는 **[Index.md](../Index.md)** 를 참조하세요.

---

## 프로젝트 환경 요약

| 항목 | 값 |
|------|-----|
| **Unity 버전** | 6000.3.9f1 |
| **렌더링 파이프라인** | URP 17.3.0 (2D) |
| **Input System** | 1.18.0 |
| **비동기 처리** | Coroutine (UniTask 미설치) |
| **주요 패키지** | 2D Animation, Tilemap, Aseprite, Test Framework |
| **대상 플랫폼** | Windows (StandaloneWindows64) |
| **물리 엔진** | 2D Physics |
| **카메라 모드** | Orthographic |

---

## 핵심 폴더 구조

```
Assets/
├── _Project/              ← 프로젝트 에셋 (대소문자 정렬)
│   ├── Art/
│   ├── Audio/
│   ├── Data/
│   ├── Prefabs/
│   ├── Scenes/
│   └── Scripts/
├── Scenes/                ← SampleScene (기본)
├── Settings/              ← URP 설정
└── Tests/                 ← Edit Mode / Play Mode 테스트
```

상세한 폴더 구조·네이밍 규칙은 **[UnityAssetStructure.md](../Reference/UnityAssetStructure.md)** 를 참조하세요.
