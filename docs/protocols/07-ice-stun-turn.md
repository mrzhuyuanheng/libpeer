# 07 ICE、STUN、TURN

ICE、STUN、TURN 都和 NAT 穿透有关。它们帮助两个设备找到能互相通信的 UDP 路径。

## NAT 是什么问题

ESP32 通常在路由器后面：

```text
ESP32: 192.168.32.178
```

这个地址只在家里局域网有效，公网浏览器不一定能直接访问。因此需要 NAT 穿透。

## ICE 是总流程

ICE 是 Interactive Connectivity Establishment。它不是一个单独的包格式，而是一整套“找路流程”。

它会：

```text
收集本地 candidate
收集远端 candidate
组合 candidate pair
一个个发 STUN Binding Request 测试
选出能通的一对地址
```

相关代码：`src/agent.c`、`src/ice.c`

## STUN 是什么

STUN 是一个 UDP 协议，常用于：

1. 问 STUN 服务器：“公网看到我的地址是什么？”
2. 在 ICE candidate pair 之间做连通性检查。

示例：

```text
stun:stun.l.google.com:19302
```

libpeer 会发 STUN Binding Request，收到 Binding Response 后得到 srflx candidate。

相关代码：`src/stun.c`、`src/agent.c`

## TURN 是什么

TURN 是中继协议。当 P2P 直连失败时，可以让双方都连到 TURN 服务器，由 TURN 转发数据。

libpeer 中有 TURN allocate 的基础逻辑：

```c
agent_create_turn_addr()
```

但当前 ESP32-CAM 常见测试主要依赖 STUN/UDP 直连。

## Candidate 类型

| 类型 | 来源 | 含义 |
|---|---|---|
| host | 本机网卡 | 局域网地址 |
| srflx | STUN | 公网映射地址 |
| relay | TURN | 中继地址 |

## ICE 检查成功后发生什么

ICE 成功后，libpeer 选出：

```text
selected candidate pair
```

后续所有 WebRTC 数据都通过这个 pair 对应的 UDP socket 发出去：

```text
DTLS
SRTP/RTP
SCTP/DataChannel
```

## 常见日志

```text
ice server: stun:stun.l.google.com:19302
Resolved stun.l.google.com -> 74.125.250.129
Resolved stun/turn server 74.125.250.129:19302
PeerConnectionState: 2
PeerConnectionState: 3
```

大致说明：

- STUN 服务器解析成功。
- ICE 进入 checking。
- ICE 已 connected。

## 小白理解

```text
ICE：找路总管
STUN：帮你知道自己的公网映射地址，也用来测试这条路通不通
TURN：直连失败时的中转站
```
