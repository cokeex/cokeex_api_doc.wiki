
## 连接（connect）
WebSocket服务连接地址：wss://ws.cokeex.com

## 请求（request）
请求端发送一个JSON对象表示自己要调用的方法，请求消息只返回一次结果。

参数如下：
* `method`：要调用的方法
* `params`：参数的数组
* `id`：请求ID

<pre><code>{"method":"server.ping","params":[],"id":0}</code></pre>

## 响应（response）
客户端请求信息后，服务器响应的数据格式，对于请求消息只返回一次。
响应如下：
* `result`：返回结果，如果出错result必须为null
* `error`：出错，如果请求成功，则error必须为null
* `id`：为此响应对应的请求id
<pre><code>{"error": null, "result": "pong", "id": 0}</code></pre>

## 订阅（subscribe）
请求端发送一个JSON对象表示自己要订阅的消息。
参数如下：
* `method`：要订阅的消息
* `params`：参数的数组
* `id`：请求ID
<pre><code>{ "method":"depth.subscribe", "params":[ "BTCUSDT",20,"0"], "id": 7 }</code></pre>

## 推送(update)
订阅消息后，每当有数据更新则会向客户端推送数据。
推送如下：
* `method`：推送的消息类型
* `params`：推送的数据数组
* `id`：null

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

## 错误(error)
当提交的信息有误时返回错误信息
* `error`：{ code:错误代码,message:错误信息}
* `result`：null
* `id`：发生错误的ID
<pre><code>{"error": {"code": 1, "message": "invalid argument"}, "result": null, "id": 0}</code></pre>




