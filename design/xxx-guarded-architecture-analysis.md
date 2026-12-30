# XXX Guarded Desktop 架构分析

## 1. 结论

`xxx-guarded` 是一个带强制代理出口和断网保护的容器化桌面环境，核心目标是：

- 桌面容器不能绕过受控链路直接访问公网；
- 所有公网流量必须经过 TUN、Relay 和固定 HTTP 代理；
- TUN 或代理异常时默认断网，避免网络泄漏；
- 桌面 UI 只监听宿主机回环地址；
- 可选通过 `hostrun` 从容器调用宿主机命令。

它不是直接把容器加入飞连 VPN，而是通过飞连提供的 HTTP 代理访问外网。

## 2. 总体架构

```text
                              宿主机
  +----------------------------------------------------------------+
  |                                                                |
  |  浏览器 http://127.0.0.1:${DESKTOP_PORT}                      |
  |                  |                                             |
  |                  v                                             |
  |        Docker 端口映射到 relay:172.29.161.2:3000              |
  |                  |                                             |
  |                  v                                             |
  |              relay 容器                                       |
  |        172.29.161.2 / 172.29.162.2                            |
  |                  |                                             |
  |                  | HTTP Proxy: ${PROXY_HOST}:${PROXY_PORT}      |
  |                  v                                             |
  |           飞连代理 / 公司网络 / 公网                           |
  +----------------------------------------------------------------+
                           ^
                           | SOCKS5 172.29.162.2:28780
                           |
  +------------------------+---------------------------------------+
  | 共享网络命名空间：net / tun / desktop                          |
  |                                                                |
  |  desktop：桌面、终端、Claude Code                              |
  |       |                                                        |
  |       v                                                        |
  |  tun0：172.31.246.1/30                                         |
  |       |                                                        |
  |       v                                                        |
  |  sing-box TUN                                                  |
  |       |                                                        |
  |       +---------------- SOCKS5 ------------------> relay        |
  |                                                                |
  |  net：nftables 防火墙、无默认路由                               |
  +----------------------------------------------------------------+
```

核心公网数据路径：

```text
Desktop 应用
  -> tun0
  -> sing-box TUN
  -> Relay SOCKS5/Mixed 入站
  -> 固定 HTTP Proxy
  -> 飞连网络
  -> 公网
```

## 3. 容器职责

| 容器 | 网络 | 主要职责 |
| --- | --- | --- |
| `relay` | `172.29.161.0/28`、`172.29.162.0/28` | 代理转发、桌面 UI 转发、出口防火墙 |
| `net` | 仅 `172.29.162.0/28` | 网络命名空间、防火墙、断网保护 |
| `tun` | 与 `net` 共享网络命名空间 | 创建 `tun0`，接管公网路由 |
| `desktop` | 与 `net` 共享网络命名空间 | 图形桌面、终端、Claude Code、开发环境 |

Compose 中的关键配置是：

```yaml
tun:
  network_mode: service:net

desktop:
  network_mode: service:net
```

因此 `desktop`、`tun`、`net` 实际共享一个网络命名空间，`net` 中的 nftables 规则会约束桌面和 TUN 进程的网络出口。

## 4. 网络分层

### 4.1 Relay 外部网络

网络：`172.29.161.0/28`

作用：

- 为 Relay 提供 Docker 默认出口；
- 接收宿主机发布的桌面 UI 请求；
- 仅允许 Relay 访问固定代理地址和端口。

Relay 的默认路由在该网络上，但 `relay.nft.in` 将其外连限制为：

- `${PROXY_HOST}:${PROXY_PORT}`；
- 桌面 UI `172.29.162.3:3000`；
- 已建立连接的返回流量；
- 本地回环。

### 4.2 Guarded 内部网络

网络：`172.29.162.0/28`

该网络配置为 Docker `internal: true`，不提供普通外部出口，只用于：

- Relay 与 Net/TUN/Desktop 之间的内部通信；
- Relay 接收 `172.29.162.2:28780` 的 SOCKS5/Mixed 流量；
- Relay 将 UI 请求转发至 `172.29.162.3:3000`。

