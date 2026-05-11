# 09 SCTP 与 WebRTC DataChannel

DataChannel 是 WebRTC 中传普通数据的通道。它可以传文本，也可以传二进制。

## DataChannel 是什么

DataChannel 类似浏览器和设备之间的一条消息通道：

```text
浏览器 send("ping") -> ESP32 收到 ping
ESP32 send("pong") -> 浏览器收到 pong
```

也可以传二进制，例如 ESP32-CAM 当前传 JPEG 帧。

## SCTP 是什么

SCTP 是 Stream Control Transmission Protocol。WebRTC DataChannel 使用 SCTP 来承载消息。

libpeer 中默认使用 usrsctp：

```c
#define CONFIG_USE_USRSCTP 1
```

相关文件：`src/sctp.c`

## DataChannel 协议栈

```text
应用消息
  -> SCTP
  -> DTLS
  -> ICE selected UDP socket
  -> IP/WiFi
```

注意它不是：

```text
DataChannel -> RTP
```

DataChannel 和 RTP 是两条不同的上层路径。

## libpeer 中如何启用

配置：

```c
.datachannel = DATA_CHANNEL_BINARY
```

SDP 中会出现：

```text
m=application 50712 UDP/DTLS/SCTP webrtc-datachannel
a=sctp-port:5000
```

## 发送路径

```text
peer_connection_datachannel_send()
  -> sctp_outgoing_data()
  -> dtls_srtp_write()
  -> agent_send()
  -> udp_socket_sendto()
```

## 接收路径

```text
UDP 收包
  -> 判断是 DTLS application data
  -> dtls_srtp_read()
  -> sctp_incoming_data()
  -> onmessage 回调
```

## ESP32-CAM 为什么使用 DataChannel 传画面

当前 ESP32-CAM 的摄像头 OV2640 输出 JPEG。为了快速跑通，示例把每一帧 JPEG 当作 DataChannel 二进制消息发给浏览器。

路径：

```text
OV2640 JPEG
  -> peer_connection_datachannel_send()
  -> SCTP
  -> DTLS
  -> UDP
```

## DataChannel 的限制

DataChannel 可以传二进制，但它不是专门的视频协议。

连续高频发送 JPEG 帧可能导致：

```text
Failed to sendto: Not enough space
```

因此当前 ESP32-CAM 需要控制：

- 分辨率。
- JPEG 质量。
- FPS。
- 发送失败时丢帧。

## 小白理解

```text
DataChannel：WebRTC 里的普通消息通道
SCTP：DataChannel 的消息封装协议
DTLS：给 SCTP 加密
UDP：真正发包的底层通道
```
