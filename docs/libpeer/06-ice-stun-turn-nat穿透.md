# 06 ICE、STUN、TURN 与 NAT 穿透

WebRTC 最难理解的一层通常是 ICE。本文用小白视角讲清楚它在 libpeer 里做什么。

## 为什么需要 ICE

很多设备都在路由器后面，例如：

```text
ESP32:   192.168.32.178
浏览器:  192.168.32.xxx 或另一个公网/内网地址
```

这些局域网地址对公网设备通常不可直接访问。ICE 的目标是：

```text
找到一对双方都能互相发 UDP 包的地址和端口。
```

这“一对地址”叫 candidate pair。

## Candidate 是什么

Candidate 是“候选地址”。常见类型：

| 类型 | 含义 |
|---|---|
| host | 本机局域网地址，例如 `192.168.32.178:xxxxx` |
| srflx | STUN 服务器看到的公网映射地址 |
| relay | TURN 服务器提供的中继地址 |

相关文件：

- `src/ice.c`：candidate 文本生成/解析。
- `src/agent.c`：candidate 收集和检查。

## libpeer 如何收集本地 candidate

函数：`agent_gather_candidate()`

### host candidate

当 `urls == NULL` 时，创建 host candidate：

```c
agent_create_host_addr(agent);
```

它会查找本机网络接口地址，并绑定 UDP socket 的本地端口。

### STUN candidate

如果 URL 是：

```text
stun:stun.l.google.com:19302
```

流程：

```text
解析 stun.l.google.com
-> UDP 发 STUN Binding Request
-> 收到 STUN Binding Response
-> 从 response 里取公网映射地址
-> 生成 srflx candidate
```

相关代码：`agent_create_stun_addr()`

### TURN candidate

如果 URL 是：

```text
turn:host:port
```

代码里有 TURN allocate 逻辑，会尝试申请 relayed address。

相关代码：`agent_create_turn_addr()`

## 远端 candidate 从哪里来

远端 candidate 在对方 SDP 里：

```text
a=candidate:...
```

libpeer 解析远端 SDP 时调用：

```c
agent_set_remote_description()
```

它会保存：

- remote ufrag。
- remote pwd。
- remote candidates。

## Candidate Pair 是什么

本地 candidate 和远端 candidate 两两组合：

```text
本地 candidate A + 远端 candidate X = candidate pair 1
本地 candidate A + 远端 candidate Y = candidate pair 2
本地 candidate B + 远端 candidate X = candidate pair 3
...
```

函数：`agent_update_candidate_pairs()`

之后 ICE 会一个个试这些 pair，看哪个能通。

## 连通性检查怎么做

函数：`agent_connectivity_check()`

过程：

```text
选择一个 candidate pair
-> 发 STUN Binding Request 给远端 candidate 地址
-> 对方收到后回 STUN Binding Response
-> 本端收到 Response
-> candidate pair 标记为 succeeded
```

如果成功，PeerConnection 状态进入：

```text
PEER_CONNECTION_CONNECTED
```

## STUN 包和媒体包怎么区分

在 `peer_connection_loop()` 里，ICE 连接完成前主要处理 STUN。

在连接完成后，收到 UDP 包时会判断：

```text
RTCP?
DTLS?
RTP?
Unknown?
```

STUN 处理主要在 `agent_recv()` 和 `stun_probe()` 附近。

## 为什么日志里会有 Only UDP transport is supported

文件：`src/ice.c`

解析 candidate 时，如果 transport 不是 UDP，会打印：

```text
Only UDP transport is supported
```

这表示 libpeer 当前只支持 UDP candidate。浏览器 SDP 里可能包含 TCP candidate，这些会被忽略。只要还有 UDP candidate 能连通，这不是致命问题。

## 小白理解重点

ICE 就像双方在试电话号码：

```text
我的局域网号码能不能打给你？
我的公网映射号码能不能打给你？
要不要通过中继号码？
```

试通以后，就固定使用这条 UDP 路径，后续 DTLS、SRTP、SCTP 都跑在这条路径上。
