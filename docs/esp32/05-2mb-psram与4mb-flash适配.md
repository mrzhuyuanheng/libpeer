# 05 2MB PSRAM 与 4MB Flash 适配

本文档说明 ESP32-CAM AI-Thinker 上 2MB PSRAM + 4MB Flash 是否可用于当前 `examples/esp32` 示例。

## 结论

可以使用，但需要保守配置。

当前已按该硬件约束做了适配：

- Flash size：4MB。
- App 分区：2MB。
- PSRAM：启用，运行时检测到 2MB。
- Camera：QVGA、JPEG、单 frame buffer。
- 发送帧率：AI-Thinker 默认 10 FPS。

## Flash 适配

文件：`examples/esp32/sdkconfig.defaults`

```text
CONFIG_ESPTOOLPY_FLASHSIZE_4MB=y
CONFIG_PARTITION_TABLE_CUSTOM=y
```

文件：`examples/esp32/partitions.csv`

```csv
# Name,   Type, SubType, Offset,  Size, Flags
nvs,      data, nvs,     0x9000,  0x6000,
phy_init, data, phy,     0xf000,  0x1000,
factory,  app,  factory, 0x10000, 2M,
```

启动日志确认 Flash：

```text
SPI Flash Size : 4MB
```

最近一次构建大小：

```text
esp32-peer.bin binary size 0x116050 bytes
Smallest app partition is 0x200000 bytes
0xe9fb0 bytes (46%) free
```

说明当前固件能放进 2MB app 分区。

## PSRAM 适配

文件：`examples/esp32/sdkconfig.defaults`

```text
CONFIG_SPIRAM=y
CONFIG_MBEDTLS_EXTERNAL_MEM_ALLOC=y
```

启动日志确认 PSRAM：

```text
esp_psram: Found 2MB PSRAM device
esp_psram: Speed: 40MHz
esp_psram: SPI SRAM memory test OK
esp_psram: Adding pool of 2048K of PSRAM memory to heap allocator
```

运行中空闲内存曾观察到：

```text
[APP] Free memory: 2293732 bytes
[APP] Free memory: 2122340 bytes
```

这说明 PSRAM 已加入 heap，并且 camera/WebRTC 启动后仍有可用内存。

## 为什么不能直接上 VGA/高帧率

2MB PSRAM 可以跑，但余量不算大。当前示例还包含：

- WiFi 栈。
- MQTT/TLS 或 HTTPS/TLS signaling。
- mbedTLS DTLS。
- SCTP DataChannel。
- esp32-camera DMA buffer 和 JPEG frame buffer。
- libpeer 的 ICE/STUN/WebRTC 状态机。

如果把摄像头改到 VGA、高 JPEG 质量或双 buffer，可能增加：

- 单帧 JPEG 体积。
- PSRAM 占用。
- 内部 DMA buffer 压力。
- UDP/lwIP 发送队列压力。
- 串口中 `Failed to sendto: Not enough space` 的概率。

## 当前推荐配置

AI-Thinker 路径当前推荐：

```c
#define CAMERA_FRAME_SIZE FRAMESIZE_QVGA   // 320x240
#define CAMERA_JPEG_QUALITY 15             // 较小 JPEG 体积
#define CAMERA_FB_COUNT 1                  // 单帧缓冲
#define CAMERA_TARGET_FPS 10               // 降低发送压力
```

## 可调优方向

如果画面稳定但想提高清晰度，可以按顺序尝试：

1. JPEG quality `15 -> 12`：画质提升，码率增加。
2. FPS `10 -> 12`：流畅度提升，发送压力增加。
3. `QVGA -> VGA`：清晰度明显提升，但最容易触发发送拥塞。

如果出现发送拥塞或卡顿，反向调整：

1. FPS `10 -> 8`。
2. JPEG quality `15 -> 18`。
3. 保持 QVGA，不启用双 buffer。
