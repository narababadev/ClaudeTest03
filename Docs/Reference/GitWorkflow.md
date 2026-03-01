# Git 워크플로우 및 버전 관리

**버전:** 1.0
**최종 업데이트:** 2026-02-26

---

## 개요

이 문서는 CurrentProject 프로젝트의 Git 브랜치 전략, 커밋 컨벤션, Unity 특화 주의사항을 정의합니다.

---

## .gitignore 구성

### 완전한 .gitignore 파일

프로젝트 루트에 생성하세요:

```gitignore
# ===== Unity 기본 =====
/[Ll]ibrary/
/[Tt]emp/
/[Oo]bj/
/[Bb]uild/
/[Bb]uilds/
/[Ll]ogs/
/[Uu]ser[Ss]ettings/

# ===== 컴파일 산출물 =====
*.csproj
*.sln
*.csproj.meta
*.sln.meta

# ===== IDE =====
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store
Thumbs.db

# ===== Visual Studio (선택) =====
.vs/
bin/
obj/
*.pdb
*.ilk
*.aps
*.ncb

# ===== Package Manager =====
/[Pp]ackages-[Pp]rojects/
npm-debug.log
yarn-error.log

# ===== 로컬 설정 (사용자별) =====
/[Uu]ser[Ss]ettings/
*.bak
*.backup

# ===== 빌드 산출물 =====
/[Dd]istribution/
/*.apk
/*.ipa
/*.exe
*.exe
*.app

# ===== Git LFS (선택) =====
# .git/info/attributes 설정 후 활성화
# *.psd filter=lfs diff=lfs merge=lfs -text
# *.unitypackage filter=lfs diff=lfs merge=lfs -text
```

### .gitignore 설명

| 항목 | 이유 |
|------|------|
| `/Library/`, `/Temp/`, `/Obj/`, `/Build/` | Unity 캐시 및 빌드 산출물 (용량 크고 재생성 가능) |
| `*.csproj`, `*.sln` | IDE 생성 파일 (Unity로 재생성 가능) |
| `/UserSettings/` | 개인 에디터 설정 (팀 설정과 충돌) |
| `.vs/`, `.vscode/` | IDE 캐시 (팀 공유 불필요) |
| `npm-debug.log`, `yarn-error.log` | 패키지 매니저 로그 |

### 버전 관리에 포함해야 할 항목

```
✓ Assets/
✓ Packages/manifest.json (패키지 목록)
✓ Packages/packages-lock.json
✓ ProjectSettings/
✓ Docs/
✓ .gitignore
✓ README.md
```

---

## 브랜치 전략 (Git Flow 변형)

### 브랜치 구조

```
main (릴리스 브랜치)
  ├─ v1.0.0 (태그)
  └─ v1.1.0 (태그)

develop (개발 메인 브랜치)
  ├─ feature/player-movement
  ├─ feature/enemy-ai
  ├─ feature/ui-menu
  ├─ fix/camera-follow
  ├─ fix/collision-bug
  └─ hotfix/crash-fix (main에서 분기)
```

### 브랜치 역할

| 브랜치 | 용도 | 보호 여부 |
|--------|------|---------|
| **main** | 릴리스 가능한 안정 버전 | Protected (PR 필수) |
| **develop** | 개발 메인 브랜치 (다음 릴리스 준비) | Protected (PR 필수) |
| **feature/*** | 새 기능 개발 | Protected 아님 |
| **fix/*** | 버그 수정 | Protected 아님 |
| **hotfix/*** | 긴급 버그 수정 (main → develop 역병합) | Protected 아님 |

---

## 커밋 메시지 컨벤션

### 형식

```
<type>(<scope>): <subject>

<body>

<footer>
```

### 예시

```
feat(combat): implement damage calculator

- Add DamageCalculator.cs with damage calculation logic
- Support armor and resistance multipliers
- Add unit tests for all calculation cases

Closes #123
```

### Type 목록

| Type | 설명 | 예시 |
|------|------|------|
| **feat** | 새로운 기능 | feat(player): add jump mechanic |
| **fix** | 버그 수정 | fix(camera): correct follow offset |
| **refactor** | 코드 리팩토링 (기능 변경 없음) | refactor(input): restructure input handler |
| **perf** | 성능 최적화 | perf(rendering): cache sprite renderers |
| **test** | 테스트 추가/수정 | test(combat): add damage calculator tests |
| **docs** | 문서 추가/수정 | docs(guide): update asset structure |
| **chore** | 빌드, 의존성 관리 | chore(deps): update uikit to 1.5.0 |
| **art** | 아트 에셋 추가/수정 | art(sprites): add player walk animation |
| **revert** | 이전 커밋 되돌리기 | revert: commit abc123def |

### Scope 예시

```
feat(player): ...              ← 플레이어 시스템
feat(characters): ...           ← 캐릭터 일반
feat(enemy): ...                ← 적 AI
feat(ui): ...                   ← UI
feat(combat): ...               ← 전투 시스템
feat(input): ...                ← 입력 처리
feat(audio): ...                ← 사운드
feat(core): ...                 ← 핵심 시스템
feat(animation): ...            ← 애니메이션
```

### 커밋 메시지 예시

```
feat(player): implement double jump mechanic

- Add DoubleJumpComponent.cs
- Integrate with PlayerCharacter physics
- Support variable jump height based on button hold time
- Add sound effect on second jump

Closes #45
Related-To: #40, #42

Co-Authored-By: TeamMember <email@example.com>
```

---

## Git 커맨드 및 워크플로우

### 1. 초기 clone

```bash
git clone https://github.com/your-org/current-project.git
cd current-project
git checkout develop
```

### 2. 새 기능 브랜치 생성

```bash
# develop에서 feature 브랜치 생성
git checkout develop
git pull origin develop
git checkout -b feature/player-movement

# 이제 develop과 동기화된 feature 브랜치에서 작업
```

### 3. 커밋

```bash
# 변경사항 확인
git status
git diff

# 스테이징 (특정 파일만)
git add Assets/_Project/Scripts/Characters/Player/PlayerMovement.cs
git add Docs/Technical/CodingStandards.md

# 커밋 (Type + Scope + Subject 준수)
git commit -m "feat(player): implement movement system

- Add PlayerMovement.cs with WASD input
- Support smooth acceleration/deceleration
- Add ground detection via Raycast

Related-To: #12"
```

### 4. Push 및 PR 생성

```bash
# 로컬 브랜치를 원격에 push
git push origin feature/player-movement

# 이후 GitHub 웹에서 PR 생성
# main / develop 둘 다 아닌 develop으로만 PR 생성!
```

### 5. PR 검토 및 Merge

```bash
# PR이 승인되면 develop에 merge
# GitHub 웹 인터페이스에서 "Squash and merge" 또는 "Create a merge commit"

# 로컬에서 cleanup
git checkout develop
git pull origin develop
git branch -d feature/player-movement
```

### 6. develop → main 릴리스

```bash
# 릴리스 준비
git checkout main
git pull origin main

# develop을 main에 merge
git merge --no-ff develop -m "Release v1.0.0"
git tag v1.0.0
git push origin main
git push origin v1.0.0

# develop도 업데이트
git checkout develop
git merge --no-ff main
git push origin develop
```

### 7. Hotfix (긴급 버그 수정)

```bash
# main에서 hotfix 브랜치 생성
git checkout main
git checkout -b hotfix/crash-fix

# 수정 후 커밋
git commit -m "fix(core): prevent NullReferenceException in GameManager"

# main에 merge
git checkout main
git merge --no-ff hotfix/crash-fix -m "Hotfix v1.0.1"
git tag v1.0.1
git push origin main

# develop에도 역병합
git checkout develop
git merge --no-ff hotfix/crash-fix
git push origin develop

# 로컬 cleanup
git branch -d hotfix/crash-fix
```

---

## Unity 특화 주의사항

### 씬 파일 충돌

씬 파일(`.unity`)은 텍스트 기반이므로 Git 병합 시 충돌 가능:

```bash
# 충돌 발생 시
# 1. 손상된 씬 파일 수동 수정 (권장하지 않음)
# OR
# 2. 한 쪽 선택 후 병합
git checkout --ours Assets/_Project/Scenes/Game.unity
git add Assets/_Project/Scenes/Game.unity
git commit -m "Resolve scene conflict by keeping ours"
```

### ProjectSettings 병합

`ProjectSettings/` 폴더의 YAML 파일들은 복잡한 구조:

```bash
# ProjectSettings 충돌 발생 시
# 1. 자신의 설정 유지 (권장)
git checkout --ours ProjectSettings/EditorBuildSettings.asset
git add ProjectSettings/

# 2. 또는 다른 팀원의 설정 승인
git checkout --theirs ProjectSettings/EditorBuildSettings.asset

# 3. 수동으로 세팅 재확인 (필수)
# → Edit → Project Settings에서 재확인
```

### .meta 파일 충돌

Unity는 각 에셋마다 `.meta` 파일 생성:

```bash
# .meta 파일이 있는 에셋을 이동한 경우
# Git에서 인식하지 못할 수 있음
# 해결: Unity 에디터에서 에셋 이동 (우클릭 → Move)
# 또는 커맨드라인에서
git rm old/file.png
git add new/file.png  # .meta 파일도 함께 처리됨
```

---

## 커밋 전 체크리스트

각 커밋 전 다음을 확인하세요:

- [ ] 로컬에서 빌드 성공 (에러 없음)
- [ ] 테스트 실행 (Edit Mode 최소)
- [ ] 코드 리뷰 자체 검토 (CLAUDE.md 준수)
- [ ] 커밋 메시지가 Type + Scope 형식인가?
- [ ] 불필요한 파일 포함 안 됨 (Library/, Temp/, .meta 제외 에셋)
- [ ] ProjectSettings 변경이 의도적인가?

---

## 일일 작업 흐름

### 아침 (작업 시작)

```bash
git checkout develop
git pull origin develop           # 팀의 최신 코드 받기
git checkout -b feature/my-task   # 새 기능 브랜치 생성
```

### 중간 (주기적 커밋)

```bash
# 30분~1시간마다 커밋
git add Assets/_Project/Scripts/...
git commit -m "feat(scope): short description"
```

### 저녁 (Push)

```bash
git push origin feature/my-task    # 클라우드 백업
```

### 기능 완료 (PR 생성)

```bash
# GitHub 웹에서 develop으로 PR 생성
# 팀원 리뷰 대기
# 승인 후 merge
```

---

## 유용한 Git 설정

### 글로벌 설정

```bash
# 사용자 정보 설정 (일회)
git config --global user.name "Your Name"
git config --global user.email "your.email@company.com"

# 유용한 별칭 설정
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'

# 색상 설정
git config --global color.ui true
```

### 프로젝트별 설정

```bash
# .gitconfig (프로젝트 루트)
[core]
    ignorecase = false        # 파일명 대소문자 구분 (중요!)
    safecrlf = warn           # CRLF 경고
[merge]
    conflictstyle = diff3     # 병합 충돌 정보 상세
```

---

## 자주 하는 실수와 해결

### 실수 1: main으로 직접 커밋

```bash
# 방지: main/develop은 항상 PR로만 merge
git checkout feature/my-task      # develop 기반 브랜치로 이동
```

### 실수 2: 커밋 메시지 오류

```bash
# 마지막 커밋 메시지 수정 (push 전)
git commit --amend -m "feat(scope): corrected message"

# 이미 push한 경우 (공유 브랜치는 피할 것)
git push origin feature/my-task --force-with-lease
```

### 실수 3: 실수로 삭제한 파일 복구

```bash
git reflog                        # 최근 작업 확인
git checkout abc123^^ HEAD       # 이전 상태로 복구
```

### 실수 4: 대용량 파일 실수로 commit

```bash
# Git LFS 설치 후
git lfs install
git lfs track "*.psd"
git add .gitattributes
git commit -m "chore: configure git lfs"

# 또는 history에서 제거
git filter-branch --tree-filter 'rm -f path/to/large/file' HEAD
```

---

## Git LFS 설정 (선택사항)

대용량 에셋(PSD, 고해상도 이미지 등) 관리 시:

### 1. 설치

```bash
git lfs install
```

### 2. 추적 설정 (.gitattributes)

```
*.psd filter=lfs diff=lfs merge=lfs -text
*.ai filter=lfs diff=lfs merge=lfs -text
*.unitypackage filter=lfs diff=lfs merge=lfs -text
```

### 3. 커밋

```bash
git add .gitattributes
git commit -m "chore: configure git lfs for large assets"
git push origin develop
```

---

## 초기 커밋 명령어

프로젝트 신규 생성 시:

```bash
# 1. GitHub에서 repository 생성

# 2. 로컬에서
cd /path/to/current-project
git init
git add -A
git commit -m "chore(init): initial project setup

- Create Assets/_Project folder structure
- Setup asmdef files
- Configure ProjectSettings
- Add documentation"

# 3. 원격 추가
git remote add origin https://github.com/your-org/current-project.git
git branch -M main
git push -u origin main

# 4. develop 브랜치 생성
git checkout -b develop
git push -u origin develop

# 5. 브랜치 보호 설정 (GitHub 웹)
# Settings → Branches → main, develop → Protect
```

---

## 참조

- [CodingStandards.md](../Technical/CodingStandards.md) — 코드 스타일 준수
- [UnityAssetStructure.md](../Technical/UnityAssetStructure.md) — 에셋 저장 위치
- [CLAUDE.md](../../CLAUDE.md) — 프로젝트 전체 지침

---

## 문서 이력

| 버전 | 날짜 | 변경사항 |
|------|------|---------|
| 1.0 | 2026-02-26 | 초기 작성 |

