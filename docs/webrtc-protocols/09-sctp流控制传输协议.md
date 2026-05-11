# 09 SCTP 流控制传输协议

SCTP，全称 Stream Control Transmission Protocol。WebRTC DataChannel 使用 SCTP over DTLS over UDP。当前 ESP32-CAM 示例把 JPEG 帧通过 DataChannel 发送，因此 SCTP 是当前画面路径的核心协议之一。

## 1. SCTP 的作用

| 作用 | 说明 |
|---|---|
| 消息边界 | 和 TCP 字节流不同，SCTP 保留消息边界 |
| 多 stream | 一个 association 里可以有多个 stream |
| 可靠传输 | 支持确认、重传、有序传输 |
| 部分可靠 | WebRTC DataChannel 可配置部分可靠/无序模式 |
| 承载 DataChannel | WebRTC 用 SCTP 传 DataChannel 消息 |

## 2. SCTP 在 WebRTC 中的位置

```text
DataChannel message
-> SCTP DATA chunk
-> DTLS record
-> ICE UDP
-> IP/WiFi
```

当前 ESP32-CAM：

```text
JPEG bytes -> peer_connection_datachannel_send() -> SCTP -> DTLS -> UDP
```

## 3. SCTP Common Header

SCTP common header 12 字节：

```mermaid
packet-beta
  0-15: "Source Port"
  16-31: "Destination Port"
  32-63: "Verification Tag"
  64-95: "Checksum"
  96-255: "Chunks..."
```

字段说明：

| 字段 | 长度 | 作用 |
|---|---:|---|
| Source Port | 16 bit | SCTP 源端口 |
| Destination Port | 16 bit | SCTP 目标端口 |
| Verification Tag | 32 bit | association 验证标识 |
| Checksum | 32 bit | CRC32c 校验 |
| Chunks | 可变 | INIT、DATA、SACK 等 chunk |

## 4. SCTP Chunk 通用格式

```mermaid
packet-beta
  0-7: "Chunk Type"
  8-15: "Chunk Flags"
  16-31: "Chunk Length"
  32-127: "Chunk Value..."
```

常见 chunk：

| Chunk | 作用 |
|---|---|
| INIT | 发起 association |
| INIT ACK | 响应 INIT |
| COOKIE ECHO | 回显 cookie，防止资源攻击 |
| COOKIE ACK | 确认 cookie |
| DATA | 传用户数据 |
| SACK | 确认收到的数据 |
| HEARTBEAT | 保活/路径检测 |
| ABORT | 异常终止 |
| SHUTDOWN | 正常关闭 |

## 5. DATA Chunk 格式

SCTP DATA chunk 大致：

```mermaid
packet-beta
  0-7: "Type=DATA"
  8-15: "Flags B/E/U"
  16-31: "Length"
  32-63: "TSN"
  64-79: "Stream Identifier"
  80-95: "Stream Sequence Number"
  96-127: "Payload Protocol Identifier"
  128-255: "User Data"
```

字段说明：

| 字段 | 作用 |
|---|---|
| TSN | Transmission Sequence Number，传输序号 |
| Stream Identifier | 属于哪个 stream |
| Stream Sequence Number | stream 内序号 |
| PPID | payload 类型，例如 DataChannel string/binary/control |
| User Data | 真正的 DataChannel 内容 |

## 6. WebRTC DataChannel PPID

| PPID | 含义 |
|---:|---|
| 50 | DataChannel control |
| 51 | UTF-8 string |
| 53 | Binary data |
| 54/52 | Partial string/binary，旧式分片相关 |

libpeer 中相关定义在 `src/sctp.h`。

## 7. DataChannel Open 消息

DataChannel 建立时，会通过 SCTP 发送 DataChannel control message。

抽象格式：

```mermaid
packet-beta
  0-7: "Message Type"
  8-15: "Channel Type"
  16-31: "Priority"
  32-63: "Reliability Parameter"
  64-79: "Label Length"
  80-95: "Protocol Length"
  96-159: "Label"
  160-223: "Protocol"
```

常见消息：

| 类型 | 作用 |
|---|---|
| DATA_CHANNEL_OPEN | 打开 DataChannel |
| DATA_CHANNEL_ACK | 确认 DataChannel 打开 |

## 8. SCTP 在 libpeer 中的源码位置

| 文件/函数 | 作用 |
|---|---|
| `src/sctp.c` | SCTP/DataChannel 适配逻辑 |
| `sctp_create_association()` | 创建 SCTP association |
| `sctp_outgoing_data()` | 发送 DataChannel 数据 |
| `sctp_incoming_data()` | 处理收到的 SCTP 数据 |
| `peer_connection_datachannel_send()` | libpeer 对外发送 DataChannel API |
| `peer_connection_ondatachannel()` | 注册 DataChannel 回调 |

## 9. 当前 ESP32-CAM 中的使用

`examples/esp32/main/camera.c` 中大致流程：

```text
esp_camera_fb_get()
-> peer_connection_datachannel_send(g_pc, fb->buf, fb->len)
-> sctp_outgoing_data(..., PPID_BINARY, ...)
```

当前配置：

```c
.datachannel = DATA_CHANNEL_BINARY
```

因此 JPEG 帧以二进制 DataChannel 消息发送。

## 10. SCTP 与发送压力

DataChannel 可靠传输会带来缓冲和重传。如果 camera 帧太快，网络发不出去，ESP32 可能出现：

```text
Failed to sendto: Not enough space
```

原因链路：

```text
JPEG 产生速度 > SCTP/DTLS/UDP/WiFi 实际发送速度
-> 缓冲堆积
-> lwIP sendto 失败
```

缓解：

| 方法 | 说明 |
|---|---|
| 降低 FPS | 少发帧 |
| 降低分辨率 | QVGA 比 VGA 更稳 |
| 增大 JPEG 压缩 | quality 值调整，减小帧大小 |
| 发送失败丢帧 | 实时画面旧帧意义不大 |
| 使用部分可靠/无序 DataChannel | 需要进一步适配和验证 |

## 11. 小结

```text
SCTP 是 WebRTC DataChannel 的消息传输层。
当前 ESP32-CAM demo 的 JPEG 画面实际走 SCTP/DataChannel。
它不是 RTP 视频轨，所以浏览器端需要用 JavaScript 接收二进制 JPEG 并显示。
```
