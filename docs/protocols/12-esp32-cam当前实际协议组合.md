# 12 ESP32-CAM 当前实际协议组合

本文档说明当前已经跑通的 ESP32-CAM AI-Thinker 示例实际用了哪些协议组合。

## 当前硬件和应用事实

当前示例：

- ESP32-CAM AI-Thinker。
- OV2640 摄像头。
- 2MB PSRAM。
- 4MB Flash。
- 通过 WiFi 连接网络。
- 使用 MQTT signaling。
- 浏览器能看到 camera 画面。

## 当前 signaling 协议组合

实际 URL 类似：

```text
mqtts://broker.emqx.io/public/spotted-happy-tiger
```

协议栈：

```text
JSON-RPC + SDP
  -> MQTT
  -> TLS
  -> TCP
  -> IP
  -> WiFi
```

作用：

- 设备订阅 `/public/spotted-happy-tiger/invoke`。
- 设备发布到 `/public/spotted-happy-tiger/result`。
- 浏览器和设备通过 MQTT 交换 offer/answer。

## 当前 NAT 穿透协议组合

配置了 STUN：

```text
stun:stun.l.google.com:19302
```

协议栈：

```text
STUN
  -> UDP
  -> IP
  -> WiFi
```

作用：

- 获取公网映射地址。
- 做 ICE candidate pair 连通性检查。

成功后日志会进入：

```text
PeerConnectionState: 2
PeerConnectionState: 3
```

## 当前安全通道协议组合

ICE 成功后：

```text
DTLS
  -> ICE selected UDP
  -> IP/WiFi
```

作用：

- 建立 WebRTC 安全会话。
- 验证 fingerprint。
- 创建 DataChannel 需要的 DTLS 通道。
- 同时导出 SRTP 密钥，虽然当前 camera 画面没有走标准 RTP 视频。

成功后日志：

```text
Created inbound SRTP session
Created outbound SRTP session
PeerConnectionState: 4
```

## 当前画面传输协议组合

当前 ESP32-CAM 画面不是标准 RTP 视频轨。

实际路径：

```text
OV2640 JPEG frame
  -> WebRTC DataChannel binary message
  -> SCTP
  -> DTLS
  -> ICE selected UDP
  -> IP/WiFi
```

它不是：

```text
H264
  -> RTP
  -> SRTP
  -> UDP
```

原因：

- OV2640 原生输出 JPEG。
- 经典 ESP32 没有 H264 硬编码能力。
- libpeer 中 `CODEC_MJPEG` 标注未实现。
- 当前示例调用的是 `peer_connection_datachannel_send()`，不是 `peer_connection_send_video()`。

## 当前 DataChannel 控制协议组合

浏览器发送 ping 或控制消息时：

```text
Browser DataChannel message
  -> SCTP
  -> DTLS
  -> UDP
  -> ESP32 onmessage()
```

ESP32 日志：

```text
Datachannel opened
Datachannel message: ping
```

这说明 DataChannel 双向通了。

## 当前音频协议组合

AI-Thinker 当前没有实际音频传输。

虽然 `PeerConfiguration` 中有 `CODEC_PCMA`，但：

- AI-Thinker 没有板载麦克风。
- `audio_init()` 只在 `CONFIG_ESP32S3_XIAO_SENSE` 下启用。
- `audio_task()` 也只在 XIAO ESP32S3 Sense 下创建。

所以当前实际没有：

```text
PCMA -> RTP -> SRTP -> UDP
```

## 当前最重要的协议组合图

```text
信令：
  JSON-RPC/SDP -> MQTT -> TLS -> TCP -> WiFi

找路：
  ICE/STUN -> UDP -> WiFi

安全：
  DTLS -> UDP -> WiFi

画面：
  JPEG -> DataChannel -> SCTP -> DTLS -> UDP -> WiFi

控制：
  Text/Binary command -> DataChannel -> SCTP -> DTLS -> UDP -> WiFi
```

## 和标准 WebRTC 音视频的差异

标准 WebRTC 视频应该是：

```text
H264/VP8 frame -> RTP -> SRTP -> UDP
```

当前 ESP32-CAM 是：

```text
JPEG frame -> DataChannel -> SCTP -> DTLS -> UDP
```

所以浏览器能看到画面，但它不是标准 `<video>` track 的 RTP 视频流，而是网页 JavaScript 收到 JPEG 后显示。

## 小白总结

当前 ESP32-CAM 跑通说明以下协议都已经协同成功：

```text
WiFi/IP/TCP/TLS/MQTT/JSON-RPC/SDP/ICE/STUN/UDP/DTLS/SCTP/DataChannel
```

但它没有真正使用标准 RTP 视频，也没有实际发送音频。
