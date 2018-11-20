#### 2、API Reference 

| 接口 | 说明 |
| ---------------------------- | ---------------------- |
|[POST /api_v2/mCreateOrder](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#post-api_v2mcreateorder)     | 创建委托               |
| [POST /api_v2/mCancelOrder](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#post-api_v2mcancelorder)    | 撤销一个订单           |
| [POST /api_v2/mCancelOrderAll](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#post-api_v2morderdetail) | 撤销当前委托订单       |
| [POST /api_v2/mOrderDetail](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#post-api_v2morderdetail)    | 查询一个订单详情       |
| [POST /api_v2/mOrderList](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#post-api_v2morderlist)      | 查询当前委托           |
| [POST /api_v2/mAssets](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#post-api_v2morderdetail)         | 查询当前用户的所有账户 |
| [POST /api_v2/mAsset](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#post-api_v2morderdetail)          | 查询指定账户的余额     |
| [GET /api_v2/mQuotation](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#get-api_v2mquotation)       | 查询牌价               |
| [GET /api_v2/mDepth](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#get-api_v2mdepth)           | 查询深度               |
| [GET /api_v2/mOrderBook](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#get-api_v2morderbook)       | 查询交易历史           |
| [GET /api_v2/mAllQuotation](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#get-api_v2mallquotation)    | 查询所有牌价           |
| [GET /api_v2/mKline](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#get-api_v2mkline)           | 查询K线                |
| [GET /api_v2/mCoin](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#get-api_v2mcoin)            | 查询币                 |
| [GET /api_v2/mPair](https://github.com/InfluenceChain/inex-api/wiki/API-Reference#get-api_v2mpair)            | 查询交易对             |


#### 创建委托

#### POST /api_v2/mCreateOrder

请求参数

| 参数名称     | 是否必须 | 类型       | 描述       | 描述                         |
| ------------ | -------- | ---------- | ---------- | ---------------------------- |
| pair_id      | true     | string     | 交易对ID   |                              |
| order_amount | true     | string     | 委托量     | 根据交易对amount_decimal设定 |
| price        | true     | string     | 下单价格   | 根据交易对price_decimal设定  |
| type         | true     | string     | 下单类型   | 1:买入，2：卖出              |
| api_key      | true     | string     | 应用ID     |                              |
| nonce_str    | true     | string(16) | 随机字符串 | 16位字符串                   |
| sign         | true     | string     | 签名       | 大写                         |

#### 响应数据:

| 参数名称 | 是否必须 | 数据类型 | 描述                  |
| -------- | -------- | -------- | --------------------- |
| status   | true     | string   | 状态：1，正常；-1错误 |
| msg      | true     | string   |                       |
| data     | true     | object   | 返回数据              |

#### 请求响应例子:

```
Request:
    POST /api_v2/mCreateOrder 
    {
        "api_key": "379167147529601024",
        "nonce_str": "PxSDlTI8lPp8HP6y",
        "order_amount": "121212.000000",
        "pair_id": "29",
        "price": "0.200000",
        "type": "1",
        "sign": "E5E08F3002525DA839979CD619FF2B08DDDBEC591C4162F8F10CCB25D55EA1A7"
    }
Reponse:
    {
        "status": 1,
        "msg": "order_success",
        "data": {
            "order_no": "380552280325226496"
        }
    }
```





#### 撤销单个订单 API 

##### POST /api_v2/mCancelOrder

##### 请求参数

| 参数名称  | 是否必须 | 类型       | 描述       | 描述       |
| --------- | -------- | ---------- | ---------- | ---------- |
| pair_id   | true     | string     | 交易对ID   |            |
| order_no  | true     | string     | 订单编号   |            |
| api_key   | true     | string     | 应用ID     |            |
| nonce_str | true     | string(16) | 随机字符串 | 16位字符串 |
| sign      | true     | string     | 签名       | 大写       |

#### 响应数据:

| 参数名称 | 是否必须 | 数据类型 | 描述                  |
| -------- | -------- | -------- | --------------------- |
| status   | true     | string   | 状态：1，正常；-1错误 |
| msg      | true     | string   |                       |
| data     | true     | object   | 返回数据              |

#### 请求响应例子:

```
Request:
    POST /api_v2/mCancelOrder 
    {
        "api_key": "379167147529601024",
        "nonce_str": "7FdcmsIbvRtLJ5xN",
        "order_no": "380552280325226496",
        "pair_id": "29",
        "sign": "18E0B2015B90AD7B24120F4F6626AFA04810F796C4DCE7202E4DAA692A9F04A7"
    }
Reponse:
    {
        "status": '1',
        "msg": "cancel_order_success",
        "data": []
    }
```



#### 撤销所有订单  API 

##### POST /api_v2/mCancelOrderAll

##### 请求参数

| 参数名称  | 是否必须 | 类型       | 描述       | 描述       |
| --------- | -------- | ---------- | ---------- | ---------- |
| pair_id   | true     | string     | 交易对ID   |            |
| api_key   | true     | string     | 应用ID     |            |
| nonce_str | true     | string(16) | 随机字符串 | 16位字符串 |
| sign      | true     | string     | 签名       | 大写       |

#### 响应数据:

| 参数名称 | 是否必须 | 数据类型 | 描述                  |
| -------- | -------- | -------- | --------------------- |
| status   | true     | string   | 状态：1，正常；-1错误 |
| msg      | true     | string   |                       |
| data     | true     | object   | 返回数据              |

#### 请求响应例子:

```
Request:
    POST /api_v2/mCancelOrderAll
    {
        "api_key": "379167147529601024",
        "nonce_str": "7FdcmsIbvRtLJ5xN",
        "pair_id": "29",
        "sign": "18E0B2015B90AD7B24120F4F6626AFA04810F796C4DCE7202E4DAA692A9F04A7"
    }
Reponse:
    {
        "status": '1',
        "msg": "cancel_order_success",
        "data": []
    }
```



#### 查看订单  API 

##### POST /api_v2/mOrderDetail

##### 请求参数

| 参数名称  | 是否必须 | 类型       | 描述       | 描述       |
| --------- | -------- | ---------- | ---------- | ---------- |
| pair_id   | true     | string     | 交易对ID   |            |
| api_key   | true     | string     | 应用ID     |            |
| nonce_str | true     | string(16) | 随机字符串 | 16位字符串 |
| order_no  | true     | string     | 订单编号   |            |
| sign      | true     | string     | 签名       | 大写       |

#### 响应数据（data部分）:

| 参数名称      | 是否必须 | 数据类型 | 描述                                                   |
| ------------- | -------- | -------- | ------------------------------------------------------ |
| order_no      | true     | string   | 订单编号                                               |
| order_amount  | true     | string   | 委托量                                                 |
| created_at    | true     | string   | 订单创建时间戳                                         |
| type          | true     | string   | 订单类型（1:买，2:卖）                                 |
| price         | true     | string   | 委托价                                                 |
| deal_amount   | true     | string   | 已成交量                                               |
| fee           | true     | string   | 手续费                                                 |
| status        | true     | string   | 订单状态（1:委托中，2：已成交，3:部分成交，4：已撤销） |
| updated_at    | true     | string   | 订单更新时间                                           |
| fee_coin_code | true     | string   | 手续费币码                                             |
| argv_price    | true     | string   | 成交均价                                               |

#### 请求响应例子:

```
Request:
    POST /api_v2/mOrderDetail
    {
        "api_key": "379167147529601024",
        "nonce_str": "sLmFWZulvFx0PDdq",
        "order_no": "379555178895900672",
        "pair_id": "29",
        "sign": "411F25C87CDA9A87FDD0FD806845DA3FE0951AF4C58A481052F1DD203A4E3F5B"
    }
Reponse:
    {
        "status": 1,
        "msg": "",
        "data": {
            "order_no": "379555178895900672",
            "order_amount": "121212.00000000",
            "created_at": "1542099406",
            "type": "1",
            "price": "0.20000000",
            "deal_amount": "0.00000000",
            "fee": "0.00000000",
            "status": "4",
            "updated_at": "1542288810",
            "fee_coin_code": "INC",
            "argv_price": "0.00000000",
        }
    }
```



#### 查看委托中订单列表  API 

##### POST /api_v2/mOrderList

##### 请求参数

| 参数名称  | 是否必须 | 类型       | 描述              |
| --------- | -------- | ---------- | ----------------- |
| pair_id   | true     | string     | 交易对ID          |
| api_key   | true     | string     | 应用ID            |
| nonce_str | true     | string(16) | 16位随机字符串    |
| page      | true     | string     | 分页页码          |
| limit     | true     | string     | 每页条数，最大100 |
| sign      | true     | string     | 签名              |

#### 响应数据（data部分，二维数组）:

| 参数名称      | 是否必须 | 数据类型 | 描述                                                   |
| ------------- | -------- | -------- | ------------------------------------------------------ |
| order_no      | true     | string   | 订单编号                                               |
| order_amount  | true     | string   | 委托量                                                 |
| created_at    | true     | string   | 订单创建时间戳                                         |
| type          | true     | string   | 订单类型（1:买，2:卖）                                 |
| price         | true     | string   | 委托价                                                 |
| deal_amount   | true     | string   | 已成交量                                               |
| fee           | true     | string   | 手续费                                                 |
| status        | true     | string   | 订单状态（1:委托中，2：已成交，3:部分成交，4：已撤销） |
| updated_at    | true     | string   | 订单更新时间                                           |
| fee_coin_code | true     | string   | 手续费币码                                             |
| argv_price    | true     | string   | 成交均价                                               |

#### 请求响应例子:

```
Request:
    POST /api_v2/mOrderList
    {
        "api_key": "379167147529601024",
        "limit": "2",
        "nonce_str": "FlWA72Cls4qkZx6Y",
        "page": "1",
        "pair_id": "29",
        "sign": "7F74B661E2AB03D7A3D5F2A0927F201D8E1B09F5DD9CC33540E38BBD96E36D53"
    }
Reponse:
    {
        "status": "1",
        "msg": "成功",
        "data": [{
            "order_no": "380555744115687424",
            "order_amount": "121212.00000000",
            "created_at": "1542337959",
            "type": "1",
            "price": "0.20000000",
            "deal_amount": "0.00000000",
            "fee": "0.00000000",
            "status": "1",
            "updated_at": "1542337959",
            "fee_coin_code": "INC",
            "argv_price": "0.00000000"
        }, {
            "order_no": "379555186181406720",
            "order_amount": "121212.00000000",
            "created_at": "1542099408",
            "type": "1",
            "price": "0.20000000",
            "deal_amount": "0.00000000",
            "fee": "0.00000000",
            "status": "1",
            "updated_at": "1542099408",
            "fee_coin_code": "INC",
            "argv_price": "0.00000000"
        }]
    }
```



#### 查看单个资产  API 

##### POST /api_v2/mAsset

##### 请求参数

| 参数名称  | 是否必须 | 类型       | 描述           |
| --------- | -------- | ---------- | -------------- |
| coin_id   | true     | string     | 币ID           |
| api_key   | true     | string     | 应用ID         |
| nonce_str | true     | string(16) | 16位随机字符串 |
| sign      | true     | string     | 签名           |

#### 响应数据（data部分）:

| 参数名称         | 是否必须 | 数据类型 | 描述     |
| ---------------- | -------- | -------- | -------- |
| available_amount | true     | string   | 可用资产 |
| frozen_amount    | true     | string   | 冻结资产 |
| lock_amount      | true     | string   | 锁仓     |
| coin_id          | true     | string   | 币ID     |
| amount           | true     | string   | 总资产   |
|                  |          |          |          |

#### 请求响应例子:

```
Request:
    POST /api_v2/mAsset
    {
        "api_key": "379167147529601024",
        "coin_id": "1",
        "nonce_str": "SxapeBjRLynquQui",
        "sign": "87C4642B8AF9F25A538732BCD9833F939DB49D0999A3AB636113AED8761B2B97"
    }
Reponse:
    {
        "status": "1",
        "msg": "",
        "data": {
            "available_amount": "997983.72597702",
            "frozen_amount": "0.00000000",
            "lock_amount": "0.00000000",
            "coin_id": "1",
            "amount": "997983.72597702"
        }
    }
```



#### 查看所有资产  API 

##### POST /api_v2/mAssets

##### 请求参数

| 参数名称  | 是否必须 | 类型       | 描述           |
| --------- | -------- | ---------- | -------------- |
| api_key   | true     | string     | 应用ID         |
| nonce_str | true     | string(16) | 16位随机字符串 |
| sign      | true     | string     | 签名           |

#### 响应数据（data部分,二维数组）:

| 参数名称         | 是否必须 | 数据类型 | 描述     |
| ---------------- | -------- | -------- | -------- |
| available_amount | true     | string   | 可用资产 |
| frozen_amount    | true     | string   | 冻结资产 |
| lock_amount      | true     | string   | 锁仓     |
| coin_id          | true     | string   | 币ID     |
| amount           | true     | string   | 总资产   |
|                  |          |          |          |

#### 请求响应例子:

```
Request:
    POST /api_v2/mAssets
    {
        "api_key": "379167147529601024",
        "nonce_str": "SxapeBjRLynquQui",
        "sign": "87C4642B8AF9F25A538732BCD9833F939DB49D0999A3AB636113AED8761B2B97"
    }
Reponse:
    {
        "status": "1",
        "msg": "",
        "data": [{
            "coin_id": "1",
            "available_amount": "997983.72597702",
            "frozen_amount": "0.00000000",
            "lock_amount": "0.00000000",
            "amount": "997973.72597702"
        }, {
            "coin_id": "12",
            "available_amount": "563246.28219274",
            "frozen_amount": "436363.00000000",
            "lock_amount": "0.00000000",
            "amount": "999609.28219274"
        }, {
            "coin_id": "3",
            "available_amount": "1.53400000",
            "frozen_amount": "0.0000000",
            "lock_amount": "0.00000000",
            "amount": "1.53400000"
        }]
    }
```
#### 查看牌价  API 

##### GET /api_v2/mQuotation

##### 请求参数

| 参数名称 | 是否必须 | 类型   | 描述     |
| -------- | -------- | ------ | -------- |
| pair_id  | true     | string | 交易对ID |

#### 响应数据（data部分）:

| 参数名称   | 是否必须 | 数据类型 | 描述             |
| ---------- | -------- | -------- | ---------------- |
| id         | true     | string   | 交易对ID         |
| created_at | true     | string   | 时间戳           |
| last_price | true     | string   | 最新成交价       |
| high       | true     | string   | 24小时最高成交价 |
| low        | true     | string   | 24小时最低成交价 |
| pair_name  | true     | string   | 交易对名字       |
| volume     | true     | string   | 24小时成交量     |

#### 请求响应例子:

```
Reponse:
    {
        "status": "1",
        "msg": "",
        "data": {
                "id": "3",
                "created_at": "1526470078",
                "last_price": "2.6857",
                "high": "2.6858",
                "low": "2.6857",
                "pair_name": "ETH_INC",
                "volume": "201.00000000"
        }
    }
```



#### 查看深度  API 

##### GET /api_v2/mDepth

##### 请求参数

| 参数名称 | 是否必须 | 类型   | 描述     |
| -------- | -------- | ------ | -------- |
| pair_id  | true     | string | 交易对ID |

#### 响应数据（data部分,二维数组）:

| 参数名称 | 是否必须 | 数据类型 | 描述         |
| -------- | -------- | -------- | ------------ |
| price    | true     | string   | 委托价       |
| volume   | true     | string   | 数量(非累加) |

#### 请求响应例子:

```
Reponse:
    {
        "status": "1",
        "msg": "",
        "data":[{
                "price": "0.01400000",
                "amount": "10242.6474"
            },
            {
                "price": "0.01356200",
                "amount": "2356"
            }]
    }
```



#### 查看所有牌照  API 

##### GET /api_v2/mQuotationAll

##### 请求参数

| 参数名称 | 是否必须 | 类型 | 描述 |
| -------- | -------- | ---- | ---- |
|          |          |      |      |

#### 响应数据（data部分）:

| 参数名称   | 是否必须 | 数据类型 | 描述             |
| ---------- | -------- | -------- | ---------------- |
| id         | true     | string   | 交易对ID         |
| created_at | true     | string   | 时间戳           |
| last_price | true     | string   | 最新成交价       |
| high       | true     | string   | 24小时最高成交价 |
| low        | true     | string   | 24小时最低成交价 |
| pair_name  | true     | string   | 交易对名字       |
| volume     | true     | string   | 24小时成交量     |

#### 请求响应例子:

```
Reponse:
    {
        "status": "1",
        "msg": "",
        "data":[{
            "pair_name": "MANA_BTC",
            "id": "33",
            "created_at": "1542168103",
            "last_price": "0.00001432",
            "high": "1.54E-5",
            "low": "0.00001430",
            "volume": "2522094.40050000"
        },
        {
            "pair_name": "MANA_ETH",
            "id": "32",
            "created_at": "1542168069",
            "last_price": "0.00047837",
            "high": "0.00052",
            "low": "0.000473",
            "volume": "2137502.73550000"
        }]
    }
```

#### 查看交易历史  API 

##### GET /api_v2/mOrderBook

##### 请求参数

| 参数名称 | 是否必须 | 类型   | 描述     |
| -------- | -------- | ------ | -------- |
| pair_id  | true     | string | 交易对ID |

#### 响应数据（data部分）:

| 参数名称   | 是否必须 | 数据类型 | 描述                     |
| ---------- | -------- | -------- | ------------------------ |
| type       | true     | string   | 交易方向(1:买入，2:卖出) |
| pair_id    | true     | string   | 交易对ID                 |
| price      | true     | string   | 成交价格                 |
| volume     | true     | string   | 成交量                   |
| turnover   | true     | string   | 成交额                   |
| created_at | true     | string   | 创建时间戳               |

#### 请求响应例子:

```
Reponse:
    {
        "status": "1",
        "msg": "",
        "data":[{
            "type": "1",
            "pair_id": "28",
            "price": "1.00000000",
            "volume": "2",
            "turnover": "2",
            "created_at": "1542357731"
        },
        {
            "type": "1",
            "pair_id": "28",
            "price": "1.00000000",
            "volume": "1",
            "turnover": "1",
            "created_at": "1542357601"
        }]
    }
```

#### 查看K线  API 

##### GET /api_v2/mKline

##### 请求参数

| 参数名称 | 是否必须 | 类型   | 描述                                                         |
| -------- | -------- | ------ | ------------------------------------------------------------ |
| pair_id  | true     | string | 交易对ID                                                     |
| time     | true     | string | 时间段1m, 5m, 15m, 30m; 1h, 2h, 4h, 6h, 12h; 1d, 7d (m 代表分钟; h 代表小时; d 代表天) |

#### 响应数据（data部分）:

| 参数名称   | 是否必须 | 数据类型 | 描述         |
| ---------- | -------- | -------- | ------------ |
| last_price | true     | string   | 最新价格     |
| open_price | true     | string   | 开盘价格     |
| low        | true     | string   | 最低成交价   |
| high       | true     | string   | 最高成交价   |
| volume     | true     | string   | 24小时成交量 |
| start_time | true     | string   | 开始时间     |

#### 请求响应例子:

```
Reponse:
    {
        "status": "1",
        "msg": "",
        "data":[{
            "last_price": "0.01461489",
            "open_price": "0.01461489",
            "low": "0.01461489",
            "high": "0.01461489",
            "volume": "6052",
            "start_time": "1542609000"
        },
        {
            "last_price": "0.01456317",
            "open_price": "0.01524813",
            "low": "0.01456317",
            "high": "0.01524813",
            "volume": "16490.00000000",
            "start_time": "1542608700"
        }]
    }
```



#### 查看所有币种  API 

##### GET /api_v2/mCoin

##### 请求参数

| 参数名称 | 是否必须 | 类型 | 描述 |
| -------- | -------- | ---- | ---- |
|          |          |      |      |

#### 响应数据（data部分）:

| 参数名称  | 是否必须 | 数据类型 | 描述   |
| --------- | -------- | -------- | ------ |
| coin_id   | true     | string   | 币ID   |
| coin_code | true     | string   | 币名称 |

#### 请求响应例子:

```
Reponse:
    {
        "status": "1",
        "msg": "",
        "data":[{
            "coin_id": "18",
            "coin_code": "MANA",
            "status": "1"
        },
        {
            "coin_id": "17",
            "coin_code": "GXC",
            "status": "1"
        }]
    }
```



#### 查看所有币种  API 

##### GET /api_v2/mPair

##### 请求参数

| 参数名称 | 是否必须 | 类型 | 描述 |
| -------- | -------- | ---- | ---- |
|          |          |      |      |

#### 响应数据（data部分）:

| 参数名称       | 是否必须 | 数据类型 | 描述         |
| -------------- | -------- | -------- | ------------ |
| id             | true     | string   | 交易对ID     |
| pair_name      | true     | string   | 交易对名     |
| is_trade       | true     | string   | 是否可以交易 |
| price_decimal  | true     | string   | 价格小数位   |
| amount_decimal | true     | string   | 数量小数位   |
| status         | true     | string   | 状态         |

#### 请求响应例子:

```
Reponse:
    {
        "status": "1",
        "msg": "",
        "data":[{
            "id": "33",
            "pair_name": "MANA_BTC",
            "is_trade": "1",
            "price_decimal": "8",
            "amount_decimal": "4",
            "status": "2"
        },
        {
            "id": "32",
            "pair_name": "MANA_ETH",
            "is_trade": "1",
            "price_decimal": "8",
            "amount_decimal": "4",
            "status": "2"
        }]
    }
```
