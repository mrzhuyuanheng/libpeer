# 08 DataChannel 与 SCTP 路径

DataChannel 是 WebRTC 中用来传普通消息的通道，可以传字符串，也可以传二进制。

## DataChannel 在协议栈中的位置

```text
应用消息
  -> SCTP
  -> DTLS
  -> ICE selected UDP socket
  -> IP/WiFi
```

对应代码：

- `src/peer_connection.c`：DataChannel API。
- `src/sctp.c`：SCTP 封装和 usrsctp 对接。
- `src/dtls_srtp.c`：DTLS write/read。
- `src/agent.c`：UDP send/recv。

## 启用 DataChannel

`PeerConfiguration` 中设置：

```c
.datachannel = DATA_CHANNEL_BINARY
```

或：

```c
.datachannel = DATA_CHANNEL_STRING
```

ESP32-CAM 示例当前使用：

```c
.datachannel = DATA_CHANNEL_BINARY
```

## SDP 中的 DataChannel

文件：`src/sdp.c`

```text
m=application 50712 UDP/DTLS/SCTP webrtc-datachannel
a=mid:datachannel
a=sctp-port:5000
a=max-message-size:262144
```

这表示：

```text
这个 PeerConnection 支持 WebRTC DataChannel，底层使用 SCTP。
```

## DataChannel 什么时候真正打开

ICE + DTLS 完成后，在 `peer_connection_loop()` 中：

```c
if (pc->config.datachannel) {
  sctp_create_association(&pc->sctp, &pc->dtls_srtp);
}
```

SCTP association 建立成功后，会触发 onopen 回调。

ESP32 日志中看到：

```text
SCTP create socket
Datachannel opened
```

说明 DataChannel 已可用。

## 发送消息流程

应用调用：

```c
peer_connection_datachannel_send(g_pc, message, len);
```

内部流程：

```text
peer_connection_datachannel_send()
  -> peer_connection_datachannel_send_sid()
  -> sctp_outgoing_data()
  -> dtls_srtp_write()
  -> mbedtls_ssl_write()
  -> peer_connection_dtls_srtp_send()
  -> agent_send()
  -> udp_socket_sendto()
```

## 接收消息流程

`peer_connection_loop()` 在 completed 状态收到 UDP 包后：

```text
如果是 DTLS application data
  -> dtls_srtp_read()
  -> sctp_incoming_data()
  -> onmessage callback
```

应用侧回调例子：

```c
static void onmessage(char* msg, size_t len, void* userdata, uint16_t sid) {
  ESP_LOGI(TAG, "Datachannel message: %.*s", len, msg);
}
```

## STRING 和 BINARY 的区别

发送时会选择不同 PPID：

```c
if (pc->config.datachannel == DATA_CHANNEL_STRING)
  PPID_STRING
else
  PPID_BINARY
```

含义：

- STRING：对方按文本消息处理。
- BINARY：对方按二进制消息处理。

ESP32-CAM 发送 JPEG 帧时使用 BINARY。

## ESP32-CAM 为什么用 DataChannel 发画面

ESP32-CAM 的 OV2640 原生输出 JPEG。当前示例直接把 JPEG buffer 当作二进制 DataChannel 消息发给浏览器：

```text
JPEG frame -> DataChannel binary message -> browser JS 显示
```

这不是标准 RTP 视频轨，但很适合资源有限的 ESP32-CAM 演示。

## 注意：DataChannel 不等于无限带宽

DataChannel 连续发送大 JPEG 帧时，可能出现：

```text
Failed to sendto: Not enough space
```

这是因为底层 UDP/lwIP 发送缓冲被打满。解决方向通常是：

- 降低 FPS。
- 降低 JPEG 体积。
- 拥塞时丢帧。
- 不要重发旧帧。

ESP32-CAM 当前已做过这些方向的基础缓解。
