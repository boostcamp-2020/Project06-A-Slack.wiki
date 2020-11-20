# API 전체 개요

## API 양식
---
# [title]

## request
```jsx
```

### body
```json=
```

## response
```json=
```
### error
```json=
{
    code : number,
    message : string
}
```

---

### 인증
- 로그인 
    - POST /api/auth/login
        - body : {id, pw}
- 로그아웃 
    - POST /api/auth/logout
- 회원가입 
    - POST /api/auth/signup
        - body : {id, pw, email, ...}

## middleware
- 인증 middleware
- 권한 검증 middleware

### 유저
- 전체 유저 조회 
    - GET /api/users
- 특정 유저 조회(유저 상세정보) 
    - GET /api/users/{userId}
- 특정 유저 수정 
    - PATCH /api/users/{userId}
        - body : {수정할 유저 값}
- 특정 유저 삭제(회원 탈퇴) 
    - DELETE /api/users/{userId}
- 마지막 채널 갱신
    - PATCH /api/users/{userId}/last-channel
        - body : { channelId }

### 채널 
- 모든 채널 조회
    - GET /api/channels
- 채널 추가
    - POST /api/channels
        - body : {채널 정보 - 채널 테이블 참고}
- 특정 채널 정보 조회
    - GET /api/channels/{channelId}
- 특정 채널에 특정 유저 초대 
    - POST /api/channels/{channelId}/invite
        - body : {userId} 
            -> private일 때, 내가 초대 권한이 있는가! 검증
- 특정 채널 수정 (이름 변경) 
    - PATCH /api/channels/{channelId}
        - body : {title}
            - 권한 검증
- 특정 채널 삭제 
    - DELETE /api/channels/{channelId}
            - 권한 검증(이 채널의 adminId 인지)

### 쓰레드
- 쓰레드 생성하기
    - POST /api/threads
        - body : {생성 쓰레드 정보}
        - 권한 검증
- 특정 쓰레드 조회 (해당 쓰레드 컨텐츠 + 댓글 조회)
    - GET /api/threads/{threadId}
        - { thread : {subThreads: [], ...} }
- 특정 쓰레드 수정
    - PATCH api/threads/{threadId}
        - body : {업데이트한 쓰레드 정보}
        - 권한 검증
- 특정 쓰레드 삭제
    - DELETE /api/threads/{threadId}
        - 권한 검증
- 특정 채널에 속한 스레드 모두 불러오기 
    - GET /api/threads/channels/{channelId}
        - 권한 검증
- 특정 쓰레드에 핀 추가
    - PATCH /api/threads/pin/{threadId}

## TODO🚨🚨
### 이메일 검증 API

### 이모지 (선택사항)
- 전체 이모지 조회 GET /api/emojis

---

# 유저 전체 목록 조회

### request
```jsx
GET /api/users
```

### response
- status : 200
```json=
{
    users : [
        {
            id: number, 
            email: string, 
            image: string,
            displayName: string,
            phoneNumber: string | null
        },
    ]
}
```

# 특정 유저 조회 

### request

```jsx
GET /api/users/:userId
```
### response
- status : 200
```json=
{
    user : {
        id: number, 
        email: string, 
        image: string,
        displayName: string,
        phoneNumber: string | null,
    }
},
```

# 특정 유저 정보 수정

### request
```jsx
PATCH /api/users/:userId
```

### Body
```json=
{
    user : {
        image: string,
        displayName: string,
        phoneNumber: string | null,
    }
}
```

## response
- status: 200

# 특정 유저 삭제 (회원 탈퇴)

### request
```jsx
DELETE /api/users/:userId
```
### response
- status: 200


# 마지막 채널 갱신

### request
```jsx
PATCH /api/users/{userId}/last-channel
```
### body
```json=
{ 
    channelId: number
}
```

### response
- status: 200

---

# 로그인

## request
```jsx
POST /api/auth/login
```

### body
```json=
{
    email: string,
    pw: string
}
```

## response
- status: 200

# 로그아웃

## request
```jsx
POST /api/auth/logout
```

## response
- status: 200

# 회원가입

## request
```jsx
POST /api/auth/signup
```

### body
```json=
{
    email: string,
    pw: string,
    image: string | null,
    displayName: string,
    phoneNumber: string | null,
    
}
```

## response
- status: 201

---
### 채널 
- 모든 채널 조회
    - GET /api/channels
- 채널 추가
    - POST /api/channels
        - body : {채널 정보 - 채널 테이블 참고}
