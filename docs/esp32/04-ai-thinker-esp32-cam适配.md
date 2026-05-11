# 04 AI-Thinker ESP32-CAM 适配

本文档记录当前对 ESP32-CAM AI-Thinker 的适配内容。

## Kconfig 适配

文件：`examples/esp32/main/Kconfig.projbuild`

已增加 camera model：

```text
config ESP32_AI_THINKER_CAM
    bool "ESP32-CAM AI-Thinker"
```

并将默认 camera model 设置为：

```text
default ESP32_AI_THINKER_CAM
```

## OV2640 引脚映射

文件：`examples/esp32/main/camera.c`

AI-Thinker 引脚定义：

```c
#define CAM_PIN_PWDN 32
#define CAM_PIN_RESET -1
#define CAM_PIN_XCLK 0
#define CAM_PIN_SIOD 26
#define CAM_PIN_SIOC 27
#define CAM_PIN_D7 35
#define CAM_PIN_D6 34
#define CAM_PIN_D5 39
#define CAM_PIN_D4 36
#define CAM_PIN_D3 21
#define CAM_PIN_D2 19
#define CAM_PIN_D1 18
#define CAM_PIN_D0 5
#define CAM_PIN_VSYNC 25
#define CAM_PIN_HREF 23
#define CAM_PIN_PCLK 22
```

含义：

| 信号 | GPIO | 说明 |
|---|---:|---|
| `PWDN` | 32 | 摄像头电源控制 |
| `RESET` | -1 | 不使用独立 reset 引脚 |
| `XCLK` | 0 | ESP32 输出给 OV2640 的外部时钟 |
| `SIOD` | 26 | SCCB/I2C 数据线 |
| `SIOC` | 27 | SCCB/I2C 时钟线 |
| `D0~D7` | 5/18/19/21/36/39/34/35 | DVP 8-bit 数据线 |
| `VSYNC` | 25 | 帧同步 |
| `HREF` | 23 | 行有效 |
| `PCLK` | 22 | 像素时钟 |

## 摄像头参数

当前 AI-Thinker 默认参数：

```c
#define CAMERA_FRAME_SIZE FRAMESIZE_QVGA
#define CAMERA_JPEG_QUALITY 15
#define CAMERA_FB_COUNT 1
#define CAMERA_TARGET_FPS 10
```

含义：

- `FRAMESIZE_QVGA`：分辨率 `320x240`。
- `CAMERA_JPEG_QUALITY 15`：JPEG 压缩质量。esp32-camera 中数字越大，画质越低，帧越小。
- `CAMERA_FB_COUNT 1`：只使用 1 个 frame buffer，降低 PSRAM 压力。
- `CAMERA_TARGET_FPS 10`：应用层目标发送 10 FPS，降低 WiFi/DataChannel 发送压力。

其他板卡仍保持：

```c
#define CAMERA_FRAME_SIZE FRAMESIZE_VGA
#define CAMERA_JPEG_QUALITY 10
#define CAMERA_FB_COUNT 2
#define CAMERA_TARGET_FPS 20
```

## 初始化成功日志

AI-Thinker 适配成功后，日志中应该看到：

```text
sccb: pin_sda 26 pin_scl 27
camera: Camera PID=0x26 VER=0x42
camera: Detected OV2640 camera
camera: Detected camera at address=0x30
cam_hal: cam config ok
```

如果引脚错误，常见现象是：

- 检测不到 camera。
- `Camera Init Failed`。
- SCCB/I2C 无法读到 OV2640 PID。
- 画面黑屏或持续 `NO-SOI`。

## 当前适配策略

AI-Thinker 2MB PSRAM 板卡资源有限，所以当前适配优先保证稳定跑通：

- 不追求高分辨率。
- 不追求高 FPS。
- 不启用双 frame buffer。
- 使用 JPEG over DataChannel 作为演示路径。

如果后续追求画质，可逐步尝试：

1. `CAMERA_JPEG_QUALITY 12`。
2. `CAMERA_TARGET_FPS 12` 或 `15`。
3. `FRAMESIZE_VGA`。

每次只改一个变量，并长时间观察是否出现卡顿、`NO-SOI` 或 `Failed to sendto`。
