# 01 SDP 会话描述协议

SDP，全称 Session Description Protocol，会话描述协议。它本身不负责传输数据，也不负责加密，更不负责 NAT 穿透。它是一种“文本格式的说明书”，用于告诉对方：我支持什么媒体、我有哪些候选地址、我使用什么安全指纹、我是否支持 DataChannel。

## 1. SDP 的作用

在 WebRTC/libpeer 中，SDP 主要用于 offer/answer 交换。

| 作用 | 说明 |
|---|---|
| 描述媒体能力 | 是否有 audio、video、application/DataChannel |
| 描述 codec | 例如 PCMA、H264、Opus、VP8 等 |
| 描述 ICE 参数 | `ice-ufrag`、`ice-pwd`、candidate |
| 描述 DTLS 参数 | fingerprint、setup active/passive |
| 协商传输方式 | RTP/SRTP 或 SCTP/DataChannel |

简单理解：

```text
SDP = WebRTC 连接前双方交换的“连接说明书”。
```

## 2. SDP 在 libpeer 流程中的位置

```mermaid
sequenceDiagram
  participant Browser as 浏览器
  participant MQTT as MQTT/HTTP 信令
  participant ESP32 as ESP32/libpeer

  Browser->>MQTT: 请求 offer
  MQTT->>ESP32: JSON-RPC method=offer
  ESP32->>ESP32: peer_connection_create_offer()
  ESP32->>MQTT: 返回 SDP offer
  MQTT->>Browser: 转发 SDP offer
  Browser->>Browser: createAnswer()
  Browser->>MQTT: JSON-RPC method=answer + SDP answer
  MQTT->>ESP32: 转发 SDP answer
  ESP32->>ESP32: peer_connection_set_remote_description()
```

对应源码：

| 文件 | 函数 | 作用 |
|---|---|---|
| `src/peer_connection.c` | `peer_connection_create_offer()` | 创建 SDP offer |
| `src/peer_connection.c` | `peer_connection_create_answer()` | 创建 SDP answer |
| `src/peer_connection.c` | `peer_connection_set_remote_description()` | 设置远端 SDP |
| `src/agent.c` | `agent_set_remote_description()` | 从 SDP 中解析 ICE 信息 |
| `src/sdp.c` | `sdp_append_*()` | 拼接 SDP 文本 |

## 3. SDP 文本结构

SDP 是纯文本，每行基本格式：

```text
<单字母类型>=<内容>
```

示例片段：

```text
v=0
o=- 0 0 IN IP4 127.0.0.1
s=-
t=0 0
a=group:BUNDLE 0
m=application 9 UDP/DTLS/SCTP webrtc-datachannel
a=ice-ufrag:AbCd
a=ice-pwd:123456789012345678901234
a=fingerprint:sha-256 AA:BB:CC:...
a=setup:passive
a=sctp-port:5000
a=candidate:0 1 UDP 2122260223 192.168.32.178 54321 typ host
```

## 4. SDP 行格式示意

```mermaid
packet-beta
  0-7: "type"
  8-15: "="
  16-127: "value / text payload"
```

SDP 不是二进制固定头部，所以这个 packet 图只是帮助理解每一行的抽象结构。

## 5. 常见字段说明

| 字段 | 示例 | 作用 |
|---|---|---|
| `v=` | `v=0` | SDP 版本 |
| `o=` | `o=- ...` | 会话来源信息 |
| `s=` | `s=-` | 会话名称 |
| `t=` | `t=0 0` | 会话时间 |
| `m=` | `m=application ...` | 媒体描述行 |
| `a=` | `a=ice-ufrag:...` | 属性行，WebRTC 里大量使用 |

## 6. m-line：媒体描述

`m=` 行描述一条媒体或数据通道。

```text
m=<media> <port> <proto> <fmt list>
```

| 部分 | 示例 | 含义 |
|---|---|---|
| media | `audio`、`video`、`application` | 媒体类型 |
| port | `9` | WebRTC 中常用占位端口 |
| proto | `UDP/TLS/RTP/SAVPF`、`UDP/DTLS/SCTP` | 传输协议族 |
| fmt list | `8`、`102`、`webrtc-datachannel` | payload type 或 datachannel 标识 |

当前 ESP32-CAM DataChannel 相关：

```text
m=application 9 UDP/DTLS/SCTP webrtc-datachannel
```

标准音视频会出现：

```text
m=audio 9 UDP/TLS/RTP/SAVPF 8
m=video 9 UDP/TLS/RTP/SAVPF 102
```

## 7. ICE 相关属性

| SDP 属性 | 作用 |
|---|---|
| `a=ice-ufrag:` | ICE 用户名片段，STUN 鉴权用 |
| `a=ice-pwd:` | ICE 密码，STUN message integrity 用 |
| `a=candidate:` | 一个可尝试的网络地址 |
| `a=end-of-candidates` | candidate 收集结束标记 |

candidate 示例：

```text
a=candidate:0 1 UDP 2122260223 192.168.32.178 54321 typ host
```

字段解释：

| 字段 | 示例 | 含义 |
|---|---|---|
| foundation | `0` | candidate 基础标识 |
| component | `1` | RTP/RTCP 组件，WebRTC BUNDLE 下通常为 1 |
| transport | `UDP` | 传输协议 |
| priority | `2122260223` | 优先级 |
| address | `192.168.32.178` | IP 或 `.local` 地址 |
| port | `54321` | 端口 |
| type | `host` | candidate 类型 |

## 8. DTLS 相关属性

| SDP 属性 | 示例 | 作用 |
|---|---|---|
| `a=fingerprint:` | `sha-256 AA:...` | DTLS 证书指纹校验 |
| `a=setup:` | `active`/`passive` | DTLS 握手角色 |

`setup` 常见值：

| 值 | 含义 |
|---|---|
| `active` | 主动发起 DTLS handshake |
| `passive` | 等待对方发起 handshake |
| `actpass` | offer 中表示双方可协商 |

## 9. DataChannel 相关属性

| 属性 | 作用 |
|---|---|
| `a=sctp-port:5000` | SCTP over DTLS 的端口 |
| `a=max-message-size:` | 最大消息大小，浏览器可能提供 |

DataChannel 的 SDP 只是协商通道能力，真正的消息还要通过 SCTP 发送。

## 10. libpeer 中的注意点

| 点 | 说明 |
|---|---|
| SDP 是通过 MQTT/HTTP 传递的 | MQTT 只是信令载体，不是 SDP 自己的协议层 |
| candidate 解析很关键 | 如果解析不到可用 UDP candidate，ICE 会失败 |
| `.local` candidate 依赖 mDNS | 同 WiFi 可能解析成功，5G 跨网络通常失败 |
| 当前 ESP32-CAM 画面不是标准 `m=video` RTP | 画面走 `m=application` DataChannel |

## 11. 小结

```text
SDP 不传数据。
SDP 描述连接。
SDP 通过 signaling 交换。
SDP 里面的 ICE/DTLS/SCTP/RTP 信息决定后续连接怎么建立。
```
