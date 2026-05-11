# 06 性能与资源消耗参考

本文档汇总 libpeer 在各平台上的资源消耗、带宽占用和性能参考数据，帮助开发者评估硬件选型和参数调优。

> 说明：标注"估算值"的数据基于源码结构体大小推算或经验估计，非实测精确值。实际数据会因编译器优化级别、SDK 版本和运行条件而有差异。

---

## 1. 各平台硬件规格与资源对比表

| 项目 | ESP32 (AI-Thinker CAM) | Pico W (RP2040) | Raspberry Pi 4B | Generic (Linux/Mac) |
|------|----------------------|-----------------|-----------------|---------------------|
| CPU | 240MHz 双核 Xtensa LX6 | 133MHz 双核 Cortex-M0+ | 1.5GHz 四核 Cortex-A72 | x86_64 / ARM64 |
| RAM | 520KB SRAM + 2MB PSRAM | 264KB SRAM | 1-8GB DDR4 | 充足 |
| Flash | 4MB | 2MB | SD 卡 (GB 级) | 磁盘 (GB 级) |
| 网络 | Wi-Fi (lwIP) | Wi-Fi CYW43 (lwIP) | 以太网 / Wi-Fi | 以太网 / Wi-Fi |
| 操作系统 | FreeRTOS (ESP-IDF) | FreeRTOS | Linux | Linux / macOS |
| 视频路径 | JPEG via DataChannel | 无 | H264 RTP (libcamera) | H264 RTP (文件) |
| 音频路径 | G.711 PCMA (可选) | G.711 A-law (I2S) | G.711 PCMA (ALSA) | G.711 PCMA (文件) |
| DataChannel | 内置 SCTP | 内置 SCTP | usrsctp | usrsctp |
| SCTP 实现 | 内置 sctp.c (`CONFIG_USE_USRSCTP=0`) | 内置 sctp.c (`CONFIG_USE_USRSCTP=0`) | usrsctp 库 (`CONFIG_USE_USRSCTP=1`) | usrsctp 库 (`CONFIG_USE_USRSCTP=1`) |

---

## 2. libpeer 核心库资源消耗估算

### 2.1 代码段 (text/code) 大小

libpeer 核心源码约 6000 行 C 代码（不含第三方库）。

| 组件 | 代码行数 | 编译后 text 段大小（估算值） |
|------|---------|--------------------------|
| libpeer 核心 (src/*.c) | ~4800 行 | ~30-50 KB |
| coreHTTP | ~2000 行 | ~10-15 KB |
| coreMQTT | ~3000 行 | ~15-20 KB |
| cJSON | ~1500 行 | ~8-12 KB |
| libsrtp | ~5000 行 | ~30-40 KB |
| mbedtls (DTLS 子集) | 视配置 | ~80-150 KB |
| usrsctp | ~30000 行 | ~100-150 KB |
| 内置 sctp.c | ~660 行 | ~4-6 KB |
| **总计（使用 usrsctp）** | | **~270-430 KB**（估算值） |
| **总计（使用内置 SCTP）** | | **~170-290 KB**（估算值） |

> 使用内置 sctp.c 替代 usrsctp 可节省约 100-150 KB Flash，对嵌入式平台非常关键。

### 2.2 运行时内存 (stack + heap)

#### PeerConnection 结构体内存布局

根据源码，单个 `PeerConnection` 对象包含以下主要成员：

| 成员 | 类型 / 大小 | 说明 |
|------|-----------|------|
| `config` | PeerConfiguration | ICE 服务器 + 回调指针 |
| `agent` | Agent | ICE agent，含候选者数组 |
| `dtls_srtp` | DtlsSrtp | mbedtls 上下文 + SRTP 密钥 |
| `sctp` | Sctp | SCTP 关联状态 + CONFIG_MTU 缓冲 |
| `sdp[CONFIG_SDP_BUFFER_SIZE]` | 8096 / 4096 字节 | SDP 缓冲区 |
| `temp_buf[CONFIG_MTU]` | 1300 字节 | 临时收发缓冲 |
| `agent_buf[CONFIG_MTU]` | 1300 字节 | Agent 收包缓冲 |
| `artp_encoder` / `vrtp_encoder` | RtpEncoder x2 | 各含 CONFIG_MTU+128 字节缓冲 |
| `artp_decoder` / `vrtp_decoder` | RtpDecoder x2 | 仅函数指针，体积小 |

#### Agent 内部主要缓冲

| 成员 | 大小 | 说明 |
|------|------|------|
| `local_candidates[10]` | IceCandidate x 10 | 每个约 120 字节（估算值） |
| `remote_candidates[10]` | IceCandidate x 10 | 每个约 120 字节（估算值） |
| `candidate_pairs[100]` | IceCandidatePair x 100 | 每个约 32 字节（估算值） |
| `local_ufrag` / `local_upwd` | 257 + 257 字节 | ICE 凭证 |
| `remote_ufrag` / `remote_upwd` | 257 + 257 字节 | ICE 凭证 |

#### 各平台 PeerConnection 堆内存估算

| 平台 | CONFIG_SDP_BUFFER_SIZE | 单个 PeerConnection 堆内存（估算值） |
|------|----------------------|----------------------------------|
| ESP32 | 8096 | ~20-30 KB |
| Pico W | 4096 | ~16-24 KB |
| Generic / RPi | 8096 | ~20-30 KB |

> 以上不含 mbedtls 内部 heap 分配。DTLS 握手期间 mbedtls 会额外分配约 10-30 KB heap（估算值，取决于 RSA 密钥长度和证书大小）。

#### 各平台任务栈大小

| 平台 | 任务 | 栈大小 (字节) | 说明 |
|------|------|-------------|------|
| ESP32 | main task | 12288 | `CONFIG_ESP_MAIN_TASK_STACK_SIZE`，运行信令循环 |
| ESP32 | peer_connection | 8192 | DTLS 握手需要深栈 |
| ESP32 | camera | 4096 | JPEG 捕获 + DataChannel 发送 |
| ESP32 | audio | 8192 | 分配在 PSRAM 上 (ESP32-S3) |
| ESP32 | pthread 默认 | 8192 | `CONFIG_PTHREAD_TASK_STACK_SIZE_DEFAULT` |
| Pico W | main_task | 4096 words (16KB) | 运行信令循环 |
| Pico W | peer_connection | 4096 words (16KB) | 运行 peer_connection_loop |

### 2.3 关键缓冲区配置

| 缓冲区 | ESP32 | Pico W | Generic / RPi | 用途 |
|--------|-------|--------|--------------|------|
| `CONFIG_SDP_BUFFER_SIZE` | 8096 | 4096 | 8096 | SDP offer/answer 缓冲 |
| `CONFIG_MQTT_BUFFER_SIZE` | 4096 | 4096 | 4096 | MQTT 信令收发缓冲 |
| `CONFIG_HTTP_BUFFER_SIZE` | 4096 | 1024 | 4096 | HTTP 信令收发缓冲 |
| `CONFIG_DATA_BUFFER_SIZE` | 102400 (100KB) | 512 | 未定义 | DataChannel 应用数据缓冲 |
| `CONFIG_AUDIO_BUFFER_SIZE` | 8096 | 2048 | 未定义 | 音频数据缓冲 |
| `CONFIG_MTU` | 1300 | 1300 | 1300 | 单次收发最大传输单元 |
| `SCTP_MTU` | 1200 | 1200 | 1200 | SCTP 分片阈值 |
| `CONFIG_MAX_NALU_SIZE` | 10240 (10KB) | 10240 (10KB) | 10240 (10KB) | H264 单个 NAL 单元最大值 |
| `RSA_KEY_LENGTH` | 1024 | 512 (mbedtls 2.x) | 1024 | RSA 密钥长度 |

---

## 3. 各平台实测参考数据

### 3.1 ESP32 (AI-Thinker ESP32-CAM)

**传输路径**：Camera JPEG --> DataChannel (SCTP over DTLS over UDP/lwIP)

| 分辨率 | JPEG quality | 帧大小 (典型) | 目标帧率 | 实际帧率 | 备注 |
|--------|-------------|-------------|---------|---------|------|
| QVGA (320x240) | 15 | 5-15 KB | 10 fps | 5-10 fps（估算值） | 2MB PSRAM 推荐配置 |
| VGA (640x480) | 10 | 15-40 KB | 20 fps | 10-15 fps（估算值） | 需要 4MB+ PSRAM，fb_count=2 |

**关键瓶颈**：

- **UDP/lwIP 发送压力**：高帧率时出现 `Failed to sendto` 错误，帧被丢弃。代码中每 20 次发送失败打印一次警告日志。
- **PSRAM 带宽**：PSRAM 通过 SPI 连接，带宽约 10-20 MB/s（估算值），摄像头 DMA 和 SCTP 发送共享带宽。
- **CPU 占用**：DTLS 加密 + SCTP 分片 + JPEG 采集并行，双核分工：
  - Core 0：main task (信令循环)
  - Core 1：camera task (JPEG 采集) + peer_connection task (DTLS/SCTP)
- **内存水位**：启动后空闲堆约 100-200 KB（估算值，含 PSRAM）。DTLS 握手期间峰值内存消耗最高。

**ESP32-S3 扩展能力**：

ESP32-S3 XIAO Sense 等型号支持 VGA 分辨率和双向音频。音频任务栈分配在 PSRAM 上（8192 字节）。

### 3.2 Pico W (RP2040)

**传输路径**：
- DataChannel：ping/pong 文本消息
- 音频���I2S 麦克风 --> G.711 A-law 编码 --> RTP 发送

| 指标 | 数值 | 备注 |
|------|------|------|
| 音频采样率 | 8000 Hz | G.711 标准 |
| 音频编码 | A-law (PCMA) | 每采样 8 bit |
| 音频吞吐 | 64 kbps | 8000 x 8 bit |
| DataChannel 延迟 | < 50 ms（估算值） | 局域网环境，ping/pong 往返 |
| 运行时 SRAM 占用 | ~180-220 KB（估算值） | 264KB SRAM 中 |
| RSA 密钥长度 | 512 bit | mbedtls 2.x 模式，减少握手内存 |

**关键约束**：
- 264KB SRAM 非常有限，无外部 RAM
- `CONFIG_DATA_BUFFER_SIZE=512`，不适合传输大帧数据
- `CONFIG_HTTP_BUFFER_SIZE=1024`，HTTP 信令缓冲缩小到 1KB
- `CONFIG_SDP_BUFFER_SIZE=4096`，SDP 缓冲减半
- 使用 mbedtls 2.x 且 RSA 密钥仅 512 bit，以降低内存占用

### 3.3 Raspberry Pi 4B

**传输路径**：
- 视频：libcamera --> v4l2h264enc --> H264 byte-stream --> RTP 发送
- 音频：ALSA (seeed2micvoicec) --> alawenc --> RTP 发送 / alawdec --> ALSA 播放

| 指标 | 数值 | 备注 |
|------|------|------|
| 视频分辨率 | 1280 x 960 | NV12 -> H264 |
| 视频帧率 | 30 fps | v4l2h264enc 硬件编码 |
| 视频码率 | 1-4 Mbps（估算值） | 取决于场景复杂度 |
| 音频采样率 | 8000 Hz | G.711 PCMA |
| 音频方向 | 双向（麦克风 + 扬声器） | GStreamer appsrc/appsink |
| 音频延迟 | 20 ms 帧间隔 | latency-time=20000 us |
| H264 level | 4 | 支持 1080p |
| CPU 占用 | < 10%（估算值） | 视频编码由 v4l2 硬件完成 |
| 内存占用 | < 50 MB（估算值） | 含 GStreamer + libpeer |

**RPi 4B 资源充裕**，性能瓶颈主要在网络带宽而非 CPU/RAM。

### 3.4 Generic (Linux/Mac)

**传输路径**：从文件读取 H264 + G.711 音频数据，模拟实时发送。

| 指标 | 数值 | 备注 |
|------|------|------|
| 视频帧率 | 25 fps | 每 40ms 发送一帧 |
| 音频帧率 | 50 fps | 每 20ms 发送一帧 (G.711) |
| CONFIG_MAX_NALU_SIZE | 10 KB | 单个 NAL 单元上限 |
| 视频码率 | 取决于 H264 文件 | 文件回放 |
| CPU / 内存 | 忽略不计 | 桌面资源充足 |

---

## 4. 带宽消耗参考

### 4.1 各媒体类型带宽估算

| 媒体类型 | 编码 | 传输方式 | 带宽计算 | 典型带宽 |
|---------|------|---------|---------|---------|
| JPEG 视频 (ESP32) | JPEG | DataChannel (SCTP) | 帧大小 x 帧率 x 8 | **400 kbps - 1.2 Mbps** |
| H264 视频 (RPi) | H264 | RTP | 编码器码率 | **1-4 Mbps**（估算值） |
| H264 视频 (Generic) | H264 | RTP | 文件码率 | 取决于文件 |
| G.711 音频 | PCMA/PCMU | RTP | 8000 Hz x 8 bit | **64 kbps** |
| STUN keepalive | - | UDP | ~100 字节 / 10 秒 | **~80 bps** |
| MQTT 信令 | JSON | TCP/TLS | 建连后极少流量 | **< 1 kbps** |

### 4.2 JPEG/DataChannel 带宽详细估算

| 分辨率 | JPEG quality | 帧大小 | 帧率 | 带宽 |
|--------|-------------|--------|------|------|
| QVGA 320x240 | 15 | ~8 KB | 5 fps | ~320 kbps |
| QVGA 320x240 | 15 | ~8 KB | 10 fps | ~640 kbps |
| VGA 640x480 | 10 | ~25 KB | 10 fps | ~2 Mbps |
| VGA 640x480 | 10 | ~25 KB | 20 fps | ~4 Mbps |

### 4.3 RTP 协议开销

| 层 | 开销 |
|----|------|
| RTP header | 12 字节 |
| SRTP auth tag | 10 字节 |
| UDP header | 8 字节 |
| IP header | 20 字节 |
| **总开销/包** | **50 字节** |

对于 G.711 音频（20ms 帧，160 字节 payload），协议开销约 50/(160+50) = **24%**。

### 4.4 SCTP/DTLS 协议开销 (DataChannel)

| 层 | 开销 |
|----|------|
| SCTP header | 12 字节 |
| SCTP DATA chunk header | 16 字节 |
| DTLS record header | 13 字节 |
| UDP header | 8 字节 |
| IP header | 20 字节 |
| **总开销/包** | **~69 字节** |

> 大于 SCTP_MTU (1200 字节) 的数据会被 SCTP 分片，每个分片都有独立的 chunk header 开销。

---

## 5. DataChannel 吞吐量限制

### 5.1 SCTP 分片机制

DataChannel 数据通过 SCTP over DTLS over UDP 传输。关键参数：

```
SCTP_MTU = 1200 字节 (SCTP 层单个 chunk 的最大数据载荷)
CONFIG_MTU = 1300 字节 (DTLS 层单次写入最大值)
```

当发送的数据大于 SCTP_MTU 时，会被拆分成多个 SCTP DATA chunk：

| 原始数据大小 | SCTP 分片数 | 实际 UDP 包数 | 有效载荷率 |
|------------|-----------|-------------|----------|
| 500 字节 | 1 | 1 | ~88% |
| 1200 字节 | 1 | 1 | ~95% |
| 5 KB | 5 | 5 | ~93%（估算值） |
| 10 KB | 9 | 9 | ~93%（估算值） |
| 20 KB | 17 | 17 | ~94%（估算值） |

### 5.2 usrsctp vs 内置 sctp 的差异

| 特性 | usrsctp (Generic/RPi) | 内置 sctp.c (ESP32/Pico) |
|------|----------------------|------------------------|
| 代码量 | ~30000 行 | ~660 行 |
| Flash 占用 | ~100-150 KB（估算值） | ~4-6 KB（估算值） |
| 拥塞控制 | 完整 (RFC 4960) | 无 |
| 有序/无序传输 | 支持 | 部分支持 |
| 多流 (multi-stream) | 支持 | 支持 (最多 5 个流) |
| 分片/重组 | 支持 | 支持 |
| FORWARD-TSN | 支持 | 支持 |
| 适用场景 | 资源充足的平台 | 资源受限的嵌入式平台 |

**内置 sctp.c 的局限**：
- 没有拥塞控制，高速发送时可能导致网络拥塞和丢包
- ESP32 上高帧率发送 JPEG 时会出现 `Failed to sendto`，本质是 lwIP UDP 发送缓冲区满

### 5.3 ESP32 DataChannel 吞吐上限

ESP32 通过 DataChannel 发送 JPEG 帧的理论吞吐上限（估算值）：

```
假设条件：
- Wi-Fi 有效带宽: ~5 Mbps (802.11n, 实际环境)
- SCTP/DTLS/UDP 开销: ~7%
- lwIP 发送缓冲压力: 进一步降低
- 实际可用: ~2-3 Mbps (估算值)

即：QVGA JPEG (~8KB) x 10fps = ~640 kbps（可稳定运行）
    VGA JPEG (~25KB) x 15fps = ~3 Mbps（接近上限，可能丢帧）
```

---

## 6. 优化建议

### 6.1 降低分辨率和帧率

这是最直接有效的优化手段。

```c
// ESP32 camera.c 中的配置
#define CAMERA_FRAME_SIZE  FRAMESIZE_QVGA   // 320x240，推荐 2MB PSRAM
#define CAMERA_JPEG_QUALITY 15              // 1-63，数字越大质量越低、帧越小
#define CAMERA_FB_COUNT    1                // 帧缓冲数量，1 = 最省内存
#define CAMERA_TARGET_FPS  10               // 目标帧率
```

| 调整方向 | 措施 | 效果 |
|---------|------|------|
| 降分辨率 | QVGA -> QQVGA (160x120) | 帧大小减小约 75% |
| 降帧率 | 10fps -> 5fps | 带宽减半 |
| 降 JPEG quality | 15 -> 20 | 帧大小减小约 20-30% |
| 减少帧缓冲 | fb_count = 1 | 节省一帧的 PSRAM |

### 6.2 调整 JPEG quality 参数

ESP-IDF `esp_camera` 的 `jpeg_quality` 参数范围为 0-63：
- 值越小 = 质量越高、文件越大
- 值越大 = 质量越低、文件越小

| jpeg_quality | QVGA 帧大小 (典型) | 画面质量 |
|-------------|------------------|---------|
| 5 | 15-25 KB | 高 |
| 10 | 10-18 KB | 中高 |
| 15 | 5-12 KB | 中 |
| 25 | 3-8 KB | 低 |
| 40 | 2-5 KB | 很低 |

> 以上帧大小为估算值，实际大小取决于拍摄场景的复杂度。

### 6.3 缓冲区大小调优

#### ESP32 缓冲区建议

```c
// CMakeLists.txt 中定义
CONFIG_DATA_BUFFER_SIZE=102400   // 100KB，用于 DataChannel 大帧传输
CONFIG_AUDIO_BUFFER_SIZE=8096    // ~8KB，音频缓冲
CONFIG_SDP_BUFFER_SIZE=8096      // ~8KB，SDP 缓冲
```

如果不需要传输大帧 JPEG：
```c
CONFIG_DATA_BUFFER_SIZE=8192    // 缩小到 8KB，节省 ~92KB heap
```

#### Pico W 缓冲区（已经是最小配置）

```c
CONFIG_DATA_BUFFER_SIZE=512      // 仅适合小消息 (ping/pong)
CONFIG_AUDIO_BUFFER_SIZE=2048    // 2KB 音频缓冲
CONFIG_HTTP_BUFFER_SIZE=1024     // 1KB HTTP 缓冲
CONFIG_SDP_BUFFER_SIZE=4096      // 4KB SDP 缓冲
```

### 6.4 关闭不需要的功能

#### 关闭信令模块

如果使用自定义信令（例如手动交换 SDP），可以关闭内置的 MQTT/HTTP 信令：

```c
#define DISABLE_PEER_SIGNALING 1
```

**节省**：
- 不编译 `peer_signaling.c` (~552 行)
- 不链接 coreHTTP (~10-15 KB) 和 coreMQTT (~15-20 KB)
- 节省 `CONFIG_MQTT_BUFFER_SIZE` (4KB) + `CONFIG_HTTP_BUFFER_SIZE` (4KB) 堆内存

#### 使用内置 SCTP (嵌入式平台)

```c
CONFIG_USE_USRSCTP=0   // ESP32 和 Pico 已默认使用
```

**节省**：~100-150 KB Flash（估算值）

#### 关闭 IPv6

```c
#define CONFIG_IPV6 0  // 默认已关闭
```

#### 选择合适的 RSA 密钥长度

```c
// mbedtls 2.x 模式使用 512 bit RSA (Pico)
#define CONFIG_MBEDTLS_2_X 1    // RSA_KEY_LENGTH = 512
// mbedtls 3.x 模式使用 1024 bit RSA (ESP32, Generic)
#define CONFIG_MBEDTLS_2_X 0    // RSA_KEY_LENGTH = 1024
```

512 bit RSA 安全性较低但握手内存消耗更小，适合极端内存受限的场景。

### 6.5 ESP32 特定优化

#### lwIP 配置

```
CONFIG_LWIP_TCP_SND_BUF_DEFAULT=5744
CONFIG_LWIP_TCP_WND_DEFAULT=5744
CONFIG_ESP_WIFI_STATIC_TX_BUFFER_NUM=32
```

#### 利用 PSRAM

```
CONFIG_SPIRAM=y
CONFIG_MBEDTLS_EXTERNAL_MEM_ALLOC=y   // mbedtls 分配使用 PSRAM
```

将 mbedtls 的大块内存分配放到 PSRAM 上，可以释放宝贵的内部 SRAM。

#### 任务核心绑定

ESP32 示例中的任务分配策略：

| 任务 | 绑定核心 | 优先级 | 说明 |
|------|---------|-------|------|
| app_main (信令) | 自动 | 默认 | 运行 `peer_signaling_loop()` |
| camera_task | Core 1 | 8 | JPEG 采集 + DataChannel 发送 |
| peer_connection_task | Core 1 | 5 | DTLS/SCTP 处理 |
| audio_task (S3) | Core 0 | 7 | 音频采集 + RTP 发送 |

#### 看门狗配置

```
CONFIG_ESP_TASK_WDT_CHECK_IDLE_TASK_CPU1=n   // 关闭 Core 1 空闲任务看门狗
```

高负载时 Core 1 的 idle task 可能长时间无法运行，关闭其看门狗检测可避免误触发重启。

### 6.6 性能监控

#### ESP32 帧率监控

ESP32 camera_task 中每 100 帧打印一次实际 FPS：

```c
if ((fps % 100) == 0) {
    curr_time = get_timestamp();
    ESP_LOGI(TAG, "Camera FPS=%.2f",
             1000.0f / (float)(curr_time - last_time) * 100.0f);
    last_time = curr_time;
}
```

#### ESP32 堆内存监控

```c
ESP_LOGI(TAG, "[APP] Free memory: %d bytes", esp_get_free_heap_size());
```

建议在 DTLS 握手前后各打印一次，确认内存水位安全。

#### Pico W 音频吞吐监控

Pico 示例中每秒打印音频比特率：

```c
printf("AUDIO_BUFFER_FRAMES: %d, bps: %d\n",
       AUDIO_BUFFER_FRAMES,
       1000 * total_bytes * 8 / (current_time - last_time));
```

---

## 附录：配置宏速查表

| 宏名 | 默认值 | 说明 |
|------|-------|------|
| `SCTP_MTU` | 1200 | SCTP 层分片阈值 (字节) |
| `CONFIG_MTU` | 1300 | DTLS 层最大传输单元 (字节) |
| `CONFIG_SDP_BUFFER_SIZE` | 8096 | SDP 缓冲区大小 (字节) |
| `CONFIG_MQTT_BUFFER_SIZE` | 4096 | MQTT 缓冲区大小 (字节) |
| `CONFIG_HTTP_BUFFER_SIZE` | 4096 | HTTP 缓冲区大小 (字节) |
| `CONFIG_MAX_NALU_SIZE` | 10240 | H264 NAL 单元最大值 (字节) |
| `CONFIG_KEEPALIVE_TIMEOUT` | 10000 | STUN keepalive 超时 (毫秒) |
| `CONFIG_TLS_READ_TIMEOUT` | 3000 | DTLS 读取超时 (毫秒) |
| `CONFIG_AUDIO_DURATION` | 20 | 音频帧时长 (毫秒) |
| `CONFIG_USE_USRSCTP` | 1 | 使用 usrsctp 库 (0=内置 sctp.c) |
| `CONFIG_USE_LWIP` | 0 | 使用 lwIP 网络栈 (嵌入式=1) |
| `CONFIG_DTLS_USE_ECDSA` | 0 | DTLS 使用 ECDSA (aiortc 兼容) |
| `CONFIG_MBEDTLS_2_X` | 0 | 使用 mbedtls 2.x API (Pico=1) |
| `RSA_KEY_LENGTH` | 1024/512 | RSA 密钥位数 (mbedtls 3.x=1024, 2.x=512) |
| `CONFIG_IPV6` | 0 | 启用 IPv6 |
| `DISABLE_PEER_SIGNALING` | 未定义 | 禁用内置 MQTT/HTTP 信令 |
| `AGENT_MAX_CANDIDATES` | 10 | 最大 ICE 候选者数 |
| `AGENT_MAX_CANDIDATE_PAIRS` | 100 | 最大 ICE 候选者对数 |
| `SCTP_MAX_STREAMS` | 5 | 最大 SCTP 流数 (DataChannel 数) |
