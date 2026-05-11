# 05 跨平台排障 FAQ

本文档按症状分类组织，覆盖 libpeer 在各平台（Linux/Generic、ESP32、Pico W、Raspberry Pi）上的常见问题。每个条目包含症状、原因、解决方案，以及相关日志信息。

> **连接状态速查表**
>
> | 值 | 枚举名 | 含义 |
> |:--:|--------|------|
> | 0 | `PEER_CONNECTION_CLOSED` | 已关闭 |
> | 1 | `PEER_CONNECTION_NEW` | 新建 |
> | 2 | `PEER_CONNECTION_CHECKING` | ICE 连通性检查中 |
> | 3 | `PEER_CONNECTION_CONNECTED` | ICE 连通（至少一条路径可用） |
> | 4 | `PEER_CONNECTION_COMPLETED` | ICE 完成（所有候选对检查完毕） |
> | 5 | `PEER_CONNECTION_FAILED` | ICE 失败 |
> | 6 | `PEER_CONNECTION_DISCONNECTED` | 连接断开 |

---

## 编译问题

### FAQ-01: 子模块缺失，找不到 mbedtls / libsrtp / cJSON

**症状**

编译时报错找不到头文件或库：

```
fatal error: mbedtls/ssl.h: No such file or directory
fatal error: srtp2/srtp.h: No such file or directory
fatal error: cJSON.h: No such file or directory
```

或者 `third_party/` 目录下某些文件夹为空。

**原因**

克隆仓库时忘记使用 `--recursive` 参数，导致 git submodule（mbedtls、libsrtp、usrsctp、cJSON、coreHTTP、coreMQTT）���有被拉取。

**解决方案**

```bash
# 方法一：重新克隆
git clone --recursive https://github.com/sepfy/libpeer

# 方法二：在已有仓库中补拉 submodule
cd libpeer
git submodule update --init --recursive
```

验证 `third_party/` 下每个子目录都不为空。

---

### FAQ-02: ESP-IDF 版本不匹配

**症状**

ESP32 项目编译报错，常见表现包括：

- CMake 配置阶段报未知组件或函数
- `idf_component_register` 参数错误
- `managed_components` 中的组件不兼容

```
CMake Error: idf_component_register ... unknown argument
```

**原因**

libpeer 的 ESP32 示例需要 ESP-IDF v5.2 或更高版本。低版本 IDF 的组件管理器和 CMake API 与项目不兼容。`sdkconfig.defaults` 文件头部也注明了 `ESP-IDF 5.2.2`。

**解决方案**

1. 检查当前 IDF 版本：
   ```bash
   idf.py --version
   ```
2. 如果版本低于 v5.2，升级 ESP-IDF：
   ```bash
   cd ~/esp/esp-idf
   git fetch --all --tags
   git checkout v5.2.2  # 或更新的版本
   git submodule update --init --recursive
   ./install.sh
   source export.sh
   ```

---

### FAQ-03: Pico W 编译 libsrtp 类型错误

**症状**

在 Pico W (RP2040) 上编译 libsrtp 时出现类型相关的编译错误：

```
error: implicit conversion changes signedness: 'unsigned int' to 'uint32_t'
error: incompatible types for PRIx64
```

**原因**

RP2040 是 32 位平台，libsrtp 中部分代码使用了 `unsigned int` 而非标准的 `uint32_t`，在 32 位平台上会导致类型不匹配。此外 `PRIx64` 格式化宏在该平台上也需要特殊处理。

**解决方案**

Pico 的 CMakeLists.txt 已经通过编译定义做了适配：

```cmake
target_compile_definitions(srtp PRIVATE
  HAVE_CONFIG_H
  PRIx64=PRIx32
)
```

如果仍有编译问题，检查是否使用了正确的 Pico CMakeLists.txt（位于 `examples/pico/CMakeLists.txt`），不要使用根目录的 CMakeLists 来为 Pico 编译。

如果在源码中遇到 `unsigned int` 与 `uint32_t` 不匹配的警告，需要在 libsrtp 源码中手动将相关的 `unsigned int` 改为 `uint32_t`。

---

