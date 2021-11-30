# 11월 30일 화요일 스크럼

## 해야할 것 

### 리팩토링
- 에러페이지
    - 채팅 페이지의 이미지 업로드처럼 페이지가 아닌 메시지만 띄워야 하는 경우도 있음
    - 실시간적인 기능의 에러 같은 경우는 에러 메시지만 출력하도록,
    - 아예 기능을 하지 못하는 에러는 에러 페이지로 
- typeorm queryRunner 적용해야함
    - 트랜잭션 원자성
    - post 작성, 강퇴/나가기, 채팅참여, 포인트 제출, ...

### 버그 수정
- [Bugs](https://hackmd.io/uCpGjtHdQgq5C3pheW7-5w)

### 쿼리 인덱스
1. 인덱스를 타지 않는 경우를 파악해 다른 쿼리문을 적용 (카테고리 옵션이 적은 경우)
2. USE INDEX (...)

### 학습 
- SWR
- Database Index
- Recoil
- Credential Include 관련 공부 
- 트랜젝션

### 노션 정리
- 멘토님이 피드백 주신 부분 수정해보기
- 소켓에서 하면서 생긴 문제 - credential 했던 과정을 적기, httponly 속성을 유지

### 발표 준비
- 발표 슬라이드 작성


## 리팩토링 룰

- type interface : type 폴더로 뺄지 파일에 둘지
- type 이름은 PropsType 이런식으로
- type -> interface