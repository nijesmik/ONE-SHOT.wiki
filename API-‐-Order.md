# Order

## 주문서 생성 (C)

### request

```json
[POST] /api/order/create
```
| query string          |
| --------------------- |
| `brandId={brandId}` |
service : 0 - 종료 안됨 | 1 - 종료됨

비회원은 user_id를 0으로 세션에 등록해야함

### reponse

| value  | http status code |
| ------ | ---------------- |
| `String` | 201            |
| ` `    | 500              |

```json
"sdli9ursd"
```

## 주문 내역 조회 (R)

### request

```json
[GET] /api/order
```

| query string           |
| ---------------------  |
| `orderCode={orderCode}`|
| `admin={admin}`        |

### reponse

| value  | http status code | 설명      |
| ------ | ---------------- | --------- |
| `0`    | 204              | 메뉴 선택 |
| `json` | 200              | 주문 결과 |
| `1`    | 204              | 주문 종료 |

```json
{
	"order": {
		"orderId": 1,
		"userId": 1,
		"orderUrl": "http://one-shot.io/sdli9ursd",
		"service": 0,
		"createdTime": "2023-11-16 10:57:31",
		"updatedTime": null
	},
	"orderDetail": [
		{
			"orderDetailId": 1,
			"orderId": 1,
			"menuDetailId": 1,
			"name": "김싸피",
			"amount": 2,
			"menuName": "아메리카노",
			"img": "img.com",
			"unitPrice": 3000,
			"size": "S",
			"sizeName": "톨",
			"temperature": "ICE",
			"createdTime": "2023-11-16 10:57:31",
			"updatedTime": null
		},
		{
			"orderDetailId": 2,
			"orderId": 1,
			"menuDetailId": 1,
			"name": "홍싸피",
			"amount": 2,
			"menuName": "카페라떼",
			"img": "img.com",
			"unitPrice": 3500,
			"size": "M",
			"sizeName": "그란데",
			"temperature": "HOT",
			"createdTime": "2023-11-16 10:57:31",
			"updatedTime": null
		}
	]
}
```

## 주문서 수정 (U)

### request

```json
[PATCH] /api/order/update/{orderId}

{
    "service" : 1
}
```
service : 0 - 종료 안됨 | 1 - 종료됨

### response

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 200              |

## 주문서 삭제 (D)

### request

```json
[DELETE] /api/order/delete/{orderId}
```

### reponse

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 200              |
