# 01 IP、UDP、TCP 基础

本文档解释 libpeer 中最底层的网络协议：IP、UDP、TCP。

## IP 是什么

IP 可以理解为“网络地址系统”。每台设备联网后会有 IP 地址，例如：

```text
ESP32: 192.168.32.178
路由器: 192.168.32.1
STUN 服务器: 74.125.250.129
MQTT broker: 34.243.217.54
```

IP 负责把数据包从一个地址送到另一个地址。

libpeer 相关代码：

- `src/address.c`
- `src/address.h`
- `src/socket.c`

## UDP 是什么

UDP 是一种“尽力发送”的传输协议。

特点：

- 不建立连接。
- 不保证送达。
- 不保证顺序。
- 延迟低。
- 适合实时音视频和 WebRTC。

WebRTC 真实数据通路主要跑在 UDP 上。

libpeer 中 UDP 用于：

- STUN Binding Request/Response。
- ICE 连通性检查。
- DTLS over UDP。
- SRTP 音视频包。
- DataChannel 底层传输。

相关代码：`src/socket.c`

```c
udp_socket_open()
udp_socket_sendto()
udp_socket_recvfrom()
```

## TCP 是什么

TCP 是一种“可靠连接”的传输协议。

特点：

- 先建立连接。
- 保证数据可靠送达。
- 保证顺序。
- 有重传和拥塞控制。
- 延迟通常比 UDP 高。

libpeer 中 TCP 主要用于 signaling：

- HTTP/HTTPS。
- MQTT/MQTTS。

相关代码：`src/socket.c`

```c
tcp_socket_open()
tcp_socket_connect()
tcp_socket_send()
tcp_socket_recv()
```

## 为什么 signaling 用 TCP，媒体用 UDP

signaling 传的是 SDP/JSON 这类小文本，要求可靠，不要求低延迟：

```text
MQTT/HTTP -> TCP
```

音视频和 DataChannel 需要实时性，尤其音视频宁愿丢一点，也不希望排队太久：

```text
ICE/DTLS/SRTP/SCTP -> UDP
```

## 在 ESP32 上的实际情况

ESP32 上这些 socket 最终由 ESP-IDF/lwIP 提供。

例如你看到的错误：

```text
Failed to sendto: Not enough space
```

就是 UDP `sendto()` 失败，通常表示 lwIP/UDP 发送缓冲压力过大。

## 小白理解

可以这样记：

```text
IP：地址
UDP：快递员，快但不保证
TCP：挂号信，可靠但更重
```

libpeer 中：

```text
TCP：主要用来协商连接
UDP：主要用来真正实时传数据
```
