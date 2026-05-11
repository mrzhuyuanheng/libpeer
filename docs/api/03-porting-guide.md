# libpeer 移植指南

本文档面向希望将 libpeer WebRTC 库移植到新硬件平台或 RTOS 的开发者。libpeer 已在以下平台上验证通过:

| 平台 | 网络栈 | TLS | SCTP | 线程模型 |
|------|--------|-----|------|----------|
| Linux / macOS (Native) | BSD sockets | mbedtls | usrsctp | pthread |
| ESP32 (ESP-IDF) | lwIP | ESP-IDF mbedtls | 内置精简 SCTP | FreeRTOS task |
| Raspberry Pi Pico W | lwIP + FreeRTOS | mbedtls | 内置精简 SCTP | FreeRTOS task |

---

## 1. 平台抽象层概述

libpeer 将平台相关代码集中在少量文件中,移植时需要关注的核心抽象层如下:

```
src/
├── ports.c / ports.h       -- 平台适配层 (IP地址获取、DNS解析、时间、睡眠)
├── socket.c / socket.h     -- Socket 抽象 (UDP/TCP)
├── address.c / address.h   -- 地址结构 (BSD sockaddr vs lwIP sockaddr)
├── ssl_transport.c/h       -- TLS 传输层 (用于 MQTT/HTTP 信令)
├── dtls_srtp.c/h           -- DTLS-SRTP (用于媒体加密)
├── sctp.c/h                -- SCTP (DataChannel, 有 usrsctp 和内置两种实现)
├── config.h                -- 编译开关和缓冲区大小配置
└── utils.c/h               -- 日志、随机数、HMAC 等工具函数
```

关键设计原则:

- **编译期切换**: 平台差异通过 `config.h` 中的宏开关在编译期决定,不使用运行时多态。
- **最小依赖**: 核心只依赖 C99 标准库 + POSIX 子集 (`gettimeofday`, `usleep`, BSD sockets)。
- **无操作系统抽象层**: libpeer 没有独立的 OS 抽象层 (OSAL),而是直接在各模块内通过 `#if CONFIG_USE_LWIP` 等条件编译处理差异。

---

## 2. 移植检查清单

### 2.1 Socket / 网络层 (`socket.c`, `address.h`)

**涉及文件**: `src/socket.c`, `src/socket.h`, `src/address.h`

libpeer 的网络层使用标准 BSD socket API。需要确保目标平台提供以下函数:

```c
// UDP
socket(AF_INET, SOCK_DGRAM, 0)
bind(), sendto(), recvfrom()
setsockopt(SO_REUSEADDR)
getsockname()
close()

// TCP (仅信令通道使用)
socket(AF_INET, SOCK_STREAM, 0)
connect(), send(), recv()
close()
```

**lwIP 平台**: `address.h` 已通过条件编译处理了头文件差异:

```c
#if CONFIG_USE_LWIP
#include <lwip/sockets.h>   // lwIP 的 BSD socket 兼容层
#else
#include <arpa/inet.h>      // 标准 POSIX
#include <sys/socket.h>
#endif
```

如果目标平台使用 lwIP,只需设置 `CONFIG_USE_LWIP=1`,确保 lwIP 的 socket 兼容层已启用 (`LWIP_SOCKET=1` 或 `LWIP_COMPAT_SOCKETS=1`)。

如果目标平台使用其他网络栈 (如 Zephyr 的原生 socket、TI 的 SimpleLink 等),需要:

1. 在 `address.h` 中添加新的条件编译分支,包含对应的头文件。
2. 确认 `struct sockaddr_in` / `struct sockaddr_in6` 布局与 POSIX 兼容。
3. 如果 API 签名不同,修改 `socket.c` 中的调用。

**注意**: `socket.c` 中的 `recvfrom()` 使用阻塞模式。如果目标平台的 socket 实现默认非阻塞,需要配置为阻塞模式,或者修改调用逻辑以处理 `EAGAIN`/`EWOULDBLOCK`。

### 2.2 平台适配层 (`ports.c`)

**涉及文件**: `src/ports.c`, `src/ports.h`

`ports.c` 是移植时改动最集中的文件,包含四个平台相关函数:

#### (a) 获取本机 IP 地址 -- `ports_get_host_addr()`

```c
int ports_get_host_addr(Address* addr, const char* iface_prefix);
```

