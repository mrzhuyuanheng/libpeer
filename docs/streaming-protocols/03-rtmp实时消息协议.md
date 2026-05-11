# 03 RTMP 实时消息协议

RTMP，全称 Real-Time Messaging Protocol，实时消息协议。它最初广泛用于 Flash 时代的直播和点播，后来长期作为直播推流协议使用。常见形式是：主播端/设备把 H264/AAC 封装成 FLV Tag，再通过 RTMP 推到媒体服务器。

## 1. RTMP 在协议栈的位置

```mermaid
flowchart TB
  A[H264/AAC/脚本元数据] --> B[FLV Tag]
  B --> C[RTMP Message]
  C --> D[RTMP Chunk]
  D --> E[TCP]
  E --> F[IP]
  F --> G[Ethernet/WiFi]
```

常见端口：

| 端口 | 说明 |
|---:|---|
| 1935/TCP | RTMP 默认端口 |
| 443/TCP | RTMPS 或通过代理/防火墙时可能使用 |

## 2. RTMP 的作用

| 作用 | 说明 |
|---|---|
| 建立推流连接 | handshake + connect command |
| 传输音视频 | audio/video message |
| 传输元数据 | script data message，例如分辨率、码率 |
| 控制流 | createStream、publish、play、deleteStream 等 command |
| 分块传输 | 把 message 切成 chunk，适应网络发送 |

## 3. RTMP 基本连接流程

```mermaid
sequenceDiagram
  participant Client as 推流端/客户端
  participant Server as RTMP Server

  Client->>Server: C0 + C1
  Server-->>Client: S0 + S1 + S2
  Client->>Server: C2
  Client->>Server: connect command
  Server-->>Client: _result connect
  Client->>Server: createStream
  Server-->>Client: _result stream id
  Client->>Server: publish streamName
  Client->>Server: audio/video/data messages
```

## 4. RTMP Handshake 格式

RTMP 握手分 C0/C1/C2 和 S0/S1/S2。

### C0/S0

```mermaid
packet-beta
  0-7: "Version"
```

通常版本为 `3`。

### C1/S1

```mermaid
packet-beta
  0-31: "Time"
  32-63: "Zero / Version"
  64-12287: "Random Data (1528 bytes)"
```

C1/S1 总长度 1536 字节。

### C2/S2

```mermaid
packet-beta
  0-31: "Time from peer"
  32-63: "Time2"
  64-12287: "Random Echo"
```

C2/S2 也为 1536 字节。

## 5. RTMP Chunk 结构

RTMP 传输时不是直接发送完整 message，而是切成 chunk。

```mermaid
packet-beta
  0-15: "Basic Header"
  16-95: "Message Header"
  96-127: "Extended Timestamp optional"
  128-511: "Chunk Data"
```

### Basic Header

Basic Header 包含：

| 字段 | 作用 |
|---|---|
| fmt | 决定 message header 类型/长度 |
| csid | chunk stream id，区分不同 chunk stream |

抽象图：

```mermaid
packet-beta
  0-1: "fmt"
  2-7: "csid or marker"
  8-23: "extended csid optional"
```

## 6. RTMP Message Header

RTMP message header 根据 fmt 有不同长度，完整格式包含：

```mermaid
packet-beta
  0-23: "Timestamp"
  24-47: "Message Length"
  48-55: "Message Type ID"
  56-87: "Message Stream ID"
```

| 字段 | 说明 |
|---|---|
| Timestamp | 消息时间戳 |
| Message Length | message payload 长度 |
| Message Type ID | message 类型，例如音频/视频/命令 |
| Message Stream ID | 逻辑流 ID |

常见 Message Type ID：

| Type ID | 含义 |
|---:|---|
| 1 | Set Chunk Size |
| 4 | User Control Message |
| 8 | Audio Message |
| 9 | Video Message |
| 18 | Data Message AMF0 |
| 20 | Command Message AMF0 |

## 7. FLV Tag 结构

RTMP 常承载 FLV tag 风格的数据。FLV Tag 大致结构：

```mermaid
packet-beta
  0-7: "Tag Type"
  8-31: "Data Size"
  32-55: "Timestamp lower 24"
  56-63: "Timestamp extended"
  64-87: "StreamID"
  88-255: "Tag Data: Audio/Video/Script"
```

Tag Type：

| 值 | 类型 |
|---:|---|
| 8 | Audio |
| 9 | Video |
| 18 | Script Data |

## 8. H264 over RTMP/FLV

Video Tag Data 常见结构：

```mermaid
packet-beta
  0-3: "FrameType"
  4-7: "CodecID"
  8-15: "AVCPacketType"
  16-39: "CompositionTime"
  40-255: "AVCDecoderConfig or NALUs"
```

| 字段 | 说明 |
|---|---|
| FrameType | 关键帧/普通帧 |
| CodecID | H264 常见为 AVC |
| AVCPacketType | 0=配置，1=NALU，2=end |
| CompositionTime | B 帧等场景的时间偏移 |

## 9. RTMP 封装流程

推流时：

```text
H264 NALU / AAC frame
-> FLV Audio/Video Tag
-> RTMP Message
-> RTMP Chunk
-> TCP Segment
-> IP Packet
-> Link Frame
```

拆封时：

```text
TCP 字节流
-> RTMP Chunk 重组
-> RTMP Message
-> FLV Tag
-> H264/AAC frame
-> 解码/转封装/分发
```

## 10. RTMP 适合什么

| 场景 | 是否适合 |
|---|---|
| 推流到直播服务器 | 适合，历史非常常见 |
| 浏览器直接播放 | 现代浏览器不原生支持 RTMP |
| 低延迟互动 | 不如 WebRTC |
| CDN 分发 | 常用于上行推流，播放端多转 HLS/HTTP-FLV/WebRTC |
| 摄像头局域网拉流 | 不如 RTSP 常见 |

## 11. 和 ESP32-CAM 的关系

如果 ESP32-CAM 要做 RTMP 推流，典型要求：

```text
摄像头帧 -> 编码成 H264 或可被服务器接受的格式 -> FLV Tag -> RTMP -> TCP
```

AI-Thinker ESP32-CAM OV2640 输出 JPEG，没有硬件 H264 编码，因此直接做标准 RTMP/H264 推流并不轻松。当前 libpeer 示例选择 JPEG over DataChannel 更简单。

## 12. 参考资料

- Adobe/RTMP specification mirror：https://rtmp.veriskope.com/docs/spec/
- FLV/RTMP 常见结构参考：Adobe Video File Format Specification 等公开资料
