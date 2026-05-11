# 05 JSON-RPC

JSON-RPC 是一种用 JSON 表达“调用方法”的简单格式。libpeer 的 MQTT signaling 消息使用了类似 JSON-RPC 的形式。

## JSON 是什么

JSON 是一种文本数据格式，例如：

```json
{"cmd":"set_fps","fps":10}
```

它适合在网络上传输结构化数据。

## JSON-RPC 是什么

JSON-RPC 通常长这样：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "offer",
  "params": "..."
}
```

含义：

- `jsonrpc`：版本。
- `id`：请求编号，用来对应请求和响应。
- `method`：要调用的方法名。
- `params`：参数。

响应可能长这样：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "...SDP..."
}
```

## libpeer 中有哪些 method

文件：`src/peer_signaling.c`

```c
#define RPC_METHOD_STATE "state"
#define RPC_METHOD_OFFER "offer"
#define RPC_METHOD_ANSWER "answer"
#define RPC_METHOD_CLOSE "close"
```

| method | 作用 |
|---|---|
| `offer` | 请求设备创建 offer SDP |
| `answer` | 把浏览器 answer SDP 交给设备 |
| `state` | 查询 PeerConnection 当前状态 |
| `close` | 请求关闭连接 |

## JSON-RPC 和 SDP 的关系

JSON-RPC 是外壳，SDP 是内容。

例如：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "answer",
  "params": "v=0\r\no=- ..."
}
```

其中 `params` 里装的是 SDP 文本。

## JSON-RPC 和 MQTT 的关系

MQTT 负责送消息，JSON-RPC 负责定义消息内容。

```text
JSON-RPC payload
  -> MQTT publish
  -> TLS/TCP
```

## 小白理解

```text
MQTT：快递公司
JSON-RPC：快递单格式
SDP：快递包裹里的连接说明书
```
