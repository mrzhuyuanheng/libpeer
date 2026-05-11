# libpeer 代码结构说明

本文基于当前源码树梳理 `libpeer` 的目录组织、核心模块职责和主要运行链路。

## 项目概览

`libpeer` 是一个面向嵌入式和 IoT 场景的 C 语言 WebRTC 库。它实现了建立 WebRTC 连接所需的主要基础能力：通过信令交换 SDP、执行 ICE/STUN 连通性检查、建立 DTLS-SRTP、安全传输 RTP/RTCP 媒体包，并可选支持基于 SCTP 的 WebRTC DataChannel。

项目对外暴露的 API 较少，主要集中在三个头文件：

- `src/peer.h`：进程级初始化与反初始化入口。
- `src/peer_connection.h`：PeerConnection 创建、SDP offer/answer、媒体发送、DataChannel 和回调注册接口。
- `src/peer_signaling.h`：内置 HTTP/MQTT 信令接口；定义 `DISABLE_PEER_SIGNALING` 后可禁用。
- `include/`：面向安装和外部引用的公共头文件软链接。

## 顶层目录结构

| 路径 | 作用 |
| --- | --- |
| `src/` | WebRTC 核心库源码和公共头文件。 |
| `include/` | 指向 `peer.h`、`peer_connection.h`、`peer_signaling.h` 的安装侧软链接。 |
| `examples/generic/` | 桌面端示例，发送 H264 和 G.711 测试媒体。 |
| `examples/esp32/` | ESP-IDF 示例，通过二进制 DataChannel 发送摄像头 JPEG 帧。 |
| `examples/pico/` | Raspberry Pi Pico / FreeRTOS 方向示例。 |
| `examples/raspberrypi/` | Raspberry Pi 示例。 |
| `tests/` | 若干 C 测试程序，覆盖 SDP、STUN、DTLS、agent、peer connection 等模块。 |
| `third_party/` | 桌面/非 ESP-IDF 构建使用的 Git submodule 依赖：cJSON、coreHTTP、coreMQTT、libsrtp、mbedtls、usrsctp。 |
| `CMakeLists.txt` | 根构建入口；根据是否存在 `IDF_PATH` 切换 ESP-IDF 组件构建和普通 CMake 构建。 |
| `idf_component.yml` | ESP-IDF 组件元数据和 managed component 依赖声明。 |

## 构建模式

### Native CMake 构建

当环境变量 `IDF_PATH` 未定义时，根 `CMakeLists.txt` 会按普通 CMake 项目构建 `peer` 库：

1. 引入 `third_party/coreHTTP/httpFilePaths.cmake` 和 `third_party/coreMQTT/mqttFilePaths.cmake`，获取 coreHTTP/coreMQTT 源文件列表。
2. `src/CMakeLists.txt` 从 `src/*.c`、coreHTTP 源码、coreMQTT 源码和 MQTT serializer 源码构建 `peer` 库。
3. 使用 `ExternalProject_Add` 从 `third_party/` 构建桌面端依赖：
   - `cjson`
   - `mbedtls`
   - `srtp2`
   - `usrsctp`
4. `examples/` 会构建 generic 示例。
5. `ENABLE_TESTS=ON` 时才会加入 `tests/`。

Native 构建相关选项包括 `BUILD_SHARED_LIBS`、`ENABLE_TESTS`，以及 `ADDRESS_SANITIZER` 等 sanitizer 开关。

### ESP-IDF 组件构建

当环境变量 `IDF_PATH` 已定义时，根 `CMakeLists.txt` 走 ESP-IDF 组件构建分支，并在 `idf_component_register()` 后提前 `return()`：

```cmake
idf_component_register(
  SRCS ${ESP32_CODES} ${HTTP_SOURCES} ${MQTT_SOURCES} ${MQTT_SERIALIZER_SOURCES}
  INCLUDE_DIRS "./include" ${HTTP_INCLUDE_PUBLIC_DIRS} ${MQTT_INCLUDE_PUBLIC_DIRS}
  PRIV_INCLUDE_DIRS "./src"
  REQUIRES mbedtls srtp json esp_netif
)
```

该分支会额外定义一些平台相关宏：

- `CONFIG_USE_LWIP=1`
- `CONFIG_USE_USRSCTP=0`
- `CONFIG_AUDIO_BUFFER_SIZE=8096`
- `CONFIG_DATA_BUFFER_SIZE=102400`
- `__BYTE_ORDER=__LITTLE_ENDIAN`
- `HTTP_DO_NOT_USE_CUSTOM_CONFIG`
- `MQTT_DO_NOT_USE_CUSTOM_CONFIG`

在 ESP-IDF 构建下，mbedTLS、JSON、SRTP 和网络组件由 ESP-IDF/component-manager 解析，不走桌面端 `third_party/` 的 ExternalProject 构建路径。

## 核心模块

### 对外门面层

| 文件 | 职责 |
| --- | --- |
| `src/peer.c` / `src/peer.h` | 通过 `peer_init()` / `peer_deinit()` 初始化和关闭全局 SRTP、SCTP 状态。 |
| `src/peer_connection.c` / `src/peer_connection.h` | 管理 WebRTC 主状态机、SDP 创建/解析、ICE、DTLS-SRTP、RTP/RTCP 和 DataChannel 协调。 |
| `src/peer_signaling.c` / `src/peer_signaling.h` | 可选内置信令层，基于 coreHTTP/coreMQTT 支持 HTTP 和 MQTT 信令。 |

### 传输与连通性模块

| 文件 | 职责 |
| --- | --- |
| `src/agent.c` / `src/agent.h` | 类 ICE agent：候选地址收集、候选对选择、STUN binding 检查，以及通过选中候选对收发数据。 |
| `src/ice.c` / `src/ice.h` | ICE candidate 优先级计算，以及 SDP candidate 行解析/格式化。 |
| `src/stun.c` / `src/stun.h` | STUN 消息解析、属性写入、fingerprint 校验、HMAC 完整性校验、mapped-address 处理和 TURN allocation 辅助逻辑。 |
| `src/socket.c` / `src/socket.h` | UDP/TCP socket 封装，供 ICE 和信令传输使用。 |
| `src/ports.c` / `src/ports.h` | 平台辅助函数：获取本机地址、DNS 解析、时间戳、sleep。 |
| `src/address.c` / `src/address.h` | IPv4/IPv6 地址抽象和转换辅助函数。 |
| `src/ssl_transport.c` / `src/ssl_transport.h` | coreHTTP/coreMQTT 使用的 TLS transport adapter。 |

### 安全与媒体模块

| 文件 | 职责 |
| --- | --- |
| `src/dtls_srtp.c` / `src/dtls_srtp.h` | mbedTLS DTLS 配置、证书/指纹生成、DTLS handshake、key export、SRTP policy 创建、RTP/RTCP 加解密。 |
| `src/rtp.c` / `src/rtp.h` | RTP 包校验、H264 分包/组包、通用音频 RTP 包化、序列号和时间戳管理。 |
| `src/rtcp.c` / `src/rtcp.h` | RTCP 包探测，以及 PLI/FIR 等反馈包辅助处理。 |
| `src/sdp.c` / `src/sdp.h` | SDP 字符串构造，包括 session 信息、media section、codec 和 DataChannel 描述。 |
| `src/sctp.c` / `src/sctp.h` | WebRTC DataChannel 的 SCTP 传输层。支持 usrsctp 路径，也支持由配置选择的简化内置 SCTP 路径。 |

### 工具模块

| 文件 | 职责 |
| --- | --- |
| `src/config.h` | 编译期默认配置，包含 MTU、buffer、功能开关、日志、mbedTLS 兼容和 SCTP 模式。 |
| `src/base64.c` / `src/base64.h` | Base64 编解码，主要用于信令 token 处理。 |
| `src/utils.c` / `src/utils.h` | 随机字符串、MD5、HMAC-SHA1 和日志宏。 |

## 关键数据结构

### `PeerConnection`

`PeerConnection` 在公共头文件中是不透明类型，真实定义位于 `src/peer_connection.c`。它聚合了连接运行所需的大部分状态：

