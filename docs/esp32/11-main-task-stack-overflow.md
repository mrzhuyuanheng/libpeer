# 11 main task stack overflow 问题

本文档记录早期运行时出现的 main task 栈溢出问题，以及当前修复。

## 现象

串口日志中曾出现：

```text
***ERROR*** A stack overflow in task main has been detected.
```

回溯中能看到 mbedTLS 大数计算相关函数：

```text
mbedtls_ct_compiler_opaque
mbedtls_mpi_core_lt_ct
```

问题出现在：

```text
ssl_transport.c start to handshake
```

之后设备重启。

## 根因

HTTPS/MQTTS TLS 握手和 mbedTLS 大数/证书处理会消耗较多栈空间。

ESP-IDF 的 `app_main()` 在 `main` task 中运行。当前示例中，主循环还负责：

- signaling 连接。
- TLS handshake。
- MQTT/HTTP signaling loop。

原来的 main task stack 过小，导致 mbedTLS handshake 阶段栈溢出。

## 当前修复

文件：`examples/esp32/sdkconfig.defaults`

```text
CONFIG_ESP_MAIN_TASK_STACK_SIZE=12288
```

这个值将 main task stack 提高到 12KB，当前已经能完成 MQTTS handshake。

成功日志：

```text
ssl_transport.c     start to handshake
ssl_transport.c     handshake success
peer_signaling.c    MQTT_Connect succeeded.
```

## 为什么不是 mbedTLS 本身坏了

从日志看，崩溃发生在 TLS 握手期间，但 panic 类型是：

```text
A stack overflow in task main
```

这说明根因是 task 栈空间不足，而不是证书、网络或 mbedTLS 逻辑错误。

## 如何验证

重新编译烧录后，观察是否能越过 TLS handshake：

```text
ssl_transport.c     handshake success
```

并继续到：

```text
MQTT_Connect succeeded.
MQTT Subscribe succeeded.
```

如果仍栈溢出，可以继续检查：

- `CONFIG_ESP_MAIN_TASK_STACK_SIZE` 是否真的写入当前 `sdkconfig`。
- 是否执行过 clean rebuild。
- 是否还有其他大栈对象放在 `app_main()` 或 signaling loop 的栈上。

## 相关命令

```bash
cd /home/yhzhu/esp/libpeer/examples/esp32
rg -n "CONFIG_ESP_MAIN_TASK_STACK_SIZE" sdkconfig sdkconfig.defaults
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```
