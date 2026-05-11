# 08 RTP、RTCP、SRTP

RTP/RTCP/SRTP 是标准 WebRTC 音视频路径中的核心协议。

## RTP 是什么

RTP 是 Real-time Transport Protocol，实时传输协议。

它负责把音视频编码数据切成网络包，并加上实时媒体需要的信息：

- payload type：是什么 codec。
- sequence number：包序号。
- timestamp：媒体时间戳。
- ssrc：这路媒体流的 ID。

libpeer 相关文件：`src/rtp.c`

## RTCP 是什么

RTCP 是 RTP Control Protocol，RTP 控制协议。

它不主要传音视频内容，而是传控制和反馈，例如：

- 接收报告。
- 丢包反馈。
- PLI：请求对方发关键帧。
- FIR：请求完整刷新帧。

libpeer 相关文件：`src/rtcp.c`

## SRTP 是什么

SRTP 是 Secure RTP，加密版 RTP。

WebRTC 要求媒体加密，所以 RTP/RTCP 在真正发到网络前会经过 SRTP 保护。

libpeer 相关文件：`src/dtls_srtp.c`

```text
RTP -> srtp_protect() -> UDP
UDP -> srtp_unprotect() -> RTP
```

## DTLS 和 SRTP 的关系

SRTP 的密钥不是写死的，而是通过 DTLS 握手导出。

```text
DTLS handshake
  -> export key material
  -> create inbound SRTP session
  -> create outbound SRTP session
```

## libpeer 中支持的 RTP codec

| codec | 当前情况 |
|---|---|
| H264 | 有 packetize/depacketize 基础实现 |
| PCMA | 有 generic RTP 支持 |
| PCMU | 有 generic RTP 支持 |
| VP8 | 标注未实现 |
| MJPEG | 标注未实现 |
| Opus | 标注未实现，需谨慎 |

## 和 ESP32-CAM 的关系

ESP32-CAM 当前没有走 RTP 视频路径。原因是：

```text
OV2640 输出 JPEG
libpeer 标准视频 RTP 路径主要支持 H264
经典 ESP32 没有 H264 编码器
```

所以 ESP32-CAM 示例选择：

```text
JPEG -> DataChannel
```

而不是：

```text
H264 -> RTP -> SRTP
```

## 小白理解

```text
RTP：音视频包格式
RTCP：音视频控制反馈
SRTP：给 RTP/RTCP 加密
DTLS：帮 SRTP 协商密钥
```