- `PeerConfiguration config`：codec、ICE server、DataChannel 模式和应用回调。
- `PeerConnectionState state`：连接状态机状态。
- `Agent agent`：ICE/STUN 候选地址和连通性检查状态。
- `DtlsSrtp dtls_srtp`：DTLS 和 SRTP 状态。
- `Sctp sctp`：DataChannel 状态。
- SDP buffer 和临时收包 buffer。
- 音频/视频 RTP encoder、decoder。
- 从远端 SDP 解析出的音频/视频 SSRC。

### `PeerConfiguration`

`PeerConfiguration` 定义在 `src/peer_connection.h`，是传给 `peer_connection_create()` 的主要配置对象：

- `ice_servers[5]`：STUN/TURN URL 和凭据。
- `audio_codec` / `video_codec`：音视频 codec 选择。
- `datachannel`：不开启、字符串 DataChannel 或二进制 DataChannel。
- `onaudiotrack`、`onvideotrack`、`on_request_keyframe`：应用回调。
- `user_data`：回调透传上下文。

当前枚举中包含 H264 视频、PCMA/PCMU 音频、字符串/二进制 DataChannel。VP8、MJPEG、OPUS 在枚举中声明，但注释标明尚未实现。

### `Agent`

`Agent` 定义在 `src/agent.h`，负责维护 ICE 凭据、本地/远端 candidates、UDP sockets、candidate pairs、nominated/selected pair 指针、STUN transaction ID 和 agent 模式。

agent 模式包括：

- `AGENT_MODE_CONTROLLING`
- `AGENT_MODE_CONTROLLED`

### `DtlsSrtp`

`DtlsSrtp` 定义在 `src/dtls_srtp.h`，包含：

- mbedTLS 相关上下文：SSL、config、cookie、证书、私钥、entropy、CTR-DRBG。
- libsrtp 入站/出站 session 和 policy。
- key export 后的本地/远端 SRTP key buffer。
- 回连到 `PeerConnection` 和 `Agent` 的 UDP send/recv 回调。
- 本地证书指纹、期望远端指纹、实际远端指纹。

### `Sctp`

`Sctp` 定义在 `src/sctp.h`，包含 SCTP socket/state、关联的 `DtlsSrtp`、DataChannel stream label 到 SID 的小型映射表、DataChannel 回调、userdata 和工作 buffer。

## 运行流程

### 初始化流程

应用通常按下面的顺序使用：

1. 填充 `PeerConfiguration`。
2. 调用 `peer_init()`。
3. 调用 `peer_connection_create(&config)`。
4. 通过 `peer_connection_oniceconnectionstatechange()` 和 `peer_connection_ondatachannel()` 注册回调。
5. 使用内置信令 `peer_signaling_connect()`，或由应用自己交换 SDP。
6. 在应用 event loop 或任务中持续调用 `peer_connection_loop()` 和 `peer_signaling_loop()`。
7. 连接完成后，通过 `peer_connection_send_audio()` / `peer_connection_send_video()` 发送媒体，或通过 `peer_connection_datachannel_send()` 发送 DataChannel 消息。
8. 使用 `peer_connection_destroy()` 和 `peer_deinit()` 清理资源。

### Offer/Answer 与 SDP 流程

`peer_connection_create_offer()` 和 `peer_connection_create_answer()` 都会进入 `peer_connection_create_sdp()`：

1. 选择 DTLS 角色：
   - offer：本实现中作为 server/passive 一侧。
   - answer：本实现中作为 client/active 一侧。
2. reset 并初始化 `DtlsSrtp`。
3. 通过 `sdp_create()` 生成基础 SDP。
4. 通过 `agent_create_ice_credential()` 生成 ICE ufrag/pwd。
5. 追加 ICE 凭据、DTLS fingerprint、setup role、codec 行和 DataChannel 行。
6. 通过 `agent_gather_candidate()` 收集 host/STUN/TURN candidates。
7. 通过 `agent_get_local_description()` 追加 candidate 行。
8. 通过 `onicecandidate` 回调输出完整 SDP。

`peer_connection_set_remote_description()` 会从远端 SDP 中解析：

- `a=setup:passive`
- `a=fingerprint`
- ICE ufrag/password 和 candidate 行，后者委托给 `agent_set_remote_description()`
- `m=video` / `m=audio` section 以及 `a=ssrc:` 值

