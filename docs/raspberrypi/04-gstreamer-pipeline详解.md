# 04 GStreamer Pipeline 详解

本文详细解读 Raspberry Pi 示例中的三条 GStreamer pipeline 的每一个环节。

## 1. 摄像头视频 Pipeline

```
libcamerasrc
  ! video/x-raw, format=(string)NV12, width=(int)1280, height=(int)960,
    framerate=(fraction)30/1, interlace-mode=(string)progressive,
    colorimetry=(string)bt709
  ! v4l2h264enc capture-io-mode=4 output-io-mode=4
  ! video/x-h264, stream-format=(string)byte-stream, level=(string)4,
    alighnment=(string)au
  ! h264parse config-interval=-1
  ! appsink name=camera-sink
```

### 逐段解释

| 元素 | 作用 |
|---|---|
| `libcamerasrc` | 通过 libcamera 框架采集 CSI 摄像头。替代了旧的 `raspicam`/`v4l2src` |
| `video/x-raw, NV12` | 原始视频格式，NV12 是 YUV 4:2:0 半平面格式 |
| `1280x960@30fps` | 分辨率和帧率。4:3 比例，近似 720p |
| `v4l2h264enc` | Video4Linux2 硬件 H264 编码器，利用 RPi GPU 的 VideoCore |
| `capture-io-mode=4` | DMA buffer 模式（4=DMABUF），零拷贝传输 |
| `output-io-mode=4` | 输出也用 DMABUF 模式 |
| `byte-stream` | H264 输出格式为 Annex B byte-stream（带起始码 0x00000001） |
| `level=4` | H264 Level 4.0，支持到 1080p@30fps |
| `h264parse` | H264 流解析器，确保 NAL 单元边界正确 |
| `config-interval=-1` | 每个 IDR 帧前插入 SPS/PPS。WebRTC 需要这个，因为接收端可能随时加入 |
| `appsink` | GStreamer 的"应用接收器"，将编码帧传给应用程序 |

### 修改分辨率/帧率

如需调整，修改 `main.c` 中的 `CAMERA_PIPELINE` 常量：

```c
// 降到 640x480@15fps 以减少带宽
"... width=(int)640, height=(int)480, framerate=(fraction)15/1 ..."
```

### 数据流

```
Camera sensor → libcamera → NV12 raw frame
  → VideoCore H264 encoder (GPU 硬件编码)
  → H264 NAL units (byte-stream)
  → h264parse (插入 SPS/PPS)
  → appsink → on_video_data() 回调
  → peer_connection_send_video()
  → RTP 封装 → SRTP 加密 → UDP → 网络
```

## 2. 麦克风音频 Pipeline

```
alsasrc latency-time=20000 device=plughw:seeed2micvoicec,0
  ! audio/x-raw, format=S16LE, rate=8000, channels=1
  ! alawenc
  ! appsink name=mic-sink
```

### 逐段解释

| 元素 | 作用 |
|---|---|
| `alsasrc` | ALSA 音频采集源 |
| `latency-time=20000` | 20ms 缓冲延迟（20000 微秒），与 libpeer 的 `CONFIG_AUDIO_DURATION=20` 匹配 |
| `plughw:seeed2micvoicec,0` | ReSpeaker 2-Mics Pi HAT 的 ALSA 设备 |
| `S16LE, 8000Hz, 1ch` | 16-bit 小端、8000Hz 采样率、单声道 |
| `alawenc` | G.711 A-law 编码器（8-bit，64kbps） |
| `appsink` | 输出给应用程序 |

### 数据流

```
麦克风 → I2S → ALSA driver → alsasrc
  → PCM S16LE 8000Hz mono (128 kbps)
  → G.711 A-law 编码 (64 kbps)
  → appsink → on_audio_data() 回调
  → peer_connection_send_audio()
  → RTP 封装 → SRTP 加密 → UDP → 网络
```

### 为什么用 G.711 不用 Opus

libpeer 当前标记 OPUS 为 `not implemented yet`。G.711 A-law 虽然压缩率低（64kbps），但：
- 编解码计算量极低
- 延迟极低（无需帧缓冲）
- 对嵌入式设备友好

## 3. 扬声器音频 Pipeline

```
appsrc name=spk-src format=time
  ! alawdec
  ! audio/x-raw, format=S16LE, rate=8000, channels=1
  ! alsasink sync=false device=plughw:seeed2micvoicec,0
```

### 逐段解释

| 元素 | 作用 |
|---|---|
| `appsrc` | 应用程序推入数据的源（libpeer 收到的远端音频） |
| `format=time` | 数据以时间戳方式推入 |
| `alawdec` | G.711 A-law 解码器 |
| `S16LE, 8000Hz, 1ch` | 解码后的 PCM ���式 |
| `alsasink` | ALSA 音频输出 |
| `sync=false` | 不做时间同步，直接播放。减少延迟 |

### 数据流

```
浏览器音频 → WebRTC → UDP → SRTP 解密 → RTP 拆包
  → libpeer onaudiotrack 回调
  → GStreamer appsrc 推入
  → G.711 A-law 解码
  → PCM S16LE 8000Hz mono
  → ALSA driver → 扬声器
```

### `sync=false` 的意义

设为 `false` 表示不按 PTS（展示时间戳）同步播放，而是数据到了就立刻播放。对于实时通话，这样做延迟更低。设为 `true` 会导致额外的缓冲延迟。

## 调试 GStreamer

### 查看 pipeline 状态

```bash
# 启用 GStreamer 调试日志
GST_DEBUG=3 ./raspberrypi -u <URL>

# 更详细
GST_DEBUG=5 ./raspberrypi -u <URL>
```

### 独立测试某条 pipeline

```bash
# 测试摄像头
gst-launch-1.0 libcamerasrc ! video/x-raw,width=1280,height=960,framerate=30/1 ! v4l2h264enc ! fakesink

# 测试麦克风
gst-launch-1.0 alsasrc device=plughw:seeed2micvoicec,0 ! audio/x-raw,format=S16LE,rate=8000,channels=1 ! fakesink

# 测试扬声器
gst-launch-1.0 audiotestsrc ! audio/x-raw,format=S16LE,rate=8000,channels=1 ! alsasink device=plughw:seeed2micvoicec,0
```
