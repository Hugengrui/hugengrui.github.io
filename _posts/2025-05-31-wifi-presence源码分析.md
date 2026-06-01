---
title: wifi-presence 源码分析与部署
date: 2025-05-31 10:00:00 +0800
categories: [技术, 网络]
tags: [OpenWrt, MQTT, Home Assistant, Go]
---

## 前言

在智能家居场景中，人员在离家检测是一个基础但重要的能力。常见的检测方式有运动传感器、GPS地理围栏、网络流量监控等，但这些方式各有缺点：运动传感器只能检测运动而非存在，GPS需要手机开启定位且耗电，网络流量监控存在延迟。

wifi-presence 采用了一种更为优雅的方式：直接监听 OpenWrt 路由器上 hostapd 的控制接口，实时获取 WiFi 客户端的连接和断开事件，然后通过 MQTT 协议发布给 Home Assistant。这种方式是事件驱动的，响应迅速，且几乎不消耗额外资源。

本文将从整体框架、工作原理、启动方式和代码解读四个方面对 wifi-presence 进行完整分析。

项目地址：[awilliams/wifi-presence](https://github.com/awilliams/wifi-presence)

## 整体框架

### 技术栈

- 语言：Go 1.19
- 通信协议：Unix Domain Socket（与 hostapd）、MQTT（与 Home Assistant）
- 外部依赖：
  - `github.com/eclipse/paho.mqtt.golang`：Eclipse Paho MQTT 客户端
  - `golang.org/x/sync`：提供 errgroup 并发原语

### 项目结构

```
wifi-presence/
├── cmd/wifi-presence/       # 程序入口
│   ├── main.go              # main函数，参数解析，组件组装
│   ├── version.go           # 版本号嵌入
│   └── VERSION              # 版本号文本
├── internal/
│   ├── hostapd/             # hostapd 控制接口客户端
│   │   ├── client.go        # 对外API
│   │   ├── conn.go          # Unix Socket连接
│   │   ├── ctrl.go          # 控制协议实现
│   │   ├── event.go         # 事件解析
│   │   ├── station.go       # 站点信息解析
│   │   ├── status.go        # AP状态解析
│   │   ├── mac.go           # MAC地址验证
│   │   └── hostapdtest/     # 测试用模拟hostapd
│   ├── hass/                # Home Assistant MQTT集成
│   │   ├── mqtt.go          # MQTT客户端封装
│   │   ├── topics.go        # Topic路径生成
│   │   ├── messages.go      # 消息结构体定义
│   │   └── vendors.go       # MAC→厂商映射
│   └── presence/            # 核心业务逻辑
│       ├── daemon.go        # 守护进程（核心）
│       ├── debounce.go      # 防抖器
│       └── mac.go           # MAC地址类型
└── test/                    # 集成测试
```

### 数据流

整个系统的数据流如下：

```
WiFi设备连接/断开
       │
       ▼
   hostapd（OpenWrt的WiFi管理进程）
       │  通过 ctrl_interface (Unix Domain Socket)
       ▼
   wifi-presence
       │  1. 解析事件
       │  2. 防抖处理
       │  3. 构造MQTT消息
       ▼
   MQTT Broker（如 Mosquitto）
       │
       ▼
   Home Assistant（自动发现设备追踪器）
```

这个设计的精妙之处在于，wifi-presence 直接对接 hostapd 的控制接口，获取的是操作系统层面的 WiFi 事件，不需要轮询，不依赖 ARP 表或 DHCP 租约，响应速度在毫秒级别。

## 工作原理

### hostapd 控制接口

hostapd 是 Linux 上管理 WiFi 接入点的守护进程，OpenWrt 默认使用它。hostapd 提供了一个基于 Unix Domain Socket 的控制接口（`ctrl_interface`），支持以下操作：

| 命令 | 作用 |
|------|------|
| `PING` | 心跳检测，期望返回 `PONG` |
| `STATUS` | 获取AP状态（SSID、BSSID、Channel等） |
| `STA-FIRST` | 获取已连接设备链表的第一个 |
| `STA-NEXT <MAC>` | 获取链表中下一个设备 |
| `ATTACH` | 订阅实时事件流 |
| `DETACH` | 取消订阅 |

wifi-presence 启动后，先通过 `STATUS` 获取 AP 信息，然后通过 `STA-FIRST`/`STA-NEXT` 遍历当前已连接的设备，最后通过 `ATTACH` 进入事件监听模式。

ATTACH 之后，hostapd 会推送如下格式的事件：
- `AP-STA-CONNECTED 04:ab:00:12:34:56`：设备连接
- `AP-STA-DISCONNECTED 04:ab:00:12:34:56`：设备断开
- `CTRL-EVENT-TERMINATING`：hostapd 正在退出

### 防抖机制

WiFi 信号不稳定时，设备可能频繁短暂断开再重连。如果每次断开都立即报告"离家"，会导致 Home Assistant 的状态频繁翻转。wifi-presence 通过防抖器（debouncer）解决这个问题：

1. 收到断开事件后，不立即发布"离家"状态
2. 将回调函数入队，等待一段时间（默认10秒）
3. 如果在等待期间设备重新连接，取消该回调
4. 如果超时仍未重连，执行回调，发布"离家"

这种设计让系统对瞬时的信号波动具有容忍度，只有真正离开的设备才会被标记为"离家"。

### 多AP漫游处理

对于拥有多个 AP 的环境（比如一个路由器有 2.4G 和 5G 两个 radio），设备可能在不同 AP 之间漫游。wifi-presence 通过记录设备当前连接的 BSSID 来处理这种情况：

- 如果设备已连接到 AP-A，此时收到来自 AP-B 的断开事件，说明这是一个延迟的旧事件（设备已经漫游到 AP-A），直接忽略
- 只有当断开事件来自设备当前连接的 AP 时，才触发防抖流程

### MQTT Topic 结构

wifi-presence 使用如下的 MQTT Topic 结构：

| Topic | 用途 | 示例 |
|-------|------|------|
| `<prefix>/<ap_name>/status` | wifi-presence自身状态 | `wifi-presence/my-router/status` |
| `<prefix>/config` | 配置输入（要追踪的设备） | `wifi-presence/config` |
| `<prefix>/station/<ap>/\<mac\>/state` | 设备状态 | `wifi-presence/station/my-router/aa-bb-cc-dd-ee-ff/state` |
| `<prefix>/station/<ap>/\<mac\>/attrs` | 设备属性(JSON) | `wifi-presence/station/my-router/aa-bb-cc-dd-ee-ff/attrs` |
| `<hass_prefix>/device_tracker/<ap>/\<mac\>/config` | HA自动发现 | `homeassistant/device_tracker/my-router/aa-bb-cc-dd-ee-ff/config` |

配置通过 MQTT 的 retained message 下发，这意味着 wifi-presence 重启后可以自动获取最新配置。

### Home Assistant 集成

wifi-presence 利用 Home Assistant 的 MQTT Discovery 机制实现自动集成。当配置了新设备后，wifi-presence 会向 `homeassistant/device_tracker/...` topic 发布一条符合 HA 规范的 JSON 配置：

```json
{
  "availability_topic": "wifi-presence/my-router/status",
  "device": {
    "connections": [["mac", "AA:BB:CC:DD:EE:FF"]],
    "name": "我的手机",
    "manufacturer": "Apple",
    "via_device": "my-router"
  },
  "icon": "mdi:wifi-marker",
  "state_topic": "wifi-presence/station/my-router/aa-bb-cc-dd-ee-ff/state",
  "payload_home": "connected",
  "payload_not_home": "not_connected",
  "source_type": "router",
  "unique_id": "wifipresence_aabbccddeeff_my-router"
}
```

Home Assistant 会自动发现并注册这个设备追踪器，无需手动配置。

## 启动方式

### 前提条件

- 一台运行 OpenWrt 的路由器
- 一个 MQTT Broker（如 Mosquitto）
- （可选）Home Assistant

### 安装

**方式一：通过 opkg 安装**

```bash
# 添加公钥和源
wget https://wifi-presence.s3.us-east-2.amazonaws.com/public.key
opkg-key add public.key
echo "src/gz wifi-presence http://wifi-presence.s3-website.us-east-2.amazonaws.com" >> /etc/opkg/customfeeds.conf

# 安装
opkg update
opkg install wifi-presence
```

**方式二：从源码编译**

```bash
# 需要 Go 1.19+
git clone https://github.com/awilliams/wifi-presence.git
cd wifi-presence

# 交叉编译（以 mipsel 为例）
GOOS=linux GOARCH=mipsle go build -o wifi-presence ./cmd/wifi-presence

# 传输到路由器
scp wifi-presence root@192.168.1.1:/usr/bin/
```

### 配置与启动

安装完成后，编辑 `/etc/config/wifi-presence`：

```
config wifi-presence
    option mqttAddr 'tcp://192.168.1.100:1883'
    option apName 'my-router'
    option verbose '0'
    option hassAutodiscovery '1'
```

启动服务：

```bash
/etc/init.d/wifi-presence enable
/etc/init.d/wifi-presence start
```

如果是手动运行二进制，命令行参数如下：

```bash
wifi-presence \
  -mqtt.addr "tcp://192.168.1.100:1883" \
  -apName "my-router" \
  -hostapd.socks "/var/run/hostapd/wlan0:/var/run/hostapd/wlan1" \
  -debounce 10s \
  -verbose
```

### 下发追踪配置

通过 MQTT 发布要追踪的设备列表：

```bash
mosquitto_pub -h 192.168.1.100 -t 'wifi-presence/config' -r -f - <<EOF
{
  "devices": [
    {"name": "我的手机", "mac": "AA:BB:CC:DD:EE:FF"},
    {"name": "家人手机", "mac": "11:22:33:44:55:66"}
  ]
}
EOF
```

`-r` 参数表示 retained，确保 wifi-presence 重启后仍能收到此配置。

### 验证

```bash
mosquitto_sub -h 192.168.1.100 -t 'wifi-presence/#' -v
```

应看到类似输出：
```
wifi-presence/my-router/status online
wifi-presence/station/my-router/aa-bb-cc-dd-ee-ff/state connected
wifi-presence/station/my-router/aa-bb-cc-dd-ee-ff/attrs {"name":"我的手机","mac_address":"AA:BB:CC:DD:EE:FF","is_connected":true,...}
```

### 关于 hostapd 版本

OpenWrt 默认安装的是精简版 hostapd（`wpad-basic-mbedtls`），不支持 `STA-FIRST`/`STA-NEXT` 命令。这意味着 wifi-presence 启动时无法查询已连接设备，所有设备会被视为"离家"，直到下次连接事件发生。

安装完整版可以解决这个问题：

```bash
opkg remove wpad-basic-mbedtls
opkg install wpad-mbedtls
```

安装完整版后，wifi-presence 启动时会立即查询所有已连接设备的状态。

## 代码解读

### 入口：`cmd/wifi-presence/main.go`

程序的入口非常清晰，使用了标准的 Go 程序结构：

```go
func main() {
    ctx, cancel := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
    defer cancel()

    if err := run(ctx, appName); err != nil {
        // 错误处理...
        os.Exit(1)
    }
}
```

`run()` 函数负责所有初始化工作：

1. 解析命令行参数
2. 创建 MQTT 客户端并连接
3. 发布 "online" 状态
4. 连接各个 hostapd socket
5. 创建 Daemon 并运行

值得注意的是 `findUnixSockets()` 函数，它会自动扫描 `/var/run/hostapd/` 目录下的所有 socket 文件，排除名为 `global` 的控制 socket。这意味着如果路由器有多个 radio（2.4G + 5G），wifi-presence 会自动检测并监听所有 radio。

### Unix Socket 通信：`internal/hostapd/conn.go` 与 `ctrl.go`

hostapd 使用 `unixgram`（数据报模式的 Unix Socket）进行通信。wifi-presence 需要创建一个本地 socket 作为"回信地址"：

```go
func newUnixSocketConn(localPath, remotePath string) (*conn, error) {
    laddr, _ := net.ResolveUnixAddr("unixgram", localPath)
    raddr, _ := net.ResolveUnixAddr("unixgram", remotePath)
    c, _ := net.DialUnix("unixgram", laddr, raddr)
    return &conn{localSock: laddr.String(), UnixConn: *c}, nil
}
```

`ctrl` 结构体封装了所有与 hostapd 的命令交互。`cmd()` 方法是线程安全的：

```go
func (c *ctrl) cmd(cmd string, resp func(p []byte) error) error {
    c.mu.Lock()
    defer c.mu.Unlock()
    // 写入命令
    c.conn.Write([]byte(cmd))
    // 读取响应
    n, _ := c.conn.Read(c.buf)
    // 交给回调处理
    return resp(c.buf[:n])
}
```

`attach()` 方法是最核心的部分。发送 `ATTACH` 命令后，socket 进入事件接收模式，此时不能再发送其他命令（否则响应和事件会混在一起）。为此，`Client.Attach()` 会创建一个**独立的 socket 连接**专门用于事件监听：

```go
func (c *Client) Attach(ctx context.Context, events func(Event) error) error {
    // 创建独立的socket，避免与主socket冲突
    conn, _ := newUnixSocketConn(lpath, c.ctrlSock)
    defer conn.Close()

    ctrl, _ := newCtrl(conn, time.Second, time.Second)
    return ctrl.attach(ctx, events)
}
```

这是一个很好的设计：主 socket 保持可用（可以查询状态和设备列表），而事件监听使用独立的 socket。

### 事件解析：`internal/hostapd/event.go`

事件解析器处理 hostapd 推送的原始消息：

```go
func parseEvent(msg string) (Event, error) {
    // 去除优先级前缀，如 "<3>"
    if msg[0] == '<' && len(msg) >= 3 && msg[2] == '>' {
        msg = msg[3:]
    }

    switch {
    case strings.HasPrefix(msg, "AP-STA-CONNECTED"):
        mac := strings.TrimSpace(strings.TrimPrefix(msg, eventAPStaConnected))
        if len(mac) > macLength {
            mac = mac[:macLength]  // 去除尾部额外数据
        }
        return EventStationConnect{MAC: mac}, nil

    case strings.HasPrefix(msg, "AP-STA-DISCONNECTED"):
        mac := strings.TrimSpace(strings.TrimPrefix(msg, eventAPStaDisconnected))
        return EventStationDisconnect{MAC: mac}, nil

    case msg == "CTRL-EVENT-TERMINATING":
        return EventTerminating(raw), nil

    default:
        return EventUnrecognized(raw), nil
    }
}
```

注意 `AP-STA-CONNECTED` 消息在新版 hostapd 中可能携带额外数据（如 `auth_alg=open`），代码通过截取 MAC 长度来处理这种情况。这是 v0.3.0 修复的一个 bug。

### 核心守护进程：`internal/presence/daemon.go`

Daemon 使用 Option 模式进行配置，这是 Go 中常见的设计模式：

```go
d, _ := presence.NewDaemon(
    presence.WithAPName("my-router"),
    presence.WithHassOpt(mqtt),
    presence.WithHostAPD(hostapdClient1),
    presence.WithHostAPD(hostapdClient2),  // 支持多个radio
    presence.WithDebounce(10 * time.Second),
    presence.WithHASSAutodiscovery(true),
)
```

`Run()` 方法使用 `errgroup` 并发运行多个 goroutine：

```go
func (d *Daemon) Run(ctx context.Context) error {
    eg, ctx := errgroup.WithContext(ctx)

    // 监控MQTT连接
    eg.Go(func() error { ... })

    // 订阅配置更新
    eg.Go(func() error {
        return d.hass.SubscribeConfig(ctx, func(retained bool, cfg hass.Configuration) error {
            return d.onConfigChange(ctx, retained, cfg)
        })
    })

    // 每个hostapd一个goroutine监听事件
    for _, hap := range d.haps {
        hap := hap
        eg.Go(func() error {
            return hap.client.Attach(ctx, func(event hostapd.Event) error {
                return d.onHostapdEvent(ctx, hap, event, errs)
            })
        })
    }

    return eg.Wait()
}
```

`errgroup` 的好处是：任何一个 goroutine 返回错误，所有其他 goroutine 都会通过 context 取消被通知退出。这保证了程序在遇到任何错误时能够优雅退出。

### 事件处理逻辑

连接事件的处理：

```go
case hostapd.EventStationConnect:
    // 1. 检查是否为被追踪设备
    sta, ok := d.stations[mac]
    if !ok { return nil }

    // 2. 判断是否需要更新（避免重复发布）
    shouldUpdate = !sta.connected || sta.bssid != hap.status.BSSID

    // 3. 取消可能存在的断开防抖
    if d.db.cancel(mac) {
        d.logger.Printf("cancelled disconnect event for %s", mac)
    }

    // 4. 发布"在家"状态和属性
    d.hass.StationHome(ctx, mac.String())
    d.hass.StationAttributes(ctx, mac.String(), attrs)
```

断开事件的处理（使用防抖）：

```go
case hostapd.EventStationDisconnect:
    // 1. 检查是否为被追踪设备
    sta, ok := d.stations[mac]
    if !ok { return nil }

    // 2. 智能判断：如果设备已连接到其他BSSID，忽略此事件
    if sta.connected && sta.bssid != hap.status.BSSID {
        d.logger.Printf("ignoring latent disconnect for %s", mac)
        return nil
    }

    // 3. 通过防抖器延迟发布
    d.db.enqueue(mac, func() {
        d.hass.StationNotHome(ctx, mac.String())
        d.hass.StationAttributes(ctx, mac.String(), attrs)
    })
```

### 防抖器：`internal/presence/debounce.go`

防抖器的实现简洁而高效：

```go
type debouncer struct {
    debounce time.Duration
    mu       sync.Mutex
    queue    map[MAC]*time.Timer
}

func (c *debouncer) enqueue(mac MAC, cb func()) bool {
    c.mu.Lock()
    defer c.mu.Unlock()

    if _, ok := c.queue[mac]; ok {
        return false  // 已有回调在等待，不重复入队
    }

    c.queue[mac] = time.AfterFunc(c.debounce, func() {
        c.mu.Lock()
        delete(c.queue, mac)
        c.mu.Unlock()
        cb()
    })
    return true
}

func (c *debouncer) cancel(mac MAC) bool {
    c.mu.Lock()
    defer c.mu.Unlock()
    if t, ok := c.queue[mac]; ok {
        cancelled := t.Stop()
        delete(c.queue, mac)
        return cancelled
    }
    return false
}
```

每个 MAC 地址在队列中最多只有一个待执行的回调。`time.AfterFunc` 是 Go 标准库提供的延迟执行机制，在超时后会在新的 goroutine 中执行回调。

### MQTT 客户端：`internal/hass/mqtt.go`

MQTT 连接的配置中有一个重要细节——遗嘱消息（Will）：

```go
o.SetWill(topics.Will(), StatusOffline, qosAtLeastOnce, true)
```

这保证了当 wifi-presence 异常退出（如断电、崩溃）时，MQTT Broker 会自动发布 "offline" 状态。Home Assistant 收到后就知道该设备追踪器不可用了。

另一个设计选择是禁用自动重连：

```go
o.SetConnectRetry(false)
o.SetAutoReconnect(false)
```

作者选择在 MQTT 断开时直接终止程序，而不是尝试重连。这是因为 wifi-presence 运行在 OpenWrt 上，可以依赖 init 系统（如 procd）来重启服务，比在应用层实现重连逻辑更可靠。

### 厂商识别：`internal/hass/vendors.go`

`VendorByMAC()` 函数通过 MAC 地址的前三字节（OUI，Organizationally Unique Identifier）识别设备厂商：

```go
func VendorByMAC(mac string) string {
    h, _ := hex.DecodeString(strings.Replace(mac, ":", "", 5))
    return vendorMACs[[3]byte{h[0], h[1], h[2]}]
}
```

目前内置了 Apple、Google、Samsung 三个厂商的 OUI 数据库。这让 Home Assistant 中可以显示设备的制造商信息，增加可读性。

## 总结

wifi-presence 是一个设计精良的小型项目，有以下值得学习的地方：

1. **事件驱动而非轮询**：直接对接 hostapd 控制接口，零延迟感知设备状态变化
2. **防抖设计**：用简洁的定时器队列解决了 WiFi 信号波动的问题
3. **多AP智能处理**：通过 BSSID 追踪，正确处理设备漫游场景
4. **优雅的错误处理**：支持 hostapd 精简版降级运行、MQTT 连接丢失检测、hostapd 重启处理
5. **Go 工程实践**：Option 模式、errgroup 并发、context 取消传播、独立 socket 避免竞争

对于已有 OpenWrt 路由器和 MQTT Broker 的用户，wifi-presence 是一个几乎零配置的在离家检测方案。相比 Home Assistant 的 Luci 集成（轮询 ARP 表），wifi-presence 在响应速度和准确性上都有明显优势。