### FAQ-04: mbedtls DTLS-SRTP 功能未启用

**症状**

DTLS 握手失败，日志中可能出现：

```
mbedtls_ssl_conf_dtls_srtp_protection_profiles failed
```

或者 DTLS 握手后无法导出 SRTP 密钥。

**原因**

mbedtls 默认配置中 `MBEDTLS_SSL_DTLS_SRTP` 宏是被注释掉的。libpeer 的根 CMakeLists.txt 会自动执行 patch（取消注释该宏），但以下情况可能导致 patch 未生效：

- 手动构建 mbedtls 而非使用 CMake
- 使用预编译的 mbedtls 系统库
- 在 CMake 配置后手动还原了 mbedtls 源码

**解决方案**

1. **使用 CMake 构建（推荐）** -- CMakeLists.txt 会自动 patch：
   ```cmake
   # 根 CMakeLists.txt 中已包含此逻辑：
   string(REPLACE "//#define MBEDTLS_SSL_DTLS_SRTP"
                   "#define MBEDTLS_SSL_DTLS_SRTP" ...)
   ```
   确保使用项目根目录的 CMake 构建即可。

2. **手动修复** -- 编辑 `third_party/mbedtls/include/mbedtls/mbedtls_config.h`：
   ```c
   // 找到这行，去掉前面的注释符号
   // 修改前:
   //#define MBEDTLS_SSL_DTLS_SRTP
   // 修改后:
   #define MBEDTLS_SSL_DTLS_SRTP
   ```

3. **ESP32 平台** -- 需要在 `sdkconfig` 中启用：
   ```
   CONFIG_MBEDTLS_SSL_PROTO_DTLS=y
   ```
   `sdkconfig.defaults` 已包含此配置。

---

## 信令连接问题

### FAQ-05: MQTT URL 格式错误

**症状**

信令连接失败，日志中出现：

```
WARN: Invalid URL: <你输入的URL>
```

或者连接立即返回失败。

**原因**

libpeer 信令 URL 必须使用正确的协议前缀。`peer_signaling_resolve_url()` 只识别以下四种格式：

- `mqtt://` -- MQTT 明文
- `mqtts://` -- MQTT over TLS
- `http://` -- WHIP 明文
- `https://` -- WHIP over TLS

