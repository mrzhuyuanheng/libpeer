# 01 API 参考手册

本文档是 libpeer WebRTC 库的完整 API 参考。libpeer 是一个面向 IoT/嵌入式设备的轻量级 WebRTC 实现，使用纯 C 编写，支持 Linux、ESP32、Raspberry Pi、Pico 等平台。

---

## 1. 概述

libpeer 的公开 API 由以下 3 个头文件组成：

| 头文件 | 作用 |
|---|---|
| `peer.h` | 顶层入口，包含库的初始化与反初始化函数，同时引入其余两个头文件 |
| `peer_connection.h` | PeerConnection 核心 API：连接管理、SDP 协商、媒体发送、DataChannel、回调注册 |
| `peer_signaling.h` | 信令通道 API：通过 MQTT 与信令服务器交互（可通过编译宏禁用） |

使用时只需 `#include "peer.h"` 即可获得全部公开接口。

---

## 2. 枚举类型

### 2.1 SdpType

SDP 描述的类型。

```c
typedef enum SdpType {
  SDP_TYPE_OFFER  = 0,  // Offer：发起方创建的 SDP
  SDP_TYPE_ANSWER        // Answer：应答方创建的 SDP
} SdpType;
```

### 2.2 PeerConnectionState

PeerConnection 的连接状态，遵循 ICE 连接状态机。

```c
typedef enum PeerConnectionState {
  PEER_CONNECTION_CLOSED       = 0,  // 连接已关闭
  PEER_CONNECTION_NEW,               // 新建，尚未开始协商
  PEER_CONNECTION_CHECKING,          // ICE 正在检查候选对
  PEER_CONNECTION_CONNECTED,         // ICE 已连接（至少一个候选对可用）
  PEER_CONNECTION_COMPLETED,         // ICE 检查全部完成，连接已就绪
  PEER_CONNECTION_FAILED,            // ICE 连接失败
  PEER_CONNECTION_DISCONNECTED,      // ICE 连接断开
} PeerConnectionState;
```

**说明：** 媒体数据应在状态变为 `PEER_CONNECTION_COMPLETED` 后再开始发送。

### 2.3 DataChannelType

DataChannel 的数据类型，用于 `PeerConfiguration` 中配置是否启用 DataChannel 以及其数据格式。

```c
typedef enum DataChannelType {
  DATA_CHANNEL_NONE   = 0,  // 不使用 DataChannel
  DATA_CHANNEL_STRING,      // 文本模式
  DATA_CHANNEL_BINARY,      // 二进制模式
} DataChannelType;
```

### 2.4 DecpChannelType

DCEP（Data Channel Establishment Protocol）通道类型，控制 DataChannel 的可靠性与有序性。

```c
typedef enum DecpChannelType {
  DATA_CHANNEL_RELIABLE                          = 0x00,  // 可靠有序
  DATA_CHANNEL_RELIABLE_UNORDERED                = 0x80,  // 可靠无序
  DATA_CHANNEL_PARTIAL_RELIABLE_REXMIT           = 0x01,  // 部分可靠（限制重传次数），有序
  DATA_CHANNEL_PARTIAL_RELIABLE_REXMIT_UNORDERED = 0x81,  // 部分可靠（限制重传次数），无序
  DATA_CHANNEL_PARTIAL_RELIABLE_TIMED            = 0x02,  // 部分可靠（限制重传时间），有��
  DATA_CHANNEL_PARTIAL_RELIABLE_TIMED_UNORDERED  = 0x82,  // 部分可靠（限制重传时间），无序
} DecpChannelType;
```

**说明：**

- `RELIABLE`：SCTP 保证消息按序、完整到达，适合控制指令。
- `PARTIAL_RELIABLE_REXMIT`：最多重传 `reliability_parameter` 次后放弃。
- `PARTIAL_RELIABLE_TIMED`：在 `reliability_parameter` 毫秒内未送达则放弃。
- `_UNORDERED` 变体不保证消息到达顺序，可降低队头阻塞延迟。

### 2.5 MediaCodec

支持的媒体编解码器。

```c
typedef enum MediaCodec {
  CODEC_NONE  = 0,   // 不使用
  CODEC_H264,        // H.264 视频编解码（已实现）
  CODEC_VP8,         // VP8 视频编解码（尚未实现）
  CODEC_MJPEG,       // MJPEG 视频编解码（尚未实现）
  CODEC_OPUS,        // Opus 音频编解码（尚未实现）
  CODEC_PCMA,        // G.711 A-law 音频编解码（已实现）
  CODEC_PCMU,        // G.711 u-law 音频编解码（已实现）
} MediaCodec;
```

**当前已实现的编解码器：** `CODEC_H264`（视频）、`CODEC_PCMA` 和 `CODEC_PCMU`（音频）。

---

## 3. 结构体

### 3.1 IceServer

ICE 服务器配置（STUN/TURN）。

```c
typedef struct IceServer {
  const char* urls;        // 服务器地址，如 "stun:stun.l.google.com:19302" 或 "turn:turn.example.com:3478"
  const char* username;    // TURN 服务器用户名（STUN 时可设为 NULL）
  const char* credential;  // TURN 服务器密码（STUN 时可设为 NULL）
} IceServer;
```

### 3.2 PeerConfiguration

PeerConnection 的创建配置。

```c
typedef struct PeerConfiguration {
  IceServer ice_servers[5];   // 最多 5 个 ICE 服务器
  MediaCodec audio_codec;     // 音频编解码器
  MediaCodec video_codec;     // 视频编解码器
  DataChannelType datachannel; // DataChannel 类型

  void (*onaudiotrack)(uint8_t* data, size_t size, void* userdata);
      // 接收到远端音频轨道数据时的回调

  void (*onvideotrack)(uint8_t* data, size_t size, void* userdata);
      // 接收到远端视频轨道数据时的回调

  void (*on_request_keyframe)(void* userdata);
      // 远端请求关键帧时的回调（用于视频编码器生成 IDR 帧）

  void* user_data;
      // 传递给上述三个回调函数的用户自定义数据指针
} PeerConfiguration;
```

**说明：**

- `ice_servers` 数组最多包含 5 个 ICE 服务器。未使用的槽位无需初始化（零值即可）。
- `onaudiotrack`/`onvideotrack` 是媒体接收回调，如果设备仅发送媒体则可设为 `NULL`。
- `on_request_keyframe` 回调用于对端请求关键帧（PLI/FIR）时通知应用层。对于摄像头设备应在此回调中触发编码器生成 IDR 帧。

### 3.3 PeerConnection

```c
typedef struct PeerConnection PeerConnection;
```

PeerConnection 为不透明（opaque）结构体，用户只能通过指针操作，不可直接访问内部成员。通过 `peer_connection_create()` 创建，通过 `peer_connection_destroy()` 销毁。

---

## 4. 生命周期函数

### 4.1 peer_init

```c
int peer_init();
```

初始化 libpeer 库。必须在调用任何其他 API 之前调用。

| 项目 | 说明 |
|---|---|
| **参数** | 无 |
| **返回值** | `0` 表示成功，非零表示失败 |
| **注意** | 整个进程生命周期内只需调用一次。初始化全局资源（如 SCTP 栈等）。 |

### 4.2 peer_deinit

```c
void peer_deinit();
```

反初始化 libpeer 库，释放全局资源。

| 项目 | 说明 |
|---|---|
| **参数** | 无 |
| **返回值** | 无 |
| **注意** | 应在所有 PeerConnection 销毁、信令断开之后调用。 |

### 4.3 peer_connection_create

```c
PeerConnection* peer_connection_create(PeerConfiguration* config);
```

根据配置创建一个新的 PeerConnection 实例。

| 项目 | 说明 |
|---|---|
| **参数** | `config` -- 指向 `PeerConfiguration` 结构体的指针 |
| **返回值** | 成功返回 `PeerConnection*` 指针；失败返回 `NULL` |
| **注意** | 创建后需要注册回调、启动事件循环才能正常工作。`config` 指向的数据在函数返回后可以释放（库内部会复制所需内容）。 |

### 4.4 peer_connection_destroy

```c
void peer_connection_destroy(PeerConnection* pc);
```

销毁 PeerConnection 实例并释放所有关联资源。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- 要销毁的 PeerConnection 指针 |
| **返回值** | 无 |
| **注意** | 调用后 `pc` 指针不再有效。应先停止事件循环线程，再调用此函数。 |

### 4.5 peer_connection_close

```c
void peer_connection_close(PeerConnection* pc);
```

关闭 PeerConnection 连接，但不销毁实例。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| **返回值** | 无 |
| **注意** | 关闭后连接状态变为 `PEER_CONNECTION_CLOSED`。可用于主动断开当前连接后等待新的连接。 |

---

## 5. 事件循环函数

libpeer 使用轮询模型驱动内部状态机。应用程序需要在循环中反复调用事件循环函数。

### 5.1 peer_connection_loop

```c
int peer_connection_loop(PeerConnection* pc);
```

驱动 PeerConnection 内部状态机的一次迭代，处理 ICE、DTLS、SCTP、RTP 等协议事件。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| **返回值** | `0` 表示正常，非零表示异常 |
| **注意** | 必须在独立线程或任务中以循环方式持续调用，建议每次迭代间隔 1ms（`usleep(1000)`）。 |

### 5.2 peer_signaling_loop

```c
int peer_signaling_loop();
```

驱动信令通道内部状态机的一次迭代，处理 MQTT 消息收发。

| 项目 | 说明 |
|---|---|
| **参数** | 无 |
| **返回值** | `0` 表示正常，非零表示异常 |
| **注意** | 需要在独立线程或任务中以循环方式持续调用，建议每次迭代间隔 1ms。仅在未定义 `DISABLE_PEER_SIGNALING` 时可用。 |

**典型调用方式：**

```c
// PeerConnection 事件循环线程
void* peer_connection_task(void* data) {
  while (!interrupted) {
    peer_connection_loop(pc);
    usleep(1000);
  }
  return NULL;
}

// 信令事件循环线程
void* peer_signaling_task(void* data) {
  while (!interrupted) {
    peer_signaling_loop();
    usleep(1000);
  }
  return NULL;
}
```

---

## 6. SDP 函数

### 6.1 peer_connection_create_offer

```c
const char* peer_connection_create_offer(PeerConnection* pc);
```

创建 SDP Offer。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| **返回值** | 指向 SDP 字符串的指针。该内存由库管理，调用者不应释放。 |
| **注意** | 通常由主动发起连接的一方调用。如果使用内置信令模块，一般无需���动调用此函数。 |

### 6.2 peer_connection_create_answer

```c
const char* peer_connection_create_answer(PeerConnection* pc);
```

创建 SDP Answer。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| **返回值** | 指向 SDP 字符串的指针。该内存由库管理，调用者不应释放。 |
| **注意** | 通常在收到远端 Offer 并调用 `peer_connection_set_remote_description()` 之后调用。如果使用内置信令模块，一般无需手动调用此函数。 |

### 6.3 peer_connection_set_remote_description

```c
void peer_connection_set_remote_description(PeerConnection* pc, const char* sdp, SdpType sdp_type);
```

设置远端 SDP 描述。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `sdp` -- SDP 字符串 |
| | `sdp_type` -- SDP 类型（`SDP_TYPE_OFFER` 或 `SDP_TYPE_ANSWER`） |
| **返回值** | 无 |
| **注意** | 收到远端 SDP 后调用。如果使用内置信令模块，由信令模块自动调用，无需手动操作。 |

### 6.4 peer_connection_set_local_description

```c
void peer_connection_set_local_description(PeerConnection* pc, const char* sdp, SdpType sdp_type);
```

设置本地 SDP 描述。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `sdp` -- SDP 字符串 |
| | `sdp_type` -- SDP ��型（`SDP_TYPE_OFFER` 或 `SDP_TYPE_ANSWER`） |
| **返回值** | 无 |
| **注意** | 通常在 `peer_connection_create_offer()` 或 `peer_connection_create_answer()` 之后调用，将生成的本地 SDP 设置到连接中。如果使用内置信令模块，一般无需手动调用。 |

---

## 7. 媒体函数

### 7.1 peer_connection_send_audio

```c
int peer_connection_send_audio(PeerConnection* pc, const uint8_t* packet, size_t bytes);
```

发送音频数据包。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `packet` -- 音频数据缓冲区指针（编码后的 PCM A-law 或 u-law 数据） |
| | `bytes` -- 数据字节数 |
| **返回值** | `0` 表示成功，非零表示失败 |
| **注意** | 仅在连接状态为 `PEER_CONNECTION_COMPLETED` 时调用。音频数据的发送间隔应与 `CONFIG_AUDIO_DURATION`（默认 20ms）一致。 |

