# 03 TLS 与 DTLS

TLS 和 DTLS 都是安全协议，用来加密通信、验证对方身份。但它们跑在不同底层协议上。

## TLS 是什么

TLS 通常跑在 TCP 上，例如：

```text
HTTPS = HTTP over TLS over TCP
MQTTS = MQTT over TLS over TCP
```

libpeer 中 TLS 主要用于 signaling：

- `https://...`
- `mqtts://...`

相关代码：

- `src/ssl_transport.c`
- `src/peer_signaling.c`

典型日志：

```text
start to handshake
handshake success
```

## DTLS 是什么

DTLS 可以理解为“UDP 版 TLS”。

WebRTC 的真实数据通路是 UDP，因此不能直接用 TLS，需要用 DTLS。

libpeer 中 DTLS 用于：

- WebRTC 连接建立后的安全握手。
- 保护 DataChannel 的 SCTP 数据。
- 导出 SRTP 密钥。

相关代码：`src/dtls_srtp.c`

## TLS 和 DTLS 区别

| 项目 | TLS | DTLS |
|---|---|---|
| 底层 | TCP | UDP |
| libpeer 中用途 | signaling 加密 | WebRTC 数据通路加密/密钥协商 |
| 例子 | MQTTS、HTTPS | WebRTC DTLS-SRTP |
| 代码 | `ssl_transport.c` | `dtls_srtp.c` |

## DTLS 和 SRTP 的关系

DTLS 握手完成后，libpeer 会导出 SRTP 密钥。

流程：

```text
DTLS handshake
  -> 验证 fingerprint
  -> 导出 key material
  -> 创建 inbound SRTP session
  -> 创建 outbound SRTP session
```

典型日志：

```text
Created inbound SRTP session
Created outbound SRTP session
```

## DTLS 和 DataChannel 的关系

DataChannel 路径是：

```text
SCTP -> DTLS -> UDP
```

也就是说 DataChannel 数据直接由 DTLS 加密保护。

## DTLS 和 RTP 的关系

标准音视频路径是：

```text
RTP/RTCP -> SRTP -> UDP
```

DTLS 不直接包住 RTP 数据，而是先通过握手协商 SRTP 密钥，然后 SRTP 用这些密钥加密 RTP/RTCP。

## 小白理解

```text
TLS：保护 TCP 上的 signaling
DTLS：保护 UDP 上的 WebRTC 连接
SRTP：用 DTLS 协商出的密钥保护音视频 RTP
```
