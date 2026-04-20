다음 기능을 구현해줘: $ARGUMENTS

구현 전에:
1. 요청한 기능이 개발중인 어플리케이션에서 구현할 수 있는 것인지 먼저 파악
2. 어떤 파일을 건드릴지 목록 먼저 보여줄 것
3. 기존 패턴과 일관성 확인
4. 내 CLAUDE.md 코딩 스타일 준수
5. 현재 git branch 확인해서, 구현하려는 내용과 branch 명이 일치하지 않을 경우 새 branch 생성
6. 새 branch를 생성할 경우 아래 규칙을 따를 것. 특별한 언급이 없다면 feature/* 규칙으로 branch 생성
    - main          항상 유지
    - develop       Git Flow 쓸 때만 (너는 안 씀)
    - release/*     릴리스 관리할 때 (대규모 프로젝트)
    - hotfix/*      긴급 수정 시 (바로 삭제 안 할 수도)
    - feature/*     기능개발 할때
