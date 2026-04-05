# OneCloud Proxy - 玩客云翻墙方案

将玩客云（Amlogic S805）刷入 Armbian，部署 Xray VLESS+Reality 代理服务，实现从中国大陆通过美国家庭 IP 上网。

## 特点

- **VLESS + Reality 协议** — 目前抗 GFW 封锁最强的方案，无需域名和证书
- **Cloudflare Tunnel 备选** — 无需公网 IP、无需端口转发，出口仍是家庭原生 IP
- **全自动运行** — 开机自启 Xray、UPnP 自动端口映射、DDNS 自动更新、看门狗自动恢复
- **即插即用** — 在中国预配置完成，到美国插上网线即可工作
- **美国家庭 IP 出口** — 无论直连还是 Tunnel 方案，出口 IP 都是你家宽带的真实 IP

## 硬件需求

- 玩客云（OneCloud）一台 — S805 芯片，ARMv7
- 双公头 USB 数据线（USB-A to USB-A）— 刷机用
- U 盘（8GB+）— 可选，刷 eMMC 则不需要
- 网线

## 整体架构

```
中国手机/电脑 --> GFW --> 美国家庭路由器 --> 玩客云(Xray) --> 目标网站
                          (UPnP自动映射)    (VLESS+Reality)
```

---

## 第一步：刷 Armbian 系统

### 1.1 准备工具

