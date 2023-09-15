### 브랜치 전략

feature : 기능 개발을 위한 브랜치. develop 브랜치로부터 생성된다.

<br>   

develop : 개발된 기능을 통합하는 브랜치. 현재 개발 & 운영 서버로 운영되고 있다.   

<br>

main : 차후 개발 서버, 운영 서버를 분리시 운영 서버로 사용될 브랜치이다.   

<br>

### 머지 전략

기본적으로 `Squash Merge`를 사용한다.
향후 운영 서버까지 운영할 때에는, `feature` -> `develop` 에서는 Squash Merge를, `develop` -> `main`에서는 Rebase Merge를 채택한다.

<br>

### 이슈 및 커밋 컨벤션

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
