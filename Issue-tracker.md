## Workflow

1. 새로운 이슈를 열고 변호를 확인한다.
2. 로컬 저장소에 다음과 같은 브랜치를 생성한다. "#{Issue number}-{Information}"
    1. ex) #1597-Tag
3. 이슈 내용을 해결한다.
4. 수정 사항을 커밋한다. 이 때 커밋 메세지 안에 이슈 번호를 적어야 한다.
    1. 이슈 번호를 #1 과 같이 적어야 Github에서 자동으로 추적한다
    2. 만약 해당 이슈가 마감이 됬다면 close 또는 resolve 키워드와 함께 커밋의 footer에 적는다. 
5. 작업이 잘 됬으면 목표 브랜치에 병합한다.

## 출처

[좋은 git 커밋 메시지를 작성하기 위한 8가지 약속](https://djkeh.github.io/articles/How-to-write-a-git-commit-message-kor/)