# 05 SDP、Offer、Answer

SDP 可以理解为 WebRTC 的“连接说明书”。双方先交换 SDP，才知道怎么连接、传什么、用什么加密。

## Offer 和 Answer 是什么

```text
Offer：我想和你建立连接，这是我的能力和地址。
Answer：我接受连接，这是我的能力和地址。
```

libpeer 相关函数：

- `peer_connection_create_offer()`
- `peer_connection_create_answer()`
- `peer_connection_set_remote_description()`

文件：`src/peer_connection.c`

## libpeer 生成 SDP 的流程

`peer_connection_create_sdp()` 会做：

```text
1. 设置 DTLS 角色
2. 重置 DTLS/SRTP session
3. 生成 ICE ufrag/pwd
4. 写入 fingerprint
5. 写入 audio/video/datachannel m-line
6. 收集 host/STUN/TURN candidate
7. 把 candidate 写入 SDP
8. 通过 onicecandidate 回调交给 signaling
```

## SDP 里常见字段

### 基础字段

文件：`src/sdp.c`

```text
v=0
o=- ...
s=-
t=0 0
a=group:BUNDLE ...
```

含义：

- `v/o/s/t`：SDP 基础信息。
- `a=group:BUNDLE`：多个媒体流复用同一条 ICE/DTLS 连接。

### ICE 字段

```text
a=ice-ufrag:xxxx
a=ice-pwd:xxxxxxxxxxxxxxxxxxxxxxxx
a=candidate:...
```

含义：

- `ice-ufrag` / `ice-pwd`：ICE 连通性检查时用的短期凭据。
- `candidate`：本端候选地址。

相关代码：

- `agent_create_ice_credential()`
- `agent_get_local_description()`
- `ice_candidate_to_description()`

### DTLS fingerprint

```text
a=fingerprint:sha-256 AA:BB:CC:...
a=setup:active/passive
```

含义：

- `fingerprint`：本端 DTLS 证书指纹，对端用它校验证书。
- `setup`：决定 DTLS 谁当 client，谁当 server。

相关代码：`src/dtls_srtp.c`、`src/peer_connection.c`

### 视频 m-line

如果配置 `CODEC_H264`，会生成：

```text
m=video 9 UDP/TLS/RTP/SAVPF 96
a=rtpmap:96 H264/90000
a=rtcp-fb:96 nack
a=rtcp-fb:96 nack pli
a=ssrc:1 cname:webrtc-h264
a=sendrecv
a=mid:video
a=rtcp-mux
```

文件：`src/sdp.c`

这表示标准视频路径是 RTP/SRTP，codec 是 H264。

### 音频 m-line

PCMA：

```text
m=audio 9 UDP/TLS/RTP/SAVP 8
a=rtpmap:8 PCMA/8000
a=ssrc:4 cname:webrtc-pcma
```

PCMU：

```text
m=audio 9 UDP/TLS/RTP/SAVP 0
a=rtpmap:0 PCMU/8000
```

Opus 虽然有 SDP 输出函数，但代码注释中 `CODEC_OPUS` 标注未实现，实际使用要谨慎。

### DataChannel m-line

如果启用 DataChannel，会生成：

```text
m=application 50712 UDP/DTLS/SCTP webrtc-datachannel
a=mid:datachannel
a=sctp-port:5000
a=max-message-size:262144
```

文件：`src/sdp.c`

这表示 DataChannel 使用 SCTP over DTLS。

## libpeer 如何解析远端 SDP

函数：`peer_connection_set_remote_description()`

它主要解析：

| 字段 | 保存到哪里 | 用途 |
|---|---|---|
| `a=setup` | DTLS role | 确定本端 active/passive |
| `a=fingerprint` | remote fingerprint | DTLS 证书校验 |
| `a=ice-ufrag` | remote_ufrag | STUN connectivity check |
| `a=ice-pwd` | remote_upwd | STUN message integrity |
| `a=candidate` | remote_candidates | 生成 candidate pair |
| `a=ssrc` | remote audio/video ssrc | RTP 包路由到 audio/video decoder |

解析完 answer 后，状态会进入：

```text
PEER_CONNECTION_CHECKING
```

## 小白理解重点

你可以把 SDP 当作一份文本合同：

```text
我是谁，我支持什么，我的地址可能有哪些，我的安全指纹是什么。
```

双方交换完这份合同后，才开始真正尝试 UDP 互通和 DTLS 加密。
