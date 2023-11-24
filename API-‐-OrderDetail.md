# OrderDetail

## 메뉴 선택, 주문 추가 (C)

### request - post

```json
[POST] /api/order-detail/create

{
    "orderId": 1,
    "menuDetailId": 1,
    "name": "김싸피",
    "amount": 2
}
```

### reponse

| value | http status code |
| ----- | ---------------- |
| ``    | 500              |
| `{orderDetailId}`   | 201              |

## 주문 개별 조회 (R)

### request

```json
[GET] /api/order-detail/{orderDetailId}
```

### reponse

```json
{
	"orderDetailId": 1,
	"orderId": 1,
	"menuId": 1,
	"name": "김싸피",
	"amount": 2,
	"createdTime": "2023-11-16 10:57:31",
	"updatedTime": null
}
```

## 주문 수정 (U)

### request

```json
[PATCH] /api/order-detail/update/{orderDetailId}

{
    "menuId": 1,
    "amount": 2
}
```

### reponse

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 200              |

## 주문 삭제 (D)

### request - delete

```json
[DELETE] /api/order-detail/delete/{orderDetailId}
```

### reponse

| value | http status code |
| ----- | ---------------- |
| `0`   | 500              |
| `1`   | 200              |
