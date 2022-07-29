notices에 대한 상세 구현 문서입니다.

기능 목록
1. 공지사항 생성
2. 공지사항 수정
3. 공지사항 전체 조회
4. 공지사항 상세 조회
5. 공지사항 삭제

<br/><br/><br/>

---
# 공지사항 생성

## URL
```bash 
POST http://localhost:3000/api/notices
```
## Request
```bash
{
    "title" : "공지사항 제목입니다.",
    "content" : "공지사항 내용입니다."
}
```

## Response
```bash
{
    "status": 201,
    "isSuccess": true,
    "message": "성공",
    "data": [
        {
            "id": 1,
        }
    ]
}
```


## Validation Check
- title: 제목 글자수 45자 제한


<br/><br/><br/>

---

# 공지사항 수정

## URL
```bash 
PATCH http://localhost:3000/api/notices/1

```
## Request
```bash
{
    "title" : "공지사항 수정된 제목입니다.",
    "content" : "공지사항 수정된 내용입니다."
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



<br/><br/><br/>

# 공지사항 전체 조회

## URL
```bash 
GET http://localhost:3000/api/notices
```

## Response
```bash
{
    "status": 200,
    "isSuccess": true,
    "message": "성공",
    "data": [
        {
            "id": 1,
            "title": "공지사항 제목입니다.",
            "createdAt": "2022-07-28T15:25:11.000Z"
        },
        {
            "id": 2,
            "title": "공지사항 제목2입니다.",
            "createdAt": "2022-07-30T11:05:11.000Z"
        }
    ]
}
```

<br/><br/><br/>

---
# 공지사항 상세 조회

## URL
```bash 
GET http://localhost:3000/api/notices/1
```


## Response
```bash
{
    "status": 200,
    "isSuccess": true,
    "message": "성공",
    "data": [
        {
            "id": 1,
            "title": "공지사항 수정된 제목입니다.",
            "content": "공지사항 수정된 내용입니다.",
            "createdAt": "2022-07-28T15:25:11.000Z"
        }
    ]
}
```


<br/><br/><br/>

---
# 공지사항 삭제

## URL
```bash 
DELETE http://localhost:3000/api/notices/1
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