当应用的是 answer SDP 时，agent 会更新 candidate pairs，并把连接状态切换到 `PEER_CONNECTION_CHECKING`。

### 连接状态机

核心状态机位于 `peer_connection_loop()`：

| 状态 | 主要行为 |
| --- | --- |
| `PEER_CONNECTION_NEW` | 空闲，等待 SDP/信令推动下一步。 |
| `PEER_CONNECTION_CHECKING` | 选择 candidate pair 并执行 STUN connectivity check。成功进入 `CONNECTED`，失败进入 `FAILED`。 |
| `PEER_CONNECTION_CONNECTED` | 执行 DTLS-SRTP handshake。成功后按配置创建 SCTP/DataChannel association，并进入 `COMPLETED`。 |
| `PEER_CONNECTION_COMPLETED` | 通过 ICE agent 收包，按 RTCP、DTLS/SCTP、RTP 分类并分发处理，同时检查 keepalive timeout。 |
| `PEER_CONNECTION_FAILED`、`DISCONNECTED`、`CLOSED` | 当前 loop 中主要是终止或非活跃状态。 |

### 入站包分发流程

连接完成后，入站包在 `peer_connection_loop()` 中按下面顺序处理：

1. `agent_recv()` 从选中的 candidate pair 收包。
2. `rtcp_probe()` 识别 RTCP；识别后先执行 SRTP unprotect，再交给 `peer_connection_incoming_rtcp()` 解析。
3. `dtls_srtp_probe()` 识别 DTLS record；`dtls_srtp_read()` 读出 SCTP payload，再交给 `sctp_incoming_data()`。
4. `rtp_packet_validate()` 识别 RTP；识别后先执行 SRTP unprotect，再按 SSRC 分发到音频或视频 `RtpDecoder`。
5. 不能识别的包会记录为 unknown data。

出站媒体路径与之相反：

1. 应用调用 `peer_connection_send_audio()` 或 `peer_connection_send_video()`。
2. 对应的 `RtpEncoder` 进行媒体包化。
3. encoder 回调调用 `dtls_srtp_encrypt_rtp_packet()`。
4. 加密后的包通过 `agent_send()` 发出。

### DataChannel 流程

DataChannel 使用 SCTP over DTLS：

1. `PeerConfiguration.datachannel` 打开 SDP 中的 DataChannel 描述。
2. DTLS 进入 `COMPLETED` 后，`sctp_create_association()` 创建 SCTP association。
3. `peer_connection_create_datachannel()` 或 `peer_connection_create_datachannel_sid()` 发送 DCEP `DATA_CHANNEL_OPEN` 消息。
4. `sctp_incoming_data()` 处理 SCTP data chunk 和 DCEP 控制消息。
5. `sctp_add_stream_mapping()` 维护 label 到 SID 的映射。
6. 字符串或二进制 PPID 的 DataChannel payload 会触发注册的 `onmessage` 回调。
7. `peer_connection_datachannel_send()` 和 `peer_connection_datachannel_send_sid()` 通过 SCTP 和 DTLS 发送应用消息。

在 ESP-IDF 构建中，`CONFIG_USE_USRSCTP=0` 会选择简化的 in-tree SCTP 路径。Native 构建默认 `CONFIG_USE_USRSCTP=1`，使用 usrsctp 依赖。

### 信令流程

内置信令是可选模块，位于 `peer_signaling.c`。

`peer_signaling_connect(url, token, pc)` 会先解析 URL：

- MQTT 风格 URL：连接 MQTT broker 并订阅 invoke topic。
- HTTP/HTTPS 风格 URL：立即调用 `peer_connection_create_offer()`。

MQTT 信令的入站 JSON-RPC 消息由 `peer_signaling_on_pub_event()` 处理：

| Method | 行为 |
| --- | --- |
| `offer` | 当连接处于 new/closed/failed/disconnected 时创建本地 offer。 |
| `answer` | 调用 `peer_connection_set_remote_description()` 应用 SDP answer。 |
| `state` | 返回 `peer_connection_state_to_string()`。 |
| `close` | 调用 `peer_connection_close()`。 |

