# 14 手机远程访问与 TURN 方案

本文整理 ESP32-CAM 通过 libpeer 给手机浏览器看画面时，围绕 MQTT、STUN、TURN、VPN、5G、同 WiFi 访问的排查结论。写作目标是：用小白能看懂的方式解释“为什么 MQTT 已经连上了，画面还是可能连不上”。

## 一句话结论

| 问题 | 结论 |
|---|---|
| 换一个更稳定的 MQTT broker 能解决远程看画面吗？ | 只能提升信令稳定性，不能保证画面数据通路成功。 |
| 当前日志里 `MQTT_Connect succeeded` 说明什么？ | ESP32 已经能连上 MQTT broker，信令层基本没问题。 |
| 当前日志里 `PeerConnectionState: 2 -> 5` 说明什么？ | WebRTC ICE 连通性检查失败，浏览器和 ESP32 没找到可用 UDP 通路。 |
| 手机 5G + VPN 远程访问为什么容易失败？ | ESP32 在家用 NAT 后面，手机在运营商 NAT/VPN 后面，UDP P2P 打洞很容易失败。 |
| 要稳定远程访问应该补什么？ | 通常需要 TURN 服务器，让双方直连失败时通过公网服务器中继数据。 |
| 米家这类 App 为什么能远程看摄像头？ | 它们通常有云端信令、P2P 打洞、失败中继、账号权限和重连体系。 |

## 先分清两条链路

当前 ESP32-CAM 示例不是把画面直接发到 MQTT broker。它有两条不同链路：

| 链路 | 走什么协议 | 作用 | 日志特征 | 数据量 |
|---|---|---|---|---|
| 信令链路 | TCP/TLS + MQTT | 交换 SDP、ICE 信息、连接控制消息 | `MQTT_Connect succeeded`、`MQTT Subscribe succeeded` | 很小 |
| 媒体/数据链路 | ICE/UDP + DTLS + SCTP DataChannel | 传 JPEG 画面帧、DataChannel 消息 | `PeerConnectionState: 4`、`Datachannel opened`、`Camera FPS=...` | 较大 |

所以：

```text
MQTT 通了，只代表双方可以交换“怎么连接”的信息。
真正的 camera 画面，还要等 WebRTC 数据通路打通。
```

## 用打电话来理解 MQTT、STUN、ICE、TURN

| 名词 | 小白类比 | 实际作用 | 是否传 camera 画面 |
|---|---|---|---|
| MQTT | 留言板 / 中介 / 交换名片的人 | 让 ESP32 和浏览器交换 SDP、连接请求和响应 | 否 |
| STUN | 查询“别人看到我的公网地址是多少” | 让 NAT 后面的设备知道自己的公网映射地址 | 否 |
| ICE | 拿到多个地址后一个个试电话 | 尝试 host/srflx/relay candidate，看哪条 UDP 通路能用 | 间接相关 |
| TURN | 电话打不通时找总机转接 | P2P UDP 不通时，由公网服务器中继双方数据 | 是，失败中继时会转发真实数据 |

最简流程：

```text
ESP32 和浏览器 -> 通过 MQTT 交换 SDP
ESP32 和浏览器 -> 用 STUN 查询公网映射地址
ESP32 和浏览器 -> ICE 尝试互相发 UDP 包
如果 UDP 直连成功 -> DataChannel 打开，开始传 JPEG
如果 UDP 直连失败 -> 需要 TURN 中继，否则连接失败
```

## 日志怎么判断问题在哪一层

| 日志 | 含义 | 判断 |
|---|---|---|
| `Connecting to server: broker.emqx.io:8883` | 正在连接 MQTT broker | 信令连接开始 |
| `handshake success` | MQTTS 的 TLS 握手成功 | TCP/TLS 到 broker 正常 |
| `MQTT_Connect succeeded` | MQTT 登录成功 | broker 可用 |
| `MQTT Subscribe succeeded` | 订阅 `/invoke` topic 成功 | ESP32 已准备接收浏览器信令 |
| `PeerConnectionState: 2` | ICE checking | 双方已交换 SDP，正在试 UDP 通路 |
| `PeerConnectionState: 4` | completed | WebRTC 通路完成，通常可以传 DataChannel |
| `Datachannel opened` | DataChannel 已打开 | 可以开始传 JPEG / ping 消息 |
| `PeerConnectionState: 5` | failed | ICE 失败，UDP 通路没打通 |
| `Failed to resolve mDNS address` | `.local` 地址解析失败 | 跨网络/5G 场景常见，不是 MQTT 问题 |
| `Only UDP transport is supported` | 浏览器给了 TCP candidate，libpeer 跳过 | 不一定致命，但如果没有可用 UDP candidate 就会失败 |

你的远程日志里出现了：

```text
MQTT_Connect succeeded
MQTT Subscribe succeeded
PeerConnectionState: 2
PeerConnectionState: 5
```

