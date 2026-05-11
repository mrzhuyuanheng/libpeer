# 04 HLS/DASH HTTP 分片流

HLS 和 DASH 都属于 HTTP 分片流。它们不追求最低延迟，而是强调兼容 HTTP/CDN、易缓存、易大规模分发。

## 1. 在协议栈中的位置

```mermaid
flowchart TB
  A[播放器请求 Playlist/Manifest] --> B[HTTP/HTTPS]
  B --> C[TCP 或 QUIC]
  C --> D[IP]
  D --> E[Ethernet/WiFi]
  F[媒体分片\nTS 或 fMP4] --> B
```

HLS 常见：

```text
m3u8 playlist + .ts 或 .m4s 分片
```

DASH 常见：

```text
MPD manifest + fMP4 segments
```

## 2. HLS 的作用

| 组件 | 作用 |
|---|---|
| Master Playlist | 列出多码率/多分辨率版本 |
| Media Playlist | 列出具体分片 URL |
| Segment | 媒体分片，常见 TS 或 fMP4 |
| EXT-X 标签 | 描述时长、序号、加密、低延迟等信息 |

## 3. HLS Playlist 示例

```text
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:6
#EXT-X-MEDIA-SEQUENCE:100
#EXTINF:6.000,
segment100.ts
#EXTINF:6.000,
segment101.ts
```

抽象格式：

```mermaid
packet-beta
  0-127: "M3U8 Header and Version Tags"
  128-255: "Media Sequence / Target Duration"
  256-383: "EXTINF duration + segment URL"
  384-511: "EXTINF duration + segment URL ..."
```

## 4. MPEG-TS 分片结构

MPEG-TS 每个包固定 188 字节，常用于传统 HLS。

```mermaid
packet-beta
  0-7: "Sync Byte 0x47"
  8-8: "TEI"
  9-9: "PUSI"
  10-10: "Priority"
  11-23: "PID"
  24-25: "Scrambling"
  26-27: "Adaptation Field Control"
  28-31: "Continuity Counter"
  32-1503: "Adaptation Field + Payload"
```

关键字段：

| 字段 | 作用 |
|---|---|
| Sync Byte | 固定 `0x47`，用于同步 |
| PID | 区分 PAT/PMT/音频/视频流 |
| Continuity Counter | 检测丢包或乱序 |
| Payload | PES 数据，承载 H264/AAC 等 |

## 5. fMP4 分片结构

低延迟 HLS/DASH 更常使用 fMP4。MP4 是 box 结构：

```mermaid
packet-beta
  0-31: "Box Size"
  32-63: "Box Type"
  64-255: "Box Payload"
```

常见 box：

| Box | 作用 |
|---|---|
| `ftyp` | 文件类型 |
| `moov` | 元数据 |
| `moof` | fragment metadata |
| `mdat` | media data |

fMP4 fragment 常见：

```text
moof + mdat
```

## 6. HLS/DASH 封装流程

```text
Encoded H264/AAC
-> MPEG-TS 或 fMP4 segment
-> HTTP Response Body
-> TLS optional
-> TCP/QUIC
-> IP
-> Link
```

拆封：

```text
HTTP 下载 playlist
-> 解析分片 URL
-> 下载 segment
-> TS/fMP4 demux
-> H264/AAC frame
-> 解码播放
```

## 7. HLS/DASH 的特点

| 特点 | 说明 |
|---|---|
| 兼容 HTTP/CDN | 非常适合大规模分发 |
| 延迟通常较高 | 传统 HLS 常为数秒到几十秒 |
| 自适应码率 | 可根据网络切换不同清晰度 |
| 浏览器/播放器支持好 | 尤其 HLS 在 Apple 生态支持强 |
| 不适合强互动 | 双向实时互动不如 WebRTC |

## 8. 和 RTSP/RTMP/WebRTC 对比

| 协议 | 主要场景 | 延迟 | CDN 友好 | 浏览器原生支持 |
|---|---|---:|---|---|
| RTSP | 监控拉流 | 低 | 差 | 差 |
| RTMP | 推流上行 | 中低 | 一般 | 差 |
| HLS/DASH | 大规模播放 | 中高，可低延迟优化 | 好 | HLS/DASH 视平台 |
| WebRTC | 实时互动 | 很低 | 需要专门 SFU/网关 | 好 |

## 9. 参考资料

- HLS：RFC 8216，https://www.rfc-editor.org/rfc/rfc8216
- QUIC：RFC 9000，https://www.rfc-editor.org/rfc/rfc9000