- 电脑安装 [Amlogic USB Burning Tool](https://androidmtk.com/download-amlogic-usb-burning-tool)（晶晨刷机工具）
- 下载 Armbian 镜像（推荐 Armbian Bookworm / Debian 12，内核 5.x+）
- 下载 [balenaEtcher](https://etcher.balena.io/) 用于写入镜像

### 1.2 刷机步骤

1. 拆开玩客云外壳，找到主板上的**短接点**
2. 用镊子/导线短接触点，同时用双公头 USB 线连接玩客云和电脑
3. Amlogic USB Burning Tool 识别设备后，刷入底包
4. 将 Armbian 镜像用 balenaEtcher 写入 eMMC
5. 断开 USB，接上网线和电源，等待约 2 分钟启动

> 搜索关键词 `玩客云 刷 Armbian 教程` 可找到大量图文/视频教程。

### 1.3 首次登录

```bash
# 在路由器后台找到玩客云的 IP 地址，然后 SSH 登录
ssh root@192.168.x.x
# 默认密码：1234，首次登录会要求修改
```

---

## 第二步：一键部署（推荐）

将本项目克隆到玩客云后，运行安装脚本即可自动完成所有配置：

```bash
apt install -y git
git clone https://github.com/你的用户名/onecloud-proxy.git
cd onecloud-proxy
chmod +x setup.sh
./setup.sh
```

脚本会自动完成：
- 安装 Xray
- 生成 UUID 和 Reality 密钥
- 写入配置文件
- 配置开机自启和看门狗
- 安装 UPnP 自动端口映射
- 可选：配置 Cloudflare DDNS

---

## 第三步：手动部署

如果你更喜欢手动操作，按以下步骤进行：

### 3.1 安装依赖

```bash
apt update && apt install -y curl wget cron miniupnpc
```

### 3.2 安装 Xray

```bash
bash <(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)
```

### 3.3 生成密钥

```bash
# 生成 UUID
xray uuid
# 输出示例：a1b2c3d4-5678-9abc-def0-123456789abc

# 生成 Reality 密钥对
xray x25519
# 记下 PrivateKey 和 PublicKey
```

### 3.4 写入配置

将 [config/xray-config.json](config/xray-config.json) 复制到 `/usr/local/etc/xray/config.json`，替换其中的 UUID 和 PrivateKey。

```bash
cp config/xray-config.json /usr/local/etc/xray/config.json
# 编辑并替换 YOUR_UUID 和 YOUR_PRIVATE_KEY
nano /usr/local/etc/xray/config.json
```

### 3.5 启动服务

```bash
xray run -test -config /usr/local/etc/xray/config.json  # 验证配置
systemctl enable xray
systemctl restart xray
```

### 3.6 配置自动重启

```bash
cp config/restart.conf /etc/systemd/system/xray.service.d/restart.conf
systemctl daemon-reload
```

### 3.7 安装看门狗

```bash
cp scripts/xray-watchdog.sh /usr/local/bin/
chmod +x /usr/local/bin/xray-watchdog.sh
(crontab -l 2>/dev/null; echo "* * * * * /usr/local/bin/xray-watchdog.sh") | crontab -
```

### 3.8 配置 UPnP

```bash
cp scripts/upnp-map.sh /usr/local/bin/
chmod +x /usr/local/bin/upnp-map.sh
cp config/upnp-map.service /etc/systemd/system/
cp config/upnp-map.timer /etc/systemd/system/
systemctl daemon-reload
systemctl enable upnp-map.service upnp-map.timer
```

### 3.9 配置 DDNS（可选）

如果你有 Cloudflare 域名：

```bash
cp scripts/ddns-update.sh /usr/local/bin/
chmod +x /usr/local/bin/ddns-update.sh
# 编辑填入你的 Cloudflare Zone ID、Record ID、API Token
nano /usr/local/bin/ddns-update.sh
(crontab -l 2>/dev/null; echo "*/5 * * * * /usr/local/bin/ddns-update.sh") | crontab -
```

---

## 第四步：客户端配置

### 分享链接格式

```
vless://YOUR_UUID@你的域名或IP:8443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.microsoft.com&fp=chrome&pbk=YOUR_PUBLIC_KEY&sid=abcd1234&type=tcp#OneCloud-US
```

### 推荐客户端

| 平台 | 客户端 |
|------|--------|
| Android | [v2rayNG](https://github.com/2dust/v2rayNG) |
| iOS | Shadowrocket（App Store 美区） |
| Windows | [v2rayN](https://github.com/2dust/v2rayN) |
| Mac | [Nekoray](https://github.com/MatsuriDayo/nekoray) / V2rayU |

### 客户端参数

| 参数 | 值 |
|------|-----|
| 协议 | VLESS |
| 地址 | 你的域名或公网 IP |
| 端口 | 8443 |
| UUID | 安装时生成的 UUID |
| 流控 | xtls-rprx-vision |
| 传输 | tcp |
| 安全 | reality |
| SNI | www.microsoft.com |
| Public Key | 安装时生成的公钥 |
| Short ID | abcd1234 |

---

## 到美国后的操作

### 如果配置了 UPnP（推荐）

**插电 + 插网线，完事。** 不需要任何额外操作。

### 如果路由器不支持 UPnP

需要手动设置端口转发：

1. 浏览器打开路由器后台（一般 `192.168.1.1`）
2. 找到 **Port Forwarding / 端口转发 / Virtual Server / NAT**
3. 添加规则：外部端口 `8443` → 玩客云内网 IP → 内部端口 `8443` → TCP
4. 保存

或者将玩客云设为 **DMZ 主机**（更简单但安全性稍低）。

---

## 远程维护（从中国 SSH 到玩客云）

代理连通后，可以通过代理 SSH 回玩客云进行维护：

```bash
# 通过本地 SOCKS5 代理 SSH
ssh -o ProxyCommand="nc -x 127.0.0.1:10808 %h %p" root@玩客云内网IP
```

### 故障兜底

- **Xray 崩溃** — 看门狗每分钟自动重启，systemd 也会自动重启
- **完全失联** — 请人物理重启（拔电源再插），或用智能插座远程断电重启
- **编辑配置前备份** — 使用 `xedit` 命令自动备份后再编辑

---

## 自动化清单

| 功能 | 机制 | 频率 |
|------|------|------|
| Xray 自启 | systemctl enable | 开机 |
| Xray 崩溃重启 | systemd Restart=on-failure | 实时 |
| Xray 看门狗 | crontab | 每分钟 |
| UPnP 端口映射 | systemd timer | 开机30s + 每小时 |
| DDNS 更新 | crontab | 每5分钟 |

---

## Cloudflare Tunnel 方案（无需公网 IP）

如果你的网络没有公网 IP（运营商 NAT），或者路由器不支持端口转发/UPnP，可以使用 Cloudflare Tunnel 方案。

### 工作原理

```
中国手机/电脑 --> Cloudflare --> 隧道 --> 美国家里设备(Xray) --> 美国互联网
                                                                  ↑
                                                             出口是家庭IP ✅
```

Cloudflare Tunnel 只是传输通道，Xray 从设备本地出去访问目标网站，**出口 IP 仍然是你的家庭原生 IP**。

### 与直连方案的区别

| | 直连 Reality | Cloudflare Tunnel |
|--|-------------|-------------------|
| 需要公网 IP | 是 | **否** |
| 需要端口转发 | 是（UPnP 自动） | **否** |
| 出口 IP | 家庭 IP ✅ | 家庭 IP ✅ |
| 速度 | 快（一跳） | 稍慢（多一跳） |
| 传输协议 | TCP + Reality | WebSocket + TLS |
| 抗封锁 | 强 | 强 |

### 部署 Cloudflare Tunnel

#### 1. 安装 cloudflared

```bash
# ARM64 (aarch64)
curl -L -o /usr/local/bin/cloudflared https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64
# ARMv7 (玩客云)
curl -L -o /usr/local/bin/cloudflared https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm
chmod +x /usr/local/bin/cloudflared
```

#### 2. 登录授权

```bash
cloudflared tunnel login
# 浏览器打开给出的链接，选择域名授权
```

#### 3. 创建隧道

```bash
cloudflared tunnel create my-proxy
# 记下输出的 Tunnel ID 和 credentials 文件路径
```

#### 4. 修改 Xray 配置为 WebSocket

使用 [config/xray-config-ws.json](config/xray-config-ws.json) 替换原配置：

```bash
cp /usr/local/etc/xray/config.json /usr/local/etc/xray/config.json.reality.bak
cp config/xray-config-ws.json /usr/local/etc/xray/config.json
# 编辑替换 YOUR_UUID
nano /usr/local/etc/xray/config.json
systemctl restart xray
```

#### 5. 配置 cloudflared

```bash
cat > ~/.cloudflared/config.yml << EOF
tunnel: YOUR_TUNNEL_ID
credentials-file: /root/.cloudflared/YOUR_TUNNEL_ID.json

ingress:
  - hostname: your.domain.com
    service: http://127.0.0.1:8443
  - service: http_status:404
EOF
```

#### 6. 关联域名并启动

```bash
cloudflared tunnel route dns my-proxy your.domain.com
cloudflared service install
systemctl start cloudflared
```

### Tunnel 方案客户端参数

| 参数 | 值 |
|------|-----|
| 协议 | VLESS |
| 地址 | your.domain.com |
| 端口 | **443** |
| UUID | 安装时生成的 UUID |
| 流控 | （留空） |
| 传输 | **ws** |
| 路径 | **/proxy** |
| 安全 | **tls** |
| SNI | **your.domain.com** |

### 分享链接格式

```
vless://YOUR_UUID@your.domain.com:443?encryption=none&security=tls&sni=your.domain.com&type=ws&path=%2Fproxy#My-Proxy
```

---

## 方案对比

| 方案 | 抗封锁 | 需要公网IP | 需要端口转发 | 出口 IP | 速度 |
|------|--------|-----------|-------------|---------|------|
| **VLESS+Reality（直连）** | **强** | **是** | **UPnP自动** | **家庭IP** | **快** |
| **VLESS+WS+Tunnel（备选）** | **强** | **否** | **否** | **家庭IP** | **中** |
| Shadowsocks | 差 | 是 | 是 | 家庭IP | 快 |
| VMess+WS+TLS | 中 | 是 | 是 | 家庭IP | 中 |
| WireGuard | 差(UDP) | 是 | 是 | 家庭IP | 最快 |

> **建议：** 优先使用直连 Reality 方案（速度快），如果没有公网 IP 则使用 Cloudflare Tunnel 备选方案。两种方案出口 IP 都是家庭原生 IP。

## License

MIT
