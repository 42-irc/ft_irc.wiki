# Issue
1. New Issue
2. Get started
3. 최대한 상세히 `issue` 및 `todo` 작성
4. `Assignees`에 담당자 등록
# Commit
1. git add ~
2. commit
    ```bash
    git commit -m "[Tag] 커밋 메시지 #issueNumber"
    ```
    또는 `git commit` 후 vim으로 메시지 입력

    + Tags :
        + `[Feat]` : 추가 및 구현
        + `[Fix]` : 기능 수정
        + `[Delete]` : 삭제
        + `[Refactor]` : 리팩토링
    + 커밋 메시지 : 한글로 상세히 작성
    + #issueNumber : 해당하는 이슈의 번호 (이슈를 모두 해결한 경우 `Close #issueNumber`)
# Push
1. 브랜치 생성
    ```bash
    git checkout -b Tag/브랜치이름#issueNumber
    ```
2. push
    ```bash
    git push origin 브랜치이름
    ```
# Pull request
1. Pull request 생성
2. 제목은 `[Tag] 내용 #issueNumber` 형식
3. 변경 내용 상세히 작성
# Merge
1. 본인의 pr은 반드시 본인이 merge
2. 한 명 이상의 팀원이 approve 했을 경우에 merge 가능
# Pull
1. main 브랜치로 이동
    ```bash
    git checkout main
    ```
1. pull
    ```bash
    git pull origin main
    ```