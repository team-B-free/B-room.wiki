users 에 대한 상세 구현 문서입니다.

기능 목록
1. 회원가입
2. 회원 로그인
3. 회원정보 수정
4. 회원탈퇴
5. 회원 정보 상세 조회


<br/><br/><br/>

---
# 회원가입

## URL
```bash 
POST http://localhost:3000/api/users/register
```


## Request
```bash
{ 
  "name" : "삐룸",
  "email" : "brrom@gmail.com",
  "password" : "1234"
}
```

## Response
```bash
{
    "status": 200,
    "isSuccess": true,
    "message": "성공"
}
```


## Validation Check
- password : 공백불가, 영문/숫자/특수문자 1개씩 포함되어있는 6자 이상 12자 이하의 비밀번호


<br/><br/><br/>

---

# 회원 로그인

## URL
```bash 
POST http://localhost:3000/api/users/login
```


## Request
```bash
{ 
  "email" : "brrom@gmail.com",
  "password" : "1234"
}
```

## Response
```bash
{
    "status": 200,
    "isSuccess": true,
    "accessToken": "abcdef"
}
```


## Validation Check
- email: 공백불가, @ 필수 포함


<br/><br/><br/>

# 회원정보 수정

## URL
```bash 
PATCH http://localhost:3000/api/users
```


## Request
```bash
{ 
  "name" : "삐룸",
  "password" : "1234",
  "department" : "개발2팀"
}
```

## Response
```bash
{
    "status": 200,
    "isSuccess": true,
    "message": "성공"
}
```


## Validation Check
- department: 영어 불가능


<br/><br/><br/>

# 회원탈퇴

## URL
```bash 
DELETE http://localhost:3000/api/users
```

## Response
```bash
{
    "status": 200,
    "isSuccess": true,
    "message": "성공"
}
```


<br/><br/><br/>

# 회원정보 상세조회

## URL
```bash 
GET http://localhost:3000/api/users/1
```

## Response
```bash
{
    "status": 200,
    "isSuccess": true,
    "message": "성공",
    "data" : {"name" : "삐룸", "email" : "broom@gmail.com", "department" : "개발2팀"}
}
```
