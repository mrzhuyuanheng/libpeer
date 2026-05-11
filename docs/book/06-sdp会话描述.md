# 06 SDP 会话描述

SDP 可以理解成 WebRTC 连接前双方交换的“连接说明书”。它不是传输协议，而是一段文本，描述我支持什么、我有哪些地址、我用什么安全指纹、我要不要 DataChannel/音视频。

## SDP 在流程中的位置

```mermaid
sequenceDiagram
  participant ESP32 as ESP32/libpeer
  participant MQTT as MQTT Broker
  participant Browser as Browser

  Browser->>MQTT: 请求 offer
  MQTT->>ESP32: method=offer
  ESP32->>ESP32: 创建本地 SDP offer
  ESP32->>MQTT: result=offer SDP
  MQTT->>Browser: offer SDP
  Browser->>Browser: setRemoteDescription + createAnswer
  Browser->>MQTT: method=answer, params=answer SDP
  MQTT->>ESP32: answer SDP
  ESP32->>ESP32: setRemoteDescription
```

相关代码：

| 文件 | 函数 | 作用 |
|---|---|---|
| `src/peer_connection.c` | `peer_connection_create_offer()` | 创建 SDP offer |
| `src/peer_connection.c` | `peer_connection_create_answer()` | 创建 SDP answer |
| `src/peer_connection.c` | `peer_connection_set_remote_description()` | 解析远端 SDP |
| `src/agent.c` | `agent_set_remote_description()` | 从 SDP 中提取 ICE 信息 |
| `src/sdp.c` | SDP 文本拼接辅助 | 生成各类 `m=`、`a=` 行 |

## SDP 的基本格式

SDP 是按行组织的文本，每行形如：

```text
<type>=<value>
```

常见行：

| 行 | 含义 |
|---|---|
| `v=0` | SDP 版本 |
| `o=` | origin，会话来源 |
| `s=` | session name，会话名 |
| `t=0 0` | 时间信息 |
| `m=application ...` | DataChannel/SCTP 媒体描述 |
| `m=audio ...` | 音频媒体描述 |
| `m=video ...` | 视频媒体描述 |
| `a=ice-ufrag:` | ICE 用户名片段 |
| `a=ice-pwd:` | ICE 密码 |
| `a=fingerprint:` | DTLS 证书指纹 |
| `a=setup:` | DTLS 主动/被动角色 |
| `a=candidate:` | ICE candidate 地址 |

## ICE 相关字段

```text
a=ice-ufrag:AbCd
a=ice-pwd:xxxxxxxxxxxxxxxxxxxxxxxx
a=candidate:1 1 UDP 2122260223 192.168.32.220 54321 typ host
```

| 字段 | 用途 |
|---|---|
| `ice-ufrag` | STUN Binding Request 中的用户名一部分 |
| `ice-pwd` | STUN 消息完整性校验密码 |
| `candidate` | 一个可能能连通的 IP/端口/类型 |

libpeer 解析 candidate 的代码在 `src/ice.c`。

## DTLS 相关字段

```text
a=fingerprint:sha-256 AA:BB:CC:...
a=setup:active
```

| 字段 | 用途 |
|---|---|
| `fingerprint` | 防止中间人攻击，确认 DTLS 证书指纹 |
| `setup:active` | 这一端主动发起 DTLS 握手 |
| `setup:passive` | 这一端等待 DTLS 握手 |

libpeer 创建 SDP 时会把本地 DTLS fingerprint 写进去。

## DataChannel 相关字段

WebRTC DataChannel 通常在 SDP 里表现为 application m-line，例如：

```text
m=application 9 UDP/DTLS/SCTP webrtc-datachannel
a=sctp-port:5000
```

它说明：

```text
我要建立一个基于 SCTP over DTLS 的 DataChannel。
```

当前 ESP32-CAM 的 JPEG 画面就是通过这个 DataChannel 发送。

## 音视频相关字段

标准音视频轨会出现 `m=audio` 或 `m=video`：

```text
m=audio 9 UDP/TLS/RTP/SAVPF 8
m=video 9 UDP/TLS/RTP/SAVPF 102
```

| 行 | 说明 |
|---|---|
| `m=audio` | 音频媒体轨 |
| `m=video` | 视频媒体轨 |
| `RTP/SAVPF` | RTP + SRTP + RTCP feedback 体系 |
| payload type | codec 编号，例如 PCMA/H264 |

当前 AI-Thinker ESP32-CAM 虽然代码里配置了 `audio_codec = CODEC_PCMA`，但没有实际采集和发送 AI-Thinker 音频；摄像头 JPEG 也没有走标准 RTP 视频轨。

## SDP 不是数据通道

SDP 只是一段描述文本：

```text
它告诉对方“我怎么连、我支持什么、我有哪些候选地址”。
它不传 camera 画面。
```

真正传数据要等：

```text
SDP 交换完成
-> ICE 选路成功
-> DTLS 握手成功
-> SCTP/DataChannel 打开
```

所以看到 SDP 交换成功后，还要继续看 `PeerConnectionState`。
