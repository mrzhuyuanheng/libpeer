# 04 DNS 与 mDNS 名字解析

网络协议里很多地方不会直接写 IP，而是写域名或 `.local` 名字。DNS/mDNS 就是把名字变成 IP 地址的过程。

## DNS：公网域名解析

DNS 解决的问题：

```text
broker.emqx.io 是哪个 IP？
stun.l.google.com 是哪个 IP？
```

libpeer 中 DNS 相关代码：

| 文件 | 函数 | 用途 |
|---|---|---|
| `src/ports.c` | `ports_resolve_addr()` | 调用 `getaddrinfo()` 解析域名 |
| `src/ssl_transport.c` | `ssl_transport_connect()` | 连接 MQTT/HTTP 服务器前解析 host |
| `src/agent.c` | `agent_gather_candidate()` | 解析 STUN/TURN server 地址 |

典型日志：

```text
Resolved broker.emqx.io -> 34.243.217.54
Resolved stun.l.google.com -> 74.125.250.129
Resolved stun/turn server 74.125.250.129:19302
```

这些日志说明“域名解析成功”，但不代表后续连接一定成功。

## DNS 报文大致格式

DNS 报文包含头部、问题、回答等区域：

```text
+---------------------+
| Header              |
+---------------------+
| Question            |
+---------------------+
| Answer              |
+---------------------+
| Authority           |
+---------------------+
| Additional          |
+---------------------+
```

Header 常见字段：

| 字段 | 作用 |
|---|---|
| ID | 请求/响应匹配 ID |
| Flags | 查询还是响应、是否递归等 |
| QDCOUNT | 问题数量 |
| ANCOUNT | 回答数量 |
| NSCOUNT | 权威记录数量 |
| ARCOUNT | 附加记录数量 |

libpeer 不手写 DNS 报文，而是通过系统/lwIP 的 `getaddrinfo()` 间接使用 DNS。

## mDNS：局域网 `.local` 名字解析

mDNS 是 multicast DNS，常用于局域网内的 `.local` 名字解析。浏览器 WebRTC 为了保护隐私，可能不直接把局域网 IP 放进 SDP，而是放一个 `.local` candidate：

```text
d5e810d0-c68e-4705-8ca3-c8dcde5468fd.local
```

libpeer 中相关代码：

| 文件 | 函数 | 用途 |
|---|---|---|
| `src/ice.c` | `ice_candidate_from_description()` | 如果 candidate 地址包含 `local`，调用 mDNS 解析 |
| `src/mdns.c` | `mdns_resolve_addr()` | 向 `224.0.0.251:5353` 发 mDNS 查询 |

mDNS 使用的典型地址：

| 项目 | 值 |
|---|---|
| 组播地址 | `224.0.0.251` |
| 端口 | `5353/UDP` |
| 作用范围 | 通常只在本地链路/局域网 |

## mDNS 成功和失败的含义

| 日志 | 含义 | 场景 |
|---|---|---|
| `Resolved xxx.local -> 192.168.32.220` | ESP32 成功把浏览器 `.local` 解析成局域网 IP | 同 WiFi 常见 |
| `Failed to resolve hostname` | mDNS 没解析到 | 手机 5G、跨网段、组播被隔离 |
| `not a mDNS response` | 收到的包不是目标响应 | 局域网里有其他 mDNS 流量或响应不匹配 |

## 为什么手机 5G 下 mDNS 会失败

mDNS 不跨公网。手机用 5G 时：

```text
ESP32 在家里 WiFi：192.168.32.178
手机在运营商网络：不是同一个二层局域网
```

所以 ESP32 不能解析手机浏览器的 `.local` 名字。这时候需要依赖：

```text
STUN 得到的 srflx candidate
或 TURN 得到的 relay candidate
```

如果这些也不可用，就会进入：

```text
PeerConnectionState: 5
```

## 排查建议

| 目标 | 怎么看 |
|---|---|
| DNS 是否成功 | 看 `Resolved broker...`、`Resolved stun...` |
| 同 WiFi mDNS 是否成功 | 看 `Resolved xxx.local -> 192.168.x.x` |
| 5G 远程 mDNS 失败是否正常 | 正常，mDNS 不跨公网 |
| 同 WiFi mDNS 失败 | 检查 AP 隔离、组播过滤、访客网络 |
| 远程稳定访问 | 不要依赖 mDNS，考虑 TURN |
