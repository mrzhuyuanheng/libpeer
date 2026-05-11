# 04 浏览器端对接：如何写前端页面与 libpeer 设备通信

本文档面向前端开发者，说明如何用标准 WebRTC API 编写浏览器页面，与运行 libpeer 的 IoT 设备建立连接、接收音视频、使用 DataChannel。

## 1 概述

libpeer 是一个纯 C 的 WebRTC 库，运行在 ESP32、Raspberry Pi、Pico 等嵌入式设备上。浏览器端不需要任何特殊 SDK，只需使用浏览器原生的 `RTCPeerConnection` API。

通信架构：

```text
浏览器 (Chrome/Firefox/Safari)          libpeer 设备 (ESP32/Raspberry Pi/...)
┌──────────────────────────┐           ┌──────────────────────────┐
│  RTCPeerConnection API   │           │  peer_connection API     │
│  ├─ 标准 RTP 音视频轨    │◄─── UDP ──►│  ├─ H264 视频 / PCMA 音频│
│  └─ DataChannel (SCTP)   │◄─── UDP ──►│  └─ DataChannel (SCTP)  │
└──────────┬───────────────┘           └──────────┬───────────────┘
           │                                       │
           │        ┌───────────────────┐          │
           └────────┤  信令服务器        ├──────────┘
                    │  (MQTT Broker 或   │
                    │   WHIP HTTP 服务)  │
                    └───────────────────┘
```

两端通过信令交换 SDP（会话描述）和 ICE 候选地址后，直接建立 P2P 的 UDP 连接。信令通道本身不承载音视频数据。

## 2 两种信令方式

libpeer 支持两种信令方式，浏览器端的实现方式完全不同。

| 特性 | MQTT 信令 | WHIP 信令 |
|---|---|---|
| 协议 | MQTT over WebSocket | HTTP POST |
| 依赖 | 需要 MQTT.js 库 | 无额外依赖 |
| 消息格式 | JSON-RPC | 原始 SDP |
| 浏览器 URL 示例 | `mqtts://broker.emqx.io/public/my-device` | `https://my-server.com/whip/stream` |
| 适用场景 | ESP32-CAM 示例、测试网页 | 自建服务器、生产部署 |
| SDP 发起方 | libpeer 设备创建 offer | 浏览器或 libpeer 创建 offer |

### 2.1 MQTT 信令流程

MQTT 信令使用发布/订阅模型。libpeer 设备和浏览器连接同一个 MQTT broker，通过两个 topic 交换消息：

```text
浏览器 → /public/{id}/invoke → MQTT Broker → libpeer 设备
浏览器 ← /public/{id}/result ← MQTT Broker ← libpeer 设备
```

完整流程：

```text
1. libpeer 设备启动，连接 MQTT broker，订阅 /{path}/invoke
2. 浏览器连接同一个 MQTT broker，订阅 /{path}/result
3. 浏览器发送 JSON-RPC: {"method":"offer"} → /{path}/invoke
4. libpeer 创建 SDP offer，发送到 /{path}/result
5. 浏览器用 offer 设置 remoteDescription，创建 answer
6. 浏览器发送 JSON-RPC: {"method":"answer","params":"...SDP..."} → /{path}/invoke
7. libpeer 设置 answer，开始 ICE 连接
8. P2P 连接建立，开始传输数据
```

### 2.2 WHIP 信令流程

WHIP（WebRTC-HTTP Ingestion Protocol）使用标准 HTTP POST 交换 SDP：

```text
1. libpeer 设备启动，连接 WHIP 服务器
2. libpeer 创建 SDP offer，HTTP POST 到服务器
3. 服务器返回 HTTP 201，body 是 SDP answer
4. libpeer 设置 answer，开始 ICE 连接
```

浏览器端也可以直接向 WHIP 服务器发送 offer：

```text
1. 浏览器创建 SDP offer
2. HTTP POST offer 到 WHIP 端点
3. 服务器返回 HTTP 201，body 是 answer
4. 浏览器设置 answer
```

## 3 快速开始：使用测试网页

libpeer 提供了一个现成的���试网页：

```text
https://sepfy.github.io/libpeer
```

使用步骤：

1. 打开测试网页，页面会自动生成一个 MQTT signaling URL，例如：
   ```text
   mqtts://broker.emqx.io/public/spotted-happy-tiger
   ```

2. 将这个 URL 配置到 libpeer 设备中（ESP32 通过 menuconfig 的 `Signaling URL` 设置）。

3. 设备启动后，打印类似日志：
   ```text
   ============= Configuration =============
    URL   : mqtts://broker.emqx.io/public/spotted-happy-tiger
    Token :
   =========================================
   ```

4. 浏览器打开：
   ```text
   https://sepfy.github.io/libpeer/?id=spotted-happy-tiger
   ```

5. 点击 Connect，等待连接建立。

如果你需要构建自己的前端页面，请继续阅读后续章节。

## 4 标准 RTP 音视频接收（Generic / Raspberry Pi 示例）

Generic 和 Raspberry Pi 示例使用标准 RTP 传输 H264 视频和 G.711 PCMA 音频。浏览器端通过 `ontrack` 事件接收媒体流，用 `<video>` 元素播放。

设备端配置参考（`examples/generic/main.c`）：

