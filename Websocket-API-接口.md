# 系统api
## ping
请求

* method:`server.ping`

响应
<pre><code>{"error": null, "result": "pong", "id": 0}</code></pre>

## 服务器时间
请求

* method:`server.time`

响应
<pre><code>{"error": null, "result": 1534701758, "id": 0}</code></pre>

***
# 市场api
## K线
请求

* method:`kline.query`
* params:
1. `market`   (string)
1. `start`   (开始时间 int)
1. `end`      (结束时间 int)
1. `interval` (int 如要查询1min的k线，则间隔为60)

例：`{ "method":"kline.query", "params":[ "BTCUSDT", 1534602958,1534702958,900], "id": 5 }`

响应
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
订阅：
* method:`kline.subscribe`
* params:
1. 'market' 
2. ‘interval’ (int 比如要订阅1min的k线，则间隔为60)
例：`{ "method":"kline.subscribe", "params":[ "BTCUSDT", 900], "id": 6 }`

推送：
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

  
