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
## 账户
**GET /api/v1/account/balance 获取用户余额**

#请求标头

* authorization:[签名数据](https://github.com/cokeex/cokeex_api_doc/wiki/REST-API-%E7%AD%BE%E5%90%8D%E8%AE%A4%E8%AF%81)

#请求参数:

* `access_id`：access_id
* `tonce`：unix时间戳。

#例
<pre><code>https://api.cokeex.com/api/v1/account/balance?access_id=60ba21958cb7a5319a802158e5546ae5&tonce=1534746287
</code></pre>
#响应数据:
<pre><code>{
    "id":1534746773188,
    "result":{
        "BTC":{
            "freeze":"97.08",         //冻结数量
            "available":"199.35664"   //可用数量
        }
        "USDT":{
            "freeze":"194026147.9302",
            "available":"61556.6366678"
        }
        ...
    },
    "error":null
}</code></pre>
## 订单
**GET /api/v1/order/pending 未成交订单列表**

#请求标头

* authorization:[签名数据](https://github.com/cokeex/cokeex_api_doc/wiki/REST-API-%E7%AD%BE%E5%90%8D%E8%AE%A4%E8%AF%81)

#请求参数:

* `access_id`：access_id
* `tonce`：unix时间戳。
* `market`：交易对
* `page`：页数（从1开始）
* `limit`：查询数量（最大100，返回结果为从(page-1)*limit个订单(包括)开始的后limit个订单，按下单时间排序）

#例
<pre><code>https://api.cokeex.com/api/v1/order/pending?access_id=60ba21958cb7a5319a802158e5546ae5&tonce=1534746287&market=BTCUSDT&page=1&limit=100
</code></pre>
#响应数据:
<pre><code>{
    "id":1534747700103,    //时间
    "result":{
        "amount":"7.07",   //下单数量
        "id":433103,       //订单ID
        "deal_fee":"0",    //已消耗shoxuufei
        "price":"8657.07", //下单金额
        "market":"BTCUSDT",//交易对
        "source":"api",    //下单方式
        "deal_amount":"0", //成交额
        "left":"7.07",     //未成交额
        "type":"sell",     //下单类型
        "ctime":1534747700.485553, //创建时间
        "user":1           //下单用户
    },
    "error":null
}</code></pre>
**POST /api/v1/order/place 下单**

#请求标头

* authorization:[签名数据](https://github.com/cokeex/cokeex_api_doc/wiki/REST-API-%E7%AD%BE%E5%90%8D%E8%AE%A4%E8%AF%81)

#请求参数:

* `access_id`：access_id
* `tonce`：unix时间戳。
* `market`：交易对
* `amount`：下单数量
* `price`：下单价格
* `type`：buy或sell

#例
<pre><code>https://api.cokeex.com/api/v1/account/balance?access_id=60ba21958cb7a5319a802158e5546ae5&tonce=1534746287&market=BTCUSDT&amount=0.02&price=8538.55&type=sell
</code></pre>
#响应数据:
<pre><code>{
    "id":1534747700103,    //时间
    "result":{
        "amount":"7.07",   //下单数量
        "id":433103,       //订单ID
        "deal_fee":"0",    //已消耗shoxuufei
        "price":"8657.07", //下单金额
        "market":"BTCUSDT",//交易对
        "source":"api",    //下单方式
        "deal_amount":"0", //成交额
        "left":"7.07",     //未成交额
        "type":"sell",     //下单类型
        "ctime":1534747700.485553, //创建时间
        "user":1           //下单用户
    },
    "error":null
}</code></pre>