- **Native**: 使用 `getifaddrs()` 遍历网卡接口。
- **lwIP**: 使用 `netif_list` 遍历 lwIP 网络接口。

移植时需要实现: 获取目标平台的第一个可用网络接口的 IPv4 (或 IPv6) 地址,填入 `addr->sin` (或 `addr->sin6`)。

#### (b) DNS 解析 -- `ports_resolve_addr()`

```c
int ports_resolve_addr(const char* host, Address* addr);
```

使用 POSIX `getaddrinfo()`。lwIP 也提供了兼容的 `getaddrinfo()` 实现 (需开启 `LWIP_DNS`)。如果目标平台没有此函数,需自行实现 DNS 解析并填充 `Address` 结构。

#### (c) 获取时间戳 -- `ports_get_epoch_time()`

```c
uint32_t ports_get_epoch_time();
```

返回毫秒级 epoch 时间。当前实现使用 `gettimeofday()`。移植时可替换为:

- FreeRTOS: `xTaskGetTickCount() * portTICK_PERIOD_MS`
- 裸机: 硬件定时器
- Zephyr: `k_uptime_get()`

**注意**: STUN 协议和 ICE 连接检查依赖此函数做超时判断,精度要求不高 (毫秒级即可),但必须单调递增。

#### (d) 毫秒级睡眠 -- `ports_sleep_ms()`

```c
void ports_sleep_ms(int ms);
```

- **Native**: `usleep(ms * 1000)`
- **lwIP**: `sys_msleep(ms)` (lwIP 提供的延时函数)

移植时替换为平台对应的延时函数,例如 FreeRTOS 的 `vTaskDelay(pdMS_TO_TICKS(ms))`。

### 2.3 TLS 后端 (mbedtls)

**涉及文件**: `src/dtls_srtp.c`, `src/ssl_transport.c`

libpeer 统一使用 mbedtls 作为 TLS 后端,涉及两个独立的 TLS 上下文:

| 用途 | 文件 | 协议 | 说明 |
|------|------|------|------|
| 信令通道 | `ssl_transport.c` | TLS 1.2 (TCP) | MQTT/HTTP 信令的加密传输 |
| 媒体通道 | `dtls_srtp.c` | DTLS 1.2 (UDP) | WebRTC 媒体流的加密 |

**移植要点**:

1. **mbedtls 版本**: 支持 mbedtls 2.x 和 3.x。通过 `CONFIG_MBEDTLS_2_X` 开关区分 (2.x 的 RSA 密钥长度为 512,3.x 为 1024)。

2. **必须启用 DTLS-SRTP 扩展**: mbedtls 默认不启用此扩展,需要在 mbedtls 配置文件 (`mbedtls_config.h`) 中取消注释:
   ```c
   #define MBEDTLS_SSL_DTLS_SRTP
   ```
   CMake 构建脚本会自动执行此修改 (见根 `CMakeLists.txt` 第 90-92 行)。如果使用系统自带的 mbedtls (如 ESP-IDF),需要确认此选项已开启。ESP-IDF 中通过 `menuconfig` -> `Component config` -> `mbedTLS` -> `DTLS-SRTP` 开启。

3. **证书类型**: 默认使用 RSA 自签名证书。如果需要与 aiortc (Python WebRTC) 互操作,需要启用 ECDSA:
   ```c
   #define CONFIG_DTLS_USE_ECDSA 1
   ```

4. **熵源**: mbedtls 需要一个熵源 (`mbedtls_entropy_context`)。在嵌入式平台上,确保有硬件随机数生成器 (TRNG) 或其他熵源可用。ESP32 有内置硬件 RNG;其他 MCU 可能需要配置 `MBEDTLS_ENTROPY_HARDWARE_ALT`。

5. **内存**: DTLS 握手和证书生成需要较多内存。在资源受限平台上,监控堆使用情况。可通过 `CONFIG_DTLS_USE_ECDSA=1` 切换为 ECDSA (比 RSA 省内存),或降低 `RSA_KEY_LENGTH`。

### 2.4 SCTP (usrsctp vs 内置实现)

**涉及文件**: `src/sctp.c`, `src/sctp.h`

SCTP 用于 WebRTC DataChannel。libpeer 提供两种实现:

| 模式 | 宏开关 | 依赖 | 适用场景 |
|------|--------|------|----------|
| usrsctp | `CONFIG_USE_USRSCTP=1` | usrsctp 库 | Native Linux/Mac,功能完整 |
| 内置精简 SCTP | `CONFIG_USE_USRSCTP=0` | 无 | 嵌入式 (ESP32, Pico W),资源节约 |

