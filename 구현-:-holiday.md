holiday에 대한 상세 구현 문서입니다.

기능 목록
1. 휴가 등록
2. 휴가 수정 신청
3. 휴가 조회
4. 휴가 신청 취소

<br/><br/><br/>

---
# 휴가 등록

## URL
```bash 
POST http://localhost:3000/api/holiday
```
## Request
```bash
{
    "startDate" : "20220728",
    "endDate" : "20220729"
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
            "id": 18,
            "createdAt": "2022-07-28T11:26:49.679Z",
            "updatedAt": null,
            "signType": 0,
            "signTime": "2022-07-29T11:26:49.000Z"
        }
    ]
}
```


## Validation Check
- endDate : starDate보다 이전 날짜 등록 불가능


<br/><br/><br/>

---

# 휴가 수정 신청 (관리자 권한 : 휴가 승인/거부)

## URL
```bash 
PATCH http://localhost:3000/api/holiday/2

```
## Request
```bash
{
    "startDate" : "20220702",
    "endDate" : "20220729",
    "signType" : 1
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
- endDate : starDate보다 이전 날짜 등록 불가능


<br/><br/><br/>

# 휴가 조회(관리자 권한 : 전체 인원 휴가 조회)

## URL
```bash 
GET http://localhost:3000/api/holiday?type=0
```

## Response
```bash
{
    "status": 200,
    "isSuccess": true,
    "message": "성공",
    "data": [
        {
            "id": 20,
            "startDate": "2022-07-28T15:00:00.000Z",
            "endDate": "2022-08-04T15:00:00.000Z",
            "holidaySum": 7,
            "user": {
                "id": 7,
                "name": "7",
                "email": "7@gmail.com"
            }
        },
        {
            "id": 19,
            "startDate": "2022-06-30T00:00:00.000Z",
            "endDate": "2022-07-29T13:38:28.000Z",
            "holidaySum": 2,
            "user": {
                "id": 7,
                "name": "7",
                "email": "7@gmail.com"
            }
        }
    ]
}
```

<br/><br/><br/>

---
# 휴가 신청 취소

## URL
```bash 
DELETE http://localhost:3000/api/holiday/1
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