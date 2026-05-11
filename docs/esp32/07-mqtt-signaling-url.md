# 07 MQTT Signaling URL 与网页 id

libpeer 示例需要 signaling 服务交换 WebRTC SDP 和 ICE candidate。当前推荐使用网页生成的 MQTT URL。

## 为什么 `https://libpeer.com/public/test` 不推荐

`examples/esp32/main/Kconfig.projbuild` 中默认 URL 是：

```text
https://libpeer.com/public/test
```

实际运行曾返回：

```text
Response Status: 404
Response Body: 404 Not Found
```

这说明该 HTTP 测试路径不可用或已不适合当前测试流程。

## 推荐 MQTT URL

通过测试网页生成 URL：

```text
https://sepfy.github.io/libpeer
```

设备日志中成功使用过：

```text
mqtts://broker.emqx.io/public/spotted-happy-tiger
```

含义：

| 部分 | 含义 |
|---|---|
| `mqtts://` | MQTT over TLS |
| `broker.emqx.io` | 公共 MQTT broker |
| `8883` | MQTTS 默认端口，日志中可见 |
| `/public/spotted-happy-tiger` | signaling path / room id |

## ESP32 端配置

进入 menuconfig：

```bash
cd /home/yhzhu/esp/libpeer/examples/esp32
idf.py menuconfig
```

设置：

```text
Peer Example Configuration
  -> Signaling URL
  -> mqtts://broker.emqx.io/public/spotted-happy-tiger
```

保存后重新编译烧录。

设备启动后会打印：

```text
============= Configuration =============
 URL   : mqtts://broker.emqx.io/public/spotted-happy-tiger
 Token :
=========================================
```

## 浏览器端操作

如果 URL 是：

```text
mqtts://broker.emqx.io/public/spotted-happy-tiger
```

浏览器可以打开：

```text
https://sepfy.github.io/libpeer/?id=spotted-happy-tiger
```

或者打开：

```text
https://sepfy.github.io/libpeer
```

然后确保页面中的 id/URL 与设备打印的配置一致，再点击 Connect。

## 成功日志

```text
peer_signaling.c    Host: broker.emqx.io, Port: 8883, Path: /public/spotted-happy-tiger
ssl_transport.c     handshake success
peer_signaling.c    MQTT_Connect succeeded.
peer_signaling.c    Subscribing topic /public/spotted-happy-tiger/invoke
peer_signaling.c    MQTT Subscribe succeeded.
```

随后浏览器发起连接时，会继续看到：

```text
PeerConnectionState: 4
Datachannel opened
Datachannel message: ping
```

## 注意事项

- ESP32 端和浏览器端必须使用同一个 id。
- 公共 broker 只适合测试，不适合生产。
- 如果多人使用同一个 id，可能互相干扰。
- 如果长时间连不上，可以换一个网页随机生成的新 id。
