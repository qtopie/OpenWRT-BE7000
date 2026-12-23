# Xiaomi BE7000 OpenWrt 定制方案记录

> 更新时间：2026-12-23 23:07  
> 状态：**BE7000 已上线公网、端到端透明代理（Baidu 直连 / Google 代理）验收通过、通用动态 USB/Hook 架构已落地**

## 0. 实机刷机、定制内核与完整验证记录（已完成）
- **设备**：Xiaomi 路由器 BE7000（`RC06` / `xiaomi.router.rc06`，原厂出厂版本 `1.1.7`）
- **网络拓扑（已上线）**：
  - **WAN 口（`eth3`）**：`192.168.50.217/24`（网关 `192.168.50.1`，公网 IPv6 `2408:8256:3523:4841:d653:2aff:fe6a:fc7e`，`ping 223.5.5.5` ~`10.5 ms` 0% 丢包）
  - **LAN 口（`br-lan`）**：`192.168.1.1/24`（`eth0`–`eth2` + `BE7000-2G` / `BE7000-5G`）
  - **管理入口**：`ssh root@192.168.50.217` / `http://192.168.50.217`（临时密码 `passw0rd`，正式上线前建议修改）
- **首次刷入基线**：`OpenWrt SNAPSHOT r39371+132-bce80a4b28`（`qualcommbe/ipq95xx`，Linux `6.18.67` aarch64，板型 `xiaomi,be7000-nand`）
- **Git 提交记录**：
  - `OpenWRT-BE7000` (`custom-be7000` 分支)：
    - `d433705031` — `be7000: enable tc/cgroup eBPF, exfat/ntfs3, e2fsprogs, and usbutils on NAND`
    - `8510e315ec` — `package/custom/vproxyz: add OpenWrt apk packaging for vproxyz`
  - `vproxy` (`main` 分支)：
    - `fea18d7` — `feat(vproxyz): add lean eBPF+TPROXY daemon with LPM CIDR rules and 2MB size guard`
- **定制测试固件（`custom-be7000` 分支）**：
  - 内核：`Linux OpenWrt 6.18.67 #0 SMP Tue Dec 22 17:17:22 UTC 2026 aarch64`
  - 产物：`bin/targets/qualcommbe/ipq95xx/openwrt-qualcommbe-ipq95xx-xiaomi_be7000-nand-squashfs-sysupgrade.bin`（`21 MB`，SHA256 `f7dd6f31d2ffc66694558af1cdf132f31a31554f49219062767bf56e76ccd8ff`）
  - 产物：`factory.ubi`（`22 MB`，SHA256 `fc00ed7d72eee6c46f6c1292305b22bf330e326f115da0360b48eec30348c02e`）
  - 内核 eBPF 选项（全部 `=y`）：`BPF`、`BPF_SYSCALL`、`BPF_JIT`、`CGROUP_BPF`、`NET_SCH_INGRESS`、`NET_CLS_BPF`、`NET_CLS_ACT`、`NET_ACT_BPF`（不依赖 BTF/`pahole`）
  - 实时生效文件系统：`f2fs`、`exfat`、`ext4`、`vfat`、`ntfs3`
  - 预装包校验通过（12/12）：`vproxyz`、`block-mount`、`e2fsprogs`、`usbutils`、`kmod-fs-exfat`、`kmod-fs-ext4`、`kmod-fs-ntfs3`、`kmod-fs-vfat`、`kmod-nft-tproxy`、`kmod-qcom-ppe-offload`、`luci-app-be7000-nfc`、`luci-app-be7000-wifi`
- **原厂备份（请勿删除）**：
  - `~/be7000-backups/xmir-full/`（163 MB，`mtd0`–`mtd32` 全部 33 个原厂分区）
  - `~/be7000-backups/installer/192.168.31.1-1941465.tar`（69 MB，`APPSBLENV.bin` / `mtd24.ubi` / `overlay.ubi`）
- **实测空间与内存**：
  - `/overlay`：`2.2M / 20.4M`（剩余 **`17.1 MB`，11%**）
  - `/opt`：`16.4M / 57.4G`（剩余 **`54.4 GB`，0%**）
  - 可用 RAM：`~564 MiB`
- **通用 USB 动态挂载与 JFFS 风格 Hook 架构（NAND 底座零硬编码）**：
  - `/etc/config/fstab`：已移除写死的 UUID 和 `fstype`，启用 **`anon_mount '1'`**（任意 U 盘/移动硬盘自动挂载 `/mnt/sdX1`）+ **`label 'BE7000_OPT'`**（任意打该卷标的盘自动识别并挂到 `/opt`，自动适配 `ext4`/`f2fs` 等格式）
  - 通用分发器：`/etc/hotplug.d/block/20-opt-hooks`（已加入 `/etc/sysupgrade.conf`）
    - 插盘挂载后按序执行 `/opt/hooks/add.d/*`（带 `ACTION`/`DEVNAME`）
    - 拔盘卸载时按序执行 `/etc/hotplug-hooks/remove.d/*`（NAND 保留空通用目录，不预置任何 `vlink` 硬编码）并 `umount -l /opt`
  - **原则**：NAND 只提供通用底座（eBPF + `vproxyz` + 通用挂载/Hook 机制）；**`vlink` 仅作为 U 盘扩展存在于 `/opt`**（`/opt/vlink/`、`/opt/hooks/add.d/10-vlink`）
- **`vproxyz` 打包、持久化与端到端验收**：
  - 打包配方：`package/custom/vproxyz/`（`bin/packages/aarch64_cortex-a53/base/vproxyz-0.1.0-r1.apk`，**`1.7 MB`**，严格 `< 2 MiB`；UBIFS 实占 `~2.0 MB`；运行时 **`VmRSS: 5,776 kB` / `5.6 MiB`**）
  - `/etc/vproxyz/config.json`：`dev: br-lan`、`upstream_socks: 127.0.0.1:1080`、`rule_mode: allowlist`、`all_sources: true`、`match_cidr_file: /etc/vproxyz/rules/match.cidr`（11 条测试网段）
  - `/etc/init.d/vproxyz` 已持久化策略路由与 `nftables`：
    - `ip rule`: `100: from all fwmark 0x1 lookup 100`
    - `ip route table 100`: `local default dev lo scope host`
    - `table inet vproxyz` (`prerouting` / `mangle`): `iifname "br-lan" meta mark 0x00000001 meta l4proto { tcp, udp } tproxy ip to 127.0.0.1:12345 accept`
- **`vlink` 上游种子 IP 优化（参考 `../cosmos-star`）**：
  - 本机 `/etc/vlink/config.json` 与 BE7000 `/opt/vlink/config.json`（`socks: 127.0.0.1:1080`，权限 `600`）均已更新 14 个 `fallback_hosts`（8 个 IPv4 + 6 个 IPv6）
  - `104.17.149.25:443` 实测通过 L7 gRPC 健康检查（**`576ms`**，快于 IPv6 的 `581ms`）
- **真实无线端到端验收（`rpi4` `wlan0` 零代理配置 → `BE7000-2G`，`-39 dBm`）**：
  - **Baidu 直连**（`103.235.47.188`，未命中 `match.cidr`）：**`HTTP 200 (0.625s)`** ✅
  - **Google HTTP 透明代理**（`142.251.40.78` → `tc eBPF` → `TPROXY` → `vproxyz` → `vlink`）：**`HTTP 204 (0.675s)`** ✅
  - **Google HTTPS 透明代理**（`142.251.40.78`）：**`HTTP 200 (1.591s)`** ✅
  - 备注：`rpi4` 老款 Broadcom Wi-Fi 5 网卡无法关联 `BE7000-5G`（`EHT80` Wi-Fi 7），连 `BE7000-2G`（`HE20`）稳定
- **固定网口 MAC（`/etc/config/network`，规避上游 `#18`）**：
  - `eth0`: `d4:53:2a:6a:fc:7b`、`eth1`: `d4:53:2a:6a:fc:7c`、`eth2`: `d4:53:2a:6a:fc:7d`、`eth3`: `d4:53:2a:6a:fc:7e`
- **基础 Wi-Fi（地区 `CN`，独立双频，未开 MLO）**：
  - 2.4G (`phy0-ap0`): `BE7000-2G` / `be7000wifi`（`HE20`, Ch 1, 20 dBm）
  - 5G (`phy1-ap0`): `BE7000-5G` / `be7000wifi`（`EHT80`, Ch 36, 30 dBm）
- **后续可选优化**：
  1. 正式长期使用前修改 `root` 与 Wi-Fi 临时密码
  2. 按需给 `20-opt-hooks` 增加多 U 盘场景下的底层设备名过滤
  3. 排查 `vlink` 对特定 IP（如 `142.250.190.46` / `172.217.14.238`）在 5.2s 断流的问题

