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

## 16. 开源项目与许可证

以下清单基于当前运行容器、Compose 配置、镜像 OCI 元数据和上游项目许可证整理。它区分了直接使用的开源项目、Desktop 镜像中的基础组件以及 Zeron 自研封装。

### 16.1 核心开源项目

| 项目 | 用途 | 许可证 | GitHub 仓库/官方源码 | 当前证据 |
| --- | --- | --- | --- | --- |
| [sing-box](https://github.com/SagerNet/sing-box) | TUN、SOCKS5、HTTP Proxy、DNS 和路由转发 | GPL-3.0-or-later；项目许可证还限制未经许可使用项目名称或暗示关联 | [SagerNet/sing-box](https://github.com/SagerNet/sing-box) | `tun` 进程运行 `sing-box run`；Relay、Net、TUN 镜像 OCI 元数据指向该项目 |
| nftables | 出口防火墙、默认拒绝和 Kill Switch | GPL-2.0-or-later | 官方源码：[git.netfilter.org/nftables](https://git.netfilter.org/nftables/)；无统一官方 GitHub 仓库 | `relay` 和 `net` 中加载 `nft` 规则 |
| [Docker Engine / Moby](https://github.com/moby/moby) | 容器运行、网络命名空间、卷和端口映射 | Apache-2.0 | [moby/moby](https://github.com/moby/moby) | 宿主机运行 Docker Engine |
| [Docker Compose](https://github.com/docker/compose) | 多容器编排、依赖启动和健康检查 | Apache-2.0 | [docker/compose](https://github.com/docker/compose) | 使用 `compose.yaml` 和 `docker compose` |
| [BusyBox](https://busybox.net/) | Relay、Net、TUN 镜像中的基础命令环境 | GPL-2.0-only | [mirror/busybox](https://github.com/mirror/busybox)（GitHub 镜像） | 运行时可见 BusyBox 及其 `ip`、`nc` 等工具 |
| [Selkies](https://github.com/selkies-project/selkies) | 浏览器远程桌面、视频编码和桌面 Web UI | MPL-2.0 | [selkies-project/selkies](https://github.com/selkies-project/selkies) | Desktop 进程运行 `selkies`，Compose 使用多个 `SELKIES_*` 参数 |
| [s6-overlay](https://github.com/just-containers/s6-overlay) | Desktop 容器初始化和服务进程管理 | ISC | [just-containers/s6-overlay](https://github.com/just-containers/s6-overlay) | Desktop 进程包含 `s6-svscan`、`s6-supervise` |

`sing-box` 是当前方案最核心的代理组件。它同时承担 TUN 入站、SOCKS5 出站、HTTP 代理转发和 DNS 路由功能。

### 16.2 Desktop 镜像中的开源基础组件

| 项目 | 用途 | 许可证说明 | GitHub 仓库/官方源码 |
| --- | --- | --- | --- |
| [LinuxServer.io Webtop](https://github.com/linuxserver/docker-webtop) | Linux 图形桌面基础镜像 | 上游仓库许可证为 GPL-3.0；当前内部 Desktop 镜像 OCI 元数据声明为 `PolyForm-Noncommercial-1.0.0`，应按当前镜像许可证执行 | [linuxserver/docker-webtop](https://github.com/linuxserver/docker-webtop) |
| [Xfce](https://www.xfce.org/) | Linux 桌面环境 | 组件混合使用 GPL/LGPL，需按具体组件核验 | [xfce-mirror/xfce4-session](https://github.com/xfce-mirror/xfce4-session)（GitHub 镜像；Xfce 官方代码在 GitLab） |
| [X.Org / Xvfb](https://www.x.org/) | 虚拟显示器 | 以 X.Org 具体组件许可证为准，常见为 MIT/X11 风格许可证 | [xorg/xserver](https://gitlab.freedesktop.org/xorg/xserver)（官方 GitLab；无统一官方 GitHub 仓库） |
| [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) | 音频服务 | LGPL-2.1-or-later | [pulseaudio/pulseaudio](https://github.com/pulseaudio/pulseaudio) |
| [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/) | 桌面进程间通信 | 通常为 AFL-2.1 或 GPL-2.0-or-later，按发行版包文件核验 | [dbus/dbus](https://gitlab.freedesktop.org/dbus/dbus)（官方 GitLab；无统一官方 GitHub 仓库） |
| [Python](https://www.python.org/) | `hostrun-bridge.py` 和容器内辅助脚本运行时 | PSF-2.0 | [python/cpython](https://github.com/python/cpython) |
| [OpenSSH](https://www.openssh.com/) | `hostrun` 的 SSH 通道 | BSD 风格许可证及 OpenSSH 组件许可证 | [openssh/openssh-portable](https://github.com/openssh/openssh-portable) |
| [tmux](https://github.com/tmux/tmux) | 宿主机后台任务保持、查看和恢复 | ISC | [tmux/tmux](https://github.com/tmux/tmux) |
| [curl](https://curl.se/) | 公网出口检查和本地 UI 检查 | curl License，MIT 风格许可证 | [curl/curl](https://github.com/curl/curl) |

### 16.3 非开源或内部封装部分

下列内容不能直接视为上游开源项目：

- `xxx-guarded-relay`、`xxx-guarded-net`、`xxx-guarded-tun` 和 `xxx-desktop` 镜像本身是内部构建产物；
- `compose.yaml`、`manage.sh`、nftables 模板和 Kill Switch 测试脚本是内部部署代码；
- `hostrun` 和 `hostrun-bridge.py` 是内部宿主机调用封装；
- 飞连代理属于公司或商业网络服务；
- Claude Code 不是开源项目；
- Harbor 镜像仓库是内部基础设施；
- Docker Desktop 发行版包含商业组件，不能简单等同于 Docker Engine 和 Compose 的 Apache-2.0 许可证。

### 16.4 许可证合规注意事项

1. 不能因为底层使用开源项目，就将整个 `xxx-guarded` 声明为开源软件。
2. `sing-box` 和 BusyBox 涉及 GPL 义务；如果对其进行修改并分发对应二进制，应保留许可证并评估源码提供义务。
3. Selkies 使用 MPL-2.0，若修改了 Selkies 的受许可文件并进行分发，应按照 MPL 要求提供相应修改内容。
4. 当前 Desktop 镜像元数据声明 `PolyForm-Noncommercial-1.0.0`，商业交付前必须确认该镜像及其修改版本的使用范围。
5. Webtop、Xfce、X.Org、D-Bus 等组件可能是多许可证组合，不能只看项目名称判断整个镜像的许可证。
6. 发布版本应固定镜像 digest，并保存对应版本的 SBOM、许可证文件和 NOTICE 文件。
7. 许可证最终应以实际构建产物中的包版本、镜像层和许可证文件为准，而不是只以当前文档中的上游项目链接为准。

### 16.5 建议的发布检查

```text
锁定镜像 digest
  -> 生成容器 SBOM
  -> 导出所有依赖许可证和 NOTICE
  -> 标记 GPL/MPL/PolyForm 组件
  -> 核对内部修改和源码提供义务
  -> 进行商业发布审批
```

当前文档清单覆盖主要直接依赖，不等同于完整的传递依赖清单。正式发布前应对四个镜像分别生成 SBOM，并以 SBOM 结果补齐 OpenSSL、zlib、libssh2、nghttp2 等间接依赖的许可证信息。

## 17. 依赖分级与许可证风险分级

依赖等级描述对系统运行的影响，许可证风险等级描述商业交付时的合规优先级。两者不是同一个维度：一个项目可能是间接依赖，但许可证风险仍然较高。

### 17.1 核心直接依赖

这些项目直接参与系统启动、网络出口、桌面访问或安全隔离，替换或升级时需要回归验证。

| 依赖 | 直接作用 | 运行影响 | 许可证关注点 |
| --- | --- | --- | --- |
| `sing-box` | TUN、代理、DNS、路由 | 最高；异常会导致公网不可用或路由泄漏风险 | GPL-3.0-or-later；包含项目名称和关联声明限制 |
| `nftables` | Relay/Net 出口防火墙和 Kill Switch | 最高；规则错误会导致断网或安全边界失效 | GPL-2.0-or-later；修改或分发时保留许可证和源码义务 |
| Docker Engine / Moby | 容器、网络命名空间、卷、端口映射 | 最高；决定整个运行环境是否可用 | Apache-2.0 |
| Docker Compose | 服务编排、依赖顺序、健康检查 | 高；影响启动和验收流程 | Apache-2.0 |
| Selkies | 浏览器桌面、视频和交互通道 | 高；异常会导致桌面 UI 不可用 | MPL-2.0；修改受许可文件时需要履行文件级披露义务 |
| BusyBox | Relay/Net/TUN 基础命令和启动脚本 | 高；影响健康检查和网络初始化 | GPL-2.0-only；发布镜像时需要保留对应许可证和源码信息 |
| s6-overlay | Desktop 容器初始化和服务守护 | 中高；影响 Desktop 进程生命周期 | ISC，风险较低但仍需保留版权声明 |

### 17.2 间接或基础依赖

这些项目主要由 Desktop 基础镜像、操作系统发行版或辅助工具链带入，不一定由 `compose.yaml` 直接声明，但会出现在最终镜像或运行环境中。

| 依赖 | 来源/作用 | 依赖级别 | 处理建议 |
| --- | --- | --- | --- |
| Linux kernel 网络能力 | Network Namespace、TUN/TAP、veth、路由和 nftables 内核支持 | 基础平台 | 固定 Docker Desktop/VM 版本并记录宿主环境 |
| LinuxServer.io Webtop | Desktop 镜像基础环境 | 高间接依赖 | 记录具体镜像 digest；核对上游 GPL-3.0 与当前内部镜像许可证差异 |
| Xfce | 图形桌面环境 | 中间接依赖 | 以发行版包清单拆分 GPL/LGPL 组件 |
| X.Org / Xvfb | 虚拟显示器 | 中间接依赖 | 记录具体 X.Org 包和许可证文件 |
| PulseAudio | 音频服务 | 低至中间接依赖 | 记录 LGPL 许可证和依赖版本 |
| D-Bus | Desktop 进程间通信 | 中间接依赖 | 以发行版包的版权文件为准，避免按项目名统一归类 |
| Python | `hostrun` 辅助脚本运行时 | 中间接依赖 | 记录 Python 版本及 PSF-2.0 许可证 |
| OpenSSH | `hostrun` 宿主机调用通道 | 可选依赖 | 未启用 hostrun 时可从最小镜像中移除或隔离 |
| tmux | 宿主机后台任务保持 | 可选依赖 | 仅 hostrun 后台任务需要 |
| curl / netcat | 健康检查和验收脚本 | 辅助依赖 | 可替换，但替换后需回归检查脚本行为 |
| OpenSSL、zlib、libssh2、nghttp2 等 | curl、Python、网络库的传递依赖 | 传递依赖 | 通过 SBOM 获取具体版本和许可证，不手工猜测 |

### 17.3 许可证风险分级

这里的风险等级是发布前的处理优先级，不是对许可证义务的最终法律解释。

#### 高风险：商业发布前必须完成审查

| 项目/组件 | 风险原因 | 必须动作 |
| --- | --- | --- |
| 当前内部 Desktop 镜像 | OCI 元数据声明 `PolyForm-Noncommercial-1.0.0` | 确认商业使用、内部部署、客户交付和再分发是否被允许；必要时取得授权或替换基础镜像 |
| `sing-box` | GPL-3.0-or-later，且项目许可证包含名称/关联限制 | 固定版本；保留许可证；确认是否修改；分发修改版本时准备对应源码和声明 |
| BusyBox | GPL-2.0-only | 保留 BusyBox 许可证和源码获取方式；核对是否包含修改版或静态链接产物 |
| Webtop 及其中 GPL 组件 | Desktop 基础镜像包含 GPL 组件，内部镜像许可证与上游许可证可能不同 | 生成镜像 SBOM，逐层确认实际许可证和内部修改范围 |

#### 中风险：需要保留声明并核对修改范围

| 项目/组件 | 风险原因 | 必须动作 |
| --- | --- | --- |
| Selkies | MPL-2.0，修改文件的分发存在披露要求 | 保留 LICENSE/NOTICE；记录是否修改 Selkies 文件；按 MPL 要求提供修改内容 |
| Xfce、X.Org、D-Bus | 多组件、多许可证组合 | 按 Debian/Ubuntu 或实际基础镜像包清单逐包生成许可证清单 |
| nftables | GPL-2.0-or-later，属于网络安全关键组件 | 如果只使用未修改系统包，保留许可证；如果修改或重新打包，评估源码提供义务 |

#### 低风险：保留版权和许可证即可

| 项目/组件 | 许可证 | 处理方式 |
| --- | --- | --- |
| Docker Engine / Moby | Apache-2.0 | 保留许可证和 NOTICE |
| Docker Compose | Apache-2.0 | 保留许可证和 NOTICE |
| s6-overlay | ISC | 保留版权声明 |
| Python | PSF-2.0 | 保留 Python 许可证 |
| OpenSSH | BSD 风格许可证 | 保留 OpenSSH 许可证及组件声明 |
| tmux | ISC | 保留版权声明 |
| curl | curl License | 保留版权和许可证说明 |
| PulseAudio | LGPL-2.1-or-later | 保留许可证并记录动态链接/修改情况 |

### 17.4 最终发布前的分级验收

```text
第一步：锁定四个镜像 digest 和基础镜像版本
  -> 第二步：分别为 relay/net/tun/desktop 生成 SBOM
  -> 第三步：按直接依赖、基础依赖、传递依赖分类
  -> 第四步：优先审查 PolyForm、GPL、MPL 组件
  -> 第五步：收集 LICENSE、COPYING、NOTICE 和源码获取地址
  -> 第六步：确认内部修改、再分发和商业交付边界
  -> 第七步：完成法务/开源合规审批后再发布
```
