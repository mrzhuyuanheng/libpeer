# 04 TURN 中继穿透协议

TURN，全称 Traversal Using Relays around NAT。它可以理解为“公网中转站”。当浏览器和 ESP32-CAM 不能直接 P2P UDP 通信时，TURN 服务器可以替双方转发数据。

## 1. TURN 解决什么问题

STUN 只负责探测公网映射地址，但复杂 NAT/VPN 下，即使知道公网映射地址，也可能无法互相访问。

TURN 的解决方式：

```text
ESP32-CAM 连接 TURN，申请一个 relay 地址。
浏览器也连接 TURN 或连接这个 relay 地址。
双方数据经 TURN 中继转发。
```

## 2. STUN 与 TURN 对比

| 对比项 | STUN | TURN |
|---|---|---|
| 是否转发真实数据 | 否 | 是 |
| 主要用途 | 探测地址、ICE 检查 | P2P 失败时中继 |
| 成本 | 很低 | 高，占用服务器带宽 |
| 远程成功率 | 取决于 NAT | 通常更高 |
| 适用场景 | 同 WiFi、简单 NAT | 5G/VPN/企业网/复杂 NAT |

## 3. TURN 工作模型

```mermaid
sequenceDiagram
  participant ESP32 as ESP32-CAM
  participant TURN as TURN Server
  participant Browser as Browser

  ESP32->>TURN: Allocate Request
  TURN-->>ESP32: Allocate Response + Relayed Address
  ESP32->>Browser: 通过 signaling 发送 relay candidate
  Browser->>TURN: 向 relay candidate 发送数据/权限建立
  ESP32->>TURN: Send/Data 或 ChannelData
  TURN-->>Browser: 转发给浏览器
  Browser->>TURN: 反向数据
  TURN-->>ESP32: 转发给 ESP32
```

## 4. TURN 和 STUN 的关系

TURN 复用 STUN 消息格式。TURN 里的 Allocate、CreatePermission、ChannelBind 等都是 STUN 方法/属性扩展。

TURN 消息头仍然是 STUN 头：

```mermaid
packet-beta
  0-15: "Message Type (Allocate/Send/etc.)"
  16-31: "Message Length"
  32-63: "Magic Cookie"
  64-159: "Transaction ID"
  160-255: "TURN/STUN Attributes"
```

## 5. TURN Allocate 关键属性

Allocate Request 常见属性：

| 属性 | 作用 |
|---|---|
| `REQUESTED-TRANSPORT` | 请求 relay 使用 UDP/TCP，WebRTC 常用 UDP |
| `USERNAME` | TURN 长期凭据用户名 |
| `REALM` | 认证域 |
| `NONCE` | 防重放随机值 |
| `MESSAGE-INTEGRITY` | HMAC 校验 |
| `FINGERPRINT` | 指纹校验 |

Allocate Response 常见属性：

| 属性 | 作用 |
|---|---|
| `XOR-RELAYED-ADDRESS` | TURN 分配给客户端的 relay 地址 |
| `XOR-MAPPED-ADDRESS` | TURN server 看到的客户端公网映射地址 |
| `LIFETIME` | allocation 有效期 |

## 6. REQUESTED-TRANSPORT 属性格式

```mermaid
packet-beta
  0-7: "Protocol"
  8-31: "Reserved"
```

常见值：

| Protocol | 含义 |
|---:|---|
| 17 | UDP |

libpeer `src/agent.c` 中 `agent_create_turn_addr()` 会写入 `REQUESTED_TRANSPORT` 请求 UDP relay。

## 7. TURN 数据转发方式

TURN 常见两种数据转发方式：

| 方式 | 说明 |
|---|---|
| Send Indication / Data Indication | 基于 STUN message 转发数据，开销较大 |
| ChannelData | 绑定 channel 后使用更短头部转发数据，效率更高 |

ChannelData 大致头部：

```mermaid
packet-beta
  0-15: "Channel Number"
  16-31: "Length"
  32-127: "Application Data..."
```

## 8. TURN 为什么适合远程 ESP32-CAM

你的远程场景：

```text
ESP32-CAM -> 家里 WiFi/代理/NAT
手机 -> 5G/VPN/NAT
```

只靠 STUN 时，ICE 可能失败：

```text
PeerConnectionState: 2
PeerConnectionState: 5
```

加入 TURN 后，理论上可以通过 relay candidate 兜底：

```text
ESP32-CAM -> TURN VPS -> 手机浏览器
```

## 9. coturn 推荐部署形态

常见自建方案：

```text
国内 VPS
├── coturn：TURN/STUN 中继
└── EMQX/Mosquitto：可选，MQTT signaling
```

安全组/防火墙常见端口：

| 端口 | 协议 | 作用 |
|---|---|---|
| 3478 | UDP | TURN/STUN UDP |
| 3478 | TCP | TURN TCP，可选 |
| 5349 | TCP | TURN over TLS，可选 |
| 49160-49200 | UDP | relay 端口范围，按配置开放 |

示例配置片段：

```conf
listening-port=3478
tls-listening-port=5349
external-ip=你的VPS公网IP
realm=libpeer
lt-cred-mech
user=esp32:你的强密码
fingerprint
min-port=49160
max-port=49200
```

## 10. libpeer 中的 TURN 注意事项

| 点 | 说明 |
|---|---|
| 代码有基础 TURN Allocate 逻辑 | `src/agent.c` 的 `agent_create_turn_addr()` |
| 浏览器也要配置 TURN | 只给 ESP32 配 TURN 通常不够 |
| TURN 完整流程需要实测 | 包括 permission、relay candidate、数据转发路径 |
| TURN 会消耗 VPS 流量 | camera 画面经过 TURN 时，服务器带宽压力明显 |

ESP32 侧理论配置：

```c
PeerConfiguration config = {
    .ice_servers = {
        {.urls = "stun:stun.l.google.com:19302"},
        {
            .urls = "turn:你的VPS公网IP:3478",
            .username = "esp32",
            .credential = "你的强密码",
        },
    },
    .datachannel = DATA_CHANNEL_BINARY,
};
```

## 11. 小结

```text
TURN 是 WebRTC 远程稳定性的关键兜底。
它不是 signaling broker。
它会真正转发 DataChannel/RTP 等数据。
因此它比 MQTT broker 更影响远程跨 NAT 的连接成功率。
```
