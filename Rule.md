# Commit message 형식
```
$ git commit -m "Completed : #13 togglebutton" // 13 토글기능 기능을 완료했습니다.
```
* Completed : #피쳐번호 기능 : 완료
* Doing : #피쳐번호 기능 : 하는 중(미완료) - 어떤 기능 구현 중
* Edit 횟수 : #피쳐번호 기능 : 기능 재수정
* 안에 내용 기재할 시, 기능 구현에 대한 디테일은 자유롭게 작성
* [참고 자료](https://gitmoji.carloscuesta.me/)

# Issue 형식
* [title] / body
* issue Card

```
### ISSUE
- Group:  `client`
- Type: `bug`, `feature`, `delete`
- Detail: fix actions from client redux

### TODO
1. [ ] Job1
2. [ ] Job2
3. [ ] Job3

### Labels
- Group : `server`
- Sprint: `Sprint__NUMBER__`
- Urgency: `High`, `Middle`, `Low`
```

## 변수 이름 - Camel-case
* clientLogin

## 파일 & 생성자 이름 - Pascal-case
* ClientSide ex) Home.js / MovieList.js

## Java & gradle 버전
Java v 22
gradle v 