```c
PeerConfiguration config = {
    .ice_servers = {
        {.urls = "stun:stun.l.google.com:19302"},
    },
    .datachannel = DATA_CHANNEL_STRING,
    .video_codec = CODEC_H264,
    .audio_codec = CODEC_PCMA,
};
```

### 4.1 完整 JavaScript 示例

```javascript
// ===== 标准 RTP 音视频接收 =====

// 1. 创建 RTCPeerConnection
const pc = new RTCPeerConnection({
  iceServers: [{ urls: "stun:stun.l.google.com:19302" }]
});

// 2. 处理远端媒体轨
pc.ontrack = (event) => {
  console.log("收到远端媒体轨:", event.track.kind);
  const videoEl = document.getElementById("video");
  // 将第一个流绑定到 <video> 元素
  if (event.streams && event.streams[0]) {
    videoEl.srcObject = event.streams[0];
  }
};

// 3. 监听连接状态
pc.oniceconnectionstatechange = () => {
  console.log("ICE 连接状态:", pc.iceConnectionState);
};

pc.onconnectionstatechange = () => {
  console.log("连接状态:", pc.connectionState);
};

// 4. 监听 DataChannel（用于 ping/pong 等控制消息）
pc.ondatachannel = (event) => {
  const dc = event.channel;
  dc.onopen = () => {
    console.log("DataChannel 已打开:", dc.label);
    dc.send("ping");
  };
  dc.onmessage = (msg) => {
    console.log("DataChannel 消息:", msg.data);
  };
};

// 5. SDP 交换（通过 MQTT 或 WHIP 信令，见后续章节）
// 这里用伪代码表示信令过程：
//   - 从 libpeer 获取 offer SDP
//   - 设置 remoteDescription
//   - 创建 answer
//   - 将 answer 发送给 libpeer

async function connect(offerSdp) {
  // 设置远端 SDP offer
  await pc.setRemoteDescription({
    type: "offer",
    sdp: offerSdp
  });

  // 创建本地 SDP answer
  const answer = await pc.createAnswer();
  await pc.setLocalDescription(answer);

  // 将 answer SDP 发送给 libpeer（通过信令通道）
  return answer.sdp;
}
```

### 4.2 说明

- libpeer 的 Generic/Raspberry Pi 示例会发送 H264 视频和 PCMA 音频 RTP 轨。
- 浏览器的 `<video>` 元素可以直接解码 H264。
- PCMA (G.711 A-law) 音频在大多数浏览器中也被支持。
- 如果只有视频没有音频，检查设备端是否配置了 `.audio_codec = CODEC_PCMA`。

## 5 DataChannel 接收 JPEG 帧（ESP32-CAM 示例）

ESP32-CAM 示例不走标准 RTP 视频轨。它使用 DataChannel 发送 OV2640 摄像头捕获的原始 JPEG 帧。浏览器端需要手动将 JPEG 数据渲染到 `<img>` 元素。

设备端配置参考（`examples/esp32/main/app_main.c`）：

```c
PeerConfiguration config = {
    .ice_servers = {
        {.urls = "stun:stun.l.google.com:19302"}},
    .audio_codec = CODEC_PCMA,
    .datachannel = DATA_CHANNEL_BINARY,
};
```

发送代码（`examples/esp32/main/camera.c`）：

```c
camera_fb_t* fb = esp_camera_fb_get();
peer_connection_datachannel_send(g_pc, (char*)fb->buf, fb->len);
esp_camera_fb_return(fb);
```

### 5.1 完整 JavaScript 示例

```javascript
// ===== DataChannel 接收 JPEG 帧 (ESP32-CAM) =====

const pc = new RTCPeerConnection({
  iceServers: [{ urls: "stun:stun.l.google.com:19302" }]
});

// 用于跟踪上一个 Object URL，防止内存泄漏
let previousUrl = null;

pc.ondatachannel = (event) => {
  const dc = event.channel;
  // 重要：必须设置为 arraybuffer 才能接收二进制数据
  dc.binaryType = "arraybuffer";

  dc.onopen = () => {
    console.log("DataChannel 已打开");
  };

  dc.onmessage = (msg) => {
    if (msg.data instanceof ArrayBuffer) {
      // 收到 JPEG 二进制数据
      const blob = new Blob([msg.data], { type: "image/jpeg" });
      const url = URL.createObjectURL(blob);

      // 释放上一帧的 Object URL
      if (previousUrl) {
        URL.revokeObjectURL(previousUrl);
      }
      previousUrl = url;

      // 显示到 <img> 元素
      document.getElementById("camera").src = url;
    } else {
      // 文本消息（ping/pong 等）
      console.log("文本消息:", msg.data);
    }
  };

  dc.onclose = () => {
    console.log("DataChannel 已关闭");
  };
};

pc.oniceconnectionstatechange = () => {
  console.log("ICE 连接状态:", pc.iceConnectionState);
  if (pc.iceConnectionState === "disconnected" || pc.iceConnectionState === "failed") {
    console.log("连接断开，清理资源");
    if (previousUrl) {
      URL.revokeObjectURL(previousUrl);
      previousUrl = null;
    }
  }
};
```

### 5.2 为什么不用 `<video>` 而用 `<img>`

ESP32-CAM 使用 OV2640 传感器，原生输出 JPEG 格式。经典 ESP32 没有硬件 H264 编码器，无法生成标准 WebRTC 所需的 H264 RTP 流。因此 ESP32-CAM 示例选择通过 DataChannel（SCTP over DTLS）直接发送 JPEG 帧，浏览器端用 JavaScript 将每帧 JPEG 显示到 `<img>` 标签。

这种方式更简单，但没有标准 RTP/RTCP 的拥塞控制能力，长时间运行可能出现帧积压。

## 6 DataChannel 双向通信（ping/pong 示例）

libpeer 的 Generic 和 Raspberry Pi 示例内置了 ping/pong 应答逻辑。设备端收到 `"ping"` 文本后会自动回复 `"pong"`。

设备端代码（`examples/generic/main.c`）：

```c
static void onmessage(char* msg, size_t len, void* user_data, uint16_t sid) {
  printf("on message: %d %.*s", sid, (int)len, msg);
  if (strncmp(msg, "ping", 4) == 0) {
    printf(", send pong\n");
    peer_connection_datachannel_send(g_pc, "pong", 4);
  }
}
```

### 6.1 完整 JavaScript 示例

```javascript
// ===== DataChannel 双向通信 =====

const pc = new RTCPeerConnection({
  iceServers: [{ urls: "stun:stun.l.google.com:19302" }]
});

// 方式一：接收设备端创建的 DataChannel
pc.ondatachannel = (event) => {
  const dc = event.channel;
  dc.onopen = () => {
    console.log("DataChannel 已打开，发送 ping");
    dc.send("ping");
  };

  dc.onmessage = (msg) => {
    console.log("收到回复:", msg.data);
    // 期望收到 "pong"
  };

  dc.onclose = () => {
    console.log("DataChannel 已关闭");
  };
};

// 方式二：浏览器主动创建 DataChannel
// 注意：这需要浏览器创建 offer（而不是 libpeer 创建 offer）
// const dc = pc.createDataChannel("chat");
// dc.onopen = () => { dc.send("ping"); };
// dc.onmessage = (msg) => { console.log("收到:", msg.data); };
```

### 6.2 发送自定义命令

你可以通过 DataChannel 发送任何自定义命令，只需在设备端的 `onmessage` 回调中增加处理逻辑：

```javascript
// 浏览器端
dc.send("led:on");       // 开灯
dc.send("motor:90");     // 舵机转到 90 度
dc.send("sensor:read");  // 请求传感器数据
```

```c
// 设备端 (C)
static void onmessage(char* msg, size_t len, void* user_data, uint16_t sid) {
  if (strncmp(msg, "led:on", 6) == 0) {
    gpio_set_level(LED_PIN, 1);
    peer_connection_datachannel_send(g_pc, "led:ok", 6);
  } else if (strncmp(msg, "sensor:read", 11) == 0) {
    char buf[32];
    int n = snprintf(buf, sizeof(buf), "temp:%.1f", read_temperature());
    peer_connection_datachannel_send(g_pc, buf, n);
  }
}
```

## 7 自定义前端页面模板

下面是一个完整的、可直接使用的 HTML 页面模板。它同时支持标准 RTP 视频和 DataChannel JPEG 两种模式，信令使用 MQTT。

