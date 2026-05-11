# 05 SRT 可靠 UDP 流协议

SRT，Secure Reliable Transport，是一种基于 UDP 的可靠、低延迟传输协议，常用于公网远距离传输视频流。它不是 WebRTC，也不是 RTMP；它更像一个“可靠 UDP 隧道”，承载 MPEG-TS 等上层媒体流。

## 1. SRT 在协议栈中的位置

```mermaid
flowchart TB
  A[媒体流\nMPEG-TS 或其他 payload] --> B[SRT Packet]
  B --> C[UDP]
  C --> D[IP]
  D --> E[Ethernet/WiFi]
```

SRT 典型用途：

| 场景 | 说明 |
|---|---|
| 摄像机/编码器传到云端 | 跨公网抗抖动、抗丢包 |
| 电视台/直播制作传输 | 低延迟可靠传输 |
| 替代 RTMP 上行 | 一些直播链路用 SRT 推到媒体服务器 |

## 2. SRT 解决什么问题

UDP 低延迟但不可靠；TCP 可靠但队头阻塞明显。SRT 试图折中：

| 能力 | 说明 |
|---|---|
| 基于 UDP | 避免 TCP 队头阻塞 |
| ARQ 重传 | 丢包时按窗口请求重传 |
| 延迟控制 | 通过 latency buffer 抵抗抖动 |
| 加密 | 支持 AES 加密 |
| 连接模式 | caller/listener/rendezvous |

## 3. SRT 包抽象结构

SRT 包可以分为数据包和控制包。抽象结构：

```mermaid
packet-beta
  0-0: "F: Data/Control"
  1-31: "Packet Sequence Number or Control Type"
  32-63: "Message Number / Additional Info"
  64-95: "Timestamp"
  96-127: "Destination Socket ID"
  128-511: "Payload or Control Information"
```

字段说明：

| 字段 | 作用 |
|---|---|
| F bit | 区分数据包和控制包 |
| Sequence Number | 数据包序号，用于丢包检测/重传 |
| Timestamp | 发送时间戳，用于延迟和排序 |
| Destination Socket ID | 目标 socket 标识 |
| Payload | 上层媒体数据或控制信息 |

## 4. SRT 控制包

常见控制类型包括：

| 控制包 | 作用 |
|---|---|
| Handshake | 建立连接、协商参数 |
| ACK | 确认收到数据 |
| NAK | 请求重传丢失数据 |
| ACKACK | 确认 ACK |
| Keepalive | 保活 |
| Shutdown | 关闭连接 |

控制包抽象：

```mermaid
packet-beta
  0-0: "F=1 Control"
  1-15: "Control Type"
  16-31: "Subtype / Reserved"
  32-63: "Type-specific Info"
  64-95: "Timestamp"
  96-127: "Destination Socket ID"
  128-511: "Control Payload"
```

## 5. SRT 连接流程

```mermaid
sequenceDiagram
  participant Sender as 发送端
  participant Receiver as 接收端

  Sender->>Receiver: Handshake request
  Receiver-->>Sender: Handshake response
  Sender->>Receiver: Data packets
  Receiver-->>Sender: ACK
  Receiver-->>Sender: NAK lost packet seq
  Sender->>Receiver: Retransmit lost packets
  Sender->>Receiver: Keepalive
```

## 6. SRT 封装流程

常见直播上行：

```text
H264/AAC
-> MPEG-TS
-> SRT Data Packet
-> UDP Datagram
-> IP Packet
-> Link Frame
```

拆封：

```text
UDP packet
-> SRT 排序/去重/重传恢复
-> MPEG-TS demux
-> H264/AAC
-> 解码/转推/分发
```

## 7. SRT 和 TURN/WebRTC 的区别

| 对比项 | SRT | TURN/WebRTC |
|---|---|---|
| 定位 | 两端或端到服务器的可靠媒体传输 | 实时互动和 NAT 穿透体系 |
| NAT 穿透 | 有 rendezvous 等模式，但不是 WebRTC ICE 体系 | ICE/STUN/TURN 完整体系 |
| 数据模型 | 常承载 MPEG-TS 流 | RTP/SRTP、SCTP/DataChannel |
| 浏览器支持 | 浏览器不原生支持 | 浏览器原生支持 WebRTC |
| 常见用途 | 推流、远距离传输 | 音视频通话、实时互动、P2P/中继 |

## 8. SRT 适合什么

| 场景 | 是否适合 |
|---|---|
| 摄像机推到云端媒体服务器 | 适合 |
| 跨公网直播传输 | 适合 |
| 浏览器直接播放 | 不适合，需要网关转 HLS/WebRTC 等 |
| ESP32-CAM 小设备直接实现 | 理论可行但复杂，资源压力较大 |

## 9. 参考资料

- SRT Alliance Overview：https://www.srtalliance.org/about-srt/overview/
- SRT 项目：https://github.com/Haivision/srt