这说明：

```text
MQTT 信令成功，但 WebRTC ICE 数据通路失败。
```

## 不同网络场景的成功概率

| 场景 | 推荐程度 | 是否需要 TURN | 说明 |
|---|---:|---|---|
| 手机/电脑和 ESP32 在同一个普通 WiFi | 高 | 通常不需要 | 最适合初学和本地调试。 |
| 同 WiFi，但路由器开了 AP 隔离/访客网络 | 低 | 不一定能解决 | 局域网设备互相不能发包，先关隔离。 |
| 同 WiFi，但路由器有复杂 VPN/透明代理 | 中低 | 视情况 | 代理可能影响 UDP、mDNS 或 NAT 映射。 |
| 手机 5G，ESP32 在家里 WiFi，只用 STUN | 低 | 通常需要 | 家宽 NAT + 运营商 NAT 下 UDP 打洞经常失败。 |
| 手机 5G + 手机 VPN，ESP32 WiFi + 路由器代理 | 很低 | 基本需要 | 多层 NAT/VPN/代理叠加，P2P UDP 更不稳定。 |
| 手机 5G，ESP32 WiFi，双方都配置可用 TURN | 较高 | 需要 | 直连失败时走公网中继，远程访问更稳定。 |

## 为什么“WiFi 有代理，可以翻墙”不等于 WebRTC 能通

ESP32 的 MQTT 能连上国外 broker，只能说明：

```text
ESP32 -> broker 的 TCP/TLS 链路能走通
```

但 WebRTC 画面数据通常不是 TCP/TLS，也不是 HTTP 代理流量，而是：

```text
UDP -> ICE -> DTLS -> SCTP DataChannel
```

普通 HTTP/SOCKS 代理通常不会自动代理 ESP32 的原始 UDP 包。路由器的透明代理/TUN 规则如果处理不好，还可能让 STUN 看到的公网映射和实际可回连路径不一致。

所以：

```text
能翻墙访问 broker，不代表 UDP P2P 打洞能成功。
```

## 为什么手机 5G 下会看到 mDNS 失败

浏览器为了保护隐私，可能不会直接把局域网 IP 放进 SDP，而是放一个 `.local` 名字，例如：

```text
d5e810d0-c68e-4705-8ca3-c8dcde5468fd.local
```

同一个 WiFi 下，ESP32 有机会通过 mDNS 解析成：

```text
192.168.32.220
```

但手机切到 5G 后：

```text
ESP32 在家里 WiFi
手机在运营商 5G 网络
```

mDNS 不跨公网，所以 ESP32 解析失败是正常现象：

```text
Failed to resolve hostname
Failed to resolve mDNS address
```

这不是摄像头问题，也不是 MQTT broker 问题。

## TURN 解决什么问题

没有 TURN 时，数据路径理想情况下是：

```text
ESP32-CAM  <==== UDP P2P ====>  手机浏览器
```

如果两边 NAT/防火墙/VPN 不允许互相 UDP 打洞，这条路就失败。

有 TURN 后，失败时可以变成：

```text
ESP32-CAM  --->  TURN 服务器  --->  手机浏览器
手机浏览器 --->  TURN 服务器  --->  ESP32-CAM
```

TURN 的代价：

| 项目 | 影响 |
|---|---|
| 带宽 | camera 数据会经过 TURN 服务器，VPS 要承担流量。 |
| 延迟 | 比 P2P 直连高一些。 |
| 成本 | 需要公网服务器或第三方 TURN 服务。 |
| 稳定性 | 远程跨 NAT 场景通常明显提升。 |

## 推荐解决路线

### 路线 A：只本地学习和调试

适合当前阶段快速验证 ESP32-CAM：

```text
ESP32 和手机/电脑连接同一个普通 WiFi
手机关闭 VPN
路由器关闭 AP 隔离/访客网络隔离
网页不勾选 camera/microphone
```

目标日志：

```text
PeerConnectionState: 4
Datachannel opened
Camera FPS=...
```

### 路线 B：远程 5G 稳定访问

推荐搭一台有公网 IP 的国内 VPS：

```text
公网 VPS
├── EMQX 或 Mosquitto：负责 MQTT 信令
└── coturn：负责 TURN 中继
```

整体结构：

```text
ESP32-CAM 家里 WiFi
  ├── 连接 MQTT broker：交换 SDP/ICE 信息
  └── 连接 TURN：必要时中继 WebRTC 数据

手机浏览器 5G/VPN
  ├── 连接 MQTT broker：交换 SDP/ICE 信息
  └── 连接 TURN：必要时中继 WebRTC 数据
```

这种方案更接近真实远程摄像头产品的基础形态。

## MQTT broker 推荐和定位

