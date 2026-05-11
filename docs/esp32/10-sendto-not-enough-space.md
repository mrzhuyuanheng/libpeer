# 10 `Failed to sendto: Not enough space` 问题

本文档记录 ESP32-CAM 长时间运行后出现的：

```text
ERROR socket.c 128 Failed to sendto: Not enough space
```

## 现象

运行一段时间后，日志中大量出现：

```text
ERROR   /home/yhzhu/esp/libpeer/src/socket.c    128     Failed to sendto: Not enough space
```

但同时还能看到：

```text
Datachannel message: ping
Camera FPS=15.xx
```

说明连接没有立即断开，但 UDP 发送路径出现拥塞。

## 报错来源

文件：`src/socket.c`

```c
if ((ret = sendto(udp_socket->fd, buf, len, 0, sa, sock_len)) < 0) {
  LOGE("Failed to sendto: %s", strerror(errno));
  return -1;
}
```

`Not enough space` 通常表示底层 lwIP/UDP 发送缓冲、pbuf 或相关队列暂时不足。

## 根因分析

当前 camera 数据路径是：

```text
OV2640 JPEG
  -> DataChannel/SCTP
  -> DTLS
  -> UDP sendto
  -> WiFi
```

问题点：

- JPEG 帧是连续大块二进制数据。
- DataChannel/SCTP/DTLS 会把一帧拆成多个 UDP packet。
- WiFi 短时间抖动或浏览器处理慢时，发送侧队列会积压。
- 当前不是标准 RTP 视频轨，没有成熟的媒体 pacing/拥塞控制。
- 旧代码没有检查 `peer_connection_datachannel_send()` 返回值，失败时仍继续高频发送。

## 当前已做的缓解

文件：`examples/esp32/main/camera.c`

AI-Thinker 默认发送压力降低：

```c
#define CAMERA_FRAME_SIZE FRAMESIZE_QVGA
#define CAMERA_JPEG_QUALITY 15
#define CAMERA_FB_COUNT 1
#define CAMERA_TARGET_FPS 10
```

含义：

- QVGA：降低单帧尺寸。
- JPEG quality 15：降低 JPEG 体积。
- 单 frame buffer：降低内存压力。
- 10 FPS：降低单位时间发送量。

同时，现在会检查发送返回值：

```c
int send_ret = peer_connection_datachannel_send(g_pc, (char*)fb->buf, fb->len);
if (send_ret < 0 && (++send_failures % CAMERA_SEND_FAIL_LOG_INTERVAL) == 1) {
  ESP_LOGW(TAG, "DataChannel send congested, dropping JPEG frame. failures=%d, frame_size=%zu", send_failures, fb->len);
}
```

失败时当前帧会被视为丢帧，不做重发。

## 为什么丢帧是合理的

摄像头画面是实时数据。网络拥塞时：

- 重发旧帧会增加延迟。
- 旧帧即使送到，用户也不关心。
- 最合理策略是丢掉旧帧，尽快发送新帧。

所以当前修复不是保证每帧必达，而是让系统在拥塞时继续向前跑。

## 期望变化

重新烧录后：

- `Camera FPS` 应从原来的 15~16 降到接近 10。
- `Failed to sendto: Not enough space` 应明显减少或消失。
- 如果仍出现，应该变成偶发，而不是持续刷屏。

## 如果仍然频繁出现

按顺序尝试：

1. 降帧率：`CAMERA_TARGET_FPS 10 -> 8`。
2. 降码率：`CAMERA_JPEG_QUALITY 15 -> 18`。
3. 保持 QVGA，不要改 VGA。
4. 确认 WiFi 信号强度，尽量靠近路由器。
5. 避免使用拥挤的公共 MQTT id。
6. 再考虑调大 lwIP/WiFi buffer，但这会增加内存占用，不是 2MB PSRAM 板卡的首选。

## 判断是否严重

### 可接受

```text
偶发几行 sendto not enough space
画面仍继续
ping 仍继续
FPS 仍继续
```

### 需要继续处理

```text
持续刷屏
画面卡住或延迟越来越大
DataChannel 断开
PeerConnectionState 变为 failed/disconnected
设备重启
```
