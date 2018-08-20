## 行情API
**GET /api/v1/market/list 获取交易对列表**

#请求参数:

无

#例

[https://api.cokeex.com/api/v1/market/list](https://api.cokeex.com/api/v1/market/list)

#响应数据:
<pre><code>{
    "id":1534740392783,
    "result":[
        {
            "amount_prec":下单数量精度,
            "min_amount":最小下单数量,
            "name":交易对名称,
            "price_prec":下单价格精度,
            "baseCoin":基础货币,
            "fee_prec":手续费精度,
            "quoteCoin":计价货币
        }
        ...
    ],
    "error":null
}</code></pre>
**GET /api/v1/market/kline 获取K线数据**

#请求参数:

* `market`：交易对
* `limit`：数量（0-1000）
* `type`：（1min;5min;15min;30min;1hour;4hour;1day;1week）

#例

[https://api.cokeex.com/api/v1/market/kline?market=BTCUSDT&limit=20&type=30min](https://api.cokeex.com/api/v1/market/kline?market=BTCUSDT&limit=20&type=30min)

#响应数据:
<pre><code>{
    "id":1534744692467,
    "result":[
 
        [
            1534740900,//时间
            "8652.11", //开盘
            "8651.66", //收盘
            "8653.53", //最高
            "8651.6",  //最低
            "4927.23", //数量
            "42633226.0487",//金额
            "BTCUSDT"
        ],
        [
            1534741200,
            "8651.66",
            "8653.1",
            "8653.21",
            "8651.58",
            "2931.58",
            "25365049.0399",
            "BTCUSDT"
        ]
        ...
    ],
    "error":null
}</code></pre>
**GET /api/v1/market/depth 获取深度数据**

#请求参数:

* `market`：交易对
* `merge`：合并深度（0.01 0.001 0.0001等，不合并深度为0）
* `limit`：深度数据数量（5,10,20）

#例

[https://api.cokeex.com/api/v1/market/depth?market=BTCUSDT&merge=0.01&limit=20](https://api.cokeex.com/api/v1/market/depth?market=BTCUSDT&merge=0.01&limit=20)

#响应数据:
<pre><code>{
    "id":1534745154497,
    "result":{
        "asks":[          //卖出深度
            [
                "8651.61",
                "1.61"
            ],
            [
                "8651.83",
                "0.99"
            ]
            ...
        ],
        "bids":[         //买入深度
            [
                "8651.42",
                "354.29"
            ],
            [
                "8651.41",
                "5.33"
            ]
            ...
        ]
    },
    "error":null
}</code></pre>
**GET /api/v1/market/deals 获取成交记录**

#请求参数:

* `market`：交易对
* `last_id`：交易历史ID，发送0从最新记录中提取。

#例

[https://api.cokeex.com/api/v1/market/deals?market=BTCUSDT&last_id=0](https://api.cokeex.com/api/v1/market/deals?market=BTCUSDT&last_id=0)

#响应数据:
<pre><code>{
    "id":1534745525569,
    "result":[
        {
            "amount":"0.11",          //数量
            "id":241490,              //订单id
            "time":1534744067.565376, //时间
            "price":"8651.42",        //价格
            "type":"sell"             //方向
        },
        {
            "amount":"0.22",
            "id":241489,
            "time":1534744067.356431,
            "price":"8651.42",
            "type":"buy"
        }
        ...
    ],
    "error":null
}</code></pre>