**内置精简 SCTP 的限制**:

- 仅支持基本的 DataChannel 通信
- 不支持 SCTP 分片重组 (大消息)
- 不支持多流 (部分支持,最多 `SCTP_MAX_STREAMS=5`)
- 不支持有序可靠传输的所有高级特性

**移植建议**:

- **嵌入式平台**: 使用 `CONFIG_USE_USRSCTP=0`,使用内置实现,零外部依赖。
- **有足够资源的平台**: 使用 `CONFIG_USE_USRSCTP=1`,交叉编译 usrsctp 库。
- 如果不需要 DataChannel 功能,可在 `PeerConfiguration` 中设置 `.datachannel = DATA_CHANNEL_NONE`,SCTP 初始化会被跳过。

### 2.5 时间函数

libpeer 使用 `gettimeofday()` 获取时间 (在 `ports.c` 和示例代码中)。需要确保:

- 目标平台提供 `gettimeofday()`,或在 `ports_get_epoch_time()` 中替换为等价实现。
- 返回的时间戳需要是毫秒级精度、单调递增。
- STUN/ICE 超时判断依赖此函数,不要求墙钟准确性,只要单调递增即可。

### 2.6 线程模型

libpeer 需要至少**两个并行执行流** (线程/任务):

```
任务 1: peer_signaling_loop()    -- 信令循环 (MQTT/HTTP 收发)
任务 2: peer_connection_loop()   -- 连接循环 (ICE/DTLS/SRTP/SCTP 处理)
```

此外,应用层还需要一个执行流来发送音视频数据。

**各平台的典型实现**:

```
Native Linux:    两个 pthread
ESP32 (ESP-IDF): 两个 FreeRTOS xTask (可绑定到不同核心)
Pico W:          两个 FreeRTOS xTask (可通过 vTaskCoreAffinitySet 绑核)
```

**要点**:

- 两个循环都是非阻塞轮询式设计,每次迭代处理一次事件,然后返回。调用方需要在循环中反复调用并添加适当延时 (1-10ms)。
- 如果禁用了内置信令 (`DISABLE_PEER_SIGNALING`),则不需要 `peer_signaling_loop()` 任务。
- 在 ESP32 上,`peer_connection_task` 和 `camera_task` 可能需要信号量 (`xSemaphore`) 保护对 `PeerConnection` 对象的并发访问。
- 栈大小建议: `peer_connection_loop` 至少 8KB,`peer_signaling_loop` 至少 4KB。

### 2.7 内存分配

libpeer 使用标准 `malloc()` / `calloc()` / `free()` 进行动态内存分配。主要的分配点:

- `peer_connection_create()`: 分配 `PeerConnection` 结构体 (通过 `calloc`)
- `dtls_srtp_create_cert()`: 分配证书 buffer (通过 `malloc`)
- mbedtls 内部分配

如果目标平台的 C 库提供标准的 `malloc/free`,则无需修改。如果需要使用自定义分配器 (如 FreeRTOS 的 `pvPortMalloc`),需要:

1. 通过编译器宏重定义 `malloc`/`free`,或
2. 修改源码中的分配调用。

在 ESP-IDF 上,标准 `malloc()` 已被重定向到 `heap_caps_malloc()`,无需额外处理。

---

## 3. CMake 构建集成方式

### 3.1 作为 CMake 子项目 (Native 构建)

将 libpeer 作为子模块添加到你的项目中:

```bash
git submodule add https://github.com/sepfy/libpeer.git third_party/libpeer
git submodule update --init --recursive
```

在你的 `CMakeLists.txt` 中:

```cmake
add_subdirectory(third_party/libpeer)
target_link_libraries(your_app PRIVATE peer)
```

libpeer 的根 `CMakeLists.txt` 会通过 `ExternalProject_Add` 自动构建以下依赖:

- **cJSON**: JSON 解析
- **mbedtls**: TLS/DTLS (会自动启用 `MBEDTLS_SSL_DTLS_SRTP`)
- **libsrtp**: SRTP 加密
- **usrsctp**: SCTP (Native 模式下)

这些依赖需要作为 git submodule 存在于 `third_party/` 目录下。

### 3.2 作为 ESP-IDF 组件

