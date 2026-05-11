# 05 标准 RTP 音视频路径

Raspberry Pi 示例是 libpeer 中唯一使用**标准 WebRTC RTP 音视频路径**的完整示例。本文说明其数据流与 ESP32-CAM 的 DataChannel 路径的关键区别。

## 标准 RTP 路径 vs DataChannel 路径

| 对比项 | RPi (标准 RTP) | ESP32-CAM (DataChannel) |
|---|---|---|
| 视频封装 | H264 → RTP → SRTP → UDP | JPEG bytes → SCTP → DTLS → UDP |
| 浏览器接收 | `pc.ontrack` 事件 | `dc.onmessage` 事件 |
| 浏览器解码 | 浏览器原生 H264 解码 | JavaScript 手动显示 JPEG |
| 音频 | 双向 G.711 via RTP | 无 |
| 延迟 | 低（RTP 优化） | 较高（SCTP 可靠传输开销） |
| 丢包处理 | RTP 允许丢包，RTCP 反馈 | SCTP 保证可靠，会重传 |
| 标准兼容性 | 完全标准 WebRTC | 非标准（私有协议） |

## 视频路径详解

### 发送端（RPi → 浏览器）

```
OV2640/IMX219 Camera
  → libcamera 采集 (NV12 1280×960@30fps)
  → v4l2h264enc 硬件编码 (H264 byte-stream)
  → h264parse (插入 SPS/PPS)
  → GStreamer appsink
  → on_video_data() 回调

在 on_video_data() 中：
  GstBuffer → gst_buffer_map() 获取 H264 NAL 数据
  → peer_connection_send_video(pc, data, size)

在 libpeer 内部：
  H264 NAL unit
  → RTP 封装 (rtp.c)
    - payload type: 96 (dynamic)
    - 大 NAL 会被 FU-A 分片（RTP MTU 限制）
    - 时间戳按采样率递增
  → SRTP 加密 (dtls_srtp.c)
    - AES-128-CM 加密 payload
    - HMAC-SHA1 认证
  → agent_send() → UDP socket → 网络
```

### 接收端（浏览器）

```
浏览器 RTCPeerConnection
  → 收到 SRTP 包
  → 解密、RTP 拆包
  → H264 NAL 重组
  → 浏览器内置 H264 解码器
  → <video> 元素显示
```

浏览器端代码：

```javascript
pc.ontrack = (event) => {
    document.getElementById("video").srcObject = event.streams[0];
};
```

### RTCP 反馈

libpeer 支持 RTCP Receiver Report 回调：

```c
void peer_connection_on_receiver_packet_loss(pc,
    void (*cb)(float fraction_loss, uint32_t total_loss, void* userdata));
```

RPi 示例还注册了 `on_request_keyframe` 回调：

```c
config.on_request_keyframe = on_request_keyframe;
```

当浏览器通过 RTCP 请求关键帧（PLI/FIR）时，此回调被触发。当前实现只打印日志，实际使用中应通知编码器生成 IDR 帧。

## 音频路径详解

### 发送端（RPi 麦克风 → 浏览器）

```
MEMS 麦克风 → I2S → ALSA → alsasrc
  → PCM S16LE 8000Hz mono
  → alawenc (G.711 A-law 编码)
  → GStreamer appsink
  → on_audio_data() 回调
  → peer_connection_send_audio(pc, data, size)

在 libpeer 内部：
  G.711 payload
  → RTP 封装 (rtp.c)
    - payload type: 8 (PCMA) 或 0 (PCMU)
    - 时间戳按 8000Hz 递增
  → SRTP 加密
  → UDP → 网络
```

### 接收端（浏览器 → RPi 扬声器）

```
浏览器采集麦克风 → WebRTC → RTP/SRTP → UDP → RPi

在 libpeer 内部：
  收到 SRTP 包
  → 解密 → RTP 拆包
  → onaudiotrack 回调(data, size, userdata)

在应用层：
  onaudiotrack 回调未在 RPi 示例中显式处理
  (音频接收通过 GStreamer appsrc pipeline 实现)
```

## PeerConfiguration 配置

```c
PeerConfiguration config = {
    .ice_servers = {
        {.urls = "stun:stun.l.google.com:19302"},
    },
    .datachannel = DATA_CHANNEL_STRING,  // 同时启用 DataChannel
    .video_codec = CODEC_H264,           // H264 视频
    .audio_codec = CODEC_PCMA,           // G.711 A-law 音频
    .on_request_keyframe = on_request_keyframe,
};
```

关键点：
- `video_codec = CODEC_H264`：启用 RTP 视频轨
- `audio_codec = CODEC_PCMA`：启用 RTP 音频轨
- `datachannel = DATA_CHANNEL_STRING`：同时启用 DataChannel（三条通道并存）

## SDP 中的体现

当 `video_codec` 和 `audio_codec` 被设置后，libpeer 生成的 SDP offer/answer 中会包含对应的 `m=video` 和 `m=audio` 行：

```
m=video 9 UDP/TLS/RTP/SAVP 96
a=rtpmap:96 H264/90000

m=audio 9 UDP/TLS/RTP/SAVP 8
a=rtpmap:8 PCMA/8000
```

ESP32-CAM 的 SDP 中不包含 `m=video` 和 `m=audio`（因为 codec 设为 NONE），只有 DataChannel 相关的 `m=application`。

## 关键帧策略

H264 视频流中，关键帧（IDR）是浏览器开始解码的起点。如果浏览器错过了关键帧，会看到花屏或黑屏。

- `h264parse config-interval=-1`：每个 IDR 前自动插入 SPS/PPS
- 浏览器发送 RTCP PLI 时，`on_request_keyframe` 被调用
- 当前示例未实现强制生成关键帧的逻辑——如果需要，可以通过 GStreamer 的 `force-key-unit` 事件通知编码器