### 7.1 完整 HTML 模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>libpeer WebRTC 客户端</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: #1a1a2e; color: #eee; padding: 20px;
    }
    .container { max-width: 800px; margin: 0 auto; }
    h1 { text-align: center; margin-bottom: 20px; color: #e94560; }
    .controls {
      display: flex; gap: 10px; margin-bottom: 20px;
      flex-wrap: wrap; align-items: center;
    }
    input[type="text"] {
      flex: 1; min-width: 200px; padding: 10px;
      border: 1px solid #444; border-radius: 6px;
      background: #16213e; color: #eee; font-size: 14px;
    }
    button {
      padding: 10px 20px; border: none; border-radius: 6px;
      font-size: 14px; cursor: pointer; transition: background 0.2s;
    }
    #btnConnect { background: #0f3460; color: #fff; }
    #btnConnect:hover { background: #e94560; }
    #btnDisconnect { background: #533483; color: #fff; }
    #btnPing { background: #16213e; color: #fff; border: 1px solid #444; }
    .media-container {
      position: relative; width: 100%; background: #000;
      border-radius: 8px; overflow: hidden; margin-bottom: 20px;
    }
    video, #camera {
      width: 100%; display: block;
    }
    #status {
      padding: 10px; background: #16213e; border-radius: 6px;
      margin-bottom: 10px; font-family: monospace; font-size: 13px;
    }
    #log {
      height: 200px; overflow-y: auto; padding: 10px;
      background: #0a0a1a; border-radius: 6px; font-family: monospace;
      font-size: 12px; line-height: 1.6;
    }
    .log-info { color: #4fc3f7; }
    .log-warn { color: #ffb74d; }
    .log-error { color: #ef5350; }
  </style>
</head>
<body>
  <div class="container">
    <h1>libpeer WebRTC</h1>

    <div class="controls">
      <input type="text" id="deviceId" placeholder="设备 ID，例如 spotted-happy-tiger">
      <button id="btnConnect" onclick="connect()">连接</button>
      <button id="btnDisconnect" onclick="disconnect()">断开</button>
      <button id="btnPing" onclick="sendPing()">Ping</button>
    </div>

    <div id="status">状态：未连接</div>

    <div class="media-container">
      <!-- 标准 RTP 视频 -->
      <video id="video" autoplay playsinline muted></video>
      <!-- DataChannel JPEG (ESP32-CAM) -->
      <img id="camera" style="display:none" alt="camera">
    </div>

    <div id="log"></div>
  </div>

  <!-- MQTT.js 库 -->
  <script src="https://unpkg.com/mqtt/dist/mqtt.min.js"></script>

  <script>
    // ============ 配置 ============
    const MQTT_BROKER = "wss://broker.emqx.io:8084/mqtt";
    const MQTT_BASE_PATH = "/public";
    const STUN_SERVER = "stun:stun.l.google.com:19302";

    // ============ 全局变量 ============
    let pc = null;
    let mqttClient = null;
    let dataChannel = null;
    let previousUrl = null;
    let rpcId = 0;

    // ============ 日志 ============
    function log(msg, level = "info") {
      const el = document.getElementById("log");
      const line = document.createElement("div");
      line.className = "log-" + level;
      line.textContent = "[" + new Date().toLocaleTimeString() + "] " + msg;
      el.appendChild(line);
      el.scrollTop = el.scrollHeight;
      console.log(msg);
    }

    function setStatus(text) {
      document.getElementById("status").textContent = "状态：" + text;
    }

    // ============ MQTT 信令 ============
    function mqttConnect(deviceId) {
      return new Promise((resolve, reject) => {
        const subTopic = MQTT_BASE_PATH + "/" + deviceId + "/result";
        const pubTopic = MQTT_BASE_PATH + "/" + deviceId + "/invoke";

        mqttClient = mqtt.connect(MQTT_BROKER, {
          clientId: "browser_" + Math.random().toString(16).slice(2, 10),
          clean: true,
          connectTimeout: 5000,
        });

        mqttClient.on("connect", () => {
          log("MQTT 已连接到 broker");
          mqttClient.subscribe(subTopic, (err) => {
            if (err) {
              log("MQTT 订阅失败: " + err.message, "error");
              reject(err);
            } else {
              log("MQTT 已订阅: " + subTopic);
              resolve({ pubTopic, subTopic });
            }
          });
        });

        mqttClient.on("error", (err) => {
          log("MQTT 错误: " + err.message, "error");
          reject(err);
        });

        mqttClient.on("message", (topic, message) => {
          handleSignalingMessage(message.toString());
        });
      });
    }

    function mqttPublish(topic, message) {
      if (mqttClient && mqttClient.connected) {
        mqttClient.publish(topic, JSON.stringify(message));
        log("MQTT 发送: method=" + message.method);
      }
    }

    // ============ 信令消息处理 ============
    let pubTopic = null;

    async function handleSignalingMessage(raw) {
      let msg;
      try {
        msg = JSON.parse(raw);
      } catch (e) {
        log("JSON 解析失败: " + raw, "error");
        return;
      }

      if (msg.result === undefined && msg.error === undefined) {
        log("收到非响应消息，忽略", "warn");
        return;
      }

      if (msg.error) {
        log("信令错误: " + JSON.stringify(msg.error), "error");
        return;
      }

      // msg.result 是 SDP offer 字符串
      const sdp = msg.result;
      if (!sdp || typeof sdp !== "string" || !sdp.startsWith("v=0")) {
        log("收到非 SDP 响应: " + sdp);
        return;
      }

      log("收到 SDP offer，长度=" + sdp.length);

      try {
        await pc.setRemoteDescription({ type: "offer", sdp: sdp });
        log("已设置 remoteDescription");

        const answer = await pc.createAnswer();
        await pc.setLocalDescription(answer);
        log("已创建并设置 answer");

        // 发送 answer 给 libpeer
        mqttPublish(pubTopic, {
          jsonrpc: "2.0",
          id: ++rpcId,
          method: "answer",
          params: answer.sdp
        });
      } catch (e) {
        log("SDP 处理失败: " + e.message, "error");
      }
    }

    // ============ WebRTC 连接 ============
    async function connect() {
      const deviceId = document.getElementById("deviceId").value.trim();
      if (!deviceId) {
        log("请输入设备 ID", "warn");
        return;
      }

      setStatus("连接中...");

      // 1. 创建 PeerConnection
      pc = new RTCPeerConnection({
        iceServers: [{ urls: STUN_SERVER }]
      });

      // 2. 监听标准 RTP 媒体轨（Generic / Raspberry Pi）
      pc.ontrack = (event) => {
        log("收到远端媒体轨: " + event.track.kind);
        const videoEl = document.getElementById("video");
        if (event.streams && event.streams[0]) {
          videoEl.srcObject = event.streams[0];
          videoEl.style.display = "block";
        }
      };

      // 3. 监听 DataChannel（ESP32-CAM JPEG 或 ping/pong）
      pc.ondatachannel = (event) => {
        dataChannel = event.channel;
        dataChannel.binaryType = "arraybuffer";
        log("DataChannel 创建: label=" + dataChannel.label);

        dataChannel.onopen = () => {
          log("DataChannel 已打开");
          setStatus("DataChannel 已打开");
        };

        dataChannel.onmessage = (msg) => {
          if (msg.data instanceof ArrayBuffer) {
            // 二进制数据 → JPEG 帧 (ESP32-CAM)
            const blob = new Blob([msg.data], { type: "image/jpeg" });
            const url = URL.createObjectURL(blob);

            if (previousUrl) {
              URL.revokeObjectURL(previousUrl);
            }
            previousUrl = url;

            const imgEl = document.getElementById("camera");
            imgEl.src = url;
            imgEl.style.display = "block";
            // 隐藏 video 元素（二选一）
            document.getElementById("video").style.display = "none";
          } else {
            // 文本消息
            log("DataChannel 消息: " + msg.data);
          }
        };

        dataChannel.onclose = () => {
          log("DataChannel 已关闭");
        };
      };

      // 4. ICE 连接状态
      pc.oniceconnectionstatechange = () => {
        log("ICE 状态: " + pc.iceConnectionState);
        setStatus("ICE: " + pc.iceConnectionState);

        if (pc.iceConnectionState === "connected" || pc.iceConnectionState === "completed") {
          setStatus("已连接");
        } else if (pc.iceConnectionState === "failed") {
          setStatus("连接失败");
          log("ICE 连接失败，可能需要 TURN 服务器", "error");
        } else if (pc.iceConnectionState === "disconnected") {
          setStatus("连接断开");
        }
      };

      // 5. 收集 ICE candidate（trickle ICE 不需要额外发送，libpeer 使用 vanilla ICE）
      pc.onicecandidate = (event) => {
        if (event.candidate) {
          log("ICE candidate: " + event.candidate.candidate.substring(0, 50) + "...");
        } else {
          log("ICE candidate 收集完成");
        }
      };

      // 6. 连接 MQTT 信令
      try {
        const topics = await mqttConnect(deviceId);
        pubTopic = topics.pubTopic;

        // 7. 发送 offer 请求（请求 libpeer 创建 offer）
        mqttPublish(pubTopic, {
          jsonrpc: "2.0",
          id: ++rpcId,
          method: "offer"
        });
        log("已发送 offer 请求");
      } catch (e) {
        log("MQTT 连接失败: " + e.message, "error");
        setStatus("MQTT 连接失败");
      }
    }

    function disconnect() {
      if (dataChannel) {
        dataChannel.close();
        dataChannel = null;
      }
      if (pc) {
        pc.close();
        pc = null;
      }
      if (mqttClient) {
        mqttClient.end();
        mqttClient = null;
      }
      if (previousUrl) {
        URL.revokeObjectURL(previousUrl);
        previousUrl = null;
      }

      document.getElementById("video").srcObject = null;
      document.getElementById("camera").src = "";
      setStatus("已断开");
      log("已断开连接");
    }

    function sendPing() {
      if (dataChannel && dataChannel.readyState === "open") {
        dataChannel.send("ping");
        log("已发送 ping");
      } else {
        log("DataChannel 未打开", "warn");
      }
    }
  </script>
</body>
</html>
```

### 7.2 使用说明

1. 将上面的 HTML 保存为文件（如 `libpeer-client.html`）。
2. 用浏览器直接打开，或通过本地 HTTP 服务器提供。
3. 在输入框中填入设备 ID（与设备端 MQTT URL 中最后一段一致）。
4. 点击"连接"。

## 8 ICE Server 配置

ICE（交互式连接建立）用于 NAT 穿透。libpeer 和浏览器端都需要配置 ICE server。

### 8.1 STUN 服务器

STUN 用于发现设备的公网 IP 和端口。免费的 STUN 服务器：

```javascript
const pc = new RTCPeerConnection({
  iceServers: [
    { urls: "stun:stun.l.google.com:19302" },
    { urls: "stun:stun1.l.google.com:19302" },
    { urls: "stun:stun2.l.google.com:19302" },
  ]
});
```

libpeer 设备端对应配置（C 语言）：

```c
PeerConfiguration config = {
    .ice_servers = {
        {.urls = "stun:stun.l.google.com:19302"},
    },
    // ...
};
```

### 8.2 TURN 服务器

当 STUN 无法穿透 NAT（例如对称 NAT）时，需要 TURN 服务器中继流量。常见场景：

- 设备和浏览器在不同的 NAT 网络中。
- 通过手机 4G/5G 网络远程访问设备。
- 企业防火墙限制 UDP。

```javascript
const pc = new RTCPeerConnection({
  iceServers: [
    { urls: "stun:stun.l.google.com:19302" },
    {
      urls: "turn:your-turn-server.com:3478",
      username: "user",
      credential: "password"
    }
  ]
});
```

libpeer 设备端：

```c
PeerConfiguration config = {
    .ice_servers = {
        {.urls = "stun:stun.l.google.com:19302"},
        {
            .urls = "turn:your-turn-server.com:3478",
            .username = "user",
            .credential = "password"
        },
    },
    // ...
};
```

### 8.3 注意事项

- 浏览器和设备端的 STUN/TURN 配置应保持一致。
- libpeer 的 `IceServer` 数组最多支持 5 个。
- 公共 STUN 服务器只适合测试，生产环境建议自建。
- TURN 服务器会产生带宽费用。

## 9 WHIP 信令的前端实现

WHIP 使用标准 HTTP 交换 SDP，不需要 MQTT。适合自建服务器和生产环境。

### 9.1 浏览器端作为 viewer（接收流）

当 libpeer 设备作为发布端时，浏览器通过 WHIP 端点获取流：

```javascript
async function connectWhip(whipUrl) {
  const pc = new RTCPeerConnection({
    iceServers: [{ urls: "stun:stun.l.google.com:19302" }]
  });

  pc.ontrack = (event) => {
    document.getElementById("video").srcObject = event.streams[0];
  };

  // 添加 transceiver 以声明接收意图
  pc.addTransceiver("video", { direction: "recvonly" });
  pc.addTransceiver("audio", { direction: "recvonly" });

  // 创建 offer
  const offer = await pc.createOffer();
  await pc.setLocalDescription(offer);

  // 等待 ICE 收集完成（vanilla ICE，一次性发送所有 candidate）
  await new Promise((resolve) => {
    if (pc.iceGatheringState === "complete") {
      resolve();
    } else {
      pc.onicegatheringstatechange = () => {
        if (pc.iceGatheringState === "complete") resolve();
      };
    }
  });

  // HTTP POST SDP offer 到 WHIP 端点
  const response = await fetch(whipUrl, {
    method: "POST",
    headers: {
      "Content-Type": "application/sdp",
    },
    body: pc.localDescription.sdp
  });

  if (response.status === 201) {
    const answerSdp = await response.text();
    await pc.setRemoteDescription({ type: "answer", sdp: answerSdp });
    console.log("WHIP 连接成功");
  } else {
    console.error("WHIP 请求失败:", response.status);
  }

  return pc;
}

// 使用
// connectWhip("https://your-server.com/whip/stream-id");
```

### 9.2 带认证的 WHIP

如果 WHIP 服务器需要认证（libpeer 支持 Bearer token）：

```javascript
const response = await fetch(whipUrl, {
  method: "POST",
  headers: {
    "Content-Type": "application/sdp",
    "Authorization": "Bearer your-token-here"
  },
  body: pc.localDescription.sdp
});
```

对应 libpeer 设备端启动时传入 token：

```c
peer_signaling_connect(url, token, g_pc);
```

### 9.3 完整 WHIP 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>WHIP 播放器</title>
</head>
<body>
  <h2>WHIP WebRTC 播放器</h2>
  <div>
    <input type="text" id="whipUrl" placeholder="https://your-server.com/whip/stream"
           style="width:400px;padding:8px">
    <input type="text" id="whipToken" placeholder="Bearer token (可选)"
           style="width:200px;padding:8px">
    <button onclick="startWhip()">连接</button>
    <button onclick="stopWhip()">断开</button>
  </div>
  <br>
  <video id="video" autoplay playsinline muted
         style="width:640px;background:#000"></video>

  <script>
    let pc = null;

    async function startWhip() {
      const url = document.getElementById("whipUrl").value.trim();
      const token = document.getElementById("whipToken").value.trim();
      if (!url) return alert("请输入 WHIP URL");

      pc = new RTCPeerConnection({
        iceServers: [{ urls: "stun:stun.l.google.com:19302" }]
      });

      pc.ontrack = (event) => {
        document.getElementById("video").srcObject = event.streams[0];
      };

      pc.addTransceiver("video", { direction: "recvonly" });
      pc.addTransceiver("audio", { direction: "recvonly" });

      const offer = await pc.createOffer();
      await pc.setLocalDescription(offer);

      // 等待 ICE 收集完成
      await new Promise((resolve) => {
        if (pc.iceGatheringState === "complete") resolve();
        else pc.onicegatheringstatechange = () => {
          if (pc.iceGatheringState === "complete") resolve();
        };
      });

      const headers = { "Content-Type": "application/sdp" };
      if (token) headers["Authorization"] = "Bearer " + token;

      const resp = await fetch(url, {
        method: "POST",
        headers: headers,
        body: pc.localDescription.sdp
      });

      if (resp.status === 201) {
        const answerSdp = await resp.text();
        await pc.setRemoteDescription({ type: "answer", sdp: answerSdp });
        console.log("WHIP 已连接");
      } else {
        const body = await resp.text();
        console.error("WHIP 失败:", resp.status, body);
        alert("WHIP 连接失败: " + resp.status);
      }
    }

    function stopWhip() {
      if (pc) { pc.close(); pc = null; }
      document.getElementById("video").srcObject = null;
    }
  </script>
</body>
</html>
```

## 10 MQTT 信令的前端实现

MQTT 信令是 libpeer 测试网页和 ESP32-CAM 示例使用的方式。需要 MQTT.js 库通过 WebSocket 连接 MQTT broker。

### 10.1 MQTT.js 引入方式

**CDN 引入：**

```html
<script src="https://unpkg.com/mqtt/dist/mqtt.min.js"></script>
```

**npm 安装：**

```bash
npm install mqtt
```

```javascript
import mqtt from "mqtt";
```

### 10.2 MQTT 信令封装类

```javascript
/**
 * libpeer MQTT 信令客户端
 *
 * 使用方式：
 *   const signaling = new LibpeerSignaling("spotted-happy-tiger");
 *   signaling.onOffer = async (sdp) => { ... };
 *   await signaling.connect();
 *   signaling.requestOffer();
 */
class LibpeerSignaling {
  constructor(deviceId, options = {}) {
    this.deviceId = deviceId;
    this.brokerUrl = options.brokerUrl || "wss://broker.emqx.io:8084/mqtt";
    this.basePath = options.basePath || "/public";
    this.client = null;
    this.rpcId = 0;

    // 回调
    this.onOffer = null;       // (sdp: string) => void
    this.onState = null;       // (state: string) => void
    this.onError = null;       // (error: object) => void
    this.onConnected = null;   // () => void
  }

  get subTopic() {
    return this.basePath + "/" + this.deviceId + "/result";
  }

  get pubTopic() {
    return this.basePath + "/" + this.deviceId + "/invoke";
  }

  connect() {
    return new Promise((resolve, reject) => {
      this.client = mqtt.connect(this.brokerUrl, {
        clientId: "browser_" + Math.random().toString(16).slice(2, 10),
        clean: true,
        connectTimeout: 5000,
      });

      this.client.on("connect", () => {
        this.client.subscribe(this.subTopic, (err) => {
          if (err) reject(err);
          else {
            if (this.onConnected) this.onConnected();
            resolve();
          }
        });
      });

      this.client.on("error", (err) => reject(err));

      this.client.on("message", (topic, message) => {
        this._handleMessage(message.toString());
      });
    });
  }

  disconnect() {
    if (this.client) {
      this.client.end();
      this.client = null;
    }
  }

  /**
   * 请求 libpeer 设备创建 SDP offer
   */
  requestOffer() {
    this._publish({ method: "offer" });
  }

  /**
   * 发送 SDP answer 给 libpeer 设备
   */
  sendAnswer(sdp) {
    this._publish({ method: "answer", params: sdp });
  }

  /**
   * 查询设备 PeerConnection 状态
   */
  queryState() {
    this._publish({ method: "state" });
  }

  /**
   * 关闭设备端连接
   */
  closeDevice() {
    this._publish({ method: "close" });
  }

  _publish(msg) {
    if (!this.client || !this.client.connected) return;
    const payload = {
      jsonrpc: "2.0",
      id: ++this.rpcId,
      ...msg
    };
    this.client.publish(this.pubTopic, JSON.stringify(payload));
  }

  _handleMessage(raw) {
    let msg;
    try {
      msg = JSON.parse(raw);
    } catch (e) {
      return;
    }

    if (msg.error) {
      if (this.onError) this.onError(msg.error);
      return;
    }

    if (msg.result === undefined) return;

    // SDP offer 以 "v=0" 开头
    if (typeof msg.result === "string" && msg.result.startsWith("v=0")) {
      if (this.onOffer) this.onOffer(msg.result);
    } else {
      // 状态响应或其他
      if (this.onState) this.onState(msg.result);
    }
  }
}
```

### 10.3 使用 LibpeerSignaling 的完整示例

```javascript
async function main() {
  const deviceId = "spotted-happy-tiger";

  // 1. 创建 PeerConnection
  const pc = new RTCPeerConnection({
    iceServers: [{ urls: "stun:stun.l.google.com:19302" }]
  });

  pc.ontrack = (event) => {
    document.getElementById("video").srcObject = event.streams[0];
  };

  let previousUrl = null;
  pc.ondatachannel = (event) => {
    const dc = event.channel;
    dc.binaryType = "arraybuffer";
    dc.onmessage = (msg) => {
      if (msg.data instanceof ArrayBuffer) {
        const blob = new Blob([msg.data], { type: "image/jpeg" });
        const url = URL.createObjectURL(blob);
        if (previousUrl) URL.revokeObjectURL(previousUrl);
        previousUrl = url;
        document.getElementById("camera").src = url;
      } else {
        console.log("消息:", msg.data);
      }
    };
  };

  // 2. 创建信令客户端
  const signaling = new LibpeerSignaling(deviceId);

  signaling.onOffer = async (sdp) => {
    console.log("收到 offer");
    await pc.setRemoteDescription({ type: "offer", sdp });
    const answer = await pc.createAnswer();
    await pc.setLocalDescription(answer);
    signaling.sendAnswer(answer.sdp);
  };

  signaling.onError = (err) => {
    console.error("信令错误:", err);
  };

  // 3. 连接并请求 offer
  await signaling.connect();
  signaling.requestOffer();
}
```

### 10.4 JSON-RPC 消息格式参考

浏览器发送到 `/{path}/invoke`：

| method | params | 作用 |
|---|---|---|
| `offer` | 无 | 请求设备创建 SDP offer |
| `answer` | SDP answer 字符串 | 将浏览器的 answer 发给设备 |
| `state` | 无 | 查询 PeerConnection 状态 |
| `close` | 无 | 关闭连接 |

请求格式：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "offer"
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "answer",
  "params": "v=0\r\no=- 123456 2 IN IP4 0.0.0.0\r\n..."
}
```

设备通过 `/{path}/result` 返回响应：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "v=0\r\no=- 654321 2 IN IP4 0.0.0.0\r\n..."
}
```

状态查询响应：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": "completed"
}
```

错误响应：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {"code": -32603, "message": "Internal error"}
}
```

### 10.5 MQTT WebSocket 端口

MQTT broker 通常通过 WebSocket 暴露给浏览器。常见公共 broker：

| Broker | WebSocket URL | 说明 |
|---|---|---|
| EMQX 公共 | `wss://broker.emqx.io:8084/mqtt` | libpeer 测试网页使用 |
| HiveMQ | `wss://broker.hivemq.com:8884/mqtt` | 备用 |

注意：浏览器无法直接使用 `mqtts://`（原生 TCP/TLS），必须通过 WebSocket（`wss://`）连接。libpeer 设备端使用原生 MQTTS（TCP 端口 8883），浏览器端使用 WSS（端口 8084）。两者连同一个 broker，只是传输协议不同。

## 11 常见前端问题

### 11.1 CORS 问题

**症状：** 浏览器控制台报 `Access-Control-Allow-Origin` 错误。

**原因：** WHIP 服务器没有设置 CORS 响应头。

**解决方案：**

服务器端需要返回以下响应头：

```text
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
```

MQTT 信令不存在 CORS 问题，因为使用 WebSocket 连接 broker，不受同源策略限制。

### 11.2 HTTPS / 混合内容

**症状：** `getUserMedia()` 或 WebRTC API 在 HTTP 页面上不工作。

**原因：** 部分浏览器要求 WebRTC 在安全上下文（HTTPS 或 localhost）中运行。

**解决方案：**

- 开发环境使用 `localhost` 或 `127.0.0.1`（被视为安全上下文）。
- 生产环境使用 HTTPS。
- 使用简单的本地开发服务器：
  ```bash
  # Python 3
  python3 -m http.server 8080

  # Node.js
  npx serve .
  ```

注意：libpeer 的大多数场景是接收设备端的视频，浏览器不需要调用 `getUserMedia()`。直接打开 HTML 文件（`file://` 协议）在大多数浏览器中也可以正常使用 `RTCPeerConnection`。

### 11.3 自签名证书

如果 WHIP 服务器使用自签名 TLS 证书：

- 先在浏览器中访问 WHIP 的 HTTPS 地址，手动接受证书。
- 或者在开发环境中使用 [mkcert](https://github.com/FiloSottile/mkcert) 生成本地可信证书。

### 11.4 视频无法播放

**检查清单：**

1. 确认 `<video>` 标签有 `autoplay` 和 `playsinline` 属性。
2. 添加 `muted` 属性（浏览器的自动播放策略通常要求静音）。
3. 检查 `pc.ontrack` 是否被触发（打印日志确认）。
4. 确认设备端配置了 `.video_codec = CODEC_H264`。
5. 如果是 ESP32-CAM，使用的是 DataChannel 而非 RTP 视频轨，需要用 `<img>` 元素接收。

### 11.5 DataChannel 连接成功但无图像

**检查清单：**

1. 确认设置了 `dc.binaryType = "arraybuffer"`。
2. 确认 `dc.onmessage` 回调中正确处理了 `ArrayBuffer` 类型。
3. 检查设备端是否在持续拍照并发送 (`camera_task` 是否运行)。
4. 查看设备端日志是否有 `DataChannel send congested` 警告。

### 11.6 ICE 连接失败

**症状：** `pc.iceConnectionState` 变为 `"failed"`。

**可���原因和解决方案：**

1. **STUN 不通**：防火墙拦截了 UDP 端口 3478。尝试更换 STUN 服务器。
2. **对称 NAT**：需要使用 TURN 服务器。
3. **设备和浏览器的 STUN 配置不一致**：两端应使用相同的 STUN/TURN 配置。
4. **公共 broker 延迟**：信令消息到达太晚，ICE 超时。重试连接。

### 11.7 连接断开后无法重新连接

libpeer 的 MQTT 信令状态机只在 `NEW`、`DISCONNECTED`、`FAILED`、`CLOSED` 状态下接受 `offer` 请求。如果上一次连接未正确关闭：

1. 先发送 `close` 请求：
   ```javascript
   signaling.closeDevice();
   ```
2. 等待 1-2 秒后再发送 `offer` 请求。
3. 或者重启设备。

## 12 附录：PeerConnectionState 对照表

libpeer 设备端日志中打印的状态码含义：

| 状态码 | 枚举值 | 含义 |
|---:|---|---|
| 0 | `PEER_CONNECTION_CLOSED` | 连接已关闭 |
| 1 | `PEER_CONNECTION_NEW` | 初始状态，等待信令 |
| 2 | `PEER_CONNECTION_CHECKING` | 正在进行 ICE 检查 |
| 3 | `PEER_CONNECTION_CONNECTED` | ICE 连接成功 |
| 4 | `PEER_CONNECTION_COMPLETED` | ICE 连接完成，可以传数据 |
| 5 | `PEER_CONNECTION_FAILED` | 连接失败 |
| 6 | `PEER_CONNECTION_DISCONNECTED` | 连接断开 |

浏览器端 `pc.iceConnectionState` 对应值：`"new"` / `"checking"` / `"connected"` / `"completed"` / `"failed"` / `"disconnected"` / `"closed"`。

设备端日志示例：

```text
PeerConnectionState: 1    ← NEW，等待信令
PeerConnectionState: 2    ← CHECKING，正在 ICE
PeerConnectionState: 4    ← COMPLETED，连接成功
Datachannel opened        ← DataChannel 可用
```
