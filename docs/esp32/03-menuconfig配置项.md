# 03 ESP32 menuconfig 配置项

`examples/esp32` 通过 ESP-IDF `menuconfig` 配置 WiFi、Signaling URL、Camera model 等选项。

## 打开 menuconfig

```bash
cd /home/yhzhu/esp/libpeer/examples/esp32
source /home/yhzhu/esp/esp-idf/export.sh
idf.py menuconfig
```

保存退出后重新编译烧录：

```bash
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```

## WiFi 配置

入口通常来自 ESP-IDF 示例组件 `protocol_examples_common`：

```text
Example Connection Configuration
  -> WiFi SSID
  -> WiFi Password
```

你的运行日志中 WiFi 成功连接到：

```text
Xiaomi_listenai_2.4G
IP: 192.168.32.178
```

成功标志：

```text
example_common: Connected to example_netif_sta
example_common: - IPv4 address: 192.168.32.178
```

## Camera model

入口：

```text
Peer Example Configuration
  -> Camera model
```

当前已经添加并默认选择：

```text
ESP32-CAM AI-Thinker
```

对应 Kconfig：`examples/esp32/main/Kconfig.projbuild`

```text
choice ESP32_CAMERA_MODEL
    default ESP32_AI_THINKER_CAM
    config ESP32_AI_THINKER_CAM
        bool "ESP32-CAM AI-Thinker"
```

## Signaling URL

入口：

```text
Peer Example Configuration
  -> Signaling URL
```

当前 Kconfig 默认值还是：

```text
https://libpeer.com/public/test
```

但该地址在实际运行中返回过 `404 Not Found`。推荐使用网页生成的 MQTT URL，例如：

```text
mqtts://broker.emqx.io/public/spotted-happy-tiger
```

设备启动后会打印当前配置：

```text
============= Configuration =============
 URL   : mqtts://broker.emqx.io/public/spotted-happy-tiger
 Token :
=========================================
```

浏览器网页要使用同一个 id，例如 `spotted-happy-tiger`。

## Flash size

当前 `sdkconfig.defaults` 中配置：

```text
CONFIG_ESPTOOLPY_FLASHSIZE_4MB=y
```

menuconfig 入口：

```text
Serial flasher config
  -> Flash size
  -> 4 MB
```

启动日志中确认：

```text
SPI Flash Size : 4MB
```

## PSRAM

当前 `sdkconfig.defaults` 中配置：

```text
CONFIG_SPIRAM=y
```

menuconfig 入口大致为：

```text
Component config
  -> ESP PSRAM
  -> Support for external, SPI-connected RAM
```

启动日志中确认：

```text
esp_psram: Found 2MB PSRAM device
esp_psram: SPI SRAM memory test OK
```

## main task stack

当前 `sdkconfig.defaults` 中配置：

```text
CONFIG_ESP_MAIN_TASK_STACK_SIZE=12288
```

这是为了解决 mbedTLS HTTPS/MQTTS 握手阶段的 main task 栈溢出，详见 `11-main-task-stack-overflow.md`。