## 1. 仓库与上游基线
- **本地仓库**：`/home/qtopierw/workspace/projects/OpenWRT-BE7000`
- **远程 `origin`（你的 Fork）**：`qtopie/OpenWRT-BE7000`（分支 `be7000-snapshot`）
- **上游父仓库（`upstream`）**：`Quarx2k/OpenWRT-BE7000`（当前均同步在 `869d6e5db9`，2026-12-14）
- **核心基线**：OpenWrt main snapshot（`r39371+132-bce80a4b28`）+ **Linux 6.18**（目标 `qualcommbe/ipq95xx`，CPU 架构 `aarch64_cortex-a53` / **ARM64**）
- **分支策略**（待执行）：
  - `be7000-snapshot`：仅用于同步上游，不直接改代码
  - `custom-be7000`：存放定制内核配置、`.config` 变更与自定义脚本

## 2. 硬件部署架构：NAND 系统 + U 盘挂 `/opt`
- **机身 NAND（40MB 单槽位，A/B 双分区）**：只跑定制版 OpenWrt，底层引导分区（`SBL1`/`MIBIB`/`QSEE`/`DEVCFG`/`APPSBL`/`APPSBLENV`）保持 `read-only`；保留首次安装生成的 `backups/` 目录。
- **外接 USB 3.0 U 盘（`ext4`，固定按 UUID 挂载到 `/opt`）**：存放 `vproxy`、`vlink` 二进制、配置、规则集与日志。
  - 好处：不依赖小米原厂版本、启动快、支持 Reset 键、绕开 40MB 空间限制、保护 NAND 寿命、固件升级永不覆盖业务数据。
  - **实测备注**：之前测试的金士顿 DataTraveler 3.0（`0951:1666`，62 GB）确认为**U 盘本身损坏**（出现 `error -110` 超时复位与断连），非 BE7000 USB 3.0 控制器故障；更换正常 U 盘即可。
- **面向非技术用户的预装要求（定制固件内直接内置）**：
  - 全常见文件系统即插即用：`kmod-fs-ext4`、`kmod-fs-vfat`、`kmod-fs-exfat`、`kmod-fs-ntfs3`（以及 `block-mount`）
  - （按需）`e2fsprogs`（支持引导/脚本一键格式化 `ext4` 数据盘）与 `usbutils`
  - 预装/自动部署 `vproxy-router`、`vlink` 及其 `procd` 自启服务与配置，避免让用户敲命令行
- **防覆盖清单（`/etc/sysupgrade.conf`）**：
  - `/etc/init.d/vproxy`
  - `/etc/init.d/vlink`
  - `/etc/config/fstab`
- **注**：升级时需注意，若含私有包/自编译内核，应刷自编译的 `sysupgrade` 镜像，勿直接用上游 Attended Sysupgrade 覆盖定制内核。

## 3. `vproxy` 与 `vlink` 体积实测与精简方向
| 程序 | 当前参考文件 | 原始大小 | 压缩大小（`xz -6` / `gzip`） |
| --- | --- | --- | --- |
| `vproxy`（旧） | `dist/vproxy_linux_arm64` (2026-09-06) | 11 MB | `xz`: 2.84 MB |
| `vproxy`（新） | `bin/vproxy` (2026-12-12, `amd64`) | 26 MB | `xz`: 6.74 MB |
| `vlink`（新） | `dist/vlink_0.8.0_linux_arm64.tar.gz` (2026-12-06) | 16.3 MB | `gzip`: 6.0 MB（`vlink_client` `xz`: 4.83 MB） |

- **`vproxy` 膨胀主因**：
  - `google.golang.org/grpc`（71 个子包）+ `cosmos-plugin-sdk` + `hashicorp/go-plugin` + `grpc-gateway` + `protobuf`
  - `gvisor.dev/gvisor`（43 个子包）
  - `github.com/cilium/ebpf`（15 个子包）
- **精简计划**：
  - 新建路由器特供入口 **`cmd/vproxy-router`**，隔离掉 `grpc`、`cosmos-plugin-sdk`、`http`/Web 面板、`cobra`、`gvisor`（若不走用户态 TUN）。
  - 保留核心代理 + 按需保留 `eBPF`（预计约 **9–11 MB 原始 / ~2.5–3 MB XZ**；若去掉 eBPF 则约 **4–6 MB 原始 / ~1.5 MB XZ**）。
  - 不建议使用 TinyGo（对 Go 1.26、复杂网络库与高并发吞吐兼容性/性能不如标准 Go）。
- **Go 交叉编译参数**：`GOOS=linux GOARCH=arm64 CGO_ENABLED=0 -ldflags "-s -w"`。

