# 08 DTLS、SRTP、RTP、RTCP 媒体安全层

WebRTC 不能把音视频裸奔在 UDP 上。它需要先通过 DTLS 建立安全上下文，再用 SRTP 保护 RTP/RTCP 媒体包。DataChannel 也复用 DTLS，只是上层不是 RTP，而是 SCTP。

## DTLS：UDP 上的 TLS

TLS 通常跑在 TCP 上，例如 MQTTS：

```text
MQTT -> TLS -> TCP
```

WebRTC 的数据通路跑 UDP，所以使用 DTLS：

```text
SCTP/DataChannel 或 SRTP keying -> DTLS -> UDP
```

DTLS record 大致结构：

```text
+--------------+---------+---------+----------+--------+
| Content Type | Version | Epoch   | Sequence | Length |
+--------------+---------+---------+----------+--------+
| Encrypted/Handshake Payload                         |
+-----------------------------------------------------+
```

| 字段 | 作用 |
|---|---|
| Content Type | handshake、application data 等 |
| Version | DTLS 版本 |
| Epoch/Sequence | 防重放、排序相关 |
| Length | record 长度 |

libpeer 相关文件：`src/dtls_srtp.c`。

## DTLS 在 libpeer 中的作用

| 路径 | DTLS 的作用 |
|---|---|
| DataChannel | 加密 SCTP 数据 |
| RTP/SRTP | 用 DTLS 握手导出 SRTP key |
| 安全校验 | SDP 中的 fingerprint 用来验证 DTLS 证书 |

流程：

```text
ICE UDP 通路成功
-> DTLS handshake
-> 导出 SRTP key / 建立安全上下文
-> SCTP/DataChannel 或 RTP/SRTP 开始传输
```

## RTP：标准音视频包

RTP 用于承载实时音视频。RTP 固定头部 12 字节起：

```text
0                   1                   2                   3
+--+--+--+--+---------------+------------------------------+
|V |P |X |CC|M| PayloadType | Sequence Number              |
+--+--+--+--+---------------+------------------------------+
| Timestamp                                                   |
+-------------------------------------------------------------+
| SSRC                                                        |
+-------------------------------------------------------------+
| CSRC list ...                                               |
+-------------------------------------------------------------+
```

重点字段：

| 字段 | 作用 |
|---|---|
| Payload Type | 表示 codec 类型，例如 PCMA/H264 的动态编号 |
| Sequence Number | 包序号，用于发现丢包/乱序 |
| Timestamp | 媒体时间戳，用于播放同步 |
| SSRC | 同步源标识，用于区分媒体流 |
| Marker | 帧边界等标记，具体含义取决于 codec |

libpeer 相关文件：`src/rtp.c`。

## RTCP：RTP 的控制协议

RTCP 不直接承载主要媒体数据，而是反馈媒体传输质量和控制信息。

常见类型：

| 类型 | 作用 |
|---|---|
| SR | Sender Report，发送端报告 |
| RR | Receiver Report，接收端报告 |
| NACK | 请求重传丢失包 |
| PLI | 请求关键帧 |

libpeer 中 `peer_connection_incoming_rtcp()` 会处理部分 RTCP feedback，例如 PLI。

## SRTP：加密后的 RTP

SRTP 是 RTP 的安全版本：

```text
RTP packet -> SRTP protect -> UDP
```

它提供：

| 能力 | 说明 |
|---|---|
| 加密 | 防止媒体内容被明文窃听 |
| 完整性 | 防止包被篡改 |
| 防重放 | 防止旧包被重复注入 |

libpeer 依赖 `srtp` 组件，相关声明可见 `idf_component.yml`。

## 当前 ESP32-CAM 和标准 RTP 的关系

当前 AI-Thinker ESP32-CAM 示例：

```text
OV2640 JPEG -> DataChannel -> SCTP -> DTLS -> UDP
```

不是：

```text
OV2640 JPEG/H264 -> RTP -> SRTP -> UDP
```

原因：

| 原因 | 说明 |
|---|---|
| OV2640 输出 JPEG | 浏览器标准视频轨更常见 H264/VP8/VP9/AV1 |
| 当前 libpeer 标准视频主要偏 H264 RTP | `CODEC_MJPEG` 标注为 not implemented yet |
| ESP32-CAM 资源有限 | 软件编码 H264 不现实 |
| demo 目标简单 | 用 DataChannel 传 JPEG 更容易验证 |

所以你现在看到画面，并不代表浏览器收到了标准 WebRTC video track；它更像 MJPEG over DataChannel。

## 音频现状

ESP32 示例中有 `audio.c`，但 AI-Thinker ESP32-CAM 路径没有启用音频采集任务。当前主要结论：

| 项目 | 当前状态 |
|---|---|
| AI-Thinker 板载麦克风 | 通常没有 |
| AI-Thinker 板载扬声器 | 通常没有 |
| 当前 camera demo 实际音频 | 没有实际传输 |
| libpeer 能力 | 有 PCMA/PCMU/RTP 相关路径，但硬件和示例未完整接上 |

要做音频，需要外接 I2S/PDM 麦克风、扬声器/功放，并补齐采集、编码、RTP 发送/接收流程。
