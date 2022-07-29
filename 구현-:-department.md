department에 대한 상세 구현 문서입니다.

기능 목록
1. 부서 생성
2. 부서 수정
3. 부서 전체 조회
4. 부서 상세 조회

<br/><br/><br/>

---
# 부서 생성

## URL
```bash 
POST http://localhost:3000/api/department
```
## Request
```bash
{
    "name" : "개발1팀"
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
            "createdAt": "2022-07-29T11:44:52.895Z",
            "updatedAt": null
        }
    ]
}
```


<br/><br/><br/>

---

# 부서 수정

## URL
```bash 
PATCH http://localhost:3000/api/department/1

```
## Request
```bash
{
    "name" : "개발2팀"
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

# 부서 전체 조회

## URL
```bash 
GET http://localhost:3000/api/department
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
            "name": "신입사원",
            "companyDepartment": {
                "name": "디자인팀"
            }
        },
        {
            "id": 3,
            "name": "신입사원2",
            "companyDepartment": {
                "name": "디자인팀"
            }
        },
        {
            "id": 2,
            "name": "경력사원",
            "companyDepartment": {
                "name": "개발팀"
            }
        },
        {
            "id": 4,
            "name": "경력사원2",
            "companyDepartment": {
                "name": "개발팀"
            }
        },
    ]
}
```

<br/><br/><br/>

---
# 부서 상세 조회

## URL
```bash 
GET http://localhost:3000/api/department/1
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
            "name": "신입사원",
            "companyDepartment": {
                "name": "디자인팀"
            }
        },
        {
            "id": 3,
            "name": "신입사원2",
            "companyDepartment": {
                "name": "디자인팀"
            }
        },
    ]
}
```