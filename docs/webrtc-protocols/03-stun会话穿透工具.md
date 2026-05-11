# 03 STUN 会话穿透工具

STUN，全称 Session Traversal Utilities for NAT。它是 WebRTC/ICE 中非常关键的辅助协议。它既可以用于“发现自己的公网映射地址”，也可以用于 ICE connectivity check。

## 1. STUN 的作用

| 作用 | 说明 |
|---|---|
| 发现公网映射地址 | 客户端向 STUN server 发请求，server 回答“我看到你的地址是 X:Y” |
| ICE 连通性检查 | 两个 peer 互相发送 STUN Binding Request/Response，验证 candidate pair 是否通 |
| NAT 类型辅助判断 | 可辅助理解 NAT 行为，但 WebRTC 重点是连通性检查 |

STUN 不负责转发视频数据。它只是探测和检查工具。

## 2. STUN 在 libpeer 中的位置

```mermaid
flowchart TB
  A[agent_gather_candidate] --> B[向 STUN server 发 Binding Request]
  B --> C[收到 XOR-MAPPED-ADDRESS]
  C --> D[生成 srflx candidate]
  E[agent_connectivity_check] --> F[向 remote candidate 发 Binding Request]
  F --> G[收到 Binding Response]
  G --> H[候选对成功]
```

相关文件：

| 文件 | 作用 |
|---|---|
| `src/stun.c` | STUN 消息创建、解析、校验 |
| `src/stun.h` | STUN 类型、属性定义 |
| `src/agent.c` | 发送/接收 STUN，用于 candidate 和 connectivity check |

## 3. STUN 消息头格式

STUN 消息有 20 字节固定头部：

```mermaid
packet-beta
  0-15: "Message Type"
  16-31: "Message Length"
  32-63: "Magic Cookie 0x2112A442"
  64-159: "Transaction ID (96 bits)"
  160-255: "Attributes..."
```

字段说明：

| 字段 | 长度 | 作用 |
|---|---:|---|
| Message Type | 16 bit | 方法 + 类别，例如 Binding Request/Response |
| Message Length | 16 bit | attributes 总长度，不含 20 字节头部 |
| Magic Cookie | 32 bit | 固定值 `0x2112A442`，用于识别 STUN |
| Transaction ID | 96 bit | 请求/响应匹配 ID |
| Attributes | 可变 | 携带地址、用户名、完整性校验等 |

## 4. STUN Message Type

STUN Type 同时编码 method 和 class。

| 类型 | 说明 |
|---|---|
| Binding Request | 请求对方返回映射地址或做 ICE 检查 |
| Binding Response | 正常响应 |
| Binding Error Response | 错误响应 |
| Allocate Request | TURN 使用，用于申请 relay 地址 |

libpeer 中常见定义在 `src/stun.h`：

| 名称 | 作用 |
|---|---|
| `STUN_METHOD_BINDING` | Binding 方法 |
| `STUN_METHOD_ALLOCATE` | TURN Allocate 方法 |
| `STUN_CLASS_REQUEST` | 请求类 |
| `STUN_CLASS_RESPONSE` | 响应类 |
| `STUN_CLASS_ERROR` | 错误响应类 |

## 5. STUN Attribute 格式

每个属性格式：

```mermaid
packet-beta
  0-15: "Attribute Type"
  16-31: "Attribute Length"
  32-95: "Attribute Value..."
```

注意 attribute value 需要按 32 bit 对齐。

常见属性：

| 属性 | 作用 |
|---|---|
| `USERNAME` | ICE 短期用户名，通常由 local/remote ufrag 组合 |
| `MESSAGE-INTEGRITY` | HMAC-SHA1 校验，验证消息未被伪造 |
| `FINGERPRINT` | CRC32 指纹，辅助识别和校验 |
| `XOR-MAPPED-ADDRESS` | STUN server 看到的公网映射地址 |
| `PRIORITY` | ICE candidate 优先级 |
| `USE-CANDIDATE` | 控制方提名该 candidate pair |
| `ICE-CONTROLLING` | ICE controlling 角色 |
| `ICE-CONTROLLED` | ICE controlled 角色 |

## 6. XOR-MAPPED-ADDRESS 格式

IPv4 的 XOR-MAPPED-ADDRESS 大致结构：

```mermaid
packet-beta
  0-7: "Reserved"
  8-15: "Family"
  16-31: "X-Port"
  32-63: "X-Address IPv4"
```

| 字段 | 作用 |
|---|---|
| Family | IPv4 或 IPv6 |
| X-Port | 与 Magic Cookie 异或后的端口 |
| X-Address | 与 Magic Cookie 异或后的 IP |

为什么要 XOR：主要为了避免 NAT/ALG 错误修改报文中的地址字段。

## 7. STUN Binding 发现公网地址

```mermaid
sequenceDiagram
  participant ESP32 as ESP32/libpeer
  participant STUN as STUN Server

  ESP32->>STUN: Binding Request
  STUN-->>ESP32: Binding Response + XOR-MAPPED-ADDRESS
  ESP32->>ESP32: 生成 srflx candidate
```

日志：

```text
ice server: stun:stun.l.google.com:19302
Resolved stun.l.google.com -> 74.125.250.129
Resolved stun/turn server 74.125.250.129:19302
```

注意：日志显示 STUN server 解析成功，不代表最终 P2P 一定成功。

## 8. STUN 用于 ICE 连通性检查

```mermaid
sequenceDiagram
  participant A as ESP32
  participant B as Browser

  A->>B: STUN Binding Request 到 remote candidate
  B-->>A: STUN Binding Response
  A->>A: candidate pair = succeeded
```

如果 request 发出但收不到 response，candidate pair 会失败。所有 pair 都失败后：

```text
PeerConnectionState: 5
```

## 9. libpeer 源码观察点

| 函数 | 作用 |
|---|---|
| `stun_msg_create()` | 创建 STUN 消息 |
| `stun_msg_write_attr()` | 写入 STUN 属性 |
| `stun_msg_finish()` | 添加完整性和 fingerprint |
| `stun_parse_msg_buf()` | 解析 STUN 消息 |
| `stun_msg_is_valid()` | 验证 STUN 消息 |
| `stun_probe()` | 判断收到的数据是否像 STUN |
| `agent_create_stun_addr()` | 通过 STUN server 创建 srflx candidate |
| `agent_connectivity_check()` | 发送 STUN Binding Request 做 ICE 检查 |

## 10. 小结

```text
STUN 是探测工具，不是中继。
STUN 能告诉你“公网看到你是谁”。
STUN 还能帮 ICE 验证“这条 UDP 路能不能通”。
但 STUN 不能保证复杂 NAT/VPN 下 P2P 成功。
```
