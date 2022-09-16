# GitHub Flow 사용(fork)

## 💾 브랜칭 전략
### Upstream repository
- `release` : 배포 브랜치
- `develop`
    - 본인 feature -> develop PR에서 코드 리뷰하기

### Forked repository
- `feat` 또는 `feature` : 기능 개발
- `fix`: 버그, 오류 수정
- `hotfix` : 급한 수정사항(에러 발생했을 때 등)
- `version`: develop에서 버전 올릴 때
- `ui`: 화면만 개발했을 때

## 📗 Pull Request
> [merge할 브랜치] 구현 내용 summary

> 내용은 template에 맞게 작성

- develop 브랜치로 PR 보내기
- 반드시 feature 브랜치에서 pr을 요청하기: 의미있는 단위로 요청하기
- pr을 요청할 때 `feature`, `review` 라벨 추가하기
- merge commit으로 (rebase X)
- 리뷰어 설정하기 : approval 최소 1개 설정 완료
    - 리뷰어에게 슬랙 등으로 리뷰 요청을 했다고 남기기
    - pr을 올린 사람이 머지하기
    - approval 이후에 추가 커밋이 발생한 경우 다시 review 요청을 한다.

## 📃 Commit
> #이슈번호 **type**: 커밋 내용(한글)

ex) #1 feat: 로그인 기능 구현

### 기능
- `feat` : 새로운 기능을 추가할 경우
- `fix` : 버그를 고친 경우

### 개선
- `style` : 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 거의 없는 경우
- `refactor` : 코드 리팩토링. 새로운 기능이나 버그 수정 없이 현재 구현을 개선
- `comment` : 필요한 주석 추가 및 변경

### etc
- `docs` : 문서를 수정한 경우 (README, swagger)
- `test` : 테스트 추가, 테스트 리팩토링
- `chore` : 빌드 태스크 업데이트, 패키지 매니저 설정 등
- `rename` : 파일 혹은 폴더명 수정
- `remove` : 사용하지 않는 파일 혹은 폴더 삭제

## 📰 Issue
- 기능별 이슈와 버그 생겼을 때 이슈 템플릿
- 버그 생기면 그때 그때 파기

## 🗿 Milestone
- 나중에 봤을 때 이때 뭐했는지 볼 용도

## 🏁 Projects
- 어떤 이슈가 해결되었고, 진행중인지 볼 용도
- 칸반보드