### 7.2 peer_connection_send_video

```c
int peer_connection_send_video(PeerConnection* pc, const uint8_t* packet, size_t bytes);
```

发送视频数据包。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `packet` -- 视频数据缓冲区指针（H.264 NALU 数据） |
| | `bytes` -- 数据字节数 |
| **返回值** | `0` 表示成功，非零表示失败 |
| **注意** | 仅在连接状态为 `PEER_CONNECTION_COMPLETED` 时调用。库内部会自动进行 RTP 分包（基于 `SCTP_MTU` 配置）。单个 NALU 大小不应超过 `CONFIG_MAX_NALU_SIZE`（默认 10240 字节）。 |

---

## 8. DataChannel 函数

### 8.1 peer_connection_create_datachannel

```c
int peer_connection_create_datachannel(PeerConnection* pc,
                                       DecpChannelType channel_type,
                                       uint16_t priority,
                                       uint32_t reliability_parameter,
                                       char* label,
                                       char* protocol);
```

创建一个 DataChannel。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `channel_type` -- DCEP 通道类型（参见 `DecpChannelType` 枚举） |
| | `priority` -- 通道优先级 |
| | `reliability_parameter` -- 可靠性参数（重传次数或超时毫秒数，取决于 `channel_type`） |
| | `label` -- 通道标签字符串 |
| | `protocol` -- 子协议字符串（可传空字符串 `""`） |
| **返回值** | `0` 表示成功，非零表示失败 |
| **注意** | SID（Stream ID）由库自动分配。如需指定 SID，请使用 `peer_connection_create_datachannel_sid()`。 |

### 8.2 peer_connection_create_datachannel_sid

```c
int peer_connection_create_datachannel_sid(PeerConnection* pc,
                                           DecpChannelType channel_type,
                                           uint16_t priority,
                                           uint32_t reliability_parameter,
                                           char* label,
                                           char* protocol,
                                           uint16_t sid);
```

创建一个指定 SID 的 DataChannel。

| 项目 | 说明 |
|---|---|
| **参数** | 同 `peer_connection_create_datachannel`，额外增加： |
| | `sid` -- 指定的 Stream ID |
| **返回值** | `0` 表示成功，非零表示失败 |

### 8.3 peer_connection_datachannel_send

```c
int peer_connection_datachannel_send(PeerConnection* pc, char* message, size_t len);
```

通过默认 DataChannel 发送数据。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `message` -- 要发送的数据缓冲区 |
| | `len` -- 数据长度（字节） |
| **返回值** | `0` 表示成功，非零表示失败 |

### 8.4 peer_connection_datachannel_send_sid

```c
int peer_connection_datachannel_send_sid(PeerConnection* pc, char* message, size_t len, uint16_t sid);
```

通过指定 SID 的 DataChannel 发送数据。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `message` -- 要发送的数据缓冲区 |
| | `len` -- ��据长度（字节） |
| | `sid` -- 目标 DataChannel 的 Stream ID |
| **返回值** | `0` 表示成功，非零表示失败 |
| **注意** | 用于多 DataChannel 场景，通过 SID 区分不同通道。 |

### 8.5 peer_connection_lookup_sid

```c
int peer_connection_lookup_sid(PeerConnection* pc, const char* label, uint16_t* sid);
```

根据 DataChannel 标签查找对应的 SID。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `label` -- DataChannel 标签字符串 |
| | `sid` -- 输出参数，查找到的 SID 写入此地址 |
| **返回值** | `0` 表示找到，非零表示未找到 |

### 8.6 peer_connection_lookup_sid_label

```c
char* peer_connection_lookup_sid_label(PeerConnection* pc, uint16_t sid);
```

根据 SID 查找对应的 DataChannel 标签。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `sid` -- Stream ID |
| **返回值** | 标签字符串指针；未找到返回 `NULL` |

---

## 9. 回调注册函数

### 9.1 peer_connection_oniceconnectionstatechange

```c
void peer_connection_oniceconnectionstatechange(
    PeerConnection* pc,
    void (*oniceconnectionstatechange)(PeerConnectionState state, void* userdata));
```

