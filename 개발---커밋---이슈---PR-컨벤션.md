## 개발 컨벤션
[프론트 설정](https://github.com/boostcamp-2020/Project06-A-Slack/wiki/%ED%94%84%EB%A1%A0%ED%8A%B8-%EC%BB%A8%EB%B2%A4%EC%85%98)  
[백엔드 설계](https://github.com/boostcamp-2020/Project06-A-Slack/wiki/%EB%B0%B1%EC%97%94%EB%93%9C-%EC%84%A4%EA%B3%84)  
[JS 컨벤션 / ESLint / Prettier](https://github.com/boostcamp-2020/Project06-A-Slack/wiki/JS-%EC%BB%A8%EB%B2%A4%EC%85%98---ESLint---Prettier)  
[ESlint 학습 정리](https://github.com/boostcamp-2020/Project06-A-Slack/wiki/ESlint-%EC%98%B5%EC%85%98%EB%93%A4-%ED%95%99%EC%8A%B5-%EC%A0%95%EB%A6%AC)  
[개발 관련 컨벤션 (자잘한 것들 기록)](https://github.com/boostcamp-2020/Project06-A-Slack/wiki/%EA%B0%9C%EB%B0%9C-%EA%B4%80%EB%A0%A8-%EC%BB%A8%EB%B2%A4%EC%85%98-(%EC%9E%90%EC%9E%98%ED%95%9C%EA%B2%83%EB%93%A4-%EA%B8%B0%EB%A1%9D))

## 이슈 컨벤션
`이슈 제목 (레이블1,2,3...)` 형식으로 작성

## 커밋 컨벤션

최대한 변경사항 생길 때 마다 커밋하기 

**커밋 템플릿 적용하기**
```
# <타입>: <제목>

##### 제목은 최대 50 글자까지만 입력 ############## -> |


# 본문은 위에 작성
######## 본문은 한 줄에 최대 72 글자까지만 입력 ########################### -> |

# 꼬릿말은 아래에 작성: ex) #이슈 번호

# --- COMMIT END ---
# <타입> 리스트
#   feat    : 기능 (새로운 기능)
#   fix     : 버그 (버그 수정)
#   refactor: 리팩토링
#   style   : 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)
#   docs    : 문서 (문서 추가, 수정, 삭제)
#   test    : 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)
#   chore   : 기타 변경사항 (빌드 스크립트 수정 등)
# ------------------
#     제목 첫 글자를 대문자로
#     제목은 명령문으로
#     제목 끝에 마침표(.) 금지
#     제목과 본문을 한 줄 띄워 분리하기
#     본문은 "어떻게" 보다 "무엇을", "왜"를 설명한다.
#     본문에 여러줄의 메시지를 작성할 땐 "-"로 구분
# ------------------
```

참고 : [좋은 커밋 메시지를 작성하기 위한 커밋 템플릿 만들어보기](https://junwoo45.github.io/2020-02-06-commit_template/)

## PR 컨벤션
title : `제목내용 (label1)(label2)`  
content :
```markdown
## 구현내용

### [화면]
<img width="331" alt="스크린샷 2020-10-29 오전 12 29 12" src="https://user-images.githubusercontent.com/62557093/97458209-d3cd8500-197d-11eb-9b88-d652052cad1e.png">

### [feat]
* navigationController를 추가하고, navigationBar를 커스텀하였습니다
* 새 이슈 추가 버튼을 추가하고, 사이즈 조정을 진행하였습니다
* issueListViewController 파일을 추가하고 스토리보드에서 적용시켰습니다

## 논의사항
추가적으로 주석이나, 코딩 컨벤션 같은 걸 명확히 하지 않아 함수명 짓는데 고민되는 것 같아요
```func setNavigationBar()``` 과 같은 이름의 임의로(?) 사용하였는데 같이 얘기 나눠 보고 싶네요❗️
```