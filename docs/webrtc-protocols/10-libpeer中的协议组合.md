# 10 libpeer 中的协议组合

本章把 SDP、ICE、STUN、TURN、DTLS、SRTP、RTP、RTCP、SCTP 放回 libpeer 的实际流程里，说明它们怎么协同。

## 1. 协议分工总表

| 协议/机制 | 层次 | 在 libpeer 中的作用 | 当前 ESP32-CAM 是否关键 |
|---|---|---|---|
| SDP | 会话描述 | 描述 DataChannel、ICE、DTLS、RTP 能力 | 是 |
| ICE | 连接建立 | 选择可用 UDP candidate pair | 是 |
| STUN | NAT 探测/连通性检查 | 获取 srflx 地址、做 Binding Check | 是 |
| TURN | 中继穿透 | P2P 失败时 relay 数据 | 远程访问关键，当前需额外配置/验证 |
| DTLS | 安全传输 | 加密 SCTP/DataChannel，导出 SRTP key | 是 |
| SCTP | DataChannel | 承载 JPEG 二进制消息 | 是，当前画面主路径 |
| RTP | 实时媒体 | 标准音视频 payload 封装 | libpeer 支持，当前画面不走它 |
| RTCP | 媒体控制 | 丢包/关键帧/质量反馈 | 标准媒体路径重要 |
| SRTP | 媒体安全 | 加密认证 RTP/RTCP | 标准媒体路径重要 |

## 2. 当前 ESP32-CAM 成功出画面的协议链

```mermaid
flowchart TB
  A[OV2640 输出 JPEG] --> B[camera_task]
  B --> C[peer_connection_datachannel_send]
  C --> D[SCTP DATA chunk]
  D --> E[DTLS record]
  E --> F[ICE selected UDP socket]
  F --> G[IPv4]
  G --> H[WiFi]
  H --> I[Browser JS]
  I --> J[显示 JPEG]
```

对应代码：

| 步骤 | 文件/函数 |
|---|---|
| 采集 JPEG | `examples/esp32/main/camera.c`、`esp_camera_fb_get()` |
| DataChannel 发送 | `peer_connection_datachannel_send()` |
| SCTP 封装 | `src/sctp.c` |
| DTLS 加密 | `src/dtls_srtp.c` |
| UDP 发送 | `src/agent.c`、`src/socket.c` |

## 3. 信令协议链

```mermaid
flowchart TB
  A[JSON-RPC offer/answer/state] --> B[MQTT PUBLISH/SUBSCRIBE]
  B --> C[TLS]
  C --> D[TCP]
  D --> E[IP/WiFi]
  A --> F[SDP text]
```

信令成功的日志：

```text
handshake success
MQTT_Connect succeeded
MQTT Subscribe succeeded
```

这只说明 SDP/ICE 信息可以交换，不说明数据通道已通。

## 4. ICE 找路协议链

```mermaid
flowchart TB
  A[SDP 中的 ICE candidates] --> B[ICE agent]
  B --> C[STUN Binding Request]
  C --> D{candidate pair 可通?}
  D -->|是| E[PeerConnectionState 3/4]
  D -->|否| F[尝试下一个 pair]
  F --> G{还有 pair?}
  G -->|有| C
  G -->|无| H[PeerConnectionState 5]
  B --> I[TURN relay candidate 可选]
  I --> C
```

远程 5G/VPN 场景最容易卡在这里。

## 5. 标准音视频协议链

如果以后做标准 WebRTC 音视频轨，链路会是：

```mermaid
flowchart TB
  A[Audio/Video Encoder] --> B[RTP packet]
  B --> C[SRTP protect]
  C --> D[ICE selected UDP socket]
  D --> E[IP/WiFi]
  F[RTCP feedback] --> G[SRTCP protect]
  G --> D
  H[DTLS handshake] --> I[Export SRTP keys]
  I --> C
  I --> G
```

当前 ESP32-CAM demo 没有走这条视频路径。它走 DataChannel。

## 6. 三种常见数据路径对比

| 路径 | 协议栈 | 用途 | 当前 ESP32-CAM |
|---|---|---|---|
| 信令 | JSON-RPC -> MQTT/HTTP -> TLS -> TCP | 交换 SDP/ICE | 使用 |
| DataChannel | JPEG -> SCTP -> DTLS -> UDP | 当前 camera 画面 | 使用 |
| 标准媒体 | H264/PCMA -> RTP -> SRTP -> UDP | 标准音视频轨 | libpeer 有能力，当前 demo 画面不走 |

## 7. 日志到协议层映射

| 日志 | 协议层 | 说明 |
|---|---|---|
| `MQTT_Connect succeeded` | MQTT | 信令 broker 已连接 |
| `Received HTTP response` | HTTP signaling | HTTP 信令收到响应 |
| `ice server: stun:...` | ICE/STUN | 开始收集 STUN candidate |
| `Failed to resolve mDNS address` | mDNS/ICE | `.local` candidate 无法解析 |
| `Only UDP transport is supported` | ICE | TCP candidate 被跳过 |
| `PeerConnectionState: 2` | ICE | checking |
| `PeerConnectionState: 5` | ICE | failed，通常要看 TURN/NAT |
| `SCTP create socket` | SCTP | 准备 DataChannel |
| `Datachannel opened` | SCTP/DataChannel | 数据通道打开 |
| `Camera FPS=...` | 应用/DataChannel | JPEG 正在发送 |

## 8. 小白记忆版

```text
SDP：连接说明书。
ICE：选哪条路。
STUN：查公网地址、试路通不通。
TURN：路不通时找服务器转发。
DTLS：给 UDP 通路加密。
SCTP：DataChannel 的消息层。
RTP：标准音视频包。
RTCP：音视频质量反馈。
SRTP：加密后的 RTP/RTCP。
```

## 9. 对当前项目最重要的结论

| 结论 | 说明 |
|---|---|
| MQTT 不是视频通道 | 它只承载 signaling |
| 当前画面不是 RTP 视频轨 | 是 JPEG over DataChannel |
| 远程失败重点看 ICE/TURN | `PeerConnectionState: 5` 通常不是 broker 问题 |
| 标准双向音视频需要更多工作 | 需要硬件、codec、RTP/SRTP/RTCP 完整链路 |
