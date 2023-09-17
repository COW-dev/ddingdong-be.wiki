## 🤔브랜치 전략

feature : 기능 개발을 위한 브랜치. develop 브랜치로부터 생성된다.

`feature` 브랜치의 네이밍 방식은 `커밋 타입/이슈번호-이슈내용` 으로 생성하여 관리한다.
* feature/321-로그인-기능-구현

<br>   

develop : 개발된 기능을 통합하는 브랜치. 현재 개발 & 운영 서버로 운영되고 있다.   

<br>

main : 차후 개발 서버, 운영 서버를 분리시 운영 서버로 사용될 브랜치이다.   

<br>

## 👏머지 전략

기본적으로 `Squash Merge`를 사용한다.

<br>

향후 운영 서버까지 운영할 때에는, `feature` -> `develop` 에서는 Squash Merge를, `develop` -> `main`에서는 Rebase Merge를 채택한다.

<br>

## ❓이슈 및 커밋 컨벤션

기본적인 커밋 및 PR의 제목은 아래 `커밋타입/내용`을 따른다.

<html>
<body>
<!--StartFragment-->

타입 | 설명
-- | --
feat | 기능 추가
fix | 버그 수정
design | 디자인, CSS
docs | 문서화
style | 코드 스타일
chore | 자잘한 수정 (파일/폴더의 이름/위치 수정)
build | 빌드 환경

<!--EndFragment-->
</body>
</html>

예시
* feat: 로그인 기능 구현
* fix: 테스트 사용자 인증 정보 session 으로 수정
* test: OAuth 요청 실패 테스트 추가
* refactor: OAuthException log 추가
* style: 상수처리 및 카멜케이스 적용