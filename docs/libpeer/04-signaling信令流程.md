# 04 Signaling 信令流程

Signaling 是 WebRTC 连接建立前的“牵线搭桥”。它负责交换 SDP，但不负责传真实音视频。

## libpeer 支持的 signaling URL

文件：`src/peer_signaling.c`

URL 解析逻辑支持：

| URL 前缀 | 默认端口 | 协议 |
|---|---:|---|
| `mqtts://` | 8883 | MQTT over TLS |
| `mqtt://` | 1883 | MQTT |
| `https://` | 443 | HTTP over TLS |
| `http://` | 80 | HTTP |

解析函数：

```c
peer_signaling_resolve_url()
```

## MQTT signaling 流程

以这个 URL 为例：

```text
mqtts://broker.emqx.io/public/spotted-happy-tiger
```

libpeer 会解析出：

```text
host: broker.emqx.io
port: 8883
path: /public/spotted-happy-tiger
```

然后设置：

```text
subscribe topic: /public/spotted-happy-tiger/invoke
publish topic:   /public/spotted-happy-tiger/result
client id:       spotted-happy-tiger
```

相关代码：`src/peer_signaling.c`

```c
snprintf(g_ps.subtopic, sizeof(g_ps.subtopic), "%s/invoke", g_ps.path);
snprintf(g_ps.pubtopic, sizeof(g_ps.pubtopic), "%s/result", g_ps.path);
```

## MQTT 上发的是什么

MQTT payload 使用 JSON-RPC 风格消息。常见 method：

| method | 作用 |
|---|---|
| `offer` | 请求设备生成 offer |
| `answer` | 把浏览器 answer 发给设备 |
| `state` | 查询当前 PeerConnection 状态 |
| `close` | 关闭连接 |

相关常量：`src/peer_signaling.c`

```c
#define RPC_METHOD_STATE "state"
#define RPC_METHOD_OFFER "offer"
#define RPC_METHOD_ANSWER "answer"
#define RPC_METHOD_CLOSE "close"
```

## MQTT offer/answer 过程

```text
浏览器/网页 -> MQTT invoke topic: {"method":"offer"}
ESP32/libpeer -> create_offer()
ESP32/libpeer -> MQTT result topic: 返回 SDP offer
浏览器/网页 -> 生成 answer
浏览器/网页 -> MQTT invoke topic: {"method":"answer", "params":"...SDP..."}
ESP32/libpeer -> set_remote_description(answer)
```

之后 libpeer 开始 ICE connectivity check。

## HTTP signaling 流程

如果 URL 是 HTTP/HTTPS，`peer_signaling_connect()` 会直接：

```c
peer_connection_create_offer(g_ps.pc);
```

生成 offer 后通过 HTTP POST 发给服务器：

```c
peer_signaling_http_post(..., description)
```

如果服务器返回 HTTP 201，libpeer 把 response body 当作 SDP answer：

```c
peer_connection_set_remote_description(g_ps.pc, (const char*)res.pBody, SDP_TYPE_ANSWER);
```

## TLS 在 signaling 里的位置

如果是 `mqtts://` 或 `https://`：

```text
MQTT/HTTP
  -> TLS
  -> TCP
```

相关文件：`src/ssl_transport.c`

典型日志：

```text
Connecting to server: broker.emqx.io:8883
Server is connected
start to handshake
handshake success
MQTT_Connect succeeded.
```

## signaling 和真实数据的区别

Signaling 只负责“交换连接材料”：

- SDP offer。
- SDP answer。
- ICE candidate。
- DTLS fingerprint。
- ICE ufrag/pwd。

真实数据不走 MQTT/HTTP。WebRTC 连接完成后：

- DataChannel 走 SCTP/DTLS/UDP。
- 标准音视频走 RTP/SRTP/UDP。