当 peer connection 通过 `onicecandidate` 产出本地 SDP 时，`peer_signaling_onicecandidate()` 会通过 MQTT 发布，或者通过 HTTP POST 发送；HTTP 模式支持可选 bearer auth。

## 平台示例

### Generic 桌面示例

`examples/generic/main.c` 展示了完整桌面流程：

- 从命令行解析 signaling URL/token。
- 创建启用 H264 视频、PCMA 音频和字符串 DataChannel 的 `PeerConnection`。
- 使用 pthread 启动 signaling loop 和 peer connection loop。
- 通过 `examples/generic/reader.c` 读取 `test.264` 和 `alaw08m.wav`。
- 当状态进入 `PEER_CONNECTION_COMPLETED` 后发送媒体。

### ESP32 示例

`examples/esp32/main/app_main.c` 展示 ESP-IDF 集成方式：

- 初始化 NVS、网络栈、事件循环，并通过 `example_connect()` 连接 WiFi。
- 使用包含 STUN、PCMA 音频和二进制 DataChannel 的 `PeerConfiguration`。
- 通过 `examples/esp32/main/camera.c` 初始化摄像头。
- 对 XIAO ESP32S3 Sense，通过 `examples/esp32/main/audio.c` 初始化 PDM 音频。
- 使用独立 FreeRTOS task 运行摄像头采集和 `peer_connection_loop()`。
- 当连接完成且 DataChannel 打开后，把 JPEG 帧通过二进制 DataChannel 发出。

ESP32 工程配置位于 `examples/esp32/main/Kconfig.projbuild`，包括 camera model、signaling URL、signaling token。WiFi 配置来自 ESP-IDF 的 `protocol_examples_common` 菜单。

### Pico 和 Raspberry Pi 示例

- `examples/pico/` 包含 FreeRTOS/Pico 方向示例，以及 `FreeRTOSConfig.h`、`lwipopts.h`、`mbedtls_config.h` 等平台配置头文件。
- `examples/raspberrypi/` 包含 Linux/Raspberry Pi 示例及对应 `README.md`、`main.c`。

## 编译期配置

`src/config.h` 提供可由编译参数覆盖的默认配置：

| 宏 | 默认值 | 作用 |
| --- | --- | --- |
| `SCTP_MTU` | `1200` | SCTP 包大小相关配置。 |
| `CONFIG_MTU` | `1300` | 通用 packet buffer 大小。 |
| `CONFIG_USE_LWIP` | `0` | 启用 lwIP 相关代码路径，ESP-IDF 下会打开。 |
| `CONFIG_MBEDTLS_DEBUG` | `0` | 启用 mbedTLS debug callback 设置。 |
| `CONFIG_MBEDTLS_2_X` | `0` | mbedTLS 2.x 兼容开关，会影响 RSA key length。 |
| `CONFIG_DTLS_USE_ECDSA` | `0` | 启用后自签证书使用 ECDSA key。 |
| `CONFIG_USE_USRSCTP` | `1` | 非 ESP-IDF 默认使用 usrsctp。 |
| `CONFIG_SDP_BUFFER_SIZE` | `8096` | `PeerConnection` 内 SDP buffer 大小。 |
| `CONFIG_MQTT_BUFFER_SIZE` | `4096` | MQTT fixed buffer 大小。 |
| `CONFIG_HTTP_BUFFER_SIZE` | `4096` | HTTP buffer 大小。 |
| `CONFIG_TLS_READ_TIMEOUT` | `3000` | DTLS 接收轮询上限。 |
| `CONFIG_KEEPALIVE_TIMEOUT` | `10000` | ICE binding keepalive 超时检查阈值。 |
| `CONFIG_AUDIO_DURATION` | `20` | 音频包化时长，单位毫秒。 |
| `CONFIG_MAX_NALU_SIZE` | `10 * 1024` | H264 NALU 最大大小。 |
| `CONFIG_IPV6` | `0` | IPv6 开关。 |
| `CONFIG_IFACE_PREFIX` | `""` | 本机网卡名前缀过滤；空字符串表示使用第一个 active interface。 |
| `LOG_REDIRECT` | `0` | 日志输出重定向开关。 |
| `DISABLE_PEER_SIGNALING` | 未定义 | 定义后移除内置信令 API。 |

