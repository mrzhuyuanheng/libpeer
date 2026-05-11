# 02 DNS 与 mDNS

DNS 和 mDNS 负责“把名字变成 IP 地址”。

## DNS 是什么

DNS 就像互联网电话簿。

例如 libpeer 配置中有：

```text
broker.emqx.io
stun.l.google.com
libpeer.com
```

设备不能直接给域名发包，必须先解析成 IP：

```text
broker.emqx.io -> 34.243.217.54
stun.l.google.com -> 74.125.250.129
```

相关代码：

- `src/ports.c`
- `src/agent.c`
- `src/ssl_transport.c`

## DNS 在 libpeer 中出现在哪里

### 连接 signaling 服务器

例如：

```text
mqtts://broker.emqx.io/public/spotted-happy-tiger
```

libpeer 需要先解析：

```text
broker.emqx.io -> IP
```

然后再 TCP connect 到 `IP:8883`。

### 连接 STUN/TURN 服务器

例如：

```text
stun:stun.l.google.com:19302
```

libpeer 需要先解析：

```text
stun.l.google.com -> IP
```

然后 UDP 发 STUN Binding Request。

## mDNS 是什么

mDNS 是局域网里的“本地名字解析”，常见名字是：

```text
xxx.local
```

浏览器 WebRTC candidate 中有时可能出现 mDNS host candidate，用来隐藏真实局域网 IP。

libpeer 相关代码：

- `src/mdns.c`
- `src/ice.c`

在解析 ICE candidate 时，如果地址字符串包含 `.local`，代码会尝试通过 mDNS 解析。

## DNS/mDNS 和其他协议的关系

DNS/mDNS 本身不传媒体，也不做加密。它只负责最开始找地址。

```text
DNS 成功 -> 才能连接 MQTT/HTTP/STUN 服务器
DNS 失败 -> 后续 TCP/UDP 都没有目标 IP
```

## 常见日志

```text
Resolved stun.l.google.com -> 74.125.250.129
Resolved broker.emqx.io -> 34.243.217.54
```

看到这些说明 DNS 解析成功。

## 小白理解

```text
DNS/mDNS：把名字翻译成 IP 地址
```

如果 DNS 失败，就像你只知道“张三”这个名字，但不知道他的电话号码，后面的电话根本打不出去。
