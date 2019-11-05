# git 작업 순서
*작업의 시작은 develop 브랜치로부터!*
```
git pull
```
> conflict가 발생한 경우

충돌이 발생한 파일들을 수정한 뒤
```
git add .
git commit -m "[commit message]"
```
이 때 커밋 메시지는 충돌을 수정 했다는 것을 알 수 있도록 "fix: merge conflict" 정도로 남겨주시면 되겠습니다.
> conflict이 발생하지 않았거나 fix가 완료되었다면
```
git checkout -b feature/[branch_name]
```

> feature 브랜치에서 기능을 구현합니다. 작업을 진행하면서 중간 중간 커밋을 여러번 남겼다고 가정합시다.
```
git add .
git commit -m "[commit message]"
.
.
.
git add .
git commit -m "[commit message]"
```

> develop 브랜치로 checkout 합니다. 기능을 구현하는 동안 다른 팀원이 원격 develop 브랜치에 push 해서 변경 사항이 있을 수도 있으니 pull로 가져옵니다.
```
git checkout develop
git pull
```
> 자신이 구현한 feature 브랜치로 이동해서 develop 브랜치를 merge 합니다.
```
git checkout feature/[branch_name]
git merge develop
```
> conflict이 발생했다면 맨 처음과 마찬가지로 conflict 난 파일을 수정한 뒤 커밋합니다.
```
git add .
git commit -m "fix: merge conflict"
```

> conflict이 발생하지 않았거나 fix가 완료 되었다면 원격 feature/[branch_name] 브랜치로 push 합니다.
```
git push origin feature/[branch_name]
```

기능 구현 하느라 고생하셨습니다. develop 브랜치로 Pull Request 를 날려 주신 뒤 다른 팀원 들에게 코드 리뷰를 요청하시면서 자신의 공헌을 어필하는 시간을 가지시면 됩니다.
