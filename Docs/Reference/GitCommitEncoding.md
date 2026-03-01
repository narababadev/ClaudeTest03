# Git 커밋 인코딩 규칙

**최종 업데이트:** 2026-02-27

---

## 문제

Windows 환경에서 PowerShell의 기본 코드 페이지(CP949)가 한글 커밋 메시지를 깨뜨린다.
`git commit -m "한글 메시지"` 를 Shell 도구에서 직접 실행하면 CP949 바이트가 UTF-8로 잘못 저장되어 커밋 로그가 깨진다.

---

## 필수 절차

커밋 메시지에 **비ASCII 문자(한글 등)** 가 포함될 경우 반드시 아래 절차를 따른다.

1. 커밋 메시지를 **Write 도구로 `.git/COMMIT_MSG_TMP` 파일에 기록**한다 (UTF-8 보장).
2. `git commit -F .git/COMMIT_MSG_TMP` 로 커밋한다 (`-m` 옵션으로 직접 전달하지 않는다).
3. 커밋 후 `.git/COMMIT_MSG_TMP` 파일을 삭제한다.

> **금지:** `git commit -m "한글 메시지"` 를 Shell 도구에서 직접 실행하는 것은 금지한다.
> Shell(PowerShell)을 거치면 인코딩이 깨진다.

---

## Git Config (이미 적용됨)

```
i18n.commitEncoding = utf-8
i18n.logOutputEncoding = utf-8
core.quotepath = false
```

이 설정은 git이 커밋 메시지를 UTF-8로 읽고 쓰도록 지시하지만,
셸 자체의 코드 페이지가 CP949이면 바이트가 전달되는 시점에서 이미 깨지므로
위 **필수 절차**를 반드시 병행해야 한다.

---

## 문서 작성 기록

| 버전 | 날짜 | 내용 |
|------|------|------|
| 1.0 | 2026-02-27 | 초기 작성 — .cursorrules에서 분리 |
