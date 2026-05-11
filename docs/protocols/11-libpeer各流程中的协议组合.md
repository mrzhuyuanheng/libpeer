# 11 libpeer 各流程中的协议组合

本文档按 libpeer 的不同阶段，列出每个阶段用到哪些协议，以及它们的作用。

## 流程 1：连接 signaling 服务

### MQTT URL

例子：

```text
mqtts://broker.emqx.io/public/spotted-happy-tiger
```

协议组合：

```text
DNS -> TCP -> TLS -> MQTT
```

作用：

- DNS：解析 `broker.emqx.io`。
- TCP：连接 broker 的 8883 端口。
- TLS：加密 MQTT 连接。
- MQTT：订阅/发布 signaling 消息。

相关代码：

- `src/peer_signaling.c`
- `src/ssl_transport.c`
- `src/socket.c`

### HTTP URL

例子：

```text
https://example.com/path
```

协议组合：

```text
DNS -> TCP -> TLS -> HTTP
```

作用：

- HTTP POST 发送 SDP offer。
- HTTP response 接收 SDP answer。

## 流程 2：交换 offer/answer

协议组合：

```text
JSON-RPC -> SDP -> MQTT/HTTP -> TLS/TCP
```

作用：

- JSON-RPC：表示调用 `offer`、`answer`、`state`、`close`。
- SDP：承载真正的连接说明。
- MQTT/HTTP：把这些消息送到对端。

相关代码：

- `src/peer_signaling.c`
- `src/sdp.c`
- `src/peer_connection.c`

## 流程 3：收集本地 candidate

协议组合：

```text
本地网卡查询 -> host candidate
DNS -> UDP -> STUN -> srflx candidate
UDP -> TURN -> relay candidate，可选
```

作用：

- host candidate：本机局域网地址。
- srflx candidate：STUN 服务器看到的公网映射地址。
- relay candidate：TURN 中继地址。

相关代码：

- `src/agent.c`
- `src/stun.c`
- `src/ice.c`

## 流程 4：解析远端 SDP

协议组合：

```text
SDP 文本解析
  -> ICE 信息
  -> DTLS fingerprint
  -> audio/video/datachannel 信息
```

作用：

- 取出远端 `ice-ufrag` / `ice-pwd`。
- 取出远端 candidate。
- 取出远端 fingerprint。
- 取出远端 audio/video SSRC。

相关代码：

- `peer_connection_set_remote_description()`
- `agent_set_remote_description()`

## 流程 5：ICE 连通性检查

协议组合：

```text
STUN Binding Request/Response -> UDP
```

作用：

- 测试本地 candidate 和远端 candidate 是否能互发 UDP。
- 成功后选出 selected candidate pair。

相关代码：

- `agent_select_candidate_pair()`
- `agent_connectivity_check()`

## 流程 6：DTLS 握手和 SRTP 密钥

协议组合：

```text
DTLS -> ICE selected UDP
DTLS exporter -> SRTP keys
```

作用：

- DTLS：在已打通的 UDP 路径上做安全握手。
- fingerprint：验证对端证书。
- exporter：导出 SRTP 密钥。
- SRTP session：准备加密/解密 RTP/RTCP。

相关代码：`src/dtls_srtp.c`

## 流程 7：DataChannel 打开与收发

协议组合：

```text
DataChannel API
  -> SCTP
  -> DTLS
  -> ICE selected UDP
```

作用：

- SCTP：提供 DataChannel 消息语义。
- DTLS：加密 SCTP 数据。
- UDP：实际发送。

相关代码：

- `src/sctp.c`
- `src/peer_connection.c`

## 流程 8：标准音视频发送

协议组合：

```text
编码音视频
  -> RTP
  -> SRTP
  -> ICE selected UDP
```

作用：

- RTP：封装音视频时间戳、序号、SSRC。
- SRTP：加密 RTP。
- UDP：实时发送。

相关代码：

- `peer_connection_send_audio()`
- `peer_connection_send_video()`
- `src/rtp.c`
- `src/dtls_srtp.c`

## 流程 9：标准音视频接收

协议组合：

```text
ICE selected UDP
  -> SRTP decrypt
  -> RTP depacketize
  -> audio/video callback
```

作用：

- 解密对端 RTP 包。
- 根据 SSRC 判断音频还是视频。
- 调用应用回调。

相关代码：`peer_connection_loop()`

## 流程 10：RTCP 控制反馈

协议组合：

```text
RTCP
  -> SRTP/SRTCP
  -> ICE selected UDP
```

作用：

- 处理 PLI/FIR 等关键帧请求。
- 未来可扩展拥塞控制和丢包反馈。

相关代码：

- `src/rtcp.c`
- `peer_connection_incoming_rtcp()`

## 小白总结

libpeer 每个阶段用的协议不一样：

```text
先用 MQTT/HTTP 认识对方
再用 SDP 交换说明书
再用 ICE/STUN 找 UDP 路
再用 DTLS 建安全层
最后才用 SCTP 传 DataChannel，或用 RTP/SRTP 传音视频
```
