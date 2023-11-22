# Menu

## 메뉴 추가 (C)

### requset

```json

[POST] /api/menu/create

{
    "brandId": 1,
    "menuName": "아이스 카페 아메리카노",
    "img": "http://img.com",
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
[GET] /api/menu
```
| query string          |
| --------------------- |
| `brandId={brandId}`   |

### reponse

|        | http status code |
| ------ | ---------------- |
| `json` | 200              |
| ` `    | 401              |

```json
{
        "menuType" : ["커피","라떼","아이스티"],
        "menuList" :[
	                {
                            "menuId": 39,
                            "brandId": 1,
                            "menuName": "고구마 라떼",
                            "img": "https://www.mmthcoffee.com/files/menu/149584b027f37949651152ad07fcca7f.png",
                            "type": "논커피",
                            "defaultPrice": 3100,
                            "defaultSize": "M",
                            "defaultSizeName": "미디움",
                            "createdTime": "2023-11-21 15:53:12",
                            "updatedTime": null
                        },
                        {
                            "menuId": 51,
                            "brandId": 1,
                            "menuName": "깔라만시 에이드",
                            "img": "https://www.mmthcoffee.com/files/menu/c77ff17d91b29c1e79f8536764dcc8b0.png",
                            "type": "티·에이드",
                            "defaultPrice": 3600,
                            "defaultSize": "M",
                            "defaultSizeName": "미디움",
                            "createdTime": "2023-11-21 15:53:12",
                            "updatedTime": null
            }
        ]
}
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
	"type": "COFFEE",
        "defaultPrice": 0,
        "defaultSize": null,
        "defaultSizeName": null,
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
