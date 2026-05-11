# 07 和 WebRTC/libpeer 对比

本章把 RTSP、RTMP、HLS/DASH、SRT 和本项目 libpeer/WebRTC 做一个横向对比，帮助你理解它们不是互相替代的同一种东西，而是面向不同场景的方案。

## 1. 总体对比

| 协议/方案 | 主要用途 | 传输方式 | 延迟 | 浏览器支持 | NAT 穿透 | 双向互动 |
|---|---|---|---:|---|---|---|
| RTSP | 摄像头拉流/监控 | RTSP/TCP + RTP/UDP | 低 | 原生差 | 弱 | 弱 |
| RTMP | 推流到服务器 | TCP | 中低 | 原生差 | 依赖服务器 | 弱 |
| HLS | 大规模播放 | HTTP 分片 | 中高 | 好，平台相关 | 好，走 HTTP | 弱 |
| DASH | 大规模播放 | HTTP 分片 | 中高 | 需 MSE 播放器 | 好，走 HTTP | 弱 |
| SRT | 远距离可靠传输 | UDP + ARQ | 低到中 | 原生无 | 一般，不是 WebRTC ICE | 弱 |
| WebRTC | 实时互动 | UDP + ICE/DTLS/SRTP/SCTP | 很低 | 好 | 强，ICE/STUN/TURN | 强 |

## 2. 和当前 ESP32-CAM 示例对比

当前 ESP32-CAM 示例：

```text
JPEG -> DataChannel -> SCTP -> DTLS -> ICE/UDP
```

不是：

```text
RTSP: H264/JPEG -> RTP -> UDP + RTSP 控制
RTMP: H264/AAC -> FLV -> RTMP -> TCP
HLS: H264/AAC -> TS/fMP4 segment -> HTTP
SRT: MPEG-TS -> SRT -> UDP
```

## 3. 为什么 ESP32-CAM 没直接用 RTSP/RTMP

| 原因 | 说明 |
|---|---|
| 当前项目目标是 libpeer/WebRTC | 重点演示 WebRTC DataChannel/peer connection |
| OV2640 输出 JPEG | RTMP/大多数直播链路更常见 H264/AAC |
| 浏览器不原生播放 RTSP/RTMP | 还需要网关或播放器插件/转封装 |
| WebRTC 更适合浏览器实时互动 | 浏览器直接支持 WebRTC |
| ESP32 资源有限 | 标准音视频编码和协议栈都需要权衡 |

## 4. 如果要做“摄像头监控”，哪种路线好？

| 目标 | 推荐路线 |
|---|---|
| 局域网 NVR/监控软件接入 | RTSP 更通用 |
| 推到直播服务器 | RTMP 或 SRT |
| 浏览器网页低延迟查看 | WebRTC 或 WebRTC 网关 |
| 大量用户观看 | HLS/DASH/CDN |
| 手机远程看家里设备 | WebRTC + TURN，或厂商云中继 |

## 5. 米家类产品的协议思路

成熟摄像头 App 通常不是只用一种协议：

```text
设备长连接/信令
+ 局域网发现/直连
+ P2P 打洞
+ 云端中继
+ 媒体封装/转码
+ 权限/账号/重连/弱网策略
```

它可能在不同链路上混用多种技术：

| 链路 | 可能技术 |
|---|---|
| 设备上线和控制 | MQTT/私有长连接/HTTPS |
| 局域网预览 | RTSP/私有 UDP/WebRTC |
| 远程 P2P | STUN/ICE/私有打洞 |
| 远程失败中继 | TURN/私有 relay |
| 云端回放 | HLS/DASH/HTTP 文件 |

## 6. libpeer 的定位

libpeer 更接近：

```text
嵌入式 WebRTC 协议栈
```

它关注：

| 能力 | 状态 |
|---|---|
| signaling | MQTT/HTTP 基础支持 |
| SDP | 有 |
| ICE/STUN | 有 |
| TURN | 有基础逻辑，远程中继需实际验证 |
| DTLS/SRTP | 有 |
| RTP/RTCP | 有相关能力 |
| DataChannel/SCTP | 有，当前 ESP32-CAM 用它传 JPEG |

## 7. 学习路线建议

如果你想从网络协议角度理解完整体系：

```text
TCP/IP 基础
-> RTP/RTCP
-> RTSP
-> RTMP/FLV
-> HLS/DASH
-> ICE/STUN/TURN
-> DTLS/SRTP/SCTP
-> WebRTC/libpeer
```

如果你想从项目落地角度选择：

```text
本地监控兼容性：RTSP
直播推流：RTMP/SRT
网页大规模播放：HLS/DASH
网页低延迟互动：WebRTC
ESP32-CAM 当前 demo：libpeer DataChannel JPEG
```
