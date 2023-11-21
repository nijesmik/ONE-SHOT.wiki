# MenuDetail

## 메뉴 상세 추가 (C)

### requset

```json

[POST] /api/menu-detail/create

{
    "menuId": 1,
    "price": 3000,
    "size": "S",
    "sizeName": "tall 355ml",
    "temperature": "ICE"
}
```
size : "S" | "M" | "L"

temperature : "ICE" | "HOT" | "ELSE"

### response

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 201              |

## 주문별 메뉴 상세 조회 (R)

### request

```json
[GET] /api/menu-detail
```
| query string          |
| --------------------- |
| `menuId={menuId}`     |

### response

|        | http status code |
| ------ | ---------------- |
| `json` | 200              |
| ` `    | 401              |

```json

[
	{
 	    "menuDetailId": 1,
	    "menuId": 1,
	    "price": 3000,
	    "size": "S",
	    "sizeName": "tall 355ml",
	    "temperature": "ICE",
	    "createdTime": "2023-11-16 10:57:31",
	    "updatedTime": null
	},
	{
 	    "menuDetailId": 2,
	    "menuId": 1,
	    "price": 3500,
	    "size": "M",
	    "sizeName": "tall 355ml",
	    "temperature": "HOT",
	    "createdTime": "2023-11-16 10:57:31",
	    "updatedTime": null
	}
]
```

## 개별 메뉴 상세 조회 (R)

### request

```json
[GET] /api/menu-detail/{menuDetailId}
```

### response

|        | http status code |
| ------ | ---------------- |
| `json` | 200              |
| ` `    | 401              |

```json
{
    "menuDetailId": 1,
    "menuId": 1,
    "price": 3000,
    "size": "S",
    "sizeName": "tall 355ml",
    "temperature": "ICE",
    "createdTime": "2023-11-16 10:57:31",
    "updatedTime": null
}
```

## 메뉴 상세 수정 (U)

### requset

```json
[PATCH] /api/menu-detail/update/{menuDetailId}

{
    "price": 3000,
    "size": "S",
    "sizeName": "tall 355ml",
    "temperature": "ICE"
}
```
size : "S" | "M" | "L"

temperature : "ICE" | "HOT" | "ELSE"

### response

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 200              |

## 메뉴 상세 삭제 (D)

### requset

```json
[DELETE] /api/menu-detail/delete/{menuDetailId}
```

### response

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 200              |
