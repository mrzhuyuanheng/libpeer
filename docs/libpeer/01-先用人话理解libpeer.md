# 01 先用人话理解 libpeer

如果你是第一次接触 WebRTC/libpeer，可以先不要记协议名。先把它理解成“让两个设备直接聊天”的一套流程。

## libpeer 想解决什么问题

假设有两个设备：

```text
设备 A：ESP32 / 摄像头 / Raspberry Pi
设备 B：浏览器网页
```

它们想互相传数据，例如：

- 发摄像头画面。
- 发麦克风音频。
- 发控制命令。
- 发普通字符串或二进制消息。

问题是：两个设备通常都躲在 NAT/路由器后面，不能直接知道对方在哪里，也不能一开始就直接发 UDP 包。

libpeer 要做的事就是：

```text
1. 让双方先通过一个中间信令服务认识彼此
2. 互相交换自己的网络地址和安全信息
3. 尝试建立能互通的 UDP 通路
4. 在 UDP 通路上做加密
5. 在加密通路上传音视频或 DataChannel 数据
```

## 可以用打电话比喻

把 WebRTC/libpeer 想成两个人打电话：

| 现实打电话 | libpeer/WebRTC |
|---|---|
| 先通过微信约好手机号 | signaling 交换 SDP |
| 知道对方可能有多个号码 | ICE candidate |
| 试哪个号码能打通 | ICE connectivity check |
| 确认对方身份，建立安全通话 | DTLS handshake + fingerprint |
| 正式说话 | RTP 音视频 / DataChannel 消息 |

## libpeer 里面几个最重要的词

### Signaling

“信令”。它不是传音视频的通道，只是用来交换连接信息。

在本仓库里，信令可以走：

- MQTT/MQTTS。
- HTTP/HTTPS。

相关文件：`src/peer_signaling.c`

### SDP

“连接说明书”。里面写着：

- 我支持什么媒体：audio/video/datachannel。
- 我支持什么 codec：H264、PCMA 等。
- 我的 ICE 用户名密码。
- 我的候选地址 candidate。
- 我的 DTLS 证书 fingerprint。

相关文件：`src/sdp.c`、`src/peer_connection.c`

### ICE Candidate

“我可能能被你连上的地址”。比如：

- 局域网地址。
- STUN 服务器看到的公网映射地址。
- TURN relay 地址。

相关文件：`src/agent.c`、`src/ice.c`

### STUN

用来问服务器：“从公网看，我的 IP/端口是什么？”

相关文件：`src/stun.c`、`src/agent.c`

### TURN

当双方直连失败时，通过中继服务器转发流量。代码里有 TURN allocate 的基础逻辑，但当前实际常见测试主要依赖 STUN/UDP 直连。

相关文件：`src/agent.c`

### DTLS

UDP 上的 TLS。用于让双方在 UDP 通路上建立安全连接，并为 SRTP/DataChannel 提供加密基础。

相关文件：`src/dtls_srtp.c`

### SRTP

加密版 RTP。标准音视频包走 SRTP。

相关文件：`src/dtls_srtp.c`、`src/rtp.c`

### RTP/RTCP

RTP 负责传音视频数据包，RTCP 负责媒体控制反馈，例如丢包、请求关键帧等。

相关文件：`src/rtp.c`、`src/rtcp.c`

### SCTP/DataChannel

WebRTC DataChannel 底层使用 SCTP。DataChannel 可以发字符串或二进制数据。

相关文件：`src/sctp.c`、`src/peer_connection.c`

## 最容易混淆的一点

WebRTC 连接中有两条概念上不同的路：

```text
信令路：
  MQTT/HTTP -> 只交换 SDP/offer/answer/control，不传真正视频

媒体/数据路：
  UDP + ICE -> DTLS/SRTP/SCTP -> 传真正音视频或 DataChannel 数据
```

你看到的 `mqtts://broker.emqx.io/...` 只是信令地址，不是视频流服务器。视频/数据真正跑起来以后，是浏览器和设备之间通过 ICE 选出来的 UDP 通路传输。
