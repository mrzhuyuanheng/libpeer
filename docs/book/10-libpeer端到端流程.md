# 10 libpeer 端到端流程

本章把前面所有协议串起来，按 ESP32-CAM 从上电到浏览器看到画面的顺序讲。

## 总流程图

```mermaid
flowchart TB
  A[ESP32 上电启动] --> B[WiFi 连接 AP]
  B --> C[获取 IPv4 地址]
  C --> D[初始化 OV2640 camera]
  D --> E[创建 PeerConnection]
  E --> F[连接 MQTT broker]
  F --> G[订阅 /invoke topic]
  G --> H[浏览器打开网页并使用同一个 id]
  H --> I[MQTT 交换 JSON-RPC signaling]
  I --> J[交换 SDP offer/answer]
  J --> K[收集并解析 ICE candidate]
  K --> L[ICE/STUN 连通性检查]
  L -->|成功| M[DTLS 握手]
  L -->|失败| X[PeerConnectionState: 5]
  M --> N[SCTP/DataChannel 建立]
  N --> O[Datachannel opened]
  O --> P[ESP32 发送 JPEG 帧]
  P --> Q[浏览器显示 camera 画面]
```

## 第 1 阶段：WiFi/IP 准备

日志：

```text
example_netif_sta ip: 192.168.32.178
Connected to example_netif_sta
```

协议层：

| 层 | 协议/机制 |
|---|---|
| 链路层 | WiFi 连接 AP |
| 网络层 | DHCP 获取 IPv4 |
| 后续依赖 | DNS、MQTT、STUN 都依赖 IP 可用 |

## 第 2 阶段：camera 初始化

日志：

```text
Detected OV2640 camera
cam config ok
Camera Task Started
```

应用层：

| 模块 | 文件 |
|---|---|
| camera init | `examples/esp32/main/camera.c` |
| camera task | `examples/esp32/main/camera.c` |
| AI-Thinker pins | `examples/esp32/main/camera.c` |

这阶段只说明摄像头能采集，不代表网络已连通。

## 第 3 阶段：MQTT signaling 建立

日志：

```text
Host: broker.emqx.io, Port: 8883, Path: /public/id
Connecting to server: ...:8883
handshake success
MQTT_Connect succeeded.
Subscribing topic /public/id/invoke
MQTT Subscribe succeeded.
```

封装路径：

```text
MQTT -> TLS -> TCP -> IP -> WiFi
```

这阶段成功说明：

```text
ESP32 可以连 broker，准备接收浏览器 signaling。
```

它不说明：

```text
浏览器和 ESP32 的 UDP 数据通路已经成功。
```

## 第 4 阶段：SDP offer/answer

浏览器和 ESP32 通过 MQTT 交换 SDP。

SDP 包含：

| 内容 | 作用 |
|---|---|
| codec 信息 | 支持哪些音视频/数据能力 |
| DataChannel 信息 | 是否建立 SCTP DataChannel |
| ICE ufrag/pwd | STUN 连通性检查凭据 |
| ICE candidate | 可尝试连接的地址 |
| DTLS fingerprint | 安全校验 |

相关代码：

| 文件 | 作用 |
|---|---|
| `src/peer_signaling.c` | 收发 JSON-RPC signaling |
| `src/peer_connection.c` | 创建/解析 SDP |
| `src/agent.c` | 解析 ICE 字段 |

## 第 5 阶段：ICE/STUN 找 UDP 通路

日志：

```text
ice server: stun:stun.l.google.com:19302
Resolved stun.l.google.com -> ...
PeerConnectionState: 2
```

含义：

```text
进入 ICE checking，开始测试候选地址组合。
```

成功：

```text
PeerConnectionState: 3
PeerConnectionState: 4
```

失败：

```text
PeerConnectionState: 5
```

远程 5G/VPN 下失败时，通常不是 MQTT 问题，而是没有可用 UDP candidate pair，需要 TURN。

## 第 6 阶段：DTLS/SCTP/DataChannel

成功后日志：

```text
SCTP create socket
PeerConnectionState: 4
Datachannel opened
```

封装路径：

```text
SCTP -> DTLS -> UDP -> IP -> WiFi
```

这阶段完成后，应用层才能开始稳定发送 JPEG。

## 第 7 阶段：camera JPEG 传输

日志：

```text
Camera FPS=15.xx
Datachannel message: ping
```

数据路径：

```text
OV2640 JPEG
  -> camera_task
  -> peer_connection_datachannel_send
  -> SCTP
  -> DTLS
  -> ICE UDP
  -> 手机浏览器
```

如果出现：

```text
Failed to sendto: Not enough space
```

通常说明发送压力过大或网络拥塞，应降低 FPS、降低分辨率、增大压缩、丢弃旧帧。

## 本地同 WiFi 与远程 5G 的差异

| 阶段 | 同 WiFi | 手机 5G/VPN |
|---|---|---|
| MQTT signaling | 通常可用 | 通常可用 |
| mDNS `.local` | 可能解析成功 | 通常失败 |
| host candidate | 可能可用 | 通常不可用 |
| srflx candidate | 视 NAT | 视运营商/VPN/NAT |
| TURN relay | 通常不需要 | 推荐使用 |
| 成功率 | 高 | 只靠 STUN 较低 |

## 一句话串联

```text
WiFi/IP 让 ESP32 上网；
DNS 找到 broker/STUN；
MQTT/TLS/TCP 交换 SDP；
SDP 告诉双方连接参数；
ICE/STUN/TURN 找到 UDP 通路；
DTLS 建立安全层；
SCTP 打开 DataChannel；
JPEG 通过 DataChannel 发给浏览器。
```
