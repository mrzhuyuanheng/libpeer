# 02 ICE 交互式连接建立

ICE，全称 Interactive Connectivity Establishment，交互式连接建立。它不是一个单独报文格式，而是一套机制：收集多个候选地址，交换给对方，然后通过 STUN connectivity check 选出真正能通的网络路径。

## 1. ICE 要解决什么问题

大多数设备不直接暴露公网 IP：

```text
ESP32-CAM -> 家里路由器 NAT -> 公网
手机浏览器 -> 5G 运营商 NAT/VPN -> 公网
```

双方直接互相发 UDP 包可能失败。ICE 的目标是：

```text
在双方可能的多个地址之间，找出一对真正能互通的地址。
```

## 2. ICE 的核心概念

| 概念 | 说明 |
|---|---|
| Candidate | 一个可能可用的通信地址，例如 IP + port + type |
| Candidate Pair | 本地 candidate + 远端 candidate 的组合 |
| Gathering | 收集本地 candidate 的过程 |
| Connectivity Check | 用 STUN Binding Request 测试 pair 是否能通 |
| Nomination | 选定最终使用的 pair |
| ICE ufrag/pwd | 用于 STUN 短期凭据校验 |

## 3. ICE candidate 类型

| 类型 | 来源 | 示例 | 说明 |
|---|---|---|---|
| host | 本机网卡地址 | `192.168.32.178:54321` | 同局域网常用，公网不可直接访问 |
| srflx | STUN 映射地址 | `公网IP:端口` | NAT 友好时可用于 P2P |
| relay | TURN 中继地址 | `TURN服务器IP:端口` | P2P 失败时最稳，但占服务器带宽 |
| prflx | peer reflexive | 检查过程中发现 | 复杂场景中动态发现 |

libpeer 当前主要处理 host、srflx、relay。

## 4. ICE 总流程

```mermaid
sequenceDiagram
  participant A as ESP32/libpeer
  participant S as STUN/TURN Server
  participant Sig as MQTT/HTTP Signaling
  participant B as Browser

  A->>A: 收集 host candidate
  A->>S: STUN Binding Request
  S-->>A: XOR-MAPPED-ADDRESS -> srflx candidate
  A->>Sig: 发送 SDP + candidates
  Sig->>B: 转发给浏览器
  B->>Sig: 返回 SDP + candidates
  Sig->>A: 转发给 ESP32
  A->>A: 组成 candidate pairs
  loop Connectivity Check
    A->>B: STUN Binding Request 到某个 remote candidate
    B-->>A: STUN Binding Response
  end
  A->>A: 选定 nominated pair
```

## 5. Candidate 字符串格式

SDP 中 candidate 行示例：

```text
a=candidate:0 1 UDP 2122260223 192.168.32.178 54321 typ host
```

抽象格式：

```text
a=candidate:<foundation> <component> <transport> <priority> <address> <port> typ <type> [扩展字段]
```

字段表：

| 字段 | 示例 | 作用 |
|---|---|---|
| foundation | `0` | 候选基础标识 |
| component | `1` | 组件 ID，WebRTC BUNDLE 下常用 1 |
| transport | `UDP` | 传输协议 |
| priority | `2122260223` | 优先级，ICE 用来排序 |
| address | `192.168.32.178` | IP 或 `.local` 名字 |
| port | `54321` | UDP 端口 |
| type | `host` | candidate 类型 |

## 6. ICE candidate 抽象包格式

candidate 本身是 SDP 文本，不是二进制包。可以用 packet 图表示它的字段布局：

```mermaid
packet-beta
  0-15: "foundation"
  16-23: "component"
  24-39: "transport"
  40-63: "priority"
  64-103: "address / .local"
  104-119: "port"
  120-143: "typ + type"
  144-191: "extensions"
```

## 7. ICE 状态与 libpeer 日志

libpeer 的状态定义在 `src/peer_connection.h`。

| 数字 | 状态 | 含义 |
|---:|---|---|
| 0 | closed | 关闭 |
| 1 | new | 新建 |
| 2 | checking | 正在做 ICE 连通性检查 |
| 3 | connected | 已找到可用 UDP 通路 |
| 4 | completed | WebRTC 连接完成，可用 DataChannel/媒体 |
| 5 | failed | 所有候选路径失败 |
| 6 | disconnected | 已断开 |

典型成功：

```text
PeerConnectionState: 2
PeerConnectionState: 3
PeerConnectionState: 4
Datachannel opened
```

典型失败：

```text
PeerConnectionState: 2
PeerConnectionState: 5
```

## 8. ICE 在 libpeer 源码中的位置

| 文件 | 函数 | 作用 |
|---|---|---|
| `src/agent.c` | `agent_gather_candidate()` | 收集 host/STUN/TURN candidate |
| `src/agent.c` | `agent_set_remote_description()` | 从 SDP 中解析远端 ICE 信息 |
| `src/agent.c` | `agent_update_candidate_pairs()` | 组合 candidate pairs |
| `src/agent.c` | `agent_connectivity_check()` | 发送 STUN Binding Request 做连通性检查 |
| `src/ice.c` | `ice_candidate_from_description()` | 解析 candidate 文本 |
| `src/ice.c` | `ice_candidate_to_description()` | 生成 candidate 文本 |
| `src/peer_connection.c` | `peer_connection_loop()` | 驱动 ICE 状态机 |

## 9. 常见失败原因

| 现象 | 原因 | 处理 |
|---|---|---|
| 同 WiFi 卡 state 2 | AP 隔离、组播/mDNS 问题、UDP 被拦 | 关闭 AP 隔离，换普通 WiFi |
| 5G 下 mDNS 失败 | `.local` 不跨公网 | 正常，依赖 srflx/relay |
| 5G/VPN state 5 | NAT/VPN 导致 P2P UDP 不通 | 部署 TURN |
| `Only UDP transport is supported` | 浏览器给了 TCP candidate | libpeer 跳过，需有可用 UDP candidate |
| STUN 解析成功但仍失败 | STUN 只发现地址，不保证可回连 | 上 TURN |

## 10. 小结

```text
ICE 是 WebRTC 的“选路系统”。
STUN 是 ICE 用来探测和检查的工具。
TURN 是 ICE 在直连失败时的中继候选。
```
