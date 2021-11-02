# 11월 2일 화요일 스크럼

## SSH 터널링을 통해 DB에 접속할 수 없는 문제

### 에러 1
```
Error: listen EADDRINUSE: address already in use 127.0.0.1:3306
```

### 에러 2
```
(node:7252) UnhandledPromiseRejectionWarning: Error: Access denied for user 'sajagachi'@'localhost' (using password: YES)
```

### 문제 상황
- 서버의 3306 포트를 계속 사용하고 있다는 오류가 뜸 
- sql ace 로 똑같이 터널링을 해보면 되는데, 왜 안되는지
- 현재는 터널링은 조금 내려두고 다른걸로 시작 


## 위치정보 상태관리를 무엇으로 할 것인지? 
locatstorage?
recoil?
contextApi?
redux?

### recoil
1. 코드의 복잡도를 줄여준다.
2. 리액트 전용 상태관리 라이브러리이다.
3. 불필요한 리렌더링을 줄일 수 있다.
4. react 내장 hooks와 사용방식이 비슷해 쉽다.

## 오늘의 작업

### 안병웅 & 신우진 팀

-  TypeORM 사용해 DB 연결
-  메인 리스트 UI 구현
-  15개씩 offset으로 데이터 받아오기
-  플로팅 버튼
-  다량의 데이터 추가? 

### 우재석 & 이유노 팀
- 지도 API 관련 기능