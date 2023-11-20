# User

## 회원 가입 (C)

### request

```json
[POST] /api/user/singup

{
    "eamil": "kim@ssafy.com",
    "password": 1234,
    "nickname": "김싸피"
}
```
admin : 0 - 일반유저 | 1 - 관리자
### response

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 201              |

## 로그인 (R)

### request

```json
[POST] /api/user/login

{
    "email": "junghoon1039@gmail.com",
    "password": "000123"
}
```

### reponse

|        | http status code |
| ------ | ---------------- |
| `json` | 200              |
| ` `    | 401              |

```json
{
	"userId": 2,
	"email": "junghoon1039@gmail.com",
	"password": "000123",
	"nickname": "관리자",
	"admin": 1,
	"createdTime": "2023-11-16 10:57:31",
	"updatedTime": null
}
```

## 로그아웃

### request

```json
[GET] /api/user/logout
```

### reponse

|     | http status code |
| --- | ---------------- |
| ` ` | 200              |


## 유저 정보 조회 (R)

### request

```json
[GET] /api/user?email={email}
```

### reponse

|        | http status code |
| ------ | ---------------- |
| `0`    | 200              |
| `1`    | 409              |


## 유저 정보 수정 (U)

### request

```json
[PATCH] /api/user/update/{userId}

{
    "password": "000123",
    "nickname": "관리자",
    "admin": 1
}
```
admin : 0 | 1
### reponse

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 200              |

## 유저 탈퇴 (D)

### request

```json
[DELETE] /api/user/delete/{userId}
```

### reponse

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 200              |

