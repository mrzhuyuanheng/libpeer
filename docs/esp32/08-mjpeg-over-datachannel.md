# 08 MJPEG over DataChannel，不是标准 RTP 视频轨

当前 `examples/esp32` 在 AI-Thinker ESP32-CAM 上看到的画面，不是标准 WebRTC RTP 视频轨，而是 JPEG 帧通过 WebRTC DataChannel 发送给浏览器。

## 当前数据路径

文件：`examples/esp32/main/camera.c`

核心发送代码：

```c
camera_fb_t* fb = esp_camera_fb_get();
peer_connection_datachannel_send(g_pc, (char*)fb->buf, fb->len);
esp_camera_fb_return(fb);
```

当前数据路径：

```text
OV2640 JPEG frame
  -> esp_camera_fb_get()
  -> peer_connection_datachannel_send()
  -> SCTP
  -> DTLS
  -> ICE/UDP socket
  -> 浏览器 DataChannel
  -> JS 将 JPEG 显示到页面
```

这更像“MJPEG over WebRTC DataChannel”。

## 标准 WebRTC 视频轨路径

标准 WebRTC 视频一般是：

```text
H264/VP8/VP9/AV1 encoded frame
  -> RTP packetization
  -> SRTP
  -> ICE/UDP
  -> 浏览器 WebRTC video decoder
  -> <video> 元素播放
```

对应 SDP 会有：

```text
m=video ... RTP/SAVPF ...
a=rtpmap:...
```

## 当前为什么不是 RTP 视频

### 1. `PeerConfiguration` 没有配置 video codec

文件：`examples/esp32/main/app_main.c`

当前配置了 DataChannel：

```c
.datachannel = DATA_CHANNEL_BINARY,
```

但没有配置：

```c
.video_codec = CODEC_H264,
```

### 2. 摄像头帧调用的是 DataChannel API

文件：`examples/esp32/main/camera.c`

```c
peer_connection_datachannel_send(g_pc, (char*)fb->buf, fb->len);
```

没有调用：

```c
peer_connection_send_video(...)
```

### 3. `CODEC_MJPEG` 尚未实现

文件：`src/peer_connection.h`

```c
CODEC_MJPEG,  // not implemented yet
```

### 4. libpeer 当前视频 RTP 主要实现 H264

文件：`src/sdp.c`

```c
void sdp_append_h264(char* sdp) {
  sdp_append(sdp, "m=video 9 UDP/TLS/RTP/SAVPF 96");
  sdp_append(sdp, "a=rtpmap:96 H264/90000");
}
```

文件：`src/rtp.c` 中也有 H264 RTP packetization。

## 为什么 ESP32-CAM 用 DataChannel 更容易跑通

OV2640 原生能输出 JPEG，但不能输出 H264/VP8。经典 ESP32 也没有硬件 H264 编码器。

如果要做标准 WebRTC 视频轨，需要解决：

- 选择浏览器支持的 codec。
- 在 ESP32 端得到对应 codec 的编码帧。
- 实现 SDP 协商。
- 实现 RTP packetization。
- 实现 SRTP、RTCP、NACK/PLI、时间戳和 pacing。
- 处理浏览器端媒体解码。

对于 ESP32-CAM，直接把 OV2640 输出的 JPEG 通过 DataChannel 发给网页，是更容易演示成功的方案。

## 优点和缺点

优点：

- 不需要 H264 编码器。
- 不需要浏览器把它当标准 video track 解码。
- 实现简单，适合 ESP32-CAM 资源限制。
- 可以直接利用 OV2640 JPEG 输出。

缺点：

- 不是标准 `<video>` WebRTC 媒体轨。
- 没有标准 RTP/RTCP 的媒体拥塞控制能力。
- DataChannel/SCTP 上承载连续大 JPEG 帧，容易积压。
- 长时间运行可能出现 `Failed to sendto: Not enough space`。
- 延迟和流畅度受 JS 渲染、DataChannel buffer、WiFi 状态影响。

## 与当前问题的关系

`Failed to sendto: Not enough space` 的一个根本原因就是：JPEG 帧通过 DataChannel 连续发送，没有标准 RTP 视频流的 pacing 和拥塞控制能力。当前通过降低 FPS 和 JPEG 体积进行缓解，详见 `10-sendto-not-enough-space.md`。