## 依赖关系

| 依赖 | 使用位置 | 说明 |
| --- | --- | --- |
| mbedTLS | `dtls_srtp.c`、`ssl_transport.c`、`utils.c` | DTLS、TLS 信令传输、hash/HMAC。 |
| libsrtp | `peer.c`、`dtls_srtp.c` | 全局 SRTP 初始化/关闭，以及 RTP/RTCP protect/unprotect。 |
| usrsctp | `sctp.c` | `CONFIG_USE_USRSCTP=1` 时的 Native DataChannel SCTP 路径。 |
| cJSON | `peer_signaling.c`、tests | JSON-RPC 信令解析和生成。 |
| coreHTTP | `peer_signaling.c` | HTTP 信令请求/响应。 |
| coreMQTT | `peer_signaling.c` | MQTT 信令传输。 |
| lwIP / ESP-IDF networking | ESP-IDF 构建路径 | `CONFIG_USE_LWIP=1` 时使用。 |

## 测试覆盖关系

| 测试文件 | 覆盖方向 |
| --- | --- |
| `tests/test_agent.c` | ICE agent 行为。 |
| `tests/test_dtls.c` | DTLS-SRTP 初始化/handshake 相关行为。 |
| `tests/test_peer_connection.c` | Peer connection 和 SDP/信令交互。 |
| `tests/test_sdp.c` | SDP 字符串生成辅助函数。 |
| `tests/test_stun.c` | STUN 辅助函数。 |

Native CMake 构建中开启 `ENABLE_TESTS=ON` 后，每个 `tests/*.c` 会生成一个测试可执行文件。`test_peer_connection` 额外链接 `cjson`。

## 重要实现注意点

- `peer_connection_loop()` 需要由应用反复调用；核心库本身不创建自己的事件循环。
- 使用内置信令时，也需要反复调用 `peer_signaling_loop()`，尤其是 MQTT 模式。
- SDP 生成当前会在触发 `onicecandidate` 前追加完整 candidate 信息；它不是浏览器风格的 trickle ICE API。
- RTP 媒体和 DataChannel 都通过选中的 ICE candidate pair 传输，但接收端会根据包形态分流到 RTCP、DTLS/SCTP 或 RTP 处理路径。
- ESP32 示例发送的是 DataChannel 上的 JPEG 帧，不是 RTP 视频流。
- `include/` 下的公共头文件是指向 `src/` 的软链接；`src/CMakeLists.txt` 的 install 规则会把 `peer.h`、`peer_connection.h`、`peer_signaling.h` 作为 public headers。
- 当前工作树中存在 `build/` 和 `examples/esp32/build/` 等生成/忽略目录；这些不属于源码结构本身。

## 高层调用链

```text
Application
  |
  |-- peer_init()
  |     |-- srtp_init()
  |     `-- sctp_usrsctp_init()
  |
  |-- peer_connection_create(config)
  |     |-- agent_create()
  |     |-- rtp_encoder_init(audio/video)
  |     `-- rtp_decoder_init(audio/video)
  |
  |-- peer_signaling_connect(url, token, pc)
  |     |-- HTTP: peer_connection_create_offer()
  |     `-- MQTT: connect + subscribe + wait for JSON-RPC methods
  |
  |-- peer_connection_create_offer()/create_answer()
  |     |-- dtls_srtp_init()
  |     |-- sdp_create() + codec/datachannel sections
  |     |-- agent_create_ice_credential()
  |     |-- agent_gather_candidate()
  |     `-- onicecandidate(full_sdp)
  |
  |-- peer_connection_set_remote_description()
  |     |-- parse fingerprint, setup role, SSRCs
  |     |-- agent_set_remote_description()
  |     `-- agent_update_candidate_pairs()
  |
  `-- repeated peer_connection_loop()
        |-- CHECKING: agent_select_candidate_pair() + agent_connectivity_check()
        |-- CONNECTED: dtls_srtp_handshake() + optional sctp_create_association()
        `-- COMPLETED: agent_recv() -> RTCP / DTLS-SCTP / RTP dispatch
```
