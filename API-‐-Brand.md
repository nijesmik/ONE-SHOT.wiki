# Brand

## 브랜드 추가 (C)

### request

```json
[POST] /api/brand/create

{
    "brandName": "스타벅스",
    "logo": "https://img.com",
    "brandUrl": "https://crawling.com"
}
```

### response

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 201              |

## 브랜드 조회 (R)

### request

```json
[GET] /api/brand
```

### reponse

|        | http status code |
| ------ | ---------------- |
| `json` | 200              |
| ` `    | 500 or 204       |

```json
[
	{
		"brandId": 1,
		"brandName": "스타벅스",
		"logo": "https://img.com",
		"brandUrl": "https://crawling.com",
                "service": 1,
		"createdTime": "2023-11-16 10:57:31",
		"updatedTime": null
	},
	{
		"brandId": 2,
		"brandName": "매머드 커피",
		"logo": "https://img2.com",
		"brandUrl": "https://crawling2.com",
                "service": 1,
		"createdTime": "2023-11-16 10:57:31",
		"updatedTime": null
	}
]
```

## 브랜드 수정 (U)

### requset

```json
[PATCH] /api/brand/update/{brandId}

{
    "brandName": "스타벅스",
    "logo": "https://img.com",
    "service": 0,
    "brandUrl": "https://crawling.com"
}
```
serviece 서비스 여부 : 0 서비스 안함 | 1 서비스 함

### response

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 200              |

## 브랜드 삭제 (D)

### request

```json
[DELETE] /api/brand/delete/{brandId}
```

### response

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 200              |
