# Claude Code 개인 설정

개발 시 Claude Code를 효율적으로 사용하기 위한 개인 설정 모음입니다.

## 디렉토리 구조

```
.claude/
├── CLAUDE.md           # 자동 로드되는 개인 개발 스타일 설정
└── commands/           # 슬래시 커맨드 모음
    ├── commit.md       # /commit
    ├── push.md         # /push
    ├── new-feature.md  # /new-feature
    ├── design.md       # /design
    └── save.md         # /save
```

---

## CLAUDE.md

새 채팅을 열 때마다 **자동으로 로드**되는 설정 파일입니다.
별도 명령 없이도 아래 스타일이 항상 적용됩니다.

- 응답 언어: 한국어 (기술 용어는 영어 원문 유지)
- 코딩 스타일: 4-space 들여쓰기, 변수/함수 camelCase, 클래스 PascalCase
- 주석: 언어별 표준 문서화 주석 + "왜" 위주 인라인 주석
- 기본 규칙: 구현 전 플랜 제시, PR 단위 작업, 테스트 코드 포함
- UI: 파스텔톤, 1~2번 클릭으로 기능 접근

---

## 슬래시 커맨드

슬래시 커맨드는 직접 호출해야 실행됩니다.

### `/commit`
현재까지 작업한 내용을 git commit합니다 (push 제외).

- Conventional Commits 형식 적용: `$TYPE($SCOPE): $MESSAGE`
- TYPE: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`
- SCOPE: `backend`, `frontend`, `infra`, `ci`, `db`
- 현재 작업과 무관한 변경분이 있으면 먼저 확인 요청

### `/push`
commit된 내용을 원격 repository에 push합니다.

- upstream 미설정 시 `-u` 옵션 포함해서 push
- main/master branch에 직접 push 시 확인 요청

### `/new-feature <기능 설명>`
새로운 기능을 구현합니다.

```
/new-feature 로그인 페이지 UI 추가
```

- 구현 가능 여부 먼저 파악
- 수정할 파일 목록 사전 제시
- 현재 branch와 기능 불일치 시 새 branch 생성 (`feature/*`)

### `/design <URL 또는 이미지>`
참고 UI를 바탕으로 화면을 개발합니다.

```
/design https://...
```

- 테마만 참고하고 앱 컨셉에 맞게 재구성
- 파스텔톤, 사용자 친화적 UI 패턴 적용

### `/save`
현재까지의 작업 포인트를 CLAUDE.md에 저장합니다.

- `/clear` 전에 실행하면 다음 채팅에서 자동으로 컨텍스트 복원
- CLAUDE.md의 "마지막 작업 포인트" 섹션을 항상 최신 내용으로 덮어씀

---

## 권장 워크플로우

```
개발 시작  →  /new-feature <기능명>
개발 중    →  /commit (중간중간)
종료 전    →  /save → /clear
재시작     →  새 채팅 열면 CLAUDE.md 자동 로드 → 바로 개발 시작
배포 전    →  /push
```

---

## 다른 프로젝트에 적용하기

`.claude/` 폴더 전체를 원하는 프로젝트 루트에 복사하면 됩니다.
전역 적용이 필요하면 `~/.claude/`에 두세요.