### 4.3 TUN 网络

TUN 地址：`172.31.246.1/30`

桌面容器没有传统的公网默认路由，公网目的地址通过 sing-box 的 TUN 路由转发：

```text
1.1.1.1 via 172.31.246.2 dev tun0
```

## 5. Relay 工作方式

Relay 配置包含两个入站：

```text
172.29.162.2:28780
```

用于接收 Desktop 通过 SOCKS5/Mixed 协议发来的网络流量。

```text
172.29.161.2:3000
```

用于接收宿主机的桌面 UI 请求，并通过内部网络转发至：

```text
172.29.162.3:3000
```

Relay 的最终出口是固定 HTTP 代理：

```text
${PROXY_HOST}:${PROXY_PORT}
```

对于 HTTPS 访问，HTTP Proxy 通常通过 CONNECT 建立隧道；对于 HTTP 访问，代理可能根据公司策略返回 `403 Forbidden`。这表示连接已经建立，不等同于网络不通。

## 6. TUN、路由和 DNS

sing-box 负责：

- 创建 `tun0`；
- 接管默认公网路由；
- 将流量送至 Relay 的 SOCKS5 入站；
- 劫持 DNS 请求；
- 通过代理访问 DoH DNS；
- 禁止 UDP 直接外发；
- 排除内部 Relay 网段，避免代理回环。

DNS 路径为：

```text
Desktop DNS
  -> sing-box DNS hijack
  -> DoH DNS
  -> SOCKS5 Relay
  -> 固定 HTTP Proxy
```

当前设计关闭 IPv6 默认出口，并且 DNS、TCP、UDP 都不能绕过 TUN 和防火墙直接外发。

## 7. Kill Switch 断网保护

断网保护由两层机制共同完成。

### 7.1 路由层

`net` 容器没有普通 IPv4/IPv6 默认路由，公网只能通过 `tun0` 访问。

### 7.2 防火墙层

`net` 和 `relay` 都配置 nftables 默认拒绝：

```text
egress policy drop
```

`net` 仅允许：

- 从 `tun0` 出口；
- 访问 Relay 的 `28780` 端口；
- UI 返回流量；
- 本地回环。

`relay` 仅允许访问固定 HTTP 代理和内部桌面 UI。

当 TUN 停止时：

1. `tun0` 消失；
2. 公网默认路由不存在；
3. nftables 仍保持 `policy drop`；
4. 公网 TCP、UDP、DNS、IPv4、IPv6 均应失败；
5. 本地桌面 UI 仍可以访问。

这是一种 fail-closed 设计，即网络保护失效时默认断网，而不是回退到普通 Docker 网络。

## 8. 桌面 UI 访问路径

```text
浏览器
  -> 127.0.0.1:${DESKTOP_PORT}
  -> Docker 端口映射
  -> relay:172.29.161.2:3000
  -> relay local-ui
  -> desktop:172.29.162.3:3000
```

端口只绑定到宿主机 `127.0.0.1`，默认不对局域网开放。

## 9. 启动和验收流程

`bash manage.sh up` 的主要流程：

1. 读取并校验 `.env`；
2. 校验代理地址、端口和数据卷名称；
3. 检查 Docker 引擎架构和镜像；
4. 使用隔离容器校验 Relay 配置模板；
5. 创建或复用受控数据卷；
6. 启动 Relay 和 Net；
7. 等待 Relay、Net 健康检查通过；
8. 启动 TUN；
9. TUN 健康后启动 Desktop；
10. 轮询本地桌面 UI，确认入口可访问。

`bash manage.sh check` 主要检查：

- Guarded 网络是否为 Docker internal 网络；
- Net 是否只有一个网络接口；
- Desktop 是否与 Net 共享网络命名空间；
- Net 是否没有普通默认路由；
- `tun0` 是否存在并成为公网路由设备；
- 两层 nftables 是否是 `policy drop`；
- 公网出口是否可验证；
- 可选的 `EXPECTED_EXIT_IP` 是否匹配。

