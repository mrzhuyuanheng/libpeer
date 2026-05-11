# 05 MQTT、HTTP、JSON-RPC 信令层

信令层的任务不是传视频，而是让两端交换“连接说明书”。libpeer 支持 MQTT 和 HTTP 两种 signaling 方式，ESP32 示例现在主要使用 MQTT。

## 信令层在整体流程中的位置

```mermaid
sequenceDiagram
  participant ESP32 as ESP32-CAM
  participant Broker as MQTT Broker
  participant Browser as 手机浏览器

  ESP32->>Broker: 连接 MQTTS
  ESP32->>Broker: Subscribe /public/id/invoke
  Browser->>Broker: Publish offer/state 到 /public/id/invoke
  Broker->>ESP32: 转发浏览器请求
  ESP32->>Broker: Publish answer 到 /public/id/result
  Broker->>Browser: 转发 ESP32 响应
```

信令层完成后，双方才开始 ICE/DTLS/DataChannel。

## MQTT 的通信模型

MQTT 是发布/订阅模型：

| 角色 | 作用 | 在 libpeer 里的例子 |
|---|---|---|
| Publisher | 发布消息 | ESP32 发布 answer，浏览器发布 offer |
| Subscriber | 订阅消息 | ESP32 订阅 `/invoke`，浏览器订阅 `/result` |
| Broker | 中转消息 | `broker.emqx.io` 或自建 EMQX/Mosquitto |
| Topic | 消息主题 | `/public/sleek-happy-panda/invoke` |

当前 ESP32 URL：

```text
mqtts://broker.emqx.io/public/sleek-happy-panda
```

libpeer 会派生出：

| Topic | 方向 | 用途 |
|---|---|---|
| `/public/sleek-happy-panda/invoke` | 浏览器 -> ESP32 | 请求 ESP32 创建 offer/查询状态/关闭 |
| `/public/sleek-happy-panda/result` | ESP32 -> 浏览器 | 返回 SDP/状态/错误 |

## MQTT 报文格式

MQTT 控制报文大体分三部分：

```text
+----------------+
| Fixed Header   |
+----------------+
| Variable Header|
+----------------+
| Payload        |
+----------------+
```

Fixed Header 包含：

| 字段 | 作用 |
|---|---|
| Control Packet Type | CONNECT、PUBLISH、SUBSCRIBE、PINGREQ 等类型 |
| Flags | 不同报文类型有不同标志 |
| Remaining Length | 剩余报文长度 |

libpeer 中常见 MQTT 报文：

| 报文 | 作用 | 日志 |
|---|---|---|
| CONNECT | 客户端连接 broker | `MQTT_Connect succeeded` |
| SUBSCRIBE | 订阅 `/invoke` | `Subscribing topic ...` |
| SUBACK | broker 确认订阅 | `MQTT Subscribe succeeded` |
| PUBLISH | 发布 JSON-RPC 信令消息 | debug 级别可看到 publish |
| PINGREQ/PINGRESP | keepalive | coreMQTT 内部维护 |

## MQTTS：MQTT over TLS

ESP32 示例用的是：

```text
mqtts://broker.emqx.io:8883
```

封装路径：

```text
JSON-RPC -> MQTT -> TLS -> TCP -> IP -> WiFi
```

对应代码：

| 文件 | 作用 |
|---|---|
| `src/peer_signaling.c` | 初始化 coreMQTT、连接、订阅、发布 |
| `src/ssl_transport.c` | 用 mbedTLS 建立 TLS 连接 |
| `src/socket.c` | TCP socket connect/send/recv |

典型日志：

```text
Connecting to server: 34.243.217.54:8883
Server is connected
start to handshake
handshake success
MQTT_Connect succeeded.
MQTT Subscribe succeeded.
```

## JSON-RPC：信令消息的业务格式

libpeer 的 MQTT payload 不是随便的字符串，而是类似 JSON-RPC 的结构。

常见方法：

| 方法 | 方向 | 作用 |
|---|---|---|
| `offer` | 浏览器 -> ESP32 | 请求 ESP32 创建 SDP offer |
| `answer` | 浏览器 -> ESP32 | 浏览器返回 SDP answer |
| `state` | 浏览器 -> ESP32 | 查询 PeerConnection 状态 |
| `close` | 浏览器 -> ESP32 | 关闭连接 |

典型结构：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "offer"
}
```

ESP32 返回：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "v=0\r\n...SDP..."
}
```

相关代码：`src/peer_signaling.c` 中 `peer_signaling_on_pub_event()`。

## HTTP signaling

libpeer 也支持 HTTP/HTTPS signaling：

| URL | 协议 | 说明 |
|---|---|---|
| `https://libpeer.com/public/test` | HTTPS | HTTP POST 方式交换 SDP |
| `mqtts://broker.emqx.io/public/id` | MQTTS | MQTT pub/sub 方式交换 SDP |

你之前看到过：

```text
Response Status: 404
```

那是 HTTP signaling 访问路径不对或服务端没有对应资源；后来切到 MQTT 后，信令成功。

## 信令层的边界

信令层解决：

```text
两端如何交换 SDP/ICE 信息
两端如何知道对方要连接
```

信令层不解决：

```text
NAT 打洞是否成功
UDP 是否能互通
DataChannel 是否打开
camera 画面是否流畅
```

所以如果日志已经有：

```text
MQTT_Connect succeeded
MQTT Subscribe succeeded
PeerConnectionState: 2
PeerConnectionState: 5
```

重点不再是 MQTT，而是 ICE/STUN/TURN。
