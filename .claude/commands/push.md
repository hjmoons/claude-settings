지금까지 commit한 목록들을 원격 repository에 push 해줘

push 전 확인사항:

1. 현재 branch 확인 후 push 대상 branch 명시
2. remote upstream이 설정되어 있는지 확인
   - 설정 안 되어 있으면 `git push -u origin <branch명>` 으로 upstream 포함해서 push
   - 이미 설정되어 있으면 `git push` 실행
3. main 또는 master branch에 직접 push하려는 경우 반드시 먼저 확인 요청할 것
4. push 완료 후 원격 repository URL 안내 (가능한 경우)
