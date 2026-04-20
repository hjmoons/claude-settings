지금까지 개발한 내용을 git에 commit 해줘(단, push는 실행하지 않음)

commit 전 확인사항:
1. commit 메시지 기본 형식은 아래 내용을 참조
    [형식]
        $TYPE($SCOPE): $MESSAGE
    [TYPE]
        feat      새로운 기능 추가
        fix       버그 수정
        docs      문서 수정 (README, 주석 등)
        style     코드 포맷팅, 세미콜론 누락 등 (기능 변경 X)
        refactor  코드 리팩토링 (기능 변경 X)
        test      테스트 코드 추가/수정
        chore     빌드, 패키지 매니저, 설정 파일 수정
        perf      성능 개선
        ci        CI/CD 설정 파일 수정
    [SCOPE]
        backend       Spring Boot 백엔드
        frontend      React 프론트엔드
        infra         K8s, ArgoCD, Helm 등
        ci            GitHub Actions, Jenkins
        db            데이터베이스 스키마, 마이그레이션
    [MESSAGE]
        소스코드 변경분에 대한 요약 메시지
    [예시]
        feat(backend): Keycloak OAuth 인증 구현
        feat(frontend): 로그인 페이지 UI 추가
        fix(backend): JWT 토큰 검증 로직 수정
        chore(infra): ArgoCD Application 설정 추가
2. 소스코드 변경분 중에 현재 개발하는 것과 관계없는 내용이 있다면 확인 요청부터 할것