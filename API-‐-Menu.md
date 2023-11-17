# Menu

## 메뉴 추가 (C)

### requset

```json

[POST] /api/menu/create

{
    "brandId": 1,
    "menuName": "아이스 카페 아메리카노",
    "img": "http://img.com",
    "price": 4500,
    "size": "tall 355ml",
    "temperature": "ICE",
    "type": "COFFEE"
}
```

### response

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 201              |

## 브랜드 메뉴 조회 (R)

### request

```json
[GET] /api/menu?brandId={brandId}
```

### reponse

|        | http status code |
| ------ | ---------------- |
| `json` | 200              |
| ` `    | 401              |

```json
[
	{
		"menuId": 1,
		"brandId": 1,
		"menuName": "아이스 카페 아메리카노",
		"img": "http://img.com",
		"price": 4500,
		"size": "tall 355ml",
		"temperature": "ICE",
		"type": "COFFEE",
		"createdTime": "2023-11-16 10:57:31",
		"updatedTime": null
	},
	{
		"menuId": 2,
		"brandId": 1,
		"menuName": "카페 아메리카노",
		"img": "http://img.com",
		"price": 4500,
		"size": "tall 355ml",
		"temperature": "HOT",
		"type": "COFFEE",
		"createdTime": "2023-11-16 10:57:31",
		"updatedTime": null
	}
]
```

## 개별 메뉴 조회 (R)

### request

```json
[GET] /api/menu/{menuId}
```

### response

|        | http status code |
| ------ | ---------------- |
| `json` | 200              |
| ` `    | 401              |

```json
{
	"menuId": 1,
	"brandId": 1,
	"menuName": "아이스 카페 아메리카노",
	"img": "http://img.com",
	"price": 4500,
	"size": "tall 355ml",
	"temperature": "ICE",
	"type": "COFFEE",
	"createdTime": "2023-11-16 10:57:31",
	"updatedTime": null
}
```

## 메뉴 수정 (U)

### requset

```json
[PATCH] /api/menu/update/{menuId}

{
    "menuName": "카페 아메리카노",
    "img": "http://img.com",
    "price": 4500,
    "size": "tall 355ml",
    "temperature": "HOT",
    "type": "COFFEE"
}
```

### response

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 200              |

## 메뉴 삭제 (D)

### requset

```json
[DELETE] /api/menu/delete/{menuId}
```

### response

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 200              |
