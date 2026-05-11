# 09 RTP/RTCP 音视频路径

DataChannel 用来传普通消息；标准音视频流则应该走 RTP/RTCP。

## 音视频发送路径

应用调用：

```c
peer_connection_send_audio(g_pc, audio_buf, audio_len);
peer_connection_send_video(g_pc, video_buf, video_len);
```

内部路径：

```text
编码后的音频/视频数据
  -> rtp_encoder_encode()
  -> peer_connection_outgoing_rtp_packet()
  -> dtls_srtp_encrypt_rtp_packet()
  -> agent_send()
  -> udp_socket_sendto()
```

相关文件：

- `src/peer_connection.c`
- `src/rtp.c`
- `src/dtls_srtp.c`
- `src/agent.c`

## 音视频接收路径

`peer_connection_loop()` 收到 UDP 包后：

```text
判断是 RTP 包
  -> dtls_srtp_decrypt_rtp_packet()
  -> rtp_get_ssrc()
  -> 根据 SSRC 判断 audio/video
  -> rtp_decoder_decode()
  -> onaudiotrack/onvideotrack 回调
```

相关代码：`src/peer_connection.c`

```c
if (ssrc == pc->remote_assrc) {
  rtp_decoder_decode(&pc->artp_decoder, pc->agent_buf, pc->agent_ret);
} else if (ssrc == pc->remote_vssrc) {
  rtp_decoder_decode(&pc->vrtp_decoder, pc->agent_buf, pc->agent_ret);
}
```

## 当前 codec 能力

文件：`src/peer_connection.h`

```c
CODEC_H264,
CODEC_VP8,    // not implemented yet
CODEC_MJPEG,  // not implemented yet

CODEC_OPUS,  // not implemented yet
CODEC_PCMA,
CODEC_PCMU,
```

可以理解为：

| 媒体 | 当前情况 |
|---|---|
| H264 视频 | 有 RTP packetize/depacketize 基础实现 |
| VP8 | 未实现 |
| MJPEG | 未实现 |
| PCMA | 有基础 RTP 支持 |
| PCMU | 有基础 RTP 支持 |
| Opus | 标注未实现，虽然有部分通用 RTP 包装路径 |

## H264 视频路径

`src/rtp.c` 中实现了：

- H264 single NALU packet。
- H264 FU-A fragmentation。
- H264 RTP depacketize，输出带 start code 的 NALU。

发送时需要应用传入 H264 NALU 数据。libpeer 不负责把 JPEG/RGB 编码成 H264。

这对 ESP32-CAM 很重要：OV2640 输出 JPEG，不输出 H264，所以当前 ESP32-CAM 示例没有使用标准 H264 RTP 视频路径。

## PCMA/PCMU 音频路径

PCMA/PCMU 是 G.711 音频，采样率 8000Hz。

`src/rtp.c` 对 PCMA/PCMU 使用 generic RTP packetizer：

```text
payload -> RTP header + payload
```

ESP32 示例中 `audio.c` 使用 G.711A encoder，然后调用：

```c
peer_connection_send_audio(...)
```

但 AI-Thinker ESP32-CAM 路径没有启动 `audio_task()`。

## RTCP 做什么

RTCP 是 RTP 的控制协议。在 libpeer 中目前主要可见：

- 解析 RTCP packet 类型。
- 处理 PLI/FIR，触发 `on_request_keyframe` 回调。
- 有 RR 相关代码，但 REMB/GCC 等拥塞控制还只是占位/未完整实现。

相关文件：

- `src/rtcp.c`
- `src/peer_connection.c`

## 和 DataChannel 的区别

| 项目 | DataChannel | RTP 音视频 |
|---|---|---|
| 用途 | 普通消息/二进制数据 | 标准实时音视频 |
| 主要协议 | SCTP over DTLS | RTP/RTCP over SRTP |
| 浏览器 API | `RTCDataChannel` | `MediaStreamTrack` |
| 当前 ESP32-CAM 画面 | 使用它 | 未使用 |
| 拥塞/媒体控制 | 不适合大视频流 | 更符合 WebRTC 媒体模型 |

## 小白理解重点

如果你手里已经有 H264 或 PCMA/PCMU 编码数据，libpeer 能帮你包成 WebRTC RTP/SRTP 发出去。  
如果你只有 OV2640 的 JPEG，当前仓库没有把它变成标准 RTP 视频轨，所以 ESP32-CAM 示例选择了 DataChannel 方案。
