# 07 DTLS 与 SRTP 安全通道

ICE 找到 UDP 通路后，还不能直接传敏感数据。WebRTC 需要先建立安全通道。

## TLS 和 DTLS 的区别

| 名称 | 运行在 | libpeer 中用途 |
|---|---|---|
| TLS | TCP | MQTTS/HTTPS signaling |
| DTLS | UDP | WebRTC 数据通路握手、DataChannel 加密 |

相关文件：

- TLS：`src/ssl_transport.c`
- DTLS/SRTP：`src/dtls_srtp.c`

## DTLS 在 libpeer 中什么时候开始

`peer_connection_loop()` 中：

```text
PEER_CONNECTION_CHECKING
  -> ICE 检查成功
  -> PEER_CONNECTION_CONNECTED
  -> dtls_srtp_handshake()
  -> PEER_CONNECTION_COMPLETED
```

也就是说：

```text
先 ICE 打通 UDP，再 DTLS 握手。
```

## DTLS role 如何决定

SDP 中有：

```text
a=setup:active
a=setup:passive
```

libpeer 生成 offer/answer 时设置 role：

- offer 默认 `DTLS_SRTP_ROLE_SERVER`。
- answer 默认 `DTLS_SRTP_ROLE_CLIENT`。

解析远端 SDP 时，如果看到：

```text
a=setup:passive
```

本端会设为 client。

相关文件：`src/peer_connection.c`

## Fingerprint 是什么

WebRTC 不像 HTTPS 那样依赖传统 CA 证书链。双方把证书指纹写进 SDP：

```text
a=fingerprint:sha-256 AA:BB:CC:...
```

DTLS 握手时，对方发来证书，本端计算证书指纹，看是否和 SDP 里的 fingerprint 一致。

相关文件：`src/dtls_srtp.c`

## DTLS-SRTP 密钥导出

DTLS 握手完成后，libpeer 从 DTLS master secret 中导出 SRTP 密钥。

相关代码：`dtls_srtp_key_derivation()`

它使用 label：

```text
EXTRACTOR-dtls_srtp
```

导出后创建：

```text
inbound SRTP session
outbound SRTP session
```

日志示例：

```text
Created inbound SRTP session
Created outbound SRTP session
```

含义：

- inbound：解密从对方来的 RTP/RTCP。
- outbound：加密发给对方的 RTP/RTCP。

## 音视频为什么走 SRTP

标准 RTP 本身不加密。WebRTC 要求媒体加密，所以用 SRTP。

发送音视频时：

```text
RTP packet
  -> srtp_protect()
  -> UDP sendto()
```

接收音视频时：

```text
UDP packet
  -> srtp_unprotect()
  -> RTP decoder
```

相关函数：

- `dtls_srtp_encrypt_rtp_packet()`
- `dtls_srtp_decrypt_rtp_packet()`
- `dtls_srtp_encrypt_rctp_packet()`
- `dtls_srtp_decrypt_rtcp_packet()`

## DataChannel 为什么走 DTLS 而不是 SRTP

DataChannel 的标准路径是：

```text
SCTP over DTLS over UDP
```

SCTP 数据本身通过 DTLS 加密，不走 SRTP。

音视频路径是：

```text
RTP/RTCP over SRTP over UDP
```

两者都用同一个 ICE 选中的 UDP 通路，但上层封装不同。

## 小白理解重点

可以把 ICE 和 DTLS/SRTP 分工理解成：

```text
ICE：找到哪条 UDP 路能走
DTLS：确认对方身份，并协商密钥
SRTP：用密钥加密音视频包
DTLS：也直接保护 DataChannel 的 SCTP 数据
```