libpeer 的 `CMakeLists.txt` 通过检测 `IDF_PATH` 环境变量自动切换到 ESP-IDF 组件模式:

```cmake
if (DEFINED ENV{IDF_PATH})
  idf_component_register(
   SRCS ${ESP32_CODES} ${HTTP_SOURCES} ${MQTT_SOURCES} ${MQTT_SERIALIZER_SOURCES}
   INCLUDE_DIRS "./include" ${HTTP_INCLUDE_PUBLIC_DIRS} ${MQTT_INCLUDE_PUBLIC_DIRS}
   PRIV_INCLUDE_DIRS "./src"
   REQUIRES mbedtls srtp json esp_netif
  )
  add_definitions("-DCONFIG_USE_LWIP=1" "-DCONFIG_USE_USRSCTP=0" ...)
  return()
endif()
```

ESP-IDF 模式下的自动行为:

- 自动设置 `CONFIG_USE_LWIP=1` 和 `CONFIG_USE_USRSCTP=0`
- 依赖从 ESP-IDF 组件管理器获取 (`idf_component.yml`): `sepfy/srtp`, `sepfy/usrsctp`
- mbedtls、cJSON 使用 ESP-IDF 内置版本
- coreHTTP 和 coreMQTT 源码直接编译 (从 `third_party/` 目录)

### 3.3 交叉编译 (CMAKE_TOOLCHAIN_FILE)

对于非 ESP-IDF 的交叉编译场景,通过 `CMAKE_TOOLCHAIN_FILE` 指定工具链:

```bash
cmake -B build \
  -DCMAKE_TOOLCHAIN_FILE=/path/to/your-toolchain.cmake \
  -DCMAKE_INSTALL_PREFIX=/path/to/sysroot
```

libpeer 会将 `CMAKE_TOOLCHAIN_FILE` 传递给所有 `ExternalProject_Add` 的子项目 (cjson, mbedtls, libsrtp, usrsctp),确保一致的交叉编译。

工具链文件示例 (ARM Cortex-M):

```cmake
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR arm)

set(CMAKE_C_COMPILER arm-none-eabi-gcc)
set(CMAKE_CXX_COMPILER arm-none-eabi-g++)

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
```

如果目标平台不使用 usrsctp,在 CMakeLists.txt 中移除 `usrsctp` 的 `ExternalProject_Add` 和链接,并定义 `CONFIG_USE_USRSCTP=0`。

---

## 4. 编译开关裁剪

通过 `config.h` 中的宏开关,可以裁剪不需要的功能以节省资源。

### 4.1 禁用内置信令 (`DISABLE_PEER_SIGNALING`)

```c
#define DISABLE_PEER_SIGNALING 1
```

**效果**:
- 移除 MQTT 和 HTTP 信令客户端 (`peer_signaling.c`, `ssl_transport.c`)
- 移除对 coreHTTP、coreMQTT 的依赖
- 移除对 TLS (TCP) 的依赖 (DTLS 仍然需要)
- 移除对 cJSON 的依赖

**适用场景**: 应用层自行实现信令 (如通过 WebSocket、自定义协议等),通过 `peer_connection_set_remote_description()` 和 `peer_connection_create_offer/answer()` 手动交换 SDP。

### 4.2 禁用 usrsctp (`CONFIG_USE_USRSCTP=0`)

```c
#define CONFIG_USE_USRSCTP 0
```

**效果**:
- 使用内置精简 SCTP 实现
- 移除 usrsctp 库依赖
- 大幅减少代码和内存占用
- DataChannel 功能仍然可用,但受限 (见 2.4 节)

### 4.3 关闭 DataChannel

在 `PeerConfiguration` 中不配置 datachannel:

```c
PeerConfiguration config = {
    .datachannel = DATA_CHANNEL_NONE,   // 不启用 DataChannel
    .video_codec = CODEC_H264,
    .audio_codec = CODEC_PCMA,
};
```

这会跳过 SCTP 初始化,进一步节省资源。

### 4.4 关闭音频或视频

只需在 `PeerConfiguration` 中不设置对应的 codec:

```c
// 仅视频,无音频
PeerConfiguration config = {
    .video_codec = CODEC_H264,
    .audio_codec = CODEC_NONE,
};

// 仅音频,无视频
PeerConfiguration config = {
    .video_codec = CODEC_NONE,
    .audio_codec = CODEC_PCMA,
};
```

