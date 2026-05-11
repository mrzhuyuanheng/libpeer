# 05 DTLS 数据报传输层安全

DTLS，全称 Datagram Transport Layer Security。它可以理解为“UDP 版本的 TLS”。WebRTC 的数据通路以 UDP 为主，因此不能直接使用普通 TLS/TCP，而是使用 DTLS 在 UDP 上建立安全通道。

## 1. DTLS 的作用

| 作用 | 说明 |
|---|---|
| 身份校验 | 通过证书 fingerprint 和 SDP 中的指纹互相校验 |
| 密钥协商 | 生成加密密钥 |
| 加密 DataChannel | SCTP 数据通过 DTLS 加密传输 |
| 导出 SRTP 密钥 | RTP/RTCP 媒体使用 DTLS-SRTP 导出密钥 |

在 WebRTC 中：

```text
ICE 先找到 UDP 通路。
DTLS 再在这条 UDP 通路上建立安全会话。
```

## 2. DTLS 与 TLS 的区别

| 对比项 | TLS | DTLS |
|---|---|---|
| 下层传输 | TCP | UDP |
| 是否有序可靠 | 依赖 TCP 保证 | 自己处理丢包/乱序/重传 |
| libpeer 中用途 | MQTTS signaling | WebRTC 数据通路安全 |
| 典型封装 | MQTT -> TLS -> TCP | SCTP/RTP keying -> DTLS -> UDP |

## 3. DTLS 在 libpeer 中的位置

```mermaid
flowchart TB
  ICE[ICE 选中的 UDP socket] --> DTLS[DTLS handshake]
  DTLS --> SCTP[SCTP/DataChannel]
  DTLS --> SRTPKEY[导出 SRTP keys]
  SRTPKEY --> SRTP[SRTP/SRTCP]
```

相关源码：

| 文件 | 作用 |
|---|---|
| `src/dtls_srtp.c` | DTLS 初始化、handshake、读写、SRTP key 导出 |
| `src/peer_connection.c` | 在 `CONNECTED` 后驱动 DTLS handshake |
| `src/sctp.c` | DataChannel 数据经 DTLS 发送 |
| `idf_component.yml` | 依赖 `srtp`、`usrsctp` |

## 4. DTLS Record 格式

DTLS record header：

```mermaid
packet-beta
  0-7: "Content Type"
  8-23: "Version"
  24-39: "Epoch"
  40-87: "Sequence Number"
  88-103: "Length"
  104-191: "Fragment / Ciphertext"
```

字段说明：

| 字段 | 长度 | 作用 |
|---|---:|---|
| Content Type | 8 bit | handshake、application data、alert 等 |
| Version | 16 bit | DTLS 版本 |
| Epoch | 16 bit | 密钥阶段，handshake 前后不同 |
| Sequence Number | 48 bit | record 序号，防重放/排序 |
| Length | 16 bit | 后续数据长度 |
| Fragment/Ciphertext | 可变 | 明文握手片段或加密后的应用数据 |

## 5. DTLS Handshake 大致流程

```mermaid
sequenceDiagram
  participant A as 一端 active
  participant B as 一端 passive

  A->>B: ClientHello
  B-->>A: HelloVerifyRequest 或 ServerHello...
  A->>B: ClientHello with cookie
  B-->>A: ServerHello + Certificate + ServerKeyExchange
  A->>B: ClientKeyExchange + Finished
  B-->>A: Finished
  A->>B: Application Data
```

WebRTC 中角色由 SDP 的 `a=setup:` 协商：

| SDP | 作用 |
|---|---|
| `a=setup:active` | 主动发起 DTLS |
| `a=setup:passive` | 等待对方发起 |
| `a=setup:actpass` | offer 中表示可协商 |

## 6. Fingerprint 校验

SDP 中会有：

```text
a=fingerprint:sha-256 AA:BB:CC:...
```

作用：

```text
远端收到 DTLS 证书后，计算证书 fingerprint。
如果和 SDP 里给的不一致，说明可能被中间人替换。
```

这就是 WebRTC 不依赖传统 CA 证书链，也能确认对端身份的关键机制之一。

## 7. DTLS 与 DataChannel

DataChannel 路径：

```text
DataChannel message
-> SCTP
-> DTLS application data
-> UDP
```

DTLS 保护 SCTP 数据，使 DataChannel 内容不会明文暴露在网络中。

## 8. DTLS 与 SRTP

标准音视频路径：

```text
DTLS handshake
-> 导出 SRTP master key/salt
-> RTP packet
-> SRTP protect
-> UDP
```

这叫 DTLS-SRTP：DTLS 不直接承载 RTP 媒体，而是协商出 SRTP 用的密钥。

## 9. 常见日志和问题

| 日志/现象 | 层 | 说明 |
|---|---|---|
| `PeerConnectionState: 3` 后卡住 | DTLS/SCTP | ICE 通了，但 DTLS 或后续失败 |
| `SCTP create socket` | DTLS 后 | DTLS 成功后创建 SCTP association |
| `PeerConnectionState: 4` | WebRTC 完成 | DTLS/SCTP 等完成 |
| main task stack overflow in mbedTLS | TLS/DTLS/mbedTLS 栈 | ESP32 栈过小，需增大 main task stack |

## 10. 小结

```text
ICE 负责找到 UDP 路。
DTLS 负责让这条 UDP 路变安全。
SCTP/DataChannel 和 SRTP 都依赖 DTLS 提供安全基础。
```