| 方案 | 推荐程度 | 适合场景 | 说明 |
|---|---:|---|---|
| `broker.emqx.io` 公共 broker | 测试可用 | 临时 demo | 免费公共服务，不建议长期或敏感数据使用。 |
| EMQX Cloud 国内区域 | 高 | 不想维护 broker | 标准 MQTT broker，通常比云厂商 IoT 平台接入简单。 |
| 国内 VPS 自建 EMQX | 高 | 想长期折腾和可控 | 可和 coturn 放同一台 VPS，方便排查。 |
| 国内 VPS 自建 Mosquitto | 中高 | 轻量 MQTT | 功能简单，适合纯 MQTT，但 WebSocket/TLS 配置要自己处理。 |
| 阿里云/腾讯云/华为云 IoT 平台 | 中 | 正式 IoT 设备管理 | 稳定，但认证、Topic、权限模型更复杂。 |

要注意：

```text
换 broker 只改善 signaling，不自动解决 ICE/TURN 问题。
```

如果自建 broker，浏览器侧也要连同一个 broker。ESP32 用的是原生 MQTT/MQTTS，浏览器一般需要 MQTT over WebSocket/WSS。

## coturn 部署方向

如果使用 VPS，可以考虑部署 `coturn`。示例配置思路：

```conf
listening-port=3478
tls-listening-port=5349
external-ip=你的VPS公网IP
realm=libpeer
server-name=turn.example.com
lt-cred-mech
user=esp32:你的强密码
fingerprint
min-port=49160
max-port=49200
no-loopback-peers
no-multicast-peers
```

云服务器安全组至少考虑开放：

| 端口 | 协议 | 作用 |
|---|---|---|
| 3478 | UDP | TURN/STUN 常用 UDP 入口 |
| 3478 | TCP | TURN TCP 入口，可选 |
| 5349 | TCP | TURN over TLS，可选 |
| 49160-49200 | UDP | TURN relay 端口范围，按配置开放 |

ESP32 侧 `examples/esp32/main/app_main.c` 里当前是：

```c
PeerConfiguration config = {
    .ice_servers = {
        {.urls = "stun:stun.l.google.com:19302"}},
    .audio_codec = CODEC_PCMA,
    .datachannel = DATA_CHANNEL_BINARY,
};
```

理论上可以加入 TURN：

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

但要特别注意：当前仓库里的 TURN 支持看起来比较基础，实际远程中继是否完整可用需要测试；浏览器页面也必须配置同一个 TURN，否则只有 ESP32 一侧配置不一定够。

## 浏览器页面也要支持 TURN

如果继续使用公共页面：

```text
https://sepfy.github.io/libpeer/?id=...
```

需要确认它是否支持自定义 TURN。若不支持，建议复制或 fork 前端页面，修改 `RTCPeerConnection` 配置：

```js
const pc = new RTCPeerConnection({
  iceServers: [
    { urls: "stun:stun.l.google.com:19302" },
    {
      urls: "turn:你的VPS公网IP:3478",
      username: "esp32",
      credential: "你的强密码"
    }
  ]
});
```

远程 5G 访问要稳定，通常需要：

```text
ESP32 侧配置 TURN
浏览器侧配置 TURN
TURN 服务公网可达
云服务器安全组放行 UDP relay 端口
```

## 米家 App 大概怎么做到远程看摄像头

以下是通用 IoT 摄像头产品常见架构理解，不代表某个具体型号的内部实现细节。

| 能力 | 普通 libpeer ESP32 demo | 米家这类成熟产品通常具备 |
|---|---|---|
| 云端信令 | MQTT broker | 自有云端长连接/信令服务 |
| 局域网直连 | 依赖 WebRTC/ICE | 通常会优先尝试局域网直连 |
| NAT 穿透 | STUN + 基础 ICE | 自研或标准 P2P 打洞能力更完整 |
| 失败中继 | 当前未稳定接入 TURN | 云端中继/Relay/类似 TURN 的能力 |
| 账号权限 | demo 基本没有 | 账号、设备绑定、权限控制 |
| 重连和弱网 | 很基础 | 完整重连、弱网、码率自适应策略 |
| 运维 | 用户自己处理 | 厂商维护云服务和节点 |

可以理解为：

```text
米家 App 不是只靠一个 MQTT broker。
它背后通常有信令服务、P2P 打洞服务、失败中继服务、账号权限系统和长期运维。
```

## 当前最推荐的下一步

如果目标是继续学习：

```text
先保持同 WiFi 普通网络跑通，理解 MQTT/STUN/ICE/DataChannel。
```

如果目标是手机 5G 远程看家里 ESP32-CAM：

```text
1. 准备国内 VPS
2. 部署 coturn
3. 可选部署 EMQX/Mosquitto
4. 修改浏览器页面支持自定义 TURN
5. ESP32 侧加入 TURN ice_server
6. 看日志是否从 PeerConnectionState: 2/5 变成 4
```

最终判断标准：

```text
PeerConnectionState: 4
Datachannel opened
Camera FPS=...
```
