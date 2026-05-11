# 11 ESP32 示例如何套用 libpeer

本文档把 `examples/esp32` 和 libpeer 核心流程对应起来。

## ESP32 示例入口

文件：`examples/esp32/main/app_main.c`

主要流程：

```text
app_main()
  -> 初始化 ESP-IDF 网络
  -> example_connect() 连接 WiFi
  -> peer_init()
  -> camera_init()
  -> peer_connection_create()
  -> 注册回调
  -> peer_signaling_connect()
  -> 创建 camera_task
  -> 创建 peer_connection_task
  -> 主循环 peer_signaling_loop()
```

## WiFi 是 libpeer 的底层前提

libpeer 自己不负责连 WiFi。ESP32 示例先调用：

```c
example_connect();
```

连接成功后，lwIP socket 才能工作。后续 libpeer 的 TCP/UDP 都依赖 ESP-IDF/lwIP。

## signaling loop 和 peer connection loop

ESP32 示例里有两个循环：

### 主循环

```c
while (1) {
  peer_signaling_loop();
  vTaskDelay(pdMS_TO_TICKS(10));
}
```

作用：处理 MQTT signaling 消息。

### peer connection task

```c
for (;;) {
  peer_connection_loop(g_pc);
  vTaskDelay(pdMS_TO_TICKS(1));
}
```

作用：处理 ICE、DTLS、SCTP、RTP/RTCP 等 WebRTC 数据通路。

这两个 loop 都必须持续运行。

## 摄像头任务如何发送画面

文件：`examples/esp32/main/camera.c`

当前 ESP32-CAM 路径：

```text
esp_camera_fb_get()
  -> 拿到 OV2640 JPEG buffer
  -> peer_connection_datachannel_send()
  -> DataChannel 发给浏览器
```

这说明 ESP32-CAM 示例没有使用标准 `peer_connection_send_video()`，而是使用 DataChannel 传 JPEG。

## 音频任务为什么 AI-Thinker 没有启用

文件：`examples/esp32/main/audio.c`

音频任务只在：

```c
CONFIG_ESP32S3_XIAO_SENSE
```

下启用。AI-Thinker ESP32-CAM 没有板载麦克风，也没有启动 `audio_task()`。

## ESP32 示例和 generic 示例的区别

### `examples/generic`

更接近标准媒体流示例：

- 可以读取 H264 文件并调用 `peer_connection_send_video()`。
- 可以读取音频并调用 `peer_connection_send_audio()`。
- 使用 RTP/SRTP 媒体路径。

### `examples/esp32`

更贴近 ESP32-CAM 实际硬件：

- OV2640 输出 JPEG。
- 使用 DataChannel 发 JPEG。
- 不走标准 H264 RTP 视频轨。
- AI-Thinker 当前没有音频。

## ESP32 运行成功时发生了什么

当你看到：

```text
MQTT_Connect succeeded.
MQTT Subscribe succeeded.
PeerConnectionState: 4
Datachannel opened
Datachannel message: ping
Camera FPS=...
```

表示：

```text
WiFi 已连接
MQTTS signaling 已连接
SDP offer/answer 已交换
ICE UDP 通路已打通
DTLS/SCTP 已建立
DataChannel 已可收发
camera_task 正在发 JPEG 帧
```

## ESP32 上几个容易踩坑的点

### main task stack

MQTTS/HTTPS TLS handshake 会消耗栈，当前已把：

```text
CONFIG_ESP_MAIN_TASK_STACK_SIZE=12288
```

写入 `examples/esp32/sdkconfig.defaults`。

### sendto not enough space

连续发 JPEG 大帧可能打满 UDP/lwIP 发送缓冲。当前 AI-Thinker 已降到 QVGA、10 FPS、JPEG quality 15，并检查发送失败。

### PSRAM/Flash

当前 2MB PSRAM + 4MB Flash 可以跑，但需要保守 camera 参数。

### MQTT URL

`https://libpeer.com/public/test` 曾返回 404。推荐使用测试网页生成的：

```text
mqtts://broker.emqx.io/public/<id>
```