## 4. OpenWrt 透明代理方案对比
| 方案 | 原理 | 协议支持 | 性能 / 资源 | 路由器适用性 & 注意点 |
| --- | --- | --- | --- | --- |
| **1. `nftables` + `REDIRECT` + `TPROXY`** | TCP 用 `redirect`，UDP 用 `tproxy`（策略路由 `fwmark` + `ip rule`） | TCP + UDP 全支持（含 IPv6） | **高** | OpenWrt `fw4` 事实标准，依赖 `kmod-nft-tproxy` + `kmod-nft-socket`，**无需改内核** |
| **2. `TUN` 模式（`gvisor` / `system`）** | 创建 `tun0`，策略路由导入用户态解包 | TCP + UDP + ICMP | 中~高 | 接管最彻底，但 `gvisor` 体积大、吃 CPU/内存 |
| **3. `eBPF`（`tc` / `cgroup` / `sockops`）** | 在内核网络栈早期拦截/打标/重定向 | `cgroup` 仅管本机；**LAN 转发需 `tc`** | **理论最高** | OpenWrt 默认未开 `CONFIG_NET_CLS_BPF` 等，必须自编译内核；需处理与 PPE 硬件卸载的共存 |
| **4. 混合方案（`nftables` TPROXY + `eBPF` 分流）** | `tc BPF` / `nftables set` 做高速白名单分流，实际重定向走 `TPROXY`/`REDIRECT` | TCP + UDP 全支持（本机 + LAN） | **高 + 稳** | 直连流量走 PPE 硬件加速跑满 2.5G，代理流量精确进 `vproxy` |

### `vproxy` 现有 eBPF Hook 提醒
- `proxy/ebpf/bpf/redirect.c`：`SEC("sockops")`、`SEC("cgroup/connect4|6")`、`SEC("cgroup/sendmsg4|6")` → **仅作用于路由器本机流量，拦不住 LAN 转发流量**。
- `proxy/ebpf/bpf/tc_redirect.c`：`SEC("classifier")`（`mac_whitelist` / `ip_whitelist`）→ **可作用于转发流量，但需内核开启 `CONFIG_NET_CLS_BPF`**。

## 5. OpenWrt 内核 eBPF 选项（若自编译开启 eBPF）
当前 `target/linux/generic/config-6.18` 已有 `CONFIG_BPF=y`、`CONFIG_BPF_SYSCALL=y`、`CONFIG_BPF_JIT=y`，但**缺少**：
- `CONFIG_CGROUP_BPF=y`
- `CONFIG_NET_CLS_BPF=y`
- `CONFIG_NET_ACT_BPF=y`
- `CONFIG_NET_CLS_ACT=y`
- `CONFIG_NET_SCH_INGRESS=y`
- （可选）`CONFIG_DEBUG_INFO_BTF=y`（如需 BTF/CO-RE，需在宿主机安装 `pahole` / `dwarves`）

## 6. 本机编译环境与待确认事项
- **资源**：8 核 CPU、30 GB 内存（~15 GB 可用）、**磁盘剩余 41 GB（91% 已用）**。
- **工具**：`gcc`/`g++`/`make`/`python3`/`perl`/`gawk`/`rsync`/`unzip`/`patch`/`clang`/`llvm-strip` 齐全；**缺少 `pahole`**。
- **开编前待确认**：
  1. 透明代理最终选型（纯 `nftables` `TPROXY`/`REDIRECT`，还是 `eBPF` `tc` + `TPROXY` 混合）
  2. 是否开启 `CONFIG_DEBUG_INFO_BTF=y`（开启需先 `sudo apt install dwarves`）
  3. 是否关闭 `CONFIG_ALL_KMODS=y`（强烈建议关闭以控制磁盘占用）

## 7. 已知上游 BE7000 注意事项
- `#18`：NAND 版 `eth2`/`eth3` 重启后默认 MAC 可能变化（建议固定 `macaddr`）
- `#21`：LAN3 手动 down/up 后可能无法恢复 carrier
- `#11`：`eth2` 与 Intel I226-V 在 2.5G + EEE 下可能出现 CRC 错包（关闭 EEE 可规避）
- `#16` / `#23`：Wi-Fi 7 MLO 仍在活跃修复中（求稳建议暂用常规独立频段）
- **PPE 硬件卸载**：`kmod-qcom-ppe-offload` 会让直连/已建立流绕过部分内核软转发路径，调试透明代理时需确认受代理流量不被提前旁路。