注册 ICE 连接状态变化回调。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `oniceconnectionstatechange` -- 回调函数指针 |
| **返回值** | 无 |
| **回调参数** | `state` -- 新的连接状态 |
| | `userdata` -- `PeerConfiguration.user_data` 中设置的用户数据指针 |
| **注意** | 这是最常用的回调。通常在此回调中监测 `PEER_CONNECTION_COMPLETED` 状态以开始发送媒体数据。 |

### 9.2 peer_connection_ondatachannel

```c
void peer_connection_ondatachannel(
    PeerConnection* pc,
    void (*onmessage)(char* msg, size_t len, void* userdata, uint16_t sid),
    void (*onopen)(void* userdata),
    void (*onclose)(void* userdata));
```

注册 DataChannel 事件回调。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `onmessage` -- 收到消息时的回调 |
| | `onopen` -- DataChannel 打开时的回调 |
| | `onclose` -- DataChannel 关闭时的回调 |
| **返回值** | 无 |
| **onmessage 回调参数** | `msg` -- 消息数据指针 |
| | `len` -- 消息长度 |
| | `userdata` -- 用户数据指针 |
| | `sid` -- 发送消息的 DataChannel 的 Stream ID |
| **注意** | 需要在 `PeerConfiguration` 中将 `datachannel` 设为 `DATA_CHANNEL_STRING` 或 `DATA_CHANNEL_BINARY` 才会触发这些回调。 |

### 9.3 peer_connection_onicecandidate

```c
void peer_connection_onicecandidate(
    PeerConnection* pc,
    void (*onicecandidate)(char* sdp_text, void* userdata));
```

注册 ICE 候选者生成回调。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `onicecandidate` -- 回调函数指针 |
| **返回值** | 无 |
| **回调参数** | `sdp_text` -- 包含 ICE 候选者信息的 SDP 文本 |
| | `userdata` -- 用户数据指针 |
| **注意** | 当不使用内置信令模块而自行实现信令时，需要通过此回调获取本地 ICE 候选者并发送给远端。使用内置信令模块时，库内部自动处理 ICE 候选者交换。 |

### 9.4 peer_connection_on_receiver_packet_loss

```c
void peer_connection_on_receiver_packet_loss(
    PeerConnection* pc,
    void (*on_receiver_packet_loss)(float fraction_loss, uint32_t total_loss, void* userdata));
```

注册接收端丢包报告回调。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `on_receiver_packet_loss` -- 回调函数指针 |
| **返回值** | 无 |
| **回调参数** | `fraction_loss` -- 丢包率（0.0 ~ 1.0 之间的浮点数） |
| | `total_loss` -- 累计丢包总数 |
| | `userdata` -- 用户数据指针 |
| **注意** | 可用于实现自适应码率控制（ABR）。当丢包率升高时，应用层可降低视频编码码率或帧率。 |

---

## 10. ICE 函数

### 10.1 peer_connection_add_ice_candidate

```c
int peer_connection_add_ice_candidate(PeerConnection* pc, char* ice_candidate);
```

添加远端 ICE 候选者。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| | `ice_candidate` -- ICE 候选者字符串 |
| **返回值** | `0` 表示成功，非零表示失败 |
| **注意** | 当自行实现信令通道时，从远端收到 ICE 候选者后调用此函数。使用内置信令模块时，库内部自动处理。 |

---

## 11. 辅助函数

### 11.1 peer_connection_state_to_string

```c
const char* peer_connection_state_to_string(PeerConnectionState state);
```

将连接状态枚举转换为可读字符串。

| 项目 | 说明 |
|---|---|
| **参数** | `state` -- 连接状态枚举值 |
| **返回值** | 状态对应的字符串（如 `"connected"`、`"completed"` 等） |

### 11.2 peer_connection_get_state

```c
PeerConnectionState peer_connection_get_state(PeerConnection* pc);
```

获取 PeerConnection 的当前连接状态。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| **返回值** | 当前 `PeerConnectionState` 枚举值 |

### 11.3 peer_connection_get_sctp

```c
void* peer_connection_get_sctp(PeerConnection* pc);
```

获取底层 SCTP 关联的指针。

| 项目 | 说明 |
|---|---|
| **参数** | `pc` -- PeerConnection 指针 |
| **返回值** | SCTP 关联的指针（`void*`） |
| **注意** | 此函数供高级用途或内部调试使用，一般应用无需调用。 |

---

## 12. 信令函数

以下函数仅在未定义 `DISABLE_PEER_SIGNALING` 编译宏时可用。内置信令模块基于 MQTT 协议实现。

### 12.1 peer_signaling_connect

```c
int peer_signaling_connect(const char* url, const char* token, PeerConnection* pc);
```

连接到信令服务器。

| 项目 | 说明 |
|---|---|
| **参数** | `url` -- 信令服务器 URL |
| | `token` -- 认证令牌（可为 `NULL`） |
| | `pc` -- 要关联的 PeerConnection 指针 |
| **返回值** | `0` 表示成功，非零表示失败 |
| **注意** | 连接建立后，信令模块会自动处理 SDP 和 ICE 候选者的交换。 |

### 12.2 peer_signaling_disconnect

```c
void peer_signaling_disconnect();
```

断开与信令服务器的连接。

| 项目 | 说明 |
|---|---|
| **参数** | 无 |
| **返回值** | 无 |
| **注意** | 应在停止信令事件循环之后调用。 |

### 12.3 peer_signaling_loop

参见 [5.2 peer_signaling_loop](#52-peer_signaling_loop)。

---

## 13. 编译时配置（config.h）

以下编译宏可在 `config.h` 中修改，用于定制 libpeer 的行为和资源占用。

| 宏定义 | 默认值 | 说明 |
|---|---|---|
| `SCTP_MTU` | 1200 | SCTP 层的最大传输单元（字节）。影响 DataChannel 和 RTP over SCTP 的分包大小。 |
| `CONFIG_MTU` | 1300 | 网络层 MTU（字节）。应大于 `SCTP_MTU`，包含 DTLS/UDP 等协议开销。 |
| `CONFIG_USE_LWIP` | 0 | 设为 1 使用 lwIP 网络栈（ESP-IDF 平台默认启用）。 |
| `CONFIG_USE_USRSCTP` | 1 | 设为 1 使用 usrsctp 库（ESP-IDF 平台设为 0，使用内置 SCTP 实现）。 |
| `CONFIG_DTLS_USE_ECDSA` | 0 | 设为 1 在 DTLS 握手中使用 ECDSA 证书（默认使用 RSA）。 |
| `CONFIG_SDP_BUFFER_SIZE` | 8096 | SDP 缓冲区大小（字节）。若 SDP 较长可适当增大。 |
| `CONFIG_MQTT_BUFFER_SIZE` | 4096 | MQTT 消息缓冲区大小（字节）。 |
| `CONFIG_HTTP_BUFFER_SIZE` | 4096 | HTTP 缓冲区大小（字节）。 |
| `CONFIG_TLS_READ_TIMEOUT` | 3000 | TLS 读取超时（毫秒）。 |
| `CONFIG_KEEPALIVE_TIMEOUT` | 10000 | 连接保活超时（毫秒）。 |
| `CONFIG_AUDIO_DURATION` | 20 | 音频帧时长（毫秒）。影响音频 RTP 时间戳的递增步长。 |
| `CONFIG_MAX_NALU_SIZE` | 10*1024 | 单个 H.264 NALU 的最大允许大小（字节）。 |
| `CONFIG_IPV6` | 0 | 设为 1 启用 IPv6 支持。 |
| `DISABLE_PEER_SIGNALING` | 未定义 | 定义此宏将禁用内置信令模块，排除 `peer_signaling.h` 中的所有函数。适用于自行实现信令通道的场景。 |

**ESP-IDF 平台典型配置：**

```c
#define CONFIG_USE_LWIP     1
#define CONFIG_USE_USRSCTP  0
```

---

## 14. 典型使用流程

以下是一个完整的使用示例，展示了 libpeer 从初始化到发送媒体数据的完整流程：

```c
#include <pthread.h>
#include <unistd.h>
#include "peer.h"

PeerConnection* g_pc = NULL;
PeerConnectionState g_state = PEER_CONNECTION_CLOSED;
int g_interrupted = 0;

/* 1. 定义回调函数 */
static void onconnectionstatechange(PeerConnectionState state, void* userdata) {
  g_state = state;
  printf("连接状态: %s\n", peer_connection_state_to_string(state));
}

static void onmessage(char* msg, size_t len, void* userdata, uint16_t sid) {
  printf("收到 DataChannel 消息 [SID=%d]: %.*s\n", sid, (int)len, msg);
}

static void onopen(void* userdata) {
  printf("DataChannel 已打开\n");
}

static void onclose(void* userdata) {
  printf("DataChannel 已关闭\n");
}

/* 2. 事件循环线程函数 */
static void* peer_connection_task(void* data) {
  while (!g_interrupted) {
    peer_connection_loop(g_pc);
    usleep(1000);  // 1ms
  }
  return NULL;
}

static void* peer_signaling_task(void* data) {
  while (!g_interrupted) {
    peer_signaling_loop();
    usleep(1000);  // 1ms
  }
  return NULL;
}

int main() {
  pthread_t conn_thread, sig_thread;

  /* 3. 初始化库 */
  peer_init();

  /* 4. 配置 PeerConnection */
  PeerConfiguration config = {
    .ice_servers = {
      {.urls = "stun:stun.l.google.com:19302"},
    },
    .video_codec = CODEC_H264,
    .audio_codec = CODEC_PCMA,
    .datachannel = DATA_CHANNEL_STRING,
  };

  /* 5. 创建 PeerConnection */
  g_pc = peer_connection_create(&config);

  /* 6. 注册回调 */
  peer_connection_oniceconnectionstatechange(g_pc, onconnectionstatechange);
  peer_connection_ondatachannel(g_pc, onmessage, onopen, onclose);

  /* 7. 连接信令服务器 */
  peer_signaling_connect("mqtt://your-signaling-server.com", NULL, g_pc);

  /* 8. 启动事件循环线程 */
  pthread_create(&conn_thread, NULL, peer_connection_task, NULL);
  pthread_create(&sig_thread, NULL, peer_signaling_task, NULL);

  /* 9. 主循环：连接完成后发送媒体数据 */
  while (!g_interrupted) {
    if (g_state == PEER_CONNECTION_COMPLETED) {
      // 发送视频帧（H.264 NALU）
      uint8_t* video_frame = /* 从摄像头或文件获取 */;
      int video_size = /* 帧大小 */;
      peer_connection_send_video(g_pc, video_frame, video_size);

      // 发送音频帧（PCM A-law）
      uint8_t* audio_frame = /* 从麦克风或文件获取 */;
      int audio_size = /* 帧大小 */;
      peer_connection_send_audio(g_pc, audio_frame, audio_size);
    }
    usleep(1000);
  }

  /* 10. 清理资源 */
  pthread_join(sig_thread, NULL);
  pthread_join(conn_thread, NULL);

  peer_signaling_disconnect();
  peer_connection_destroy(g_pc);
  peer_deinit();

  return 0;
}
```

**流程摘要：**

1. 调用 `peer_init()` 初始化库
2. 填充 `PeerConfiguration` 结构体（ICE 服务器、编解码器、DataChannel 类型）
3. 调用 `peer_connection_create()` 创建连接
4. 注册回调函数（状态变化、DataChannel 等）
5. 调用 `peer_signaling_connect()` 连接信令服务器
6. 在独立线程中分别运行 `peer_connection_loop()` 和 `peer_signaling_loop()`
7. 当状态变为 `PEER_CONNECTION_COMPLETED` 后，开始发送媒体数据
8. 退出时依次调用 `peer_signaling_disconnect()`、`peer_connection_destroy()`、`peer_deinit()`

---

## 15. 线程安全说明

- **`peer_connection_loop()` 和 `peer_signaling_loop()`** 应各自在独立线程中运行，不可在同一线程中混合调用。
- **媒体发送函数**（`peer_connection_send_video()`、`peer_connection_send_audio()`）可以在事件循环线程之外的其他线程中调用。
- **回调函数** 在事件循环线程的上下文中被调用。回调中不应执行耗时操作，以免阻塞协议栈处理。如需在回调中做复杂处理，建议通过消息队列将数据转发到其他线程。
- **`peer_connection_destroy()`** 不是线程安全的。调用前必须先停止事件循环线程（确保 `peer_connection_loop()` 不再被调用）。
- **全局信令状态：** `peer_signaling_*` 系列函数使用全局状态，不支持同时维护多个信令连接。如需多个 PeerConnection，应自行实现信令通道。
- **ESP-IDF 平台：** 在 FreeRTOS 环境下，使用 `xTaskCreate()` 替代 `pthread_create()`。建议为事件循环任务分配至少 8KB 栈空间。