- 특정 채널 정보 조회
    - GET /api/channels/{channelId}
- 특정 채널에 특정 유저 초대 
    - POST /api/channels/{channelId}/invite
        - body : {userId} 
            -> private일 때, 내가 초대 권한이 있는가! 검증
- 특정 채널 수정 (이름 변경) 
    - PATCH /api/channels/{channelId}
        - body : {title}
            - 권한 검증
- 특정 채널 삭제 
    - DELETE /api/channels/{channelId}
            - 권한 검증(이 채널의 adminId 인지)


# 모든 채널 조회

## request
```jsx
GET /api/channels
```

## response
- status: 200
```json=
{
    channels:[
        {
            id: number,
            ownerId: number,
            name: string,
            channelType: number,
            isPublic: number,
            memberCount: number,
            description: string | null,
        }
    ]
}

```

# 채널 추가

## request
```jsx
POST /api/channels
```
 
### body
```json=
{
    name: string,
    channelType: number,
    isPublic: number,
    description: string | null,
}
```

## response
- status: 201


# 특정 채널 정보 조회

## request
```jsx
GET /api/channels/:channelId
```

## response
```json
{
    channel : {
          id: number,
          ownerId: number,
          name: string,
          channelType: string,
          isPublic: number,
          isDelete: number,
          memberCount: number,
          description: string | null,
          created_at: string,
          updated_at: string   
        }
}
```

# 특정 채널에 특정 유저 초대 
> 🚨권한 검증🚨
## request
```jsx
POST /api/channels/:channelId/invite
```

### body
```json
{
    userId: string
}
```

## response
- status : 200


# 특정 채널 수정 (이름 변경)
> 🚨권한 검증🚨
## request
```jsx=
PATCH /api/channels/:channeldId
```

### body
```json=
{
    title: string,
}
```

## response
- status: 200


# 특정 채널 삭제
> 🚨권한 검증🚨
## request
```jsx=
DELETE /api/channels/:channelId
```

## response
- status: 200

---

### 쓰레드
- 쓰레드 생성하기
    - POST /api/threads
        - body : {생성 쓰레드 정보}
        - 권한 검증
- 특정 쓰레드 조회 (해당 쓰레드 컨텐츠 + 댓글 조회)
    - GET /api/threads/{threadId}
        - { thread : {subThreads: [], ...} }
- 특정 쓰레드 수정
    - PATCH api/threads/{threadId}
        - body : {업데이트한 쓰레드 정보}
        - 권한 검증
- 특정 쓰레드 삭제
    - DELETE /api/threads/{threadId}
        - 권한 검증
- 특정 채널에 속한 스레드 모두 불러오기 
    - GET /api/threads/channels/{channelId}
        - 권한 검증


# 쓰레드 생성하기
> 🚨권한 검증🚨
## request
```jsx=
POST /api/threads
```

### body
```json=
{
    thread: {
        userId: number,
        channelId: number,
        content: string,
        parentId: number | null,
    }
}
```

## response
- status: 201


# 특정 쓰레드 조회
## request
```jsx=
GET /api/threads/:threadId
```

## response
```json=
{
    thread : {
        id: number,
        userId: number,
        channelId: number,
        content: string,
        url: string,
        isPinned: number,
        subThreads: [
            {    
                id: number,
                userId: number,
                channelId: number,
                content: string,
                url: string,
                isPinned: number
            },
            ...
        ]
    }
}
```

# 특정 쓰레드 수정
> 🚨권한 검증🚨
## request
```jsx
PATCH /api/threads/{threadId}
```

### body
```json
{
    content: string
}
```

## response
- status 200

# 특정 쓰레드 삭제
> 🚨권한 검증🚨
## request
```jsx
DELETE /api/threads/{threadId}
```

## response
- status 200

# 특정 채널에 속한 스레드 모두 불러오기

## request
```jsx
GET /api/threads/channels/{channelId}
```

## response
- status 200
```json=
{
    threads : [
        {
            id: number,
            userId: number,
            channelId: number,
            content: string,
            url: string,
            isPinned: number,
            subThread: [
                {    
                    id: number,
                    userId: number,
                    channelId: number,
                    content: string,
                    url: string,
                    isPinned: number
                }, ...
            ]
        }, ...
    ]
}
```

# 특정 쓰레드에 핀 추가

## request
```jsx
PATCH /api/threads/{threadId}/pin
```
## response
- status 200