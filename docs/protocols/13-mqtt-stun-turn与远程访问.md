# 13 MQTT、STUN、TURN 与远程访问协同关系

本文从协议角度整理 ESP32-CAM + libpeer + 手机浏览器远程访问时，各协议分别负责什么，以及为什么 MQTT 成功不代表画面一定能通。

## 总体分层

| 层次 | 协议/组件 | 在 libpeer ESP32 示例中的作用 | 典型日志 |
|---|---|---|---|
| 域名解析 | DNS | 解析 `broker.emqx.io`、`stun.l.google.com` 等域名 | `Resolved broker.emqx.io -> ...` |
| 信令传输 | MQTT over TLS | 交换 offer/answer/ICE 信息 | `MQTT_Connect succeeded` |
| 会话描述 | SDP | 描述 codec、DataChannel、ICE candidate、DTLS fingerprint | `ice server: ...` 后开始生成/解析 SDP |
| NAT 探测 | STUN | 获取公网映射地址，参与 ICE 检查 | `Resolved stun/turn server ...:19302` |
| 连通性选择 | ICE | 从多个 candidate pair 中选择能通的 UDP 路径 | `PeerConnectionState: 2` |
| 失败中继 | TURN | P2P 不通时通过公网服务器转发 | 需要看到 relay candidate/最终 completed |
| 安全通道 | DTLS | 建立 WebRTC 安全通道 | `DTLS-SRTP handshake done` 或相关 handshake 日志 |
| DataChannel | SCTP over DTLS | 承载 ESP32-CAM JPEG 帧和 ping 消息 | `Datachannel opened` |

## 两条主链路

### 信令链路

```text
ESP32-CAM
  -> TCP
  -> TLS
  -> MQTT broker
  -> 手机浏览器
```

作用：

```text
交换 SDP offer/answer
交换 ICE candidate
查询状态
关闭连接
```

特点：

```text
数据量小
对实时性要求不高
只要双方都能连 broker 就可以交换信息
```

### WebRTC 数据链路

```text
ESP32-CAM JPEG
  -> SCTP DataChannel
  -> DTLS
  -> ICE 选中的 UDP 通路
  -> 手机浏览器
```

作用：

```text
传 camera 画面帧
传 DataChannel ping/control 消息
```

特点：

```text
数据量大
依赖 UDP/NAT 穿透
远程跨网络时可能失败
```

## 为什么 MQTT 成功但画面失败

| 阶段 | 成功代表什么 | 不代表什么 |
|---|---|---|
| `MQTT_Connect succeeded` | ESP32 能连上 broker | 不代表浏览器和 ESP32 能互相发 UDP |
| `MQTT Subscribe succeeded` | ESP32 能收到信令 topic | 不代表 DataChannel 已打开 |
| `PeerConnectionState: 2` | SDP 已交换，开始 ICE 检查 | 不代表连接成功 |
| `PeerConnectionState: 5` | ICE 检查失败 | 说明真实数据通路没有建立 |

简化理解：

```text
MQTT 负责“认识对方”。
ICE/TURN 负责“真正把路打通”。
```

## STUN 与 TURN 的区别

| 对比项 | STUN | TURN |
|---|---|---|
| 核心作用 | 查询公网映射地址 | 中继转发数据 |
| 是否承载 camera 数据 | 否 | 是，使用 relay 时会承载 |
| 成本 | 低 | 高，需要服务器带宽 |
| 适合场景 | NAT 比较简单，P2P 可打通 | NAT/VPN/防火墙复杂，P2P 打不通 |
| 当前示例默认 | 使用 `stun:stun.l.google.com:19302` | 未默认稳定配置 |

## 不同 candidate 的小白理解

| Candidate 类型 | 含义 | 例子 | 远程可用性 |
|---|---|---|---|
| host | 本机/局域网地址 | `192.168.32.178` | 同 WiFi 可能可用，公网通常不可用 |
| srflx | STUN 看到的公网映射地址 | `公网IP:端口` | NAT 友好时可用 |
| relay | TURN 分配的中继地址 | `TURN服务器IP:端口` | 远程最稳，但消耗服务器流量 |
| mDNS host | 浏览器隐藏局域网 IP 的 `.local` 地址 | `xxxx.local` | 同局域网可能解析，5G 跨网络通常失败 |
| TCP candidate | 浏览器提供的 TCP 候选 | `tcp` | 当前 libpeer 代码会跳过 |

## 日志场景对照

