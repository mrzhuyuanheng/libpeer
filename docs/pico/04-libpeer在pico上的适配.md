# 04 libpeer 在 Pico W 上的适配

本文说明 libpeer 在 RP2040 / Pico W 上的平台适配细节，以及与桌面/ESP32 构建的差异。

## 网络栈：lwIP + FreeRTOS

Pico W 使用 Pico SDK 自带的 lwIP 网络栈，通过 `pico_cyw43_arch_lwip_sys_freertos` 集成。

```c
CONFIG_USE_LWIP = 1
```

libpeer 在 `src/socket.c` 中根据此宏切换 socket API 实现。lwIP 的 socket API 与 POSIX BSD socket 基本兼容，但有一些限制：

- `select()` 最大 fd 数量有限
- 没有 `getifaddrs()`，ICE candidate 收集方式不同
- UDP 发送缓冲区较小

## TLS/DTLS：mbedtls 2.x

Pico SDK 集成的是 mbedtls 2.x 版本（不是 3.x）：

```c
CONFIG_MBEDTLS_2_X = 1
```

这个宏影响：

| 差异点 | mbedtls 2.x (Pico) | mbedtls 3.x (桌面/ESP32) |
|---|---|---|
| RSA 密钥长度 | 512 位 | 1024 位 |
| API 函数名 | 部分使用旧名称 | 使用新名称 |
| DTLS-SRTP 扩展 | 需要在 `mbedtls_config.h` 中启用 | CMake 自动 patch |

`mbedtls_config.h` 位于 `examples/pico/mbedtls_config.h`，需要确保 `MBEDTLS_SSL_DTLS_SRTP` 已启用。

## SCTP：内置实现

```c
CONFIG_USE_USRSCTP = 0
```

Pico 不使用 usrsctp 库（太大），而是使用 libpeer 在 `src/sctp.c` 中的内置 SCTP 实现。这个实现：

- 仅支持 WebRTC DataChannel 所需的最小功能集
- 不支持多流（multi-stream）的完整特性
- 内存占用远小于 usrsctp

## 时间函数

Pico SDK 提供 `gettimeofday()` 兼容实现。代码中使用：

```c
uint32_t get_epoch_time() {
    struct timeval tv;
    gettimeofday(&tv, NULL);
    return (uint32_t)tv.tv_sec * 1000 + tv.tv_usec / 1000;
}
```

注意：Pico W 没有 RTC 电池，开机时间从 0 开始计。libpeer 内部只用相对时间差，所以不影响功能。

## 线程模型

使用 FreeRTOS 双任务：

```
Core 1: main_task
  - WiFi 初始化
  - peer_signaling_loop()（10ms 间隔）

Core 0: peer_connection_task
  - peer_connection_loop()（1ms 间隔）
```

两个核心分别运行不同任务，避免信令处理和连接处理互相阻塞。

音频采集通过 DMA 中断驱动，不占用任务时间。但 `peer_connection_send_audio()` 在 ISR 上下文中被调用，需要注意线程安全。

## 与 ESP32 适配的对比

| 项目 | Pico W | ESP32 |
|---|---|---|
| 网络栈 | lwIP (Pico SDK) | lwIP (ESP-IDF) |
| mbedtls 版本 | 2.x | 3.x |
| SCTP | 内置 | 内置 |
| RSA 密钥长度 | 512 位 | 1024 位 |
| DataChannel 缓冲区 | 512 字节 | 100KB |
| 音频缓冲区 | 2048 字节 | 8096 字节 |
| SDP 缓冲区 | 4096 字节 | 8096 字节 |
| 构建方式 | CMake + Pico SDK | ESP-IDF 组件 |
| 信令 API | `peer_signaling_set_config` | `peer_signaling_connect` |
