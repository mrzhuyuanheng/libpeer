# 08 SRTP 安全实时传输协议

SRTP，全称 Secure Real-time Transport Protocol，是 RTP 的安全版本。WebRTC 标准音视频媒体不会直接明文 RTP 发送，而是使用 SRTP/SRTCP 进行加密、认证和防重放。

## 1. SRTP 的作用

| 能力 | 说明 |
|---|---|
| 加密 | 防止音视频内容被窃听 |
| 完整性认证 | 防止 RTP/RTCP 包被篡改 |
| 防重放 | 防止旧包被重复注入 |
| 与 RTP 兼容 | 保留 RTP 头部大体结构，方便路由和处理 |

## 2. SRTP 在 WebRTC 中的位置

```mermaid
flowchart LR
  A[Encoded media] --> B[RTP packet]
  B --> C[SRTP protect]
  C --> D[ICE UDP socket]
  E[DTLS handshake] --> F[Export SRTP keys]
  F --> C
```

SRTP 的密钥通常由 DTLS 握手导出，这就是 DTLS-SRTP。

## 3. SRTP 包格式

SRTP 大体保留 RTP 头部，然后加密 payload，并在尾部追加认证标签。

```mermaid
packet-beta
  0-95: "RTP Header (mostly clear)"
  96-191: "Encrypted RTP Payload"
  192-223: "Optional MKI"
  224-255: "Authentication Tag"
```

说明：

| 部分 | 是否加密 | 作用 |
|---|---|---|
| RTP Header | 通常不加密 | 让接收端识别 SSRC、序号、时间戳 |
| RTP Payload | 加密 | 保护媒体内容 |
| MKI | 可选 | Master Key Identifier |
| Authentication Tag | 认证 | 校验完整性、防篡改 |

## 4. SRTCP 包格式

SRTCP 是 RTCP 的安全版本：

```mermaid
packet-beta
  0-63: "RTCP Header + Body"
  64-95: "SRTCP Index + E flag"
  96-127: "Optional MKI"
  128-191: "Authentication Tag"
```

| 字段 | 说明 |
|---|---|
| SRTCP Index | SRTCP 包序号，防重放 |
| E flag | RTCP payload 是否加密 |
| Auth Tag | 完整性认证 |

## 5. SRTP 与 DTLS 的关系

WebRTC 中常见流程：

```text
ICE 连接成功
-> DTLS handshake
-> 双方导出 SRTP master key / master salt
-> RTP 包用 SRTP 保护
-> RTCP 包用 SRTCP 保护
```

libpeer 相关：

| 文件 | 作用 |
|---|---|
| `src/dtls_srtp.c` | DTLS-SRTP key derivation、SRTP session 创建 |
| `src/peer_connection.c` | RTP/RTCP 收发时调用 SRTP protect/unprotect |
| `idf_component.yml` | 依赖 `sepfy/srtp` |

## 6. SRTP 不解决什么

| 不解决 | 说明 |
|---|---|
| NAT 穿透 | NAT 由 ICE/STUN/TURN 解决 |
| 丢包恢复 | 丢包靠 RTP/RTCP/NACK/FEC/编码策略 |
| 信令交换 | 信令靠 MQTT/HTTP/SDP |
| DataChannel 加密 | DataChannel 走 SCTP over DTLS，不走 SRTP |

## 7. 当前 ESP32-CAM 示例中的状态

当前 AI-Thinker ESP32-CAM 画面：

```text
JPEG -> SCTP/DataChannel -> DTLS
```

不是：

```text
JPEG/H264 -> RTP -> SRTP
```

因此 SRTP 在当前 camera 画面路径里不是主角。它在未来标准音视频轨中会更重要。

## 8. 小结

```text
RTP/RTCP 是媒体和控制包。
SRTP/SRTCP 是它们的安全包装。
DTLS 负责协商 SRTP 密钥。
DataChannel 不走 SRTP，而是直接走 DTLS 加密 SCTP。
```
