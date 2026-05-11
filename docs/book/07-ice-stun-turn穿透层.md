# 07 ICE、STUN、TURN 穿透层

这是远程访问最关键、也最容易误解的一层。MQTT 让双方交换连接信息，但真正能不能传画面，要看 ICE 能不能找到一条可用 UDP 通路。

## 为什么需要 NAT 穿透

家里 WiFi 下 ESP32 的地址可能是：

```text
192.168.32.178
```

手机 5G 下浏览器的地址可能在运营商 NAT/VPN 后面。两边都不是直接暴露在公网的服务器，所以需要 NAT 穿透。

## ICE 是什么

ICE 的工作方式：

```text
1. 收集本地 candidate
2. 通过 signaling 交换 candidate
3. 组合 candidate pair
4. 对每个 pair 发 STUN Binding Request
5. 哪个 pair 能收到响应，就选哪个
6. 如果都失败，PeerConnectionState 进入 failed
```

libpeer 相关代码：

| 文件 | 作用 |
|---|---|
| `src/agent.c` | ICE agent，收集 candidate、连通性检查 |
| `src/ice.c` | candidate 字符串解析/生成 |
| `src/stun.c` | STUN 消息编码/解析/校验 |
| `src/peer_connection.c` | 根据 ICE 状态切换 PeerConnection 状态 |

## Candidate 类型

| 类型 | 名字 | 来源 | 远程可用性 |
|---|---|---|---|
| host | 本机地址 | 本地网卡 IP | 同局域网可能可用 |
| srflx | Server Reflexive | STUN 服务器看到的公网映射 | NAT 友好时可用 |
| relay | Relay | TURN 服务器分配 | 最适合复杂远程网络 |

浏览器还可能给 `.local` mDNS candidate 或 TCP candidate。当前 libpeer 只支持 UDP candidate，看到 TCP candidate 会打印：

```text
Only UDP transport is supported
```

## STUN 报文格式

STUN 消息有 20 字节固定头部，后面跟属性：

```text
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-------------------+-------------------+
| Message Type      | Message Length    |
+-------------------+-------------------+
| Magic Cookie: 0x2112A442              |
+---------------------------------------+
| Transaction ID 96 bits                |
+---------------------------------------+
| Attributes ...                        |
+---------------------------------------+
```

常见属性：

| 属性 | 作用 |
|---|---|
| `USERNAME` | ICE ufrag 组合 |
| `MESSAGE-INTEGRITY` | HMAC 校验，防止伪造 |
| `FINGERPRINT` | CRC 指纹 |
| `XOR-MAPPED-ADDRESS` | STUN 返回的公网映射地址 |
| `PRIORITY` | candidate 优先级 |
| `USE-CANDIDATE` | 控制方提名 candidate pair |

## TURN 是什么

STUN 只告诉你公网映射地址，不帮你转发数据。TURN 会分配一个 relay 地址，让双方都通过 TURN 服务器转发：

```text
ESP32-CAM  --->  TURN 服务器  --->  手机浏览器
手机浏览器 --->  TURN 服务器  --->  ESP32-CAM
```

| 对比项 | STUN | TURN |
|---|---|---|
| 是否转发真实数据 | 否 | 是 |
| 成本 | 低 | 高，占服务器带宽 |
| 远程成功率 | 取决于 NAT | 更高 |
| libpeer 默认 ESP32 示例 | 有 STUN | 未默认稳定配置 TURN |

## libpeer 的 ICE 状态

`src/peer_connection.h` 中状态：

| 数字 | 状态 | 含义 |
|---:|---|---|
| 0 | closed | 关闭 |
| 1 | new | 新建 |
| 2 | checking | ICE 连通性检查中 |
| 3 | connected | ICE UDP 通路连上 |
| 4 | completed | DTLS/SCTP 等完成，通路可用 |
| 5 | failed | ICE 失败 |
| 6 | disconnected | 断开 |

典型失败：

```text
PeerConnectionState: 2
PeerConnectionState: 5
```

含义：

```text
双方已经交换 SDP，但没有任何 candidate pair 能打通。
```

## 你的手机 5G/VPN 场景为什么容易失败

网络拓扑：

```text
ESP32-CAM -> 家里 WiFi -> 路由器/代理/VPN
手机浏览器 -> 5G -> 手机 VPN
```

风险点：

| 风险 | 影响 |
|---|---|
| 家用 NAT | 外部无法直接访问 ESP32 |
| 运营商 CGNAT | 手机公网映射不可控 |
| 手机 VPN | 浏览器 candidate 和 UDP 路径可能变化 |
| 路由器代理 | TCP 能翻墙不代表 UDP P2P 可用 |
| mDNS 不跨公网 | `.local` candidate 解析失败 |

这就是为什么 MQTT 成功后，仍然可能 ICE failed。

## 推荐解决方式

| 目标 | 建议 |
|---|---|
| 本地学习 | 同 WiFi、关闭 VPN、关闭 AP 隔离 |
| 5G 远程稳定访问 | 部署 coturn，浏览器和 ESP32 都配置 TURN |
| 长期自建 | 一台 VPS 同时跑 EMQX/Mosquitto + coturn |

ESP32 侧理论配置示例：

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
    .audio_codec = CODEC_PCMA,
    .datachannel = DATA_CHANNEL_BINARY,
};
```

同时浏览器页面也要配置同一个 TURN。只改 ESP32 一侧通常不够。
