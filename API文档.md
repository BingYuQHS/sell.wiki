## 买家商品API
### 商品列表
接口

`GET /sell/buyer/product/list`

参数

`无`

返回

`{
    "code": 0,
    "msg": "成功",
    "data": [
        {
            "name": "热销榜",
            "type": 2,
            "foods": [
                {
                    "id": "123456",
                    "name": "皮蛋粥",
                    "price": 3.2,
                    "description": "很好喝的粥",
                    "icon": "http://xxx.jpg"
                }
            ]
        }
    ]
}`