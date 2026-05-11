# 06 SDP 会话描述协议

SDP 是 Session Description Protocol，会话描述协议。它不是传输协议，而是一份文本说明书。

## SDP 解决什么问题

建立 WebRTC 前，双方必须知道：

- 对方支持音频吗？
- 支持视频吗？
- 支持 DataChannel 吗？
- 用什么 codec？
- ICE 用户名密码是什么？
- 有哪些 candidate 地址？
- DTLS 证书 fingerprint 是什么？

这些信息都写在 SDP 里。

## libpeer 生成 SDP 的位置

相关文件：

- `src/sdp.c`
- `src/peer_connection.c`

核心函数：

```c
sdp_create()
sdp_append_h264()
sdp_append_pcma()
sdp_append_pcmu()
sdp_append_datachannel()
peer_connection_create_offer()
peer_connection_create_answer()
```

## SDP 中的媒体描述

### H264 视频

```text
m=video 9 UDP/TLS/RTP/SAVPF 96
a=rtpmap:96 H264/90000
a=rtcp-fb:96 nack
a=rtcp-fb:96 nack pli
```

说明：

- 这是标准视频 RTP/SRTP 路径。
- codec 是 H264。
- 支持 NACK/PLI 反馈。

### PCMA 音频

```text
m=audio 9 UDP/TLS/RTP/SAVP 8
a=rtpmap:8 PCMA/8000
```

说明：

- G.711 A-law。
- 8000Hz。

### DataChannel

```text
m=application 50712 UDP/DTLS/SCTP webrtc-datachannel
a=sctp-port:5000
```

说明：

- 这是 WebRTC DataChannel。
- 使用 SCTP over DTLS。

## SDP 中的 ICE 信息

```text
a=ice-ufrag:xxxx
a=ice-pwd:xxxxxxxxxxxxxxxxxxxxxxxx
a=candidate:...
```

说明：

- `ice-ufrag` / `ice-pwd` 用于 STUN 连通性检查。
- `candidate` 是本端可尝试连接的地址。

## SDP 中的 DTLS 信息

```text
a=fingerprint:sha-256 AA:BB:CC:...
a=setup:active/passive
```

说明：

- `fingerprint` 用于验证 DTLS 证书。
- `setup` 决定 DTLS client/server 角色。

## SDP 如何通过 signaling 传递

SDP 本身不会自己发送。libpeer 把 SDP 放进：

- HTTP POST body。
- MQTT JSON-RPC result/params。

然后对端收到后调用：

```c
peer_connection_set_remote_description()
```

## 小白理解

```text
SDP = 连接说明书
Signaling = 发送说明书的快递
ICE/DTLS/RTP/SCTP = 按说明书真正建立连接和传数据
```