### 4.5 关闭 IPv6

```c
#define CONFIG_IPV6 0   // 默认已关闭
```

关闭后可减少地址处理相关的代码路径和 `sockaddr_in6` 结构的内存占用。

### 4.6 裁剪汇总表

| 开关 | 默认值 | 关闭后节省 | 副作用 |
|------|--------|-----------|--------|
| `DISABLE_PEER_SIGNALING` | 未定义 (启用) | 移除 MQTT/HTTP/TLS(TCP)/cJSON | 需自行实现信令 |
| `CONFIG_USE_USRSCTP=0` | 1 (启用) | 移除 usrsctp 库 (~200KB) | DataChannel 功能受限 |
| `DATA_CHANNEL_NONE` | - | 跳过 SCTP 初始化 | 无 DataChannel |
| `CODEC_NONE` (audio/video) | - | 跳过对应编解码器初始化 | 无对应媒体流 |
| `CONFIG_IPV6=0` | 0 | 减少 IPv6 代码路径 | 无 IPv6 支持 |

---

## 5. 内存与缓冲区调优

`config.h` 中的缓冲区大小配置可根据目标平台的可用内存进行调整:

### 5.1 缓冲区参数

| 宏 | 默认值 | 用途 | 调优建议 |
|----|--------|------|----------|
| `CONFIG_MTU` | 1300 | 单包最大传输单元 | 通常不需要修改,与网络 MTU 匹配 |
| `SCTP_MTU` | 1200 | SCTP 层的 MTU | 小于 CONFIG_MTU,为 DTLS 头部留空间 |
| `CONFIG_SDP_BUFFER_SIZE` | 8096 | SDP 缓冲区大小 | 可缩小到 4096 (如果 ICE candidate 不多) |
| `CONFIG_MQTT_BUFFER_SIZE` | 4096 | MQTT 收发缓冲区 | 如禁用信令则无效 |
| `CONFIG_HTTP_BUFFER_SIZE` | 4096 | HTTP 收发缓冲区 | 如禁用信令则无效 |
| `CONFIG_MAX_NALU_SIZE` | 10240 (10KB) | 单个 H.264 NALU 最大大小 | 根据视频分辨率调整,低分辨率可缩小 |
| `CONFIG_AUDIO_DURATION` | 20 | 音频帧时长 (ms) | 通常不修改 |

### 5.2 内存占用估算

`PeerConnection` 结构体的核心成员内存分布:

| 组件 | 大约内存 | 说明 |
|------|----------|------|
| `PeerConnection` 本身 | ~1KB | 包含 config、状态机 |
| `DtlsSrtp` (含 mbedtls 上下文) | ~20-40KB | DTLS 握手时峰值更高 |
| `Sctp` (内置) | ~2KB | 含 CONFIG_MTU 大小的 buffer |
| `Agent` (ICE) | ~2KB | ICE candidate 列表 |
| SDP buffer | 8KB | `CONFIG_SDP_BUFFER_SIZE` |
| RTP encoder/decoder | ~4KB | 音频 + 视频编解码器状态 |
| **合计** | ~40-60KB | 不含 mbedtls 堆分配 |

mbedtls 在 DTLS 握手期间额外需要约 30-50KB 堆内存 (取决于密钥类型和证书大小)。

### 5.3 嵌入式平台内存优化建议

1. 使用 `CONFIG_USE_USRSCTP=0` 切换到内置 SCTP (节省约 200KB)
2. 定义 `DISABLE_PEER_SIGNALING` (节省 MQTT/HTTP 缓冲区和 TLS 上下文)
3. 缩小 `CONFIG_SDP_BUFFER_SIZE` 到 4096
4. 使用 ECDSA (`CONFIG_DTLS_USE_ECDSA=1`) 代替 RSA,减少密钥生成的内存需求
5. 如果使用 mbedtls 2.x,可将 `RSA_KEY_LENGTH` 设为 512 (已是默认值)
6. 仅启用需要的媒体类型 (音频或视频,而非两者都启用)

---

## 6. 典型移植步骤示例

以将 libpeer 移植到一个新的 **FreeRTOS + lwIP** 平台为例 (如 STM32 + LAN8720 以太网)。

### 步骤 1: 准备依赖

确保目标平台已具备:

- [x] FreeRTOS (任务调度)
- [x] lwIP (网络栈,启用 `LWIP_SOCKET=1`, `LWIP_DNS=1`)
- [x] mbedtls (TLS 库,启用 `MBEDTLS_SSL_DTLS_SRTP`)
- [x] libsrtp (SRTP 加密,需交叉编译)
- [x] C99 标准库 (`malloc`, `free`, `string.h`, `stdio.h`)

### 步骤 2: 配置编译开关

创建或修改 `config.h` 中的宏定义 (也可通过 CMake `add_definitions` 传入):

```c
// 必须设置
#define CONFIG_USE_LWIP      1    // 使用 lwIP
#define CONFIG_USE_USRSCTP   0    // 使用内置 SCTP

// 可选裁剪
#define DISABLE_PEER_SIGNALING 1  // 如果自行实现信令
#define CONFIG_IPV6          0
#define CONFIG_SDP_BUFFER_SIZE 4096
#define CONFIG_MAX_NALU_SIZE 4096  // 低分辨率场景可缩小
```

### 步骤 3: 适配 `ports.c`

修改 `ports.c` 中的平台相关函数。`CONFIG_USE_LWIP=1` 后大部分代码可复用,重点检查:

```c
// ports_get_host_addr() -- lwIP 分支已支持,检查 netif_list 遍历是否正确
// ports_resolve_addr()  -- 使用 lwIP 的 getaddrinfo(),确认 LWIP_DNS 已开启
// ports_get_epoch_time() -- gettimeofday() 在 lwIP 上通常可用
//                           如不可用,替换为:
uint32_t ports_get_epoch_time() {
    return xTaskGetTickCount() * portTICK_PERIOD_MS;
}

// ports_sleep_ms() -- lwIP 分支使用 sys_msleep(),确认 lwIP 的 sys_arch 已实现
//                     或替换��:
void ports_sleep_ms(int ms) {
    vTaskDelay(pdMS_TO_TICKS(ms));
}
```

### 步骤 4: 确认 Socket 层兼容

`CONFIG_USE_LWIP=1` 后,`address.h` 会包含 `<lwip/sockets.h>`。确认:

- lwIP 配置中 `LWIP_SOCKET=1`
- `struct sockaddr_in` 和相关常量 (`AF_INET`, `SOCK_DGRAM` 等) 可用
- `setsockopt`、`bind`、`sendto`、`recvfrom` 等函数签名兼容

### 步骤 5: 配置 mbedtls

确保 mbedtls 配置文件中启用以下选项:

```c
#define MBEDTLS_SSL_PROTO_DTLS          // DTLS 协议支持
#define MBEDTLS_SSL_DTLS_SRTP           // DTLS-SRTP 扩展 (关键!)
#define MBEDTLS_SSL_DTLS_HELLO_VERIFY   // DTLS cookie 验证
#define MBEDTLS_KEY_EXCHANGE_RSA_ENABLED // 或 ECDHE
#define MBEDTLS_X509_CRT_PARSE_C
#define MBEDTLS_X509_CRT_WRITE_C
#define MBEDTLS_PK_WRITE_C
#define MBEDTLS_ENTROPY_C               // 确保有可用的熵源
#define MBEDTLS_CTR_DRBG_C              // 随机数生成器
```

### 步骤 6: 构建集成

**方法 A: 直接将源文件加入工程**

```cmake
# 收集 libpeer 源文件
file(GLOB LIBPEER_SRCS "${LIBPEER_DIR}/src/*.c")

# 如果禁用了信令,排除相关文件 (可选,宏守卫已处理)
# list(REMOVE_ITEM LIBPEER_SRCS "${LIBPEER_DIR}/src/peer_signaling.c")

add_library(peer STATIC
    ${LIBPEER_SRCS}
    ${LIBPEER_DIR}/third_party/coreHTTP/...   # 如需要
    ${LIBPEER_DIR}/third_party/coreMQTT/...   # 如需要
)

target_include_directories(peer PUBLIC
    ${LIBPEER_DIR}/src
    ${LIBPEER_DIR}/third_party/coreHTTP/...
    ${LIBPEER_DIR}/third_party/coreMQTT/...
)

target_compile_definitions(peer PUBLIC
    CONFIG_USE_LWIP=1
    CONFIG_USE_USRSCTP=0
    HTTP_DO_NOT_USE_CUSTOM_CONFIG
    MQTT_DO_NOT_USE_CUSTOM_CONFIG
)

target_link_libraries(peer PUBLIC mbedtls srtp2)
```