从测试网站 (https://sepfy.github.io/libpeer) 复制的 URL 已经包含了正确的协议前缀。

**解决方案**

1. 打开 https://sepfy.github.io/libpeer 获取正确的信令 URL
2. 确认 URL 以 `mqtt://` 或 `mqtts://` 开头（MQTT 信令）或以 `http://` / `https://` 开头（WHIP 信令）
3. ESP32 中通过 `menuconfig` 配置的 `CONFIG_SIGNALING_URL` 需要包含完整的协议前缀
4. 示例：
   ```
   # 正确
   mqtt://broker.example.com/topic
   mqtts://broker.example.com:8883/topic

   # 错误
   broker.example.com/topic
   ws://broker.example.com/topic
   ```

---

### FAQ-06: 信令返回 404 或连接被拒绝

**症状**

信令连接后无法获取 offer/answer，HTTP 模式下返回 404：

```
HTTP response status: 404
```

或 MQTT 连接成功但没有收到任何消息。

**原因**

- 测试网站生成的 URL 具有时效性，过期后不可用
- URL 复制不完整或被截断
- WHIP 模式下 endpoint 路径不正确

**解决方案**

1. 重新从 https://sepfy.github.io/libpeer 获取新的 URL
2. 确认完整复制了 URL（包括路径和 token 部分）
3. 如果使用自建 MQTT broker，检查 broker 是否正常运行且端口可访问
4. 检查网络防火墙是否放行了 MQTT 端口（1883 或 8883）

---

### FAQ-07: 信令连通但无 offer/answer 交换

**症状**

MQTT 连接成功（日志显示连接已建立），但状态始终停留在 `PEER_CONNECTION_NEW`（状态 1），没有收到远端的 offer。

**原因**

- MQTT topic 订阅不匹配：设备端和浏览器端必须使用对应的 pub/sub topic
- 设备连接成功后浏览器还没有点击 Connect
- 浏览器端信令消息发送到了错误的 topic
- token 不匹配

**解决方案**

1. 确认设备端和浏览器端使用的是同一个 URL/topic
2. 确保设备连接信令后**再**在浏览器点击 Connect
3. 如果使用 ESP32，检查串口日志中 URL 和 Token 的打印输出：
   ```
   ============= Configuration =============
    URL   : mqtt://...
    Token : ...
   =========================================
   ```
   确认这些值与浏览器端一致
4. 如果使用 WHIP 模式，WHIP 是 HTTP POST，设备需要主动轮询或被动等待

---

## ICE / 连通性问题

### FAQ-08: 状态卡在 2 (CHECKING)

**症状**

日志显示：

```
PeerConnectionState: 2
```

状态停留在 `PEER_CONNECTION_CHECKING` 并长时间不变，最终可能跳到 5 (FAILED)。

**原因**

ICE 连通性检查正在进行但始终无法完成。可能原因：

- STUN 服务器不可达
- ICE candidate 没有正确交换（信令问题）
- 防火墙阻止了 UDP 流量
- 双方 ICE ufrag/upwd 不匹配

**解决方案**

1. 检查 STUN 服务器是否可达：
   ```bash
   # Linux 上测试
   nmap -sU -p 19302 stun.l.google.com
   ```
2. 确认信令交换正常（offer/answer 都已成功送达）
3. 检查防火墙是否放行 UDP 流量（WebRTC 使用随机 UDP 端口）
4. 尝试更换 STUN 服务器：
   ```c
   .ice_servers = {
       {.urls = "stun:stun.l.google.com:19302"},
       // 或尝试其他 STUN 服务器
       {.urls = "stun:stun1.l.google.com:19302"},
   },
   ```

---

### FAQ-09: 状态从 2 跳到 5 (FAILED)

**症状**

日志显示状态从 CHECKING 直接变为 FAILED：

```
PeerConnectionState: 2
PeerConnectionState: 5
```

或回调中 `state` 直接变为 `PEER_CONNECTION_FAILED`。

**原因**

ICE 连通性检查完成但所有候选对均失败。常见原因：

- **对称 NAT**（Symmetric NAT）：STUN 无法穿透对称 NAT，需要 TURN 服务器中继
- **STUN 服务器不可达**：无法获取服务器反射候选（Server Reflexive Candidate）
- **双方都在严格的 NAT/防火墙后**
- **网络环境不允许 UDP**

**解决方案**

1. **添加 TURN 服务器**（最可靠的解决方案）：
   ```c
   PeerConfiguration config = {
       .ice_servers = {
           {.urls = "stun:stun.l.google.com:19302"},
           {
               .urls = "turn:your-turn-server.com:3478",
               .username = "username",
               .credential = "password",
           },
       },
       // ...
   };
   ```
2. 检查路由器 NAT 类型，如果是对称 NAT 则必须使用 TURN
3. 先在局域网内测试，确认代码逻辑正确后再测试 NAT 穿透

---

### FAQ-10: 手机 5G / VPN / 远程访问失败

**症状**

局域网内可以正常连接，但通过手机 5G 网络、VPN 或远程网络访问时连接失败，状态停在 2 (CHECKING) 或跳到 5 (FAILED)。

**原因**

- 手机 5G 网络通常使用运营商级 NAT (CGNAT)，属于对称 NAT，STUN 无法穿透
- VPN 会改变网络拓扑，UDP 端口映射可能被阻止
- 远程网络的防火墙策略可能阻止 UDP
- 运营商可能对 UDP 流量做了限制

**解决方案**

1. **必须配置 TURN 服务器**，这是跨运营商 NAT 的唯一可靠方案
2. 可以使用开源 TURN 服务器如 [coturn](https://github.com/coturn/coturn)：
   ```bash
   # 在公网服务器上部署 coturn
   sudo apt install coturn
   ```
3. 配置 ICE 服务器时同时包含 STUN 和 TURN：
   ```c
   .ice_servers = {
       {.urls = "stun:stun.l.google.com:19302"},
       {
           .urls = "turn:your-server.com:3478",
           .username = "user",
           .credential = "pass",
       },
   },
   ```
4. 也可以考虑使用商业 TURN 服务（如 Twilio、Xirsys）

---

### FAQ-11: mDNS candidate 无法解析

**症状**

ICE 候选交换中收到了 mDNS 格式的候选地址（如 `xxxx-xxxx-xxxx.local`），但无法解析：

```
WARN: Failed to resolve mDNS address
```

导致该候选对无法建立连接。

**原因**

- mDNS（`.local` 地址）只在局域网内有效，依赖组播 DNS（224.0.0.251:5353）
- 5G/4G 蜂窝网络不支持 mDNS
- 不同子网之间 mDNS 组播无法到达
- 部分浏览器出于隐私考虑会将本地 IP 替换为 mDNS 地址

**解决方案**

1. 如果是局域网访问，确认设备与浏览器在同一子网
2. mDNS 解析有 3 次重试机制（每次 1 秒超时），如果超时说明 mDNS 不可达
3. 如果是远程访问，mDNS 候选不可用是正常的，连接应该依赖 STUN/TURN 获取的候选
4. 如果所有候选都是 mDNS 格式且无法解析，需要确认是否有其他类型的候选（host/srflx/relay）

---

## DTLS / 安全问题

### FAQ-12: DTLS 握手超时

**症状**

ICE 连通后（状态到达 3 或更高），但 DTLS 握手无法完成，连接最终失败。日志中可能出现：

```
mbedtls_ssl_handshake returned -0x6800
ssl_tls.c: timeout
```

**原因**

- ICE 通路虽然建立但不稳定（丢包率高）
- mbedtls 配置不正确（DTLS-SRTP 未启用，参见 FAQ-04）
- DTLS 握手包太大被 MTU 截断
- 对端不支持 DTLS 1.2 或所选密码套件

**解决方案**

1. 首先确认 ICE 连通性没有问题（参见 FAQ-08/09）
2. 检查 mbedtls 是否正确启用了 DTLS-SRTP（参见 FAQ-04）
3. 在 ESP32 上确认 `sdkconfig` 包含：
   ```
   CONFIG_MBEDTLS_SSL_PROTO_DTLS=y
   ```
4. 如果使用自编译 mbedtls，确认编译时 `MBEDTLS_SSL_DTLS_SRTP` 宏已启用
5. 可以尝试启用 mbedtls 调试日志来定位问题（`CONFIG_MBEDTLS_DEBUG` 设为 1）

---

### FAQ-13: ESP32 DTLS 握手栈溢出

**症状**

ESP32 上 DTLS 握手阶段出现栈溢出，设备重启或报错：

```
***ERROR*** A stack overflow in task "main" has been detected.
abort() was called at PC 0x...
```

或者在 peer_connection_loop / peer_connection_task 中出现未知崩溃。

**原因**

mbedtls 的 DTLS 握手过程需要较大的栈空间（RSA 密钥生成、证书解析等操作）。FreeRTOS 默认的 task stack size 往往不够。

libpeer 在 ESP32 上使用 RSA 1024 位密钥（`RSA_KEY_LENGTH 1024`），握手过程栈消耗较大。

**解决方案**

1. 增加 main task 栈大小，在 `sdkconfig` 或 `sdkconfig.defaults` 中设置：
   ```
   CONFIG_ESP_MAIN_TASK_STACK_SIZE=12288
   ```
   ESP32 示例默认已设置为 12288。

2. peer_connection_task 栈大小至少 8192：
   ```c
   xTaskCreatePinnedToCore(peer_connection_task, "peer_connection",
                           8192,  // 至少 8192
                           NULL, 5, &xPcTaskHandle, 1);
   ```

3. 增加 pthread 默认栈大小：
   ```
   CONFIG_PTHREAD_TASK_STACK_SIZE_DEFAULT=8192
   ```

4. 如果仍然栈溢出，可以尝试增大到 16384 或启用栈溢出检测来定位具体的任务：
   ```
   CONFIG_FREERTOS_CHECK_STACKOVERFLOW_CANARY=y
   ```

---

## 媒体 / 数据问题

### FAQ-14: DataChannel 连通但无画面

**症状**

连接状态到达 `PEER_CONNECTION_COMPLETED`（状态 4），DataChannel 也已 onopen，但浏览器端无画面显示。

```
PeerConnectionState: 4
Datachannel opened
```

**原因**

- Camera 初始化失败，`esp_camera_fb_get()` 返回 NULL
- JPEG 帧获取失败
- 发送条件未满足（`eState != PEER_CONNECTION_COMPLETED || !gDataChannelOpened`）
- 浏览器端没有正确处理接收到的二进制数据

**解决方案**

1. 检查串口日志是否有 camera 相关错误：
   ```
   Camera Init Failed
   Camera capture failed
   ```
2. 确认 camera 初始化在 `peer_connection_create` 之前调用
3. 确认 camera model 的选择正确（在 `menuconfig` 中选择对应的开发板）
4. 检查 camera 帧格式是否为 JPEG：
   ```c
   .pixel_format = PIXFORMAT_JPEG,
   ```
5. 在浏览器端确认 DataChannel 的 `binaryType` 设置为 `"arraybuffer"`，并正确将接收的数据渲染为图片

---

### FAQ-15: 画面卡顿 / 花屏

**症状**

浏览器端能显示画面，但出现明显卡顿、花屏、图像撕裂或间歇性黑屏。

**原因**

- JPEG 帧太大，超过了 DataChannel/SCTP MTU，导致分片和重传
- 帧率过高导致发送缓冲区拥塞
- 网络带宽不足以承载当前帧率和分辨率

**解决方案**

1. 降低分辨率，使用 QVGA (320x240) 而非 VGA (640x480)：
   ```c
   .frame_size = FRAMESIZE_QVGA,
   ```
2. 降低 JPEG 质量（数值越大质量越低）：
   ```c
   .jpeg_quality = 15,  // 范围 0-63，越大压缩率越高
   ```
3. 降低帧率：
   ```c
   #define CAMERA_TARGET_FPS 10  // 降到 10fps
   ```
4. 对于资源受限设备（如 ESP32-CAM AI-Thinker），建议使用 QVGA + 质量 15 + 10fps 的配置，这也是示例代码中的默认配置
5. 减少 frame buffer 数量以节省内存：
   ```c
   .fb_count = 1,
   ```

---

### FAQ-16: `Failed to sendto: Not enough space`

**症状**

日志频繁出现：

```
ERROR: Failed to sendto: Not enough space
```

或 ESP32 上出现类似警告：

```
DataChannel send congested, dropping JPEG frame. failures=N, frame_size=XXXX
```

**原因**

- UDP 发送缓冲区已满，系统的 socket 发送缓冲区无法容纳新��数据包
- 在 ESP32 (lwIP) 上，lwIP 的 TCP/UDP 缓冲区大小有限
- 发送速率超过了网络实际吞吐能力
- JPEG 帧太大，一帧就占满了缓冲区

**解决方案**

1. **降低发送频率**（最直接有效）：
   ```c
   #define CAMERA_TARGET_FPS 5  // 进一步降低帧率
   ```
2. **降低帧大小**：降低分辨率和 JPEG 质量（参见 FAQ-15）
3. **ESP32 lwIP 缓冲区调整**（在 `sdkconfig` 中）：
   ```
   CONFIG_LWIP_TCP_SND_BUF_DEFAULT=5744
   CONFIG_LWIP_TCP_WND_DEFAULT=5744
   ```
4. **Linux 系统**可以增大 socket 缓冲区：
   ```bash
   sudo sysctl -w net.core.wmem_max=2097152
   sudo sysctl -w net.core.wmem_default=262144
   ```
5. 示例代码中已经实现了发送失败的降级处理（每 20 次失败才打印一次日志），这是预期行为，不是严重错误，但频繁出现则说明需要降低发送速率

---

### FAQ-17: 音频无声

**症状**

视频连接正常但没有音频，或音频全是噪声。

**原因**

- Codec 不匹配：设备端配置了 PCMA 但浏览器端不支持，或反之
- 硬件音频设备未正确连接或初始化
- 音频采样率不匹配
- 音频 task 没有启动

**解决方案**

1. 确认 codec 配置正确，libpeer 支持以下音频 codec：
   ```c
   CODEC_PCMA,  // G.711 A-law
   CODEC_PCMU,  // G.711 mu-law
   ```
2. ESP32 上确认音频初始化正常且对应的 task 已启动：
   ```c
   audio_init();
   // audio_task 应该被创建并运行
   ```
   注意 ESP32 示例中只有 `CONFIG_ESP32S3_XIAO_SENSE` 会启用音频。
3. Raspberry Pi 上检查 ALSA 设备名是否正确：
   ```c
   // 默认设备名
   "plughw:seeed2micvoicec,0"
   ```
   使用 `arecord -l` 确认实际设备名。
4. Pico W 上确认 I2S 配置和 DMA 中断是否正常
5. 确认音频采样率为 8000Hz（G.711 标准）

---

## ESP32 特有问题

### FAQ-18: Camera 初始化失败

**症状**

启动后日志显示：

```
Camera Init Failed
```

`esp_camera_init()` 返回错误。

**原因**

- Camera 引脚配置与实际硬件不匹配
- 在 `menuconfig` 中选择了错误的 camera model
- Camera 模块硬件损坏或接触不良
- 电源不足（某些 camera 模块需要较大电流）

**解决方案**

1. 在 `menuconfig` 中确认选择了正确的 camera model：
   ```
   Peer Example Configuration → Camera model
   ```
   支持的型号：
   - ESP32-CAM AI-Thinker (`CONFIG_ESP32_AI_THINKER_CAM`)
   - ESP32-EYE (`CONFIG_ESP32_EYE`)
   - ESP32S3-EYE (`CONFIG_ESP32S3_EYE`)
   - M5STACK-CAMERA-B (`CONFIG_ESP32_M5STACK_CAMERA_B`)
   - ESP32S3-XIAO-SENSE (`CONFIG_ESP32S3_XIAO_SENSE`)

2. 确认引脚定义与你的开发板一致（参见 `camera.c` 中各型号的引脚定义）
3. 如果使用自定义开发板，需要修改 `camera.c` 中的引脚定义
4. 检查 camera 排线是否松动
5. 确保电源供电充足（USB 供电可能不足，尝试使用独立 5V 电源）

---

### FAQ-19: PSRAM 不够

**症状**

ESP32 运行时内存不足，Camera 初始化或运行过程中报错：

```
PSRAM: Not enough memory
```

或者 `esp_get_free_heap_size()` 返回的可用内存很少。

**原因**

- Camera frame buffer 占用大量 PSRAM
- 较高的分辨率和多个 frame buffer 消耗更多内存
- 部分 ESP32 模块只有 2MB PSRAM
- mbedtls 也被配置为使用外部 PSRAM（`CONFIG_MBEDTLS_EXTERNAL_MEM_ALLOC=y`）

**解决方案**

1. 如果 PSRAM 只有 2MB，使用最保守的配置：
   ```c
   .frame_size = FRAMESIZE_QVGA,    // 320x240
   .jpeg_quality = 15,               // 较高压缩
   .fb_count = 1,                    // 只用 1 个 frame buffer
   ```
2. 在 `sdkconfig` 中确认 PSRAM 已启用：
   ```
   CONFIG_SPIRAM=y
   CONFIG_SPIRAM_MODE_OCT=y  # 8线模式（ESP32-S3）
   ```
3. 监控运行时内存使用：
   ```c
   ESP_LOGI(TAG, "Free memory: %d bytes", esp_get_free_heap_size());
   ```
4. 如果使用 ESP32-S3 且有 8MB PSRAM，可以适当提高分辨率和 frame buffer 数量

---

### FAQ-20: Stack overflow（栈溢出）

**症状**

设备运行时突然重启，日志中出现：

```
***ERROR*** A stack overflow in task "xxx" has been detected.
```

**原因**

FreeRTOS task 的栈空间不足。libpeer 的各个 task 对栈的需求如下：

- `peer_connection` task：需要至少 8192 字节（DTLS 握手消耗大）
- `camera` task：需要至少 4096 字节
- `audio` task：需要至少 8192 字节（使用 PSRAM 分配栈）
- `main` task：需要至少 12288 字节

**解决方案**

1. 调整各 task 的栈大小（参考 `app_main.c` 中的默认值）：
   ```c
   // peer_connection task
   xTaskCreatePinnedToCore(peer_connection_task, "peer_connection",
                           8192, NULL, 5, &xPcTaskHandle, 1);

   // camera task
   xTaskCreatePinnedToCore(camera_task, "camera",
                           4096, NULL, 8, &xCameraTaskHandle, 1);
   ```
2. main task 栈大小在 `sdkconfig` 中配置：
   ```
   CONFIG_ESP_MAIN_TASK_STACK_SIZE=12288
   ```
3. 对于音频 task，示例代码将栈分配在 PSRAM 中：
   ```c
   StackType_t* stack_memory = (StackType_t*)heap_caps_malloc(
       8192 * sizeof(StackType_t), MALLOC_CAP_SPIRAM);
   ```
4. 启用栈溢出检测帮助定位问题：
   ```
   CONFIG_FREERTOS_CHECK_STACKOVERFLOW_CANARY=y
   ```

---

## Pico W 特有问题

### FAQ-21: WiFi 连接失败

**症状**

Pico W 启动后持续输出：

```
Connecting to Wi-Fi...
failed to connect.
```

无法连接到 WiFi 网络。

**原因**

- `WIFI_SSID` 和 `WIFI_PASSWORD` 环境变量未设置或不正确
- WiFi 网络不可用或信号弱
- Pico W 不支持 5GHz WiFi（仅支持 2.4GHz）
- WiFi 加密方式不匹配（代码中使用 `CYW43_AUTH_WPA2_AES_PSK`）

**解决方案**

1. 编译前设置环境变量：
   ```bash
   export WIFI_SSID="你的WiFi名称"
   export WIFI_PASSWORD="你的WiFi密码"
   ```
   或在 CMake 中定义。
2. 确认 WiFi 为 2.4GHz 网络
3. 确认 WiFi 使用 WPA2-PSK 加密
4. 如果 100 秒内连接失败会自动重试，检查 WiFi 路由器是否开启了 MAC 地址过滤
5. 确认 `cyw43_arch_init()` 返回成功

---

### FAQ-22: 内存不足

**症状**

Pico W 运行时崩溃、HardFault 或行为异常。可能出现：

```
Allocation failed
```

或者直接挂死无输出。

**原因**

RP2040 只有 264KB SRAM，是所有支持平台中内存最少的。WebRTC 的协议栈（ICE + DTLS + SCTP）本身就有较大的内存开销。

**解决方案**

1. 减少不必要的功能，只启用需要的 codec 和 DataChannel
2. 降低缓冲区大小（在编译时通过宏定义）：
   ```c
   CONFIG_MQTT_BUFFER_SIZE   // 默认 4096
   CONFIG_SDP_BUFFER_SIZE    // 默认 8096
   CONFIG_HTTP_BUFFER_SIZE   // 默认 4096
   ```
3. Pico 上避免使用大帧的视频传输，适合音频 + DataChannel 场景
4. 使用 `DATA_CHANNEL_STRING` 而非 `DATA_CHANNEL_BINARY` 可以减少少量开销
5. 监控内存使用：
   ```c
   printf("Free heap: %d\n", xPortGetFreeHeapSize());
   ```
6. 调整 FreeRTOS 的堆大小配置（在 `FreeRTOSConfig.h` 中）

---

## Raspberry Pi 特有问题

### FAQ-23: GStreamer pipeline 错误

**症状**

Raspberry Pi 启动后 GStreamer pipeline 创建失败或无法播放：

```
(gst-launch:xxxx): WARNING **: ... Could not create element ...
Error: ... Internal data stream error ...
```

或 `gst_parse_launch()` 返回 NULL。

**原因**

- libcamera 未安装或不可用
- 摄像头未被系统识别
- GStreamer 插件缺失
- v4l2h264enc 硬件编码器不可用

**解决方案**

1. 安装必要的依赖：
   ```bash
   sudo apt install -y libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
       gstreamer1.0-plugins-good gstreamer1.0-plugins-bad \
       gstreamer1.0-libcamera libcamera-dev
   ```
2. 确认摄像头已识别：
   ```bash
   libcamera-hello --list-cameras
   # 或
   v4l2-ctl --list-devices
   ```
3. 测试 GStreamer pipeline 是否能独立运行：
   ```bash
   gst-launch-1.0 libcamerasrc ! video/x-raw,format=NV12,width=1280,height=960 ! fakesink
   ```
4. 如果 `v4l2h264enc` 不可用，检查是否需要加载内核模块：
   ```bash
   sudo modprobe bcm2835-codec
   ```
5. 确认 `/boot/config.txt` 或 `/boot/firmware/config.txt` 中启用了 camera：
   ```
   camera_auto_detect=1
   # 或对于旧版本:
   start_x=1
   gpu_mem=128
   ```

---

### FAQ-24: 音频设备不对

**症状**

音频流无声或报 ALSA 设备错误：

```
ALSA lib pcm_hw.c: ... No such device
Cannot open audio device plughw:seeed2micvoicec,0
```

**原因**

- 示例代码中硬编码的 ALSA 设备名 `plughw:seeed2micvoicec,0` 不匹配你的实际设备
- 音频硬件未连接或驱动未加载
- 设备名格式不正确

**解决方案**

1. 列出可用的音频设备：
   ```bash
   arecord -l  # 录音设备
   aplay -l    # 播放设备
   ```
   输出示例：
   ```
   card 1: seeed2micvoicec [seeed-2mic-voicecard], device 0: ...
   ```
2. 修改 `main.c` 中的 pipeline 设备名，格式为 `plughw:<card_name>,<device_number>`：
   ```c
   // 修改 MIC_PIPELINE 和 SPK_PIPELINE 中的 device 参数
   const char MIC_PIPELINE[] = "alsasrc device=plughw:<你的设备名>,0 ...";
   const char SPK_PIPELINE[] = "... alsasink device=plughw:<你的设备名>,0";
   ```
3. 如果使用 USB 麦克风，设备名格式可能不同：
   ```bash
   # 查找具体设备
   arecord -L
   ```
4. 测试音频设备是否正常工作：
   ```bash
   arecord -D plughw:<设备名>,0 -f S16_LE -r 8000 -c 1 -d 3 test.wav
   aplay -D plughw:<设备名>,0 test.wav
   ```

---

## 调试技巧

### 启用详细日志

**libpeer 日志级别**

在 `src/config.h` 中可以设置日志级别：

```c
#define LOG_LEVEL LEVEL_DEBUG
```

**ESP32 日志级别**

在 `app_main.c` 中设置：

```c
esp_log_level_set("*", ESP_LOG_DEBUG);
```

**mbedtls 调试日志**

编译时设置：

```c
#define CONFIG_MBEDTLS_DEBUG 1
```

### 连接状态监控

注册状态变化回调来跟踪连接生命周期：

```c
void oniceconnectionstatechange(PeerConnectionState state, void* user_data) {
    printf("State: %d (%s)\n", state,
           peer_connection_state_to_string(state));
}

peer_connection_oniceconnectionstatechange(pc, oniceconnectionstatechange);
```

正常的状态变化流程为：

```
CLOSED(0) → NEW(1) → CHECKING(2) → CONNECTED(3) → COMPLETED(4)
```

如果出现异常状态跳转：

| 异常跳转 | 参考 |
|----------|------|
| 卡在 1 (NEW) | FAQ-05/06/07 (信令问题) |
| 卡在 2 (CHECKING) | FAQ-08 (ICE 候选交换问题) |
| 2 → 5 (FAILED) | FAQ-09/10 (NAT 穿透失败) |
| 3/4 → 6 (DISCONNECTED) | 网络断开或对端离开 |

### 获取帮助

- GitHub Issues: https://github.com/sepfy/libpeer/issues
- 测试网站: https://sepfy.github.io/libpeer
