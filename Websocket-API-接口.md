# 系统api
## ping
#请求

* method:`server.ping`

#例
<pre><code>{ "method":"server.ping", "params":[], "id": 0 }</code></pre>
#响应
<pre><code>{"error": null, "result": "pong", "id": 0}</code></pre>

## 服务器时间
#请求

* method:`server.time`

#例
<pre><code>{ "method":"server.time", "params":[], "id": 0 }</code></pre>
#响应
<pre><code>{"error": null, "result": 1534701758, "id": 0}</code></pre>

***
# 市场api
## K线
#请求

* method:`kline.query`
* params:
1. `market`   (string)
1. `start`   (开始时间 int)
1. `end`      (结束时间 int)
1. `interval` (int 如要查询1min的k线，则间隔为60)

#例：
<pre><code>{ "method":"kline.query", "params":[ "BTCUSDT", 1534602958,1534702958,900], "id": 5 }</code></pre>

#响应
<pre><code>{
    "error": null,
    "result": [
        [
            1534602600, //时间
            "8050.55",  //开盘
            "8047.35",  //收盘
            "8088.04",  //最高价
            "8025.33",  //最低价
            "120.51",   //交易量
            "923547.48",//金额
            "BTCUSDT"
        ], 
        ...
    ], 
    "id": 5
}</code></pre>
#订阅：
* method:`kline.subscribe`
* params:
1. 'market' 
2. ‘interval’ (int 比如要订阅1min的k线，则间隔为60)

#例：
<pre><code>{ "method":"kline.subscribe", "params":[ "BTCUSDT", 900], "id": 6 }</code></pre>

#推送：
<pre><code>{
    "method": "kline.update", 
    "params": [
        [
            1534704300, //时间
            "9008.87",  //开盘
            "8050.55",  //收盘
            "9008.87",  //最高价
            "8050.55",  //最低价
            "32",       //交易量
            "282533.92",//金额
            "BTCUSDT"
        ]
    ], 
    "id": null
}</code></pre>
## 深度
#请求

* method:`depth.query`
* params:
1. `market`  (string)
1. `limit`   (请求数量 int)
1. `interval`(合并深度 string 如“0.001”表示合并为3位小数的深度 不合并深度则为“0”)

#例：
<pre><code>{ "method":"depth.query", "params":[ "BTCUSDT",20,"0"], "id": 7 }</code></pre>

#响应
<pre><code>{
    "error": null, 
    "result": {
        "asks": [
            [
                "8053.87", 
                "12"
            ],
            ...
        ], 
        "bids": [
            [
                "8050.55", 
                "0.25"
            ], 
            ...
        ]
    }, 
    "id": 7
}</code></pre>
#订阅：
* method:`depth.subscribe`
* params:
1. `market`  (string)
1. `limit`   (请求数量 int)
1. `interval`(深度 String 如0.1 0.001 不合并深度则为“0”)

#例：
<pre><code>{ "method":"depth.subscribe", "params":[ "BTCUSDT",20,"0"], "id": 7 }</code></pre>

#推送：
<pre><code>{
    "method": "depth.update", 
    "params": [
        true, 
        {
            "asks": [
                [
                    "8053", 
                    "0.05"
                ],
                ...
            ], 
            "bids": [
                [
                    "8050.55", 
                    "3.22"
                ], 
                ...
        }, 
        "BTCUSDT"
    ], 
    "id": null
}</code></pre>
## 成交记录
#请求

* method:`deals.query`
* params:
1. `market`  (string)
1. `limit`   (请求数量 int)
1. `last_id` (上次返回结果的ID int)

#例：
<pre><code>{ "method":"deals.query", "params":[ "BTCUSDT",20,"0"], "id": 8 }</code></pre>

#响应
<pre><code>{
    "error": null, 
    "result": [
        {
            "id": 781, 
            "time": 1534704616.475093, 
            "price": "8050.55", 
            "amount": "2.1", 
            "type": "sell"
        }, 
        {
            "id": 780, 
            "time": 1534704616.468148, 
            "price": "9008.87", 
            "amount": "3", 
            "type": "buy"
        }, 
        ...
    ], 
    "id": 8
}</code></pre>
#订阅：
* method:`deals.subscribe`
* params:
1. `market`  (string)
1. `market`  (string)

...

#例：
<pre><code>{ "method":"deals.subscribe", "params":[ "BTCUSDT","ETHUSDT"], "id": 9 }</code></pre>

#推送：
<pre><code>{
    "method": "deals.update", 
    "params": [
        "BTCUSDT", 
        [
            {
                "id": 781, 
                "time": 1534704616.475093, 
                "price": "8050.55", 
                "amount": "2.1", 
                "type": "sell"
            }, 
            {
                "id": 780, 
                "time": 1534704616.468148, 
                "price": "9008.87", 
                "amount": "3", 
                "type": "buy"
            }, 
           
        ]
    ], 
    "id": null
}</code></pre>
