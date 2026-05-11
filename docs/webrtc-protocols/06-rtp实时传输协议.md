# 06 RTP 实时传输协议

RTP，全称 Real-time Transport Protocol，实时传输协议。它是标准 WebRTC 音视频媒体包的基础格式，用于承载编码后的音频帧、视频帧或帧片段。

## 1. RTP 的作用

| 作用 | 说明 |
|---|---|
| 标记媒体类型 | 通过 Payload Type 表示 codec 或动态 payload |
| 标记包序号 | 用 Sequence Number 发现丢包和乱序 |
| 标记媒体时间 | 用 Timestamp 做播放同步 |
| 标记媒体流 | 用 SSRC 区分不同音视频源 |
| 承载编码数据 | 例如 PCMA、Opus、H264、VP8 等 payload |

RTP 自身不保证可靠传输，也不负责加密。WebRTC 中通常用 SRTP 保护 RTP。

## 2. RTP 在 WebRTC 中的位置

```text
Encoded audio/video frame
-> RTP packetization
-> SRTP protect
-> ICE selected UDP socket
-> IP/WiFi
```

在 libpeer 中：

| 文件 | 作用 |
|---|---|
| `src/rtp.c` | RTP 编码/解码辅助 |
| `src/rtp.h` | RTP 结构声明 |
| `src/peer_connection.c` | 发送/接收 RTP/RTCP 分发 |
| `src/dtls_srtp.c` | SRTP protect/unprotect |

## 3. RTP 固定头部格式

RTP 固定头部最少 12 字节：

```mermaid
packet-beta
  0-1: "V"
  2-2: "P"
  3-3: "X"
  4-7: "CC"
  8-8: "M"
  9-15: "Payload Type"
  16-31: "Sequence Number"
  32-63: "Timestamp"
  64-95: "SSRC"
  96-159: "CSRC list / Extension / Payload..."
```

字段说明：

| 字段 | 长度 | 作用 |
|---|---:|---|
| V | 2 bit | RTP 版本，通常为 2 |
| P | 1 bit | Padding 标志 |
| X | 1 bit | 是否有扩展头 |
| CC | 4 bit | CSRC 个数 |
| M | 1 bit | Marker，含义由 codec 决定 |
| Payload Type | 7 bit | payload 类型/codec 编号 |
| Sequence Number | 16 bit | 包序号，每包递增 |
| Timestamp | 32 bit | 媒体时间戳 |
| SSRC | 32 bit | 同步源标识 |
| CSRC | 0~15 个 | 贡献源列表，混音等场景使用 |

## 4. Payload Type

Payload Type 告诉接收端 payload 用什么方式解释。

| 类型 | 示例 | 说明 |
|---|---|---|
| 静态 PT | PCMA 常见 PT 8 | 老式 RTP 静态编号 |
| 动态 PT | H264/VP8 常用 96~127 | 需要 SDP 中 `rtpmap` 描述 |

SDP 示例：

```text
m=audio 9 UDP/TLS/RTP/SAVPF 8
a=rtpmap:8 PCMA/8000
```

## 5. Sequence Number 与 Timestamp

| 字段 | 解决问题 |
|---|---|
| Sequence Number | 包是否丢失、乱序 |
| Timestamp | 媒体播放时间和同步 |

示例：

```text
音频每 20ms 一包，timestamp 按采样率增加。
视频同一帧的多个 RTP 包通常 timestamp 相同。
```

## 6. Marker 位

Marker 位含义由 payload 格式决定。

| 媒体 | 常见含义 |
|---|---|
| 视频 | 一帧的最后一个 RTP 包 |
| 音频 | talkspurt 等特殊边界，视 codec 而定 |

## 7. RTP 与 MTU

RTP 包最终走 UDP/IP/WiFi。过大的 payload 可能导致 IP 分片，实时场景不推荐依赖分片。

常见原则：

```text
RTP payload 要控制在网络 MTU 内。
视频大帧要切成多个 RTP 包。
```

这也是 H264 RTP packetization 需要 FU-A/STAP-A 等机制的原因。

## 8. libpeer 与当前 ESP32-CAM

libpeer 有 RTP 相关能力，但当前 AI-Thinker ESP32-CAM 示例没有把 OV2640 JPEG 画面封成 RTP 视频轨。

当前路径：

```text
JPEG -> DataChannel -> SCTP -> DTLS -> UDP
```

标准媒体路径应是：

```text
H264/PCMA/Opus frame -> RTP -> SRTP -> UDP
```

## 9. RTP 常见排查点

| 问题 | 可能原因 |
|---|---|
| 有 RTP 但浏览器不播放 | SDP codec/PT 不匹配 |
| 视频花屏 | RTP packetization、帧边界、丢包处理问题 |
| 音画不同步 | timestamp 或 RTCP 同步问题 |
| PLI 后没有关键帧 | 编码器未响应 RTCP PLI |

## 10. 小结

```text
RTP 是标准实时音视频包格式。
它负责序号、时间戳、媒体流标识和 payload 承载。
WebRTC 中 RTP 通常会变成 SRTP 后再走 UDP。
当前 ESP32-CAM demo 画面没有走 RTP。
```
