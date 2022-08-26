1. 이슈는 조금 큰 단위로, PR은 작은 단위로(이슈의 todo를 같은 prefix단위로 묶어서) 진행한다

## 🔥issue 컨벤션
```
라벨: 적절한 라벨을 설정할 것
제목: 기능 이름/간략한 주요 내용
본문: 체크박스[]를 활용한 todo 형식으로 구성, 단 prefix 단위로 구분할 것

예시
SignUp/회원 가입 기능 구현

feat
- [x] 회원 가입 요청 API 구현
- [x] 토큰을 저장하는 로직 구현
=> 이 두개에 대한 PR 생성

design
- [x] SignUp 스타일 구현
- [x] ~~ 컴포넌트 레이아웃 변경
=> 이 두개에 대한 PR 생성

conf
[] axios 버전 업데이트
[] react-uuid 설치
```

## PR 컨벤션
```
[feat]SignUp/#3
[design]SignUp/#5
```
