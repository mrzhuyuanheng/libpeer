# 02 RTSP 实时流协议

RTSP，全称 Real Time Streaming Protocol，实时流协议。RTSP 更像一个“媒体遥控器”：它负责让客户端控制服务端的媒体会话，例如查询媒体信息、建立传输通道、播放、暂停、停止。真正的音视频数据通常由 RTP/RTCP 承载。

## 1. RTSP 在协议栈的位置

```mermaid
flowchart TB
  A[RTSP 控制消息\nDESCRIBE/SETUP/PLAY/TEARDOWN] --> B[TCP]
  B --> C[IP]
  C --> D[Ethernet/WiFi]
  E[媒体数据] --> F[RTP/RTCP]
  F --> G{传输方式}
  G -->|常见| H[UDP]
  G -->|穿防火墙| I[RTSP Interleaved TCP]
  H --> C
  I --> B
```

RTSP 常见端口：

| 端口 | 说明 |
|---:|---|
| 554/TCP | RTSP 默认端口 |
| 动态 UDP 端口 | RTP/RTCP 媒体端口，SETUP 时协商 |

## 2. RTSP 的作用

| 作用 | 对应方法 |
|---|---|
| 查询服务能力 | `OPTIONS` |
| 获取媒体描述 | `DESCRIBE` |
| 建立传输通道 | `SETUP` |
| 开始播放 | `PLAY` |
| 暂停 | `PAUSE` |
| 关闭会话 | `TEARDOWN` |
| 设置参数 | `SET_PARAMETER` |
| 获取参数 | `GET_PARAMETER` |

## 3. RTSP 请求报文格式

RTSP 是文本协议，格式类似 HTTP。

```text
METHOD rtsp://example.com/live/stream RTSP/1.0\r\n
CSeq: 1\r\n
Header-Name: value\r\n
\r\n
Body optional
```

使用 Mermaid packet 图抽象：

```mermaid
packet-beta
  0-127: "Request Line: METHOD URI RTSP/version"
  128-255: "Headers: CSeq, Session, Transport..."
  256-287: "CRLF CRLF"
  288-511: "Optional Body: SDP or params"
```

常见请求行：

```text
OPTIONS rtsp://192.168.1.10/live RTSP/1.0
DESCRIBE rtsp://192.168.1.10/live RTSP/1.0
SETUP rtsp://192.168.1.10/live/trackID=0 RTSP/1.0
PLAY rtsp://192.168.1.10/live RTSP/1.0
```

## 4. RTSP 响应报文格式

```text
RTSP/1.0 200 OK\r\n
CSeq: 1\r\n
Header-Name: value\r\n
\r\n
Body optional
```

```mermaid
packet-beta
  0-127: "Status Line: RTSP/version status reason"
  128-255: "Headers: CSeq, Session, Transport..."
  256-287: "CRLF CRLF"
  288-511: "Optional Body: SDP"
```

常见状态码：

| 状态码 | 含义 |
|---:|---|
| 200 | OK |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Not Found |
| 454 | Session Not Found |
| 461 | Unsupported Transport |
|

## 5. RTSP 常见头字段

| Header | 作用 |
|---|---|
| `CSeq` | 请求序号，请求和响应匹配 |
| `Session` | RTSP 会话 ID |
| `Transport` | 指定 RTP 传输方式，例如 UDP/TCP interleaved |
| `Range` | 播放范围 |
| `RTP-Info` | RTP 初始序号、时间戳等 |
| `Content-Type` | Body 类型，例如 `application/sdp` |
| `Content-Length` | Body 长度 |

## 6. DESCRIBE：获取 SDP

客户端先向摄像头发：

```text
DESCRIBE rtsp://camera/live RTSP/1.0
CSeq: 2
Accept: application/sdp
```

服务端返回 SDP：

```text
v=0
m=video 0 RTP/AVP 96
a=rtpmap:96 H264/90000
a=control:trackID=0
m=audio 0 RTP/AVP 8
a=rtpmap:8 PCMA/8000
```

这个 SDP 描述了媒体轨、codec、控制 URL 等。

## 7. SETUP：协商 RTP 传输

UDP 模式示例：

```text
SETUP rtsp://camera/live/trackID=0 RTSP/1.0
CSeq: 3
Transport: RTP/AVP;unicast;client_port=50000-50001
```

服务端响应：

```text
RTSP/1.0 200 OK
CSeq: 3
Session: 12345678
Transport: RTP/AVP;unicast;client_port=50000-50001;server_port=60000-60001
```

含义：

| 字段 | 说明 |
|---|---|
| `client_port=50000-50001` | 客户端接收 RTP/RTCP 的 UDP 端口 |
| `server_port=60000-60001` | 服务端发送 RTP/RTCP 的 UDP 端口 |
| 第一个端口 | RTP |
| 第二个端口 | RTCP |

## 8. RTP over RTSP TCP Interleaved

如果 UDP 被防火墙阻挡，RTSP 可以把 RTP/RTCP 嵌在 RTSP TCP 连接中。Interleaved frame 格式：

```mermaid
packet-beta
  0-7: "$ magic 0x24"
  8-15: "Channel ID"
  16-31: "Length"
  32-255: "RTP or RTCP Packet"
```

示例 Transport：

```text
Transport: RTP/AVP/TCP;unicast;interleaved=0-1
```

| Channel | 内容 |
|---:|---|
| 0 | RTP |
| 1 | RTCP |

## 9. RTSP + RTP 封装流程

### UDP 媒体路径

```text
H264 frame
-> RTP packet
-> UDP datagram
-> IP packet
-> WiFi/Ethernet frame
```

### TCP interleaved 媒体路径

```text
H264 frame
-> RTP packet
-> RTSP interleaved frame
-> TCP segment
-> IP packet
-> WiFi/Ethernet frame
```

## 10. RTSP 拆封流程

```mermaid
flowchart TB
  A[收到 TCP RTSP 控制响应] --> B[解析状态行和 Header]
  B --> C{是否有 SDP Body?}
  C -->|是| D[解析媒体轨和 codec]
  D --> E[发送 SETUP]
  E --> F[协商 RTP 传输端口]
  F --> G[发送 PLAY]
  G --> H[接收 RTP/RTCP]
  H --> I[按 codec 解码播放]
```

## 11. RTSP 适合什么

| 场景 | 是否适合 |
|---|---|
| 局域网摄像头监控 | 很适合 |
| NVR/IPC 摄像头 | 很常见 |
| 浏览器直接播放 | 不适合，浏览器原生不支持 RTSP |
| 超低延迟互动 | 不如 WebRTC |
| 大规模 CDN 分发 | 不如 HLS/DASH |

## 12. 参考资料

- RTSP 2.0：RFC 7826，https://www.rfc-editor.org/rfc/rfc7826
- RTSP 1.0：RFC 2326，https://www.rfc-editor.org/rfc/rfc2326
- RTP：RFC 3550，https://www.rfc-editor.org/rfc/rfc3550
