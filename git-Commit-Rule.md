왜 커밋 메시지를 의미있게 써야 할까요?

- 정해진 규칙에 따라 커밋메시지를 작성하므로 팀원, 다른 개발자들, 우리 프로젝트에 투자한 투자자들에게 변경 사항을 공유하기가 쉽습니다.
- 정해진 양식의 커밋 메시지로 build와 publish 하는 작업을 시작시킬 수 있습니다.
- 커밋 메시지로 자동으로 semantic versioning 을 할 수 있습니다.
- 자동으로 CHANGELOG를 생성할 수 있습니다.
- 커밋 히스토리가 잘 구조화 되어있으면, 우리의 (오픈소스) 프로젝트에 contribute 하고 싶어하는 다른 개발자들이 프로젝트의 진행 상황을 이해하기 편합니다.

```
<type>(<scope>): <subject>
```

`type` : 커밋의 종류

`scope` : 커밋이 영향을 미치는 범위

`subject` : 상세한 설명

### Example

`feat: implement auction create` 

→ 기능 : 경매 생성 기능을 구현

`docs: corrent component names in Auction.vue` 

→ 문서화 : Auction.vue 에 대한 documentation에서 component 이름을 정정

`refactor(router): remove unused routers` 

→ 리팩토링(router) : router 중에 안쓰이는 router들을 삭제했다

`fix(Member): rename component name`

→ 수정(Member) : Member 컴포넌트의 이름을 바꿨다. 

### type 의 종류

각각의 type이 언제 사용되는 지, 괄호안에 들어가는 scope에는 어떤 것들이 있는지를 적어보았습니다.

- feat : 새로운 기능 추가할 때
- fix : 버그 수정할 때
- build : 빌드 시에 영향을 미치는 변경 사항, 외부 dependency 추가할 때 ( scope: gulp, npm, webpack )
- ci : CI 관련한 config 파일이나 script가 변경될 때 ( scope: Travis, Circle, BrowserStack, SauceLabs)
- docs: Documentation에 대한 변경 사항
- refactor: 버그를 고치거나 새로운 기능을 더하는 것이 아닌 code 변경할 때
- perf: 성능을 향상시키는 code 변경할 때
- style: code 로직에 직접적인 영향을 미치지 않는 부분들 (공백, formatting, 세미콜론 빠뜨린 거, 들여쓰기 space가 아니라 tab으로 되어있던 부분) 수정할 때
- test: 테스트 케이스 추가하거나 기존 테스트 수정할 때

예를 들어, vuetify 모듈을 npm으로 설치하였다면 커밋 메시지를 남길 때

`build(npm): add vuetify dependency` 

이런 식으로 커밋 메시지를 작성하면 됩니다.

 

### subject 작성 시 유의할 점

- 현재형을 사용하고, 명령문으로 표현합니다.

    docs: changed (X), docs: changing (X)

    docs: change (O)

- 첫 번째 글자를 대문자로 표기하지 않습니다.

    Change component name (X)

    change component name (O)

- 마지막에 . 을 붙이지 않습니다.

    change component name. (X)

    change component name (O)

참고 링크

- [https://www.conventionalcommits.org/en/v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
- [https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)
- [https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional)