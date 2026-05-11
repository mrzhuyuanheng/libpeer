# 02 分平台快速上手指南

本文档帮助你在 5 分钟内跑通 libpeer 的第一个 WebRTC 连接。共覆盖四个平台：

| 平台 | 传输内容 | 难度 |
|---:|---|---|
| Generic (Linux/Mac) | H.264 视频 + G.711 音频（从测试文件读取） | 最简单，推荐首次体验 |
| ESP32 | JPEG 摄像头帧，通过 DataChannel 发送 | 需要 ESP-IDF 工具链 |
| Pico W (RP2040) | DataChannel ping/pong + I2S 音频 | 需要 pico-sdk + FreeRTOS |
| Raspberry Pi | Camera H.264 视频 + 双向 G.711 音频 (GStreamer) | 需要树莓派硬件 + 外设 |

---

## 通用前提

所有平台都需要以下工具（至少其一）：

- **git** -- 拉取代码和子模块
- **cmake** (>= 3.16) -- 构建系统
- **一个现代浏览器** -- 用于打开测试网页

> **关键概念 -- 信令 (Signaling)**
>
> 所有平台都通过同一个测试网页获取信令 URL：
>
> 1. 浏览器打开 <https://sepfy.github.io/libpeer>
> 2. 网页会自动生成一个基于 MQTT 的信令 URL，形如 `mqtt://broker.emqx.io/...`
> 3. 复制这个 URL，传给设备端程序
> 4. 在设备端程序启动后，回到网页点击 **Connect**
>
> 信令 URL 是一次性的，每次重新连接都需要刷新网页获取新的 URL。

---

## 平台一：Generic (Linux/Mac)

这是最简单的入门方式，不需要任何硬件，在任意 Linux 或 Mac 上即可运行。程序会从本地文件读取 H.264 视频和 G.711 A-law 音频并推送到浏览器。

### 1.1 安装依赖

**Ubuntu/Debian:**

```bash
sudo apt -y install git cmake build-essential
```

**macOS (Homebrew):**

```bash
brew install git cmake
```

### 1.2 拉取代码

```bash
git clone --recursive https://github.com/sepfy/libpeer
cd libpeer
```

> **`--recursive` 非常重要！** libpeer 依赖多个 git 子模块（libsrtp、mbedtls、usrsctp、cJSON 等）。如果忘了加 `--recursive`，后面编译会报各种头文件找不到的错误。补救方法见文末常见问题。

### 1.3 编译

```bash
cmake -S . -B build
cmake --build build
```

编译成功后，可执行文件位于 `build/examples/generic/sample`。

### 1.4 下载测试媒体文件

```bash
cd build/examples/generic
wget http://www.live555.com/liveMedia/public/264/test.264
wget https://mauvecloud.net/sounds/alaw08m.wav
```

> 注意：`sample` 程序在运行时会在当前目录查找 `test.264` 和 `alaw08m.wav`，所以必须在可执行文件所在目录下载这两个文件，或者在放置了这两个文件的目录下运行程序。

### 1.5 获取信令 URL 并运行

1. 打开浏览器��访问 <https://sepfy.github.io/libpeer>
2. 复制页面上显示的 URL
3. 运行程序：

```bash
./sample -u "<复制的URL>"
```

4. 回到浏览器，点击 **Connect** 按钮

### 1.6 你应该看到什么

- 终端输出 `state is changed: PEER_CONNECTION_COMPLETED`，表示 ICE 连接建立成功
- 浏览器中出现视频画面（一段循环播放的 H.264 测试视频）
- 浏览器中可以听到音频（A-law 编码的测试音频）
- 在浏览器的 DataChannel 输入框发送 `ping`，终端会打印 `on message: ... ping, send pong`

### 1.7 退出

在终端按 `Ctrl+C` 终止程序。

---

## 平台二：ESP32

通过 ESP32-CAM 系列开发板的摄像头采集 JPEG 帧，经 DataChannel 发送到浏览器。

### 2.1 支持的开发板

| 开发板 | 说明 |
|---|---|
| ESP32-CAM AI-Thinker | OV2640，最常见的 ESP32 摄像头模块 |
| Freenove ESP32-S3-WROOM | ESP32-S3，带 OV2640 |
| XIAO ESP32S3 Sense | Seeed Studio 出品，体积小巧，支持音频 |
| ESP32-EYE | 乐鑫官方 AI 开发板 |
| M5Camera | M5Stack 出品 |

> 对于只有 2MB PSRAM 的开发板（如 AI-Thinker ESP32-CAM），程序默认使用 QVGA 分辨率和 1 个帧缓冲区以降低内存压力。

### 2.2 安装 ESP-IDF

需要 ESP-IDF **v5.2 或更高版本**。

```bash
git clone -b v5.2.2 https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh
source export.sh
```

> 每次打开新终端都需要重新执行 `source export.sh`，或者将其加入 shell 配置文件。

### 2.3 拉取代码

```bash
git clone https://github.com/sepfy/libpeer
cd libpeer/examples/esp32
```

### 2.4 获取信令 URL 并配置

1. 打开浏览器，访问 <https://sepfy.github.io/libpeer>，复制 URL
2. 运行 `menuconfig`：

```bash
idf.py menuconfig
```

需要配置三个地方：

- **Peer Example Configuration -> Camera model** -- 选择你的开发板型号（默认 ESP32-CAM AI-Thinker）
- **Peer Example Configuration -> Signaling URL** -- 粘贴刚才复制的信令 URL
- **Example Connection Configuration -> WiFi SSID** 和 **WiFi Password** -- 填写你的 WiFi 信息

按 `S` 保存，`Q` 退出。

### 2.5 编译与烧录

```bash
idf.py build
idf.py flash
```

> 如果烧录失败，检查 USB 线是否支持数据传输（有些线只能充电），以及串口权限是否正确。可以用 `idf.py -p /dev/ttyUSB0 flash` 手动指定端口。

### 2.6 查看日志

```bash
idf.py monitor
```

### 2.7 连接测试

回到浏览器 <https://sepfy.github.io/libpeer>，点击 **Connect**。

### 2.8 你应该看到什么

- 串口日志输出 `PeerConnectionState: 4`（即 `PEER_CONNECTION_COMPLETED`）
- 串口日志输出 `Datachannel opened`
- 浏览器中看到摄像头实时画面（JPEG 帧通过 DataChannel 传输）
- 串口日志中可看到剩余内存信息

---

## 平台三：Pico W (RP2040)

在 Raspberry Pi Pico W 上运行 WebRTC，支持 DataChannel 双向通信（ping/pong）和 I2S 音频采集。

### 3.1 硬件需求

- Raspberry Pi Pico W（必须是 W 版本，需要 WiFi）
- （可选）I2S 麦克风模块，用于音频采集

### 3.2 拉取代码

需要分别克隆三个仓库：

```bash
git clone --recursive https://github.com/sepfy/libpeer
git clone --recursive https://github.com/raspberrypi/pico-sdk
git clone --recursive https://github.com/FreeRTOS/FreeRTOS-Kernel
```

### 3.3 打补丁

Pico 平台需要修改 libsrtp 头文件中的类型定义。

编辑 `libpeer/third_party/libsrtp/include/srtp.h`，找到以下行：

```c
srtp_err_status_t srtp_remove_stream(srtp_t session, unsigned int ssrc);
```

将 `unsigned int` 改为 `uint32_t`：

```c
srtp_err_status_t srtp_remove_stream(srtp_t session, uint32_t ssrc);
```

### 3.4 设置环境变量

```bash
export PICO_SDK_PATH=/你的路径/pico-sdk
export FREERTOS_KERNEL_PATH=/你的路径/FreeRTOS-Kernel
export WIFI_SSID="你的WiFi名称"
export WIFI_PASSWORD="你的WiFi密码"
```

> WiFi 凭据会在编译时通过 CMake 的 `$ENV{}` 注入到固件中，不需要运行时配置。

### 3.5 编译

```bash
cd libpeer/examples/pico
mkdir build && cd build
cmake ..
make
```

编译成功后会生成 `pico_peer.uf2` 文件。

### 3.6 烧录

方法一：使用 picotool

```bash
sudo picotool load -f pico_peer.uf2
```

方法二：手动拖拽

1. 按住 Pico W 的 BOOTSEL 按钮，同时插入 USB 线
2. Pico W 会以 U 盘模式出现
3. 将 `pico_peer.uf2` 拖拽到 U 盘中

### 3.7 连接测试

Pico 的 `main.c` 中硬编码了 `client_id` 为 `mypico`，程序启动后会打印：

```
open https://sepfy.github.io/webrtc?deviceId=mypico
```

在浏览器中打开该链接，点击 **Connect**。

### 3.8 你应该看到什么

- Pico 通过 USB 串口输出 `Connected.`（WiFi 连接成功）
- 串口输出 `state = 4`（ICE 连接建立）
- 在浏览器 DataChannel 发送 `ping`，串口输出 `Got ping, send pong`
- 如果接了 I2S 麦克风，浏览器端可以听到音频

---

## 平台四：Raspberry Pi

使用树莓派搭建一个完整的家用摄像头，支持 Camera Module 的 H.264 视频流 + ReSpeaker 麦克风阵列的双向音频通信。通过 GStreamer 管线采集音视频数据。

### 4.1 硬件需求

| 硬件 | 说明 |
|---|---|
| Raspberry Pi 4B | 主板 |
| Camera Module (v2) | CSI 摄像头 |
| ReSpeaker 2-Mics Pi HAT | I2S 双麦克风扩展板 |
| Speaker | 扬声器，接 ReSpeaker 板上的 3.5mm 或喇叭接口 |

### 4.2 安装系统和依赖

推荐使用 **Raspberry Pi OS Lite**（无桌面环境），节省资源。

```bash
sudo apt update
sudo apt install -y git cmake build-essential \
  gstreamer1.0-libcamera \
  gstreamer1.0-alsa \
  gstreamer1.0-tools \
  gstreamer1.0-plugins-bad \
  gstreamer1.0-plugins-ugly \
  gstreamer1.0-plugins-good \
  libgstreamer1.0-dev
```

### 4.3 拉取代码并编译

```bash
git clone --recursive https://github.com/sepfy/libpeer
cd libpeer/examples/raspberrypi
mkdir build && cd build
cmake ..
make
```

> 编译过程中 CMake 会自动拉取并编译 libpeer 主库及其所有依赖（libsrtp、mbedtls、usrsctp、cJSON），这一步可能需要几分钟。

### 4.4 获取信令 URL 并运行

1. 打开浏览器，访问 <https://sepfy.github.io/libpeer>，复制 URL
2. 运行：

```bash
./raspberrypi -u "<复制的URL>"
```

3. 回到浏览器，点击 **Connect**

### 4.5 你应该看到什么

- 终端输出 `state is changed: 4`（ICE 连接建立）
- 浏览器中出现树莓派摄像头的实时 H.264 视频（1280x960 @ 30fps）
- 浏览器中可以听到 ReSpeaker 麦克风采集的声音
- 通过浏览器说话，树莓派连接的扬声器会播放出来（双向音频）
- DataChannel 同样可用：发送 `ping` 收到 `pong`

---

## 常见首次使用问题

### Q1: 编译报错 "fatal: No url found for submodule path"

**原因：** 克隆代码时忘记加 `--recursive`。

**解决：**

```bash
cd libpeer
git submodule update --init --recursive
```

### Q2: 运行 Generic 示例报 "open file test.264 failed"

**原因：** 没有下载测试媒体文件，或者不在正确目录下运行。

**解决：** 确保 `test.264` 和 `alaw08m.wav` 在当前工作目录下。回顾 1.4 节的步骤。

### Q3: 信令 URL 无效 / 连接超时

**原因：** 信令 URL 是一次性的，过期后需要重新获取。

**解决：**

1. 刷新浏览器页面 <https://sepfy.github.io/libpeer>
2. 复制新的 URL
3. 重新启动设备端程序，使用新 URL

### Q4: ESP32 WiFi 连不上

**可能原因：**

- WiFi 名称或密码输入错误 -- 重新 `idf.py menuconfig` 检查
- WiFi 是 5GHz 频段 -- ESP32 只支持 2.4GHz
- 路由器开了 MAC 过滤 -- 暂时关闭过滤测试

### Q5: ESP32 烧录失败

**可能原因：**

- USB 线只支持充电不支持数据传输 -- 换一根线
- 串口被占用 -- 关闭 `idf.py monitor` 或��他串口工具
- 需要手动进入下载模式 -- 按住 BOOT 按钮再按 RST 按钮

### Q6: Pico W 编译报 "PICO_SDK_PATH not set"

**原因：** 环境变量未设置或设置不正确。

**解决：** 确保导出了正确的绝对路径：

```bash
export PICO_SDK_PATH=$(realpath /你的路径/pico-sdk)
export FREERTOS_KERNEL_PATH=$(realpath /你的路径/FreeRTOS-Kernel)
```

### Q7: Raspberry Pi 找不到摄像头

**可能原因：**

- 摄像头排线没插紧 -- 重新插拔 CSI 排线
- 系统没启用摄像头 -- 运行 `sudo raspi-config`，在 Interface Options 中启用 Camera
- 使用了旧版 camera stack -- `gstreamer1.0-libcamera` 需要 libcamera stack，确保系统足够新

### Q8: 浏览器端没有声音

**可能原因：**

- 浏览器自动播放策略限制 -- 先在页面上点击一下，让浏览器允许音频播放
- ReSpeaker 驱动未安装 -- 参考 [ReSpeaker 官方文档](https://wiki.seeedstudio.com/ReSpeaker_2_Mics_Pi_HAT_Raspberry/) 安装驱动
- ALSA 设备名不匹配 -- 用 `arecord -l` 检查设备名，与代码中的 `plughw:seeed2micvoicec,0` 对比
