# 09 SCTP、DataChannel 与 ESP32-CAM

当前 ESP32-CAM 示例最核心的应用数据路径是 WebRTC DataChannel。它不是标准视频轨，而是把 OV2640 输出的 JPEG 帧当作二进制消息发给浏览器。

## DataChannel 在 WebRTC 里的位置

```text
应用消息
  -> SCTP
  -> DTLS
  -> ICE/UDP
  -> IP/WiFi
```

和标准 RTP 媒体路径对比：

| 路径 | 上层数据 | 中间协议 | 适合 |
|---|---|---|---|
| DataChannel | 字符串/二进制消息 | SCTP over DTLS | 控制消息、文件、小型二进制数据、demo 画面 |
| RTP 媒体轨 | 音视频帧 | RTP/SRTP | 标准浏览器音视频播放 |

## SCTP 是什么

SCTP 是 Stream Control Transmission Protocol。WebRTC DataChannel 使用的是 SCTP over DTLS over UDP。

SCTP common header：

```text
+----------------+----------------+
| Source Port    | Destination Port |
+-----------------------------------+
| Verification Tag                  |
+-----------------------------------+
| Checksum                          |
+-----------------------------------+
| Chunks ...                        |
+-----------------------------------+
```

常见 chunk：

| Chunk | 作用 |
|---|---|
| INIT | 建立 SCTP association |
| INIT ACK | 响应 INIT |
| COOKIE ECHO | 完成握手的一部分 |
| COOKIE ACK | 确认 COOKIE |
| DATA | 传输用户数据 |
| SACK | 确认收到的数据 |

libpeer 中 `src/sctp.c` 使用 usrsctp 实现相关逻辑。

## DataChannel 消息类型

WebRTC DataChannel 在 SCTP DATA 里使用 PPID 区分数据类型：

| PPID | 含义 | libpeer 相关 |
|---:|---|---|
| 50 | DataChannel control | open/ack 控制消息 |
| 51 | 字符串 | `DATA_CHANNEL_STRING` |
| 53 | 二进制 | `DATA_CHANNEL_BINARY` |

当前 ESP32-CAM 配置：

```c
.datachannel = DATA_CHANNEL_BINARY
```

所以 JPEG 帧作为二进制消息发送。

## 当前 ESP32-CAM JPEG 发送流程

源码：`examples/esp32/main/camera.c`

简化流程：

```text
camera_task()
  -> 等待 PeerConnectionState == COMPLETED
  -> esp_camera_fb_get()
  -> peer_connection_datachannel_send(g_pc, fb->buf, fb->len)
  -> esp_camera_fb_return(fb)
```

调用链：

```text
camera.c
  -> peer_connection_datachannel_send()
  -> peer_connection_datachannel_send_sid()
  -> sctp_outgoing_data()
  -> usrsctp_sendv()
  -> DTLS
  -> ICE selected UDP socket
```

## 为什么这叫 MJPEG over DataChannel

OV2640 每次输出一张 JPEG 图片。连续发送 JPEG 图片，浏览器连续显示，看起来就是视频。

```text
JPEG #1 -> DataChannel -> 显示
JPEG #2 -> DataChannel -> 显示
JPEG #3 -> DataChannel -> 显示
...
```

这和标准 RTP 视频轨不同：

| 项目 | MJPEG over DataChannel | 标准 RTP 视频轨 |
|---|---|---|
| 浏览器看到的对象 | DataChannel 二进制消息 | `MediaStreamTrack` video |
| codec | JPEG 图片序列 | H264/VP8/VP9/AV1 等 |
| 传输协议 | SCTP/DTLS/UDP | RTP/SRTP/UDP |
| 浏览器播放方式 | JavaScript 收 bytes 后显示 | 浏览器媒体管线播放 |
| 互操作性 | demo 友好，标准性弱 | 标准 WebRTC 互操作强 |

## DataChannel 的可靠性与背压问题

SCTP/DataChannel 默认可以提供可靠传输。但摄像头帧是实时数据，旧帧如果堆积太多反而没意义。

ESP32 上容易出现：

```text
Failed to sendto: Not enough space
```

常见原因：

| 原因 | 说明 |
|---|---|
| JPEG 帧太大 | QVGA/VGA、quality 值影响帧大小 |
| 帧率太高 | 网络发不出去，缓冲积压 |
| UDP/lwIP 缓冲有限 | ESP32 内存有限 |
| 远程网络差 | 发送队列更容易堵 |

当前适配中已经倾向于：

```text
QVGA
较低目标 FPS
较低帧缓冲数量
发送失败时丢帧
```

## 为什么不适合直接做双向标准音视频

AI-Thinker ESP32-CAM 限制：

| 限制 | 影响 |
|---|---|
| 没有硬件 H264 编码 | 难以生成浏览器标准 video track 常用码流 |
| 2MB PSRAM | 内存紧张 |
| WiFi/CPU 有限 | 高码率、高帧率压力大 |
| 无板载音频硬件 | 不能直接做双向音频 |

推荐方向：

```text
短期：单向 ESP32-CAM 画面 + DataChannel 控制
中期：加简单控制命令，例如调 FPS/quality
长期：换更强芯片或硬件编码方案，再做标准 RTP 音视频
```
