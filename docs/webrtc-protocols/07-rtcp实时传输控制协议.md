# 07 RTCP 实时传输控制协议

RTCP，全称 Real-time Transport Control Protocol，实时传输控制协议。它是 RTP 的配套协议，主要负责质量反馈、发送/接收统计、同步信息和关键帧请求等。

## 1. RTCP 的作用

| 作用 | 说明 |
|---|---|
| 质量反馈 | 丢包率、抖动、接收包数等 |
| 同步 | 通过 NTP/RTP timestamp 关联做音画同步 |
| 拥塞控制辅助 | 反馈网络质量给发送端 |
| 关键帧请求 | PLI/FIR 等要求视频发送关键帧 |
| 丢包重传请求 | NACK 指定丢失 RTP 包 |

RTCP 不承载主要音视频 payload，它是控制和反馈通道。

## 2. RTCP 在 WebRTC 中的位置

```text
RTP media packets  -> SRTP -> UDP
RTCP control       -> SRTCP -> UDP
```

在 BUNDLE/rtcp-mux 下，RTP 和 RTCP 通常复用同一个 ICE/UDP 通路。

## 3. RTCP Common Header

RTCP 包通用头部 4 字节：

```mermaid
packet-beta
  0-1: "V"
  2-2: "P"
  3-7: "RC/FMT"
  8-15: "Packet Type"
  16-31: "Length"
  32-127: "RTCP Body..."
```

字段说明：

| 字段 | 长度 | 作用 |
|---|---:|---|
| V | 2 bit | RTP/RTCP 版本，通常为 2 |
| P | 1 bit | Padding 标志 |
| RC/FMT | 5 bit | report count 或 feedback message type |
| Packet Type | 8 bit | RTCP 类型 |
| Length | 16 bit | 包长度，单位是 32-bit words minus one |

## 4. 常见 RTCP 类型

| Packet Type | 名称 | 作用 |
|---:|---|---|
| 200 | SR, Sender Report | 发送端报告，含 RTP/NTP 时间映射 |
| 201 | RR, Receiver Report | 接收端报告，含丢包率、jitter 等 |
| 202 | SDES | 源描述，例如 CNAME |
| 203 | BYE | 离开通知 |
| 205 | RTPFB | RTP feedback，例如 NACK |
| 206 | PSFB | Payload-specific feedback，例如 PLI/FIR |

## 5. Receiver Report 格式示意

RTCP RR 包大致：

```mermaid
packet-beta
  0-1: "V"
  2-2: "P"
  3-7: "RC"
  8-15: "PT=201"
  16-31: "Length"
  32-63: "SSRC of packet sender"
  64-95: "SSRC_1"
  96-103: "Fraction Lost"
  104-127: "Cumulative Lost"
  128-159: "Extended Highest Seq"
  160-191: "Jitter"
  192-223: "LSR"
  224-255: "DLSR"
```

关键字段：

| 字段 | 作用 |
|---|---|
| Fraction Lost | 最近统计周期丢包比例 |
| Cumulative Lost | 累计丢包数 |
| Extended Highest Seq | 收到的最高 RTP 序号 |
| Jitter | 抖动估计 |
| LSR/DLSR | 与 Sender Report 配合估算 RTT |

## 6. PLI：关键帧请求

PLI 是 Payload-specific feedback 的一种，常用于视频：

```text
接收端发现解码跟不上/丢了关键参考帧
-> 发送 PLI
-> 发送端尽快发一个关键帧
```

libpeer 中 `peer_connection_incoming_rtcp()` 会识别部分 RTCP PSFB，例如 PLI，然后调用回调通知应用。

## 7. NACK：丢包请求重传

NACK 属于 RTPFB，用于告诉发送端哪些 RTP 序号丢失。

| 优点 | 缺点 |
|---|---|
| 可以补救少量丢包 | 增加延迟和带宽 |
| 对实时视频有帮助 | 嵌入式实现复杂度更高 |

## 8. RTCP 与当前 ESP32-CAM

当前 ESP32-CAM 的 JPEG over DataChannel 路径不依赖 RTP/RTCP：

```text
JPEG -> SCTP/DataChannel
```

所以 RTCP 对当前画面路径不是主角。但如果未来要做标准 WebRTC 音视频轨：

```text
H264/PCMA -> RTP/SRTP
RTCP -> PLI/NACK/RR/SR
```

RTCP 就会非常重要。

## 9. 小结

```text
RTP 负责传媒体。
RTCP 负责反馈媒体传输质量和控制请求。
SRTP/SRTCP 负责保护它们。
当前 ESP32-CAM demo 画面走 DataChannel，所以 RTCP 主要是未来标准媒体轨才会重点使用。
```
