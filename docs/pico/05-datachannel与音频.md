# 05 DataChannel 与音频

## DataChannel

### 当前能力

Pico W 示例支持 DataChannel 双向文本通信。在 `PeerConfiguration` 中配置：

```c
PeerConfiguration config = {
    .datachannel = DATA_CHANNEL_STRING,
    // ...
};
```

### 收发流程

**接收消息**：通过 `ondatachannel` 回调中的 `onmessage`：

```c
static void onmessage(char* msg, size_t len, void* userdata, uint16_t sid) {
    if (strncmp(msg, "ping", 4) == 0) {
        peer_connection_datachannel_send(g_pc, "pong", 4);
    }
}
```

**发送消息**：使用 `peer_connection_datachannel_send()`。

### 限制

- `CONFIG_DATA_BUFFER_SIZE = 512`，单条消息不要超过这个大小
- 使用内置 SCTP（非 usrsctp），功能集有限
- SCTP_MTU = 1200，超过此大小的消息会被分片
- 适合发送控制指令、传感器数据等短消息
- **不适合**传输图片、文件等大块数据（与 ESP32-CAM 的 JPEG over DataChannel 不同）

## I2S 音频

### 硬件连接

Pico 示例使用 PIO（可编程 I/O）实现 I2S 接口，连接外部 I2S 麦克风。I2S 配置在 `rp2040_i2s_example/i2s.c` 中。

### 音频参数

| 参数 | 值 |
|---|---|
| 采样率 | 8000 Hz |
| 位深 | 32-bit I2S → 16-bit PCM → 8-bit G.711 A-law |
| 声道 | 单声道（从立体声 I2S 取一个通道） |
| 编码 | G.711 A-law (CODEC_PCMA) |
| 帧大小 | AUDIO_BUFFER_FRAMES 个采样点 |
| 比特率 | 64 kbps (8000 × 8 bit) |

### 数据流

```
I2S 麦克风 (32-bit 立体声)
  → DMA 传输到 input_buffer
  → DMA 中断 dma_i2s_in_handler()
    → 取右声道，截断为 16-bit PCM
    → G.711 A-law 编码（pcm-g711 库）
    → peer_connection_send_audio(g_pc, alaw, AUDIO_BUFFER_FRAMES)
    → RTP → SRTP → UDP → WiFi → 浏览器
```

### 中断中发送音频

注意：`peer_connection_send_audio()` 是在 DMA 中断上下文中被调用的：

```c
static void dma_i2s_in_handler(void) {
    // ... 编码处理 ...
    if (eState == PEER_CONNECTION_COMPLETED) {
        peer_connection_send_audio(g_pc, alaw, AUDIO_BUFFER_FRAMES);
    }
    dma_hw->ints0 = 1u << i2s.dma_ch_in_data;
}
```

这意味着音频发送必须是非阻塞的、快速完成的。如果 `peer_connection_send_audio` 内部有阻塞操作（如 socket send 阻塞），可能导致音频采集丢帧。

### 音频速率监控

代码中有内置的比特率监控：

```
AUDIO_BUFFER_FRAMES: 160, bps: 64000
```

如果 bps 明显偏离 64000，说明音频采集或发送有异常。

### 没有音频接收

当前 Pico 示例**只发送音频，不接收**。`PeerConfiguration` 中没有设置 `onaudiotrack` 回调。如果需要双向音频，需要：

1. 添加 `onaudiotrack` 回调
2. 实现 G.711 解码
3. 配置 I2S 输出或 PWM 音频输出
