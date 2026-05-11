# 04 HTTP 与 MQTT 信令协议

HTTP 和 MQTT 在 libpeer 中都可以用作 signaling。它们的任务是交换 SDP，而不是传真实音视频。

## Signaling 是什么

Signaling 可以理解为“牵线搭桥”。它负责交换：

- offer SDP。
- answer SDP。
- ICE candidate。
- 状态查询。
- 关闭命令。

真实数据通路建立后，音视频/DataChannel 不再通过 signaling 服务器转发。

## HTTP signaling

HTTP 是常见请求/响应协议。

libpeer 中 HTTP 流程大致是：

```text
设备生成 offer SDP
-> HTTP POST 到服务器
-> 服务器返回 answer SDP
-> 设备 set_remote_description(answer)
```

相关代码：`src/peer_signaling.c`

```c
peer_signaling_http_post()
peer_signaling_http_request()
```

如果使用 `https://`，则协议栈是：

```text
SDP
  -> HTTP
  -> TLS
  -> TCP
  -> IP
```

## MQTT signaling

MQTT 是发布/订阅协议。设备订阅一个 topic，网页往这个 topic 发命令；设备再把结果发布到另一个 topic。

以 URL 为例：

```text
mqtts://broker.emqx.io/public/spotted-happy-tiger
```

libpeer 会使用：

```text
subscribe: /public/spotted-happy-tiger/invoke
publish:   /public/spotted-happy-tiger/result
```

如果使用 `mqtts://`，则协议栈是：

```text
JSON-RPC + SDP
  -> MQTT
  -> TLS
  -> TCP
  -> IP
```

相关代码：`src/peer_signaling.c`

```c
peer_signaling_mqtt_connect()
peer_signaling_mqtt_subscribe()
peer_signaling_mqtt_publish()
peer_signaling_mqtt_event_cb()
```

## HTTP 和 MQTT 的区别

| 项目 | HTTP | MQTT |
|---|---|---|
| 通信模型 | 请求/响应 | 发布/订阅 |
| 是否适合设备常驻等待命令 | 一般 | 更适合 |
| 当前 ESP32-CAM 推荐 | 不推荐旧测试 URL | 推荐 MQTTS broker |
| 示例 URL | `https://...` | `mqtts://broker.emqx.io/public/<id>` |

## 当前 ESP32-CAM 为什么用 MQTT

之前 `https://libpeer.com/public/test` 返回过 404。当前跑通路径使用：

```text
mqtts://broker.emqx.io/public/spotted-happy-tiger
```

设备订阅 invoke topic，浏览器发 offer/answer/state/close，设备把结果发回 result topic。

## 小白理解

```text
HTTP/MQTT：只负责双方交换“连接说明书”
WebRTC 数据：连接建好后走另一条 UDP 路，不走 HTTP/MQTT
```