## 10. 数据和宿主机访问

主要挂载关系：

| 宿主机或 Docker Volume | 容器路径 | 作用 |
| --- | --- | --- |
| `xxx_guarded_profile` | `/config` | 桌面配置和持久化数据 |
| scratch volume | `/workspace/Desktop` | 桌面文件 |
| scratch volume | `/workspace/Downloads` | 下载文件 |
| `CODE_DIR` | `/workspace/code` | 项目代码 |
| `scratch-skills` | `/skills` | Skill 文件 |

当前如果配置了较大的 `CODE_DIR`，容器内程序就可以读写该宿主机目录。建议生产环境将其限制为具体项目目录。

## 11. Hostrun 机制

`hostrun` 是可选的宿主机命令执行通道：

```text
Desktop / Claude Code
  -> hostrun
  -> SSH / docker exec bridge
  -> 宿主机用户权限下执行命令
```

它可以复用宿主机的 Git、工具链、Keychain 和本地开发环境，但同时扩大了容器内程序的权限边界。启用后，容器内被执行的程序可能间接执行宿主机用户权限下的命令，因此应按高信任功能管理。

## 12. 历史故障根因

之前的故障表现为：

```text
dial tcp ${PROXY_HOST}:${PROXY_PORT}: i/o timeout
```

实际根因是 Docker 网段冲突，而不是飞连代理或 `/etc/hosts` 配置问题。

原 Casdoor Docker 网络为：

```text
172.23.0.0/16
```

而代理地址位于该网段内，Docker 将代理地址判断为本地 Docker 网络地址，导致 Relay 流量没有正确走向宿主机 VPN/代理路径。

处理方式是将 Casdoor 网络迁移到不冲突的网段，例如：

```text
172.30.0.0/16
```

迁移后，Relay 到固定代理端口恢复连通，`manage.sh check` 通过。

## 13. 当前方案优点

- 公网出口单一且可验证；
- Desktop 无普通公网默认路由；
- TUN 故障时默认断网；
- Relay 只允许访问固定代理地址和端口；
- UI 默认只绑定宿主机回环地址；
- Desktop、TUN、网络防火墙职责分离；
- 启动流程和验收逻辑自动化；
- 已提供 Kill Switch 自动化测试脚本；
- 数据卷、下载目录、代码目录可分离管理。

## 14. 风险和改进清单

### 高优先级

1. 在 `manage.sh` 中增加 Docker 网段冲突检查，自动判断 `PROXY_HOST` 是否落入现有 Docker 网络。
2. Relay 健康检查增加真实代理连通性测试，而不只检查本地端口和 nftables 规则。
3. 将 Kill Switch 测试纳入安装验收或 CI。
4. 将 `CODE_DIR` 从整个用户工作目录缩小到最小必要项目目录。
5. 非必要时关闭 `hostrun` 和宿主机 Keychain 访问。

### 中优先级

6. Relay、Net、TUN 镜像使用 digest 固定版本，减少 tag 漂移风险。
7. 配置 `EXPECTED_EXIT_IP`，同时验证“可以出网”和“从正确出口出网”。
8. 如果公司要求使用内部 DNS，将 Cloudflare DoH 替换为公司指定 DNS。
9. 为本地桌面 UI 增加应用层认证，不只依赖 `127.0.0.1` 绑定。
10. 为 `.env`、网络冲突和代理失败提供更细粒度的诊断信息。

## 15. 总结

`xxx-guarded` 的核心实现可以概括为：

```text
共享受控网络命名空间
+ TUN 强制路由
+ Relay 固定代理出口
+ nftables 默认拒绝
+ TUN 失效自动断网
+ Compose 健康检查
+ manage.sh 自动验收
```

该方案的关键安全假设是：Desktop 只能通过 Net/TUN/Relay 出网，且 Relay 只能访问固定代理。部署时最需要关注的是 Docker 网段不能覆盖代理地址、宿主机代码挂载范围以及 hostrun 的权限边界。
