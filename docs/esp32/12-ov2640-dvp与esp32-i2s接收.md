# 12 OV2640 DVP 与 ESP32 I2S 接收过程

本文档解释 ESP32-CAM 上 OV2640 的 DVP 数据如何被经典 ESP32 通过 I2S 外设接收。

## 先说结论

经典 ESP32 接 OV2640 时，底层实际使用 I2S0 的 LCD/Camera 模式。

这里的 I2S 不是普通音频 I2S，而是把 I2S0 复用成：

```text
并行 camera 采样器 + FIFO + DMA
```

OV2640 的图像数据不是通过 I2C/SCCB 传输，而是通过 DVP 并口传输。

## OV2640 DVP 信号

AI-Thinker 当前引脚：

```c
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

信号含义：

| 信号 | 方向 | 作用 |
|---|---|---|
| `XCLK` | ESP32 -> OV2640 | 给摄像头的外部主时钟，当前 20MHz |
| `SIOD/SIOC` | 双向/输出 | SCCB/I2C，用于配置 OV2640 寄存器 |
| `D0~D7` | OV2640 -> ESP32 | 8-bit 并行数据总线 |
| `PCLK` | OV2640 -> ESP32 | 像素/字节采样时钟 |
| `HREF` | OV2640 -> ESP32 | 行有效信号 |
| `VSYNC` | OV2640 -> ESP32 | 帧同步/帧边界信号 |

## DVP 时序简化图

```text
VSYNC:  ____|---------------- frame ----------------|____

HREF :  ____|--- line 0 ---|____|--- line 1 ---|____|--- line 2 ---|____

PCLK :      _|‾|_|‾|_|‾|_       _|‾|_|‾|_|‾|_       _|‾|_|‾|_|‾|_

D0~D7:       B0  B1  B2          Bn Bn+1 ...         ...
```

理解规则：

- `PCLK` 每跳一次，`D0~D7` 上有一个 8-bit 数据。
- `HREF` 有效时，表示当前是一行有效图像数据。
- `VSYNC` 表示一帧边界。
- 软件不从数据字节里解析 HREF/VSYNC，它们是独立硬件信号。

## ESP32 GPIO Matrix 映射

文件：`examples/esp32/managed_components/espressif__esp32-camera/target/esp32/ll_cam.c`

关键映射：

```c
gpio_matrix_in(config->pin_pclk, I2S0I_WS_IN_IDX, false);
gpio_matrix_in(config->pin_vsync, I2S0I_V_SYNC_IDX, false);
gpio_matrix_in(config->pin_href, I2S0I_H_SYNC_IDX, false);

gpio_matrix_in(data_pins[i], I2S0I_DATA_IN0_IDX + i, false);
gpio_matrix_in(0x38, I2S0I_H_ENABLE_IDX, false);
```

含义：

| OV2640 信号 | ESP32 I2S Camera 输入 |
|---|---|
| `PCLK` | `I2S0I_WS_IN_IDX` |
| `VSYNC` | `I2S0I_V_SYNC_IDX` |
| `HREF` | `I2S0I_H_SYNC_IDX` |
| `D0~D7` | `I2S0I_DATA_IN0_IDX + i` |
| 常量 1 | `I2S0I_H_ENABLE_IDX` |

`0x38` 是 ESP32 GPIO Matrix 的常量 1 输入，即 `GPIO_MATRIX_CONST_ONE_INPUT`。

## 为什么 PCLK 接到 I2S 的 WS

普通音频 I2S 里 `WS` 是左右声道选择；但 ESP32 的 LCD/Camera 模式复用了 I2S 外设内部信号名。在 camera mode 下，`WS_IN` 被用作 camera 的采样节拍输入，也就是 PCLK。

因此这里不能按普通音频 I2S 的语义理解 `WS`。

## I2S Camera 模式配置

文件：`examples/esp32/managed_components/espressif__esp32-camera/target/esp32/ll_cam.c`

关键配置：

```c
I2S0.conf.rx_slave_mod = 1;
I2S0.conf2.lcd_en = 1;
I2S0.conf2.camera_en = 1;
I2S0.fifo_conf.dscr_en = 1;
I2S0.fifo_conf.rx_fifo_mod = sampling_mode;
```

含义：

- `rx_slave_mod = 1`：接收时钟由外部 camera/PCLK 驱动。
- `lcd_en = 1`、`camera_en = 1`：启用 LCD/Camera 模式。
- `dscr_en = 1`：启用 DMA descriptor。
- `rx_fifo_mod`：选择采样模式。

## 数据如何进入内存

简化流程：

```text
OV2640 D0~D7 + PCLK/HREF/VSYNC
  -> GPIO Matrix
  -> I2S0 camera slave RX
  -> I2S RX FIFO
  -> DMA descriptor 链
  -> DMA buffer
  -> cam_task 组帧
  -> frame_buffer_queue
  -> esp_camera_fb_get()
```

应用层调用：

```c
camera_fb_t* fb = esp_camera_fb_get();
```

拿到的 `fb->buf` 就是完整 JPEG 帧数据。

## VSYNC 如何被使用

驱动给 VSYNC 单独配置了 GPIO 中断：

```c
gpio_isr_handler_add(config->pin_vsync, ll_cam_vsync_isr, cam);
```

VSYNC ISR 中发送事件：

```c
ll_cam_send_event(cam, CAM_VSYNC_EVENT, &HPTaskAwoken);
```

HAL 状态机中：

```text
CAM_STATE_IDLE:
  收到 CAM_VSYNC_EVENT -> 开始一帧

CAM_STATE_READ_BUF:
  收到 CAM_IN_SUC_EOF_EVENT -> 接收一段 DMA 数据
  收到 CAM_VSYNC_EVENT -> 当前帧结束，停止 I2S，投递 frame buffer
```

对应文件：`examples/esp32/managed_components/espressif__esp32-camera/driver/cam_hal.c`

## HREF 如何被使用

HREF 没有像 VSYNC 一样频繁进中断，而是直接接到 I2S camera 硬件同步输入：

```c
gpio_matrix_in(config->pin_href, I2S0I_H_SYNC_IDX, false);
```

它主要作为硬件行有效门控：

```text
HREF 无效：不采当前 D0~D7
HREF 有效：PCLK 到来时采样 D0~D7
```

这样避免每行都让 CPU 处理中断。

## JPEG 模式下收到的是什么

当前配置：

```c
.pixel_format = PIXFORMAT_JPEG
```

OV2640 内部完成 JPEG 压缩，DVP 输出的是 JPEG 字节流：

```text
FF D8 ... JPEG payload ... FF D9
```

驱动会检查 JPEG 起始标记 `FF D8`。如果偶发看到：

```text
cam_hal: NO-SOI - JPEG start marker missing
```

表示某次帧开头没有对齐到 JPEG SOI，偶发一般非致命；持续出现则需要检查时序、帧率、buffer 或引脚。

## 为什么 DMA 后还要 filter

ESP32 I2S camera mode 进入 DMA 的数据不一定是连续纯净字节。驱动中定义了 sampling mode，例如 JPEG 模式使用：

```c
sampling_mode = SM_0A00_0B00;
dma_filter = ll_cam_dma_filter_jpeg;
```

注释说明类似：

```text
camera sends byte sequence: s1, s2, s3, s4, ...
fifo receives: 00 s1 00 00, 00 s2 00 00, ...
```

`ll_cam_dma_filter_jpeg()` 会从 DMA item 中提取真正的 JPEG 字节，形成连续的 `fb->buf`。

## 一句话总结

经典 ESP32 用 I2S0 的 Camera Slave RX 模式接 OV2640：`PCLK` 做采样节拍，`HREF` 做行有效门控，`VSYNC` 做帧边界，`D0~D7` 是并行数据；I2S FIFO 和 DMA 负责高速搬运，软件只处理 VSYNC 帧事件和 DMA 分块事件。