**方法 B: 模仿 ESP-IDF 组件注册方式**

参考根 `CMakeLists.txt` 中 ESP-IDF 分支的写法,适配为目标构建系统的格式。

### 步骤 7: 编写应用代码

参考 ESP32 或 Pico W 示例的 FreeRTOS 任务结构:

```c
#include "peer.h"

PeerConnection* g_pc = NULL;

// 任务 1: 信令循环
void signaling_task(void* arg) {
    for (;;) {
        peer_signaling_loop();
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}

// 任务 2: 连接循环
void connection_task(void* arg) {
    for (;;) {
        peer_connection_loop(g_pc);
        vTaskDelay(pdMS_TO_TICKS(1));
    }
}

void app_main(void) {
    // 1. 初始化网络、Wi-Fi/以太网
    // 2. 初始化 libpeer
    peer_init();

    // 3. 配置并创建 PeerConnection
    PeerConfiguration config = {
        .ice_servers = {{.urls = "stun:stun.l.google.com:19302"}},
        .audio_codec = CODEC_PCMA,
        .datachannel = DATA_CHANNEL_STRING,
    };
    g_pc = peer_connection_create(&config);

    // 4. 注册回调
    peer_connection_oniceconnectionstatechange(g_pc, on_state_change);
    peer_connection_ondatachannel(g_pc, on_message, on_open, on_close);

    // 5. 连接信令服务器
    peer_signaling_connect("mqtt://your-server/webrtc", NULL, g_pc);

    // 6. 创建任务
    xTaskCreate(connection_task, "pc_loop", 8192, NULL, 5, NULL);
    xTaskCreate(signaling_task, "sig_loop", 4096, NULL, 4, NULL);

    // 7. 主循环: 发送媒体数据
    for (;;) {
        if (peer_connection_get_state(g_pc) == PEER_CONNECTION_COMPLETED) {
            // 发送音频/视频帧...
        }
        vTaskDelay(pdMS_TO_TICKS(20));
    }
}
```

### 步骤 8: 调试与验证

1. **编译**: 确保无未解析符号和头文件缺失。
2. **DTLS 握手**: 首次运行时重点关注 DTLS 握手是否成功。常见问题:
   - mbedtls 缺少 `MBEDTLS_SSL_DTLS_SRTP`: 握手失败,SRTP 密钥协商不会发生。
   - 熵源不足: `mbedtls_ctr_drbg_seed()` 返回错误。
   - 内存不足: DTLS 握手期间 `malloc` 返回 NULL。
3. **ICE 连接**: 检查 `ports_get_host_addr()` 是否正确返回本机 IP。
4. **时间戳**: 检查 `ports_get_epoch_time()` 返回值是否单调递增。
5. **日志**: 设置 `LOG_LEVEL` 为 `LEVEL_DEBUG` ���获取详细日志输出。如果默认的 `fprintf(stdout, ...)` 在目标平台不可用,开启 `LOG_REDIRECT=1` 并实现 `peer_log()` 函数重定向日志到串口等输出。

---

## 附录: 平台差异速查表

| 项目 | Native (Linux/Mac) | ESP-IDF | FreeRTOS + lwIP (通用) |
|------|--------------------|---------|-----------------------|
| `CONFIG_USE_LWIP` | 0 | 1 | 1 |
| `CONFIG_USE_USRSCTP` | 1 | 0 | 0 |
| 网络头文件 | `<arpa/inet.h>` | `<lwip/sockets.h>` | `<lwip/sockets.h>` |
| IP 获取 | `getifaddrs()` | `netif_list` | `netif_list` |
| DNS 解析 | POSIX `getaddrinfo()` | lwIP `getaddrinfo()` | lwIP `getaddrinfo()` |
| 睡眠 | `usleep()` | `sys_msleep()` | `vTaskDelay()` |
| 时间 | `gettimeofday()` | `gettimeofday()` | `gettimeofday()` / `xTaskGetTickCount()` |
| 线程 | `pthread` | `xTaskCreate` | `xTaskCreate` |
| mbedtls 来源 | git submodule | ESP-IDF 内置 | 交叉编译 |
| libsrtp 来源 | git submodule | 组件管理器 | 交叉编译 |
| 信令依赖 | coreHTTP + coreMQTT + cJSON | 同左 (源码编译) | 同左 或 自行实现 |