| 场景 | 日志表现 | 解释 | 建议 |
|---|---|---|---|
| MQTT 失败 | 没有 `MQTT_Connect succeeded` | broker、网络、TLS 或认证问题 | 换 broker/检查 token/检查网络 |
| 信令成功但未连接 | 有 MQTT 成功，后面进入 state 2 | 已收到浏览器 SDP，正在 ICE | 继续看是否到 state 4 |
| 同 WiFi mDNS 成功 | `Resolved xxx.local -> 192.168.x.x` | ESP32 找到浏览器局域网地址 | 若仍失败，检查 AP 隔离/UDP |
| 5G mDNS 失败 | `Failed to resolve mDNS address` | `.local` 不能跨公网解析 | 正常现象，远程要靠 srflx/relay |
| TCP candidate 被跳过 | `Only UDP transport is supported` | libpeer 当前只支持 UDP candidate | 如果没有可用 UDP，连接会失败 |
| ICE 失败 | `PeerConnectionState: 5` | 所有可用 candidate pair 都没通 | 远程场景优先考虑 TURN |
| 完整成功 | `PeerConnectionState: 4` + `Datachannel opened` | DataChannel 已建立 | 可以传 camera JPEG |

## 国内远程访问推荐组合

| 组合 | 信令 | 数据通路 | 适合程度 | 说明 |
|---|---|---|---:|---|
| 公共 EMQX broker + 默认 STUN | 公共 MQTT | P2P UDP | 测试可用 | 适合 demo，不适合长期远程。 |
| 自建 EMQX + 默认 STUN | 自己控制信令 | P2P UDP | 中 | 信令稳定，但远程 NAT 仍可能失败。 |
| EMQX Cloud + coturn | 托管信令 | TURN 中继兜底 | 高 | 维护少，但 TURN 仍需部署或购买。 |
| VPS 自建 EMQX + coturn | 自建信令 | TURN 中继兜底 | 高 | 最适合学习和排查，所有链路可控。 |
| 云厂商 IoT 平台 + 自研中继 | 云 IoT 信令 | 自研/TURN/Relay | 高但复杂 | 接近产品化，需要更多开发。 |

## 推荐的最小远程架构

```text
                 公网 VPS
        ┌────────────────────┐
        │ EMQX/Mosquitto     │  MQTT signaling
        │ coturn             │  TURN relay
        └─────────┬──────────┘
                  │
      ┌───────────┴───────────┐
      │                       │
  ESP32-CAM               手机浏览器
  家里 WiFi               5G/VPN
```

协议路径：

```text
信令：ESP32 <-> MQTT broker <-> Browser
数据：ESP32 <-> TURN relay <-> Browser
```

如果 P2P 能通，数据可以不走 TURN；如果 P2P 不通，TURN 作为兜底。

## 和米家这类产品的关系

商用摄像头 App 一般不是只靠 MQTT。它通常包含：

| 模块 | 作用 |
|---|---|
| 账号系统 | 确认谁有权看哪台摄像头 |
| 设备长连接 | 摄像头在线、心跳、接收命令 |
| 信令服务 | 协调手机和摄像头建立观看会话 |
| NAT 穿透 | 尝试 P2P 直连，降低延迟和云端流量 |
| 中继服务 | P2P 失败时转发音视频数据 |
| 弱网策略 | 降码率、重连、切换线路 |
| 运维系统 | 监控节点、扩容、故障迁移 |

libpeer ESP32 示例更像技术 demo：

```text
它演示了 MQTT signaling + WebRTC DataChannel 的基本链路。
但要达到米家那种远程稳定性，需要补齐 TURN/中继、权限、重连和运维。
```

## 排查优先级

当远程手机看不到 ESP32-CAM 时，按下面顺序判断：

| 顺序 | 看什么 | 成功标志 | 失败时处理 |
|---:|---|---|---|
| 1 | ESP32 WiFi | 拿到 IPv4 地址 | 检查 SSID/密码/路由器 |
| 2 | 摄像头 | `Detected OV2640 camera` | 检查 AI-Thinker 引脚和供电 |
| 3 | MQTT | `MQTT_Connect succeeded` | 检查 broker、TLS、token、topic |
| 4 | 信令交互 | 进入 `PeerConnectionState: 2` | 检查网页 id、topic 是否一致 |
| 5 | ICE 结果 | `PeerConnectionState: 4` | 失败则看 NAT/VPN/UDP/TURN |
| 6 | DataChannel | `Datachannel opened` | 检查 DTLS/SCTP/DataChannel |
| 7 | 画面 | `Camera FPS=...` | 检查 JPEG 发送、浏览器解析、发送压力 |

## 最重要的结论

```text
MQTT 不是视频通道。
MQTT 只是让双方交换连接信息。

STUN 不是中继服务器。
STUN 只是帮你知道公网映射地址。

TURN 才是 P2P 失败时真正转发数据的服务器。

手机 5G/VPN 远程看家里 ESP32-CAM，要稳定，重点是 TURN。
```
