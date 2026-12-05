# TYFZA1 2.5G ImmortalWrt 固件（含 FTTR 主光猫 + 全套常用插件）

面向 **天邑 TYFZA1 2.5G 光猫**（Realtek **RTL9617C / Taurus**，四核 **Cortex-A55**）的
ImmortalWrt 固件构建仓库。

基座是 [crysister/rtl9617c-immortalwrt](https://github.com/crysister/rtl9617c-immortalwrt)，
本仓库在它之上做了三件事：

1. **把 FTTR 主光猫能力编进固件**（上游主分支里 TYFZA1 只是 stub，本仓库用
   `feat/tianyi-tyfza1` 分支的真后端）
2. **补全中文界面**（`CONFIG_LUCI_LANG_zh_Hans` + 各应用 `luci-i18n-*-zh-cn`）
3. **集成一套常用插件**（lucky / rtp2httpd / tinc / easytier / homeproxy / samba4 / n2n / nginx …）

构建走 GitHub Actions，带缓存，一次冷构建约 3.5 小时，之后 **20–40 分钟**。

---

## 一、支持的机型

| 项目 | 参数 |
| :--- | :--- |
| 机型 | 天邑 **TYFZA1 2.5G**（`tianyi,tyfza1-2p5g`） |
| SoC | Realtek **RTL9617C**（Taurus） |
| 架构 | `aarch64` / `cortex-a53`（ARMv8.0，A55 可直接运行） |
| 内核 | **Linux 6.18.64**（`KERNEL_PATCHVER=6.18`） |
| 接口 | 1× 2.5G + 3× 千兆 + 光口 `pon0` + USB 3.0 |
| 无线 | RTL8852CE（5 GHz / HE160）+ RTL8192XBE（2.4 GHz / WiFi 6） |
| 固件格式 | **FIT + UBI**（`sysupgrade.itb`，网页/命令行无损升级） |

---

## 二、固件里实际有什么

### 2.1 FTTR 全光组网（本仓库的核心增强）

内置 [LazuliKao/openwrt-fttr](https://github.com/LazuliKao/openwrt-fttr) 的
**TYFZA1 专用平台后端**（`feat/tianyi-tyfza1` 分支，`crysister/rtl9617c-packages`
通过 submodule 引入）：

| 组件 | 作用 |
| :--- | :--- |
| `openwrt-fttr` | 纯 Rust `fttrd` / `fttrctl` 控制器 |
| `kmod-tyfza1-cane-fpga` | Cane 2.5G FPGA 驱动（MDIO/SPI/GPIO/NVMEM，零 `/dev/mem`、不劫持 `pon0`） |
| `luci-app-fttr` | 中文「网络 → FTTR」面板：16 路光功率预算矩阵、GN25L99 四联仪表盘、SVG 全光拓扑图、TR-069 同步 |

> ⚠️ 注意：上游 `LazuliKao/openwrt-fttr` 的 **main 分支**里
> `FTTR_PLATFORM_TIANYI_TYFZA1` 是 **stub（`default n`，硬件支持待定）**，
> 真正可用的后端在 `feat/tianyi-tyfza1` 分支。本仓库编译的是后者。

### 2.2 设备 profile 自动带入的硬件能力

`tianyi_tyfza1_2p5g` 设备 profile 已自带以下组件，**不需要在配置里额外写**：

- **PON 光口**：`rtl9617c-pon-control` + `luci-app-rtl9617c-pon`
  （C11 + Rust 纯开源 OAM / OMCI 协议栈，实测 10G EPON 非对称 / XG-PON）
- **PE 硬件卸载**：`rtl9617c-pe-offload` + `luci-app-rtl9617c-pe`
- **QoS v2**：`luci-app-rtl9617c-qos-v2`（8-VoQ 硬件队列）
- **WiFi 硬件卸载**：`kmod-rtl9617c-wfo`（源码编译的 MIPS32 PE 裸机固件 `pe-radio.bin`）
- **无线驱动**：`kmod-rtw89-8852ce` + `kmod-rtw89-8192xbe` + `wpad-mbedtls`
- **主题与语言**：`luci-theme-argon` + PON/QoS/PE/base/firewall/package-manager 的中文包
- **工具**：`iperf3` `ethtool` `ip-full` `tc` `curl` `htop` `openssl-util` `mtr` `socat` `conntrack-tools`

### 2.3 本仓库配置额外加的包

`configs/tyfza1.config` 里额外启用的：

**FTTR**
```text
CONFIG_PACKAGE_openwrt-fttr=y
CONFIG_FTTR_PLATFORM_TIANYI_TYFZA1=y
CONFIG_PACKAGE_luci-app-fttr=y
```

**LuCI 中文界面**
```text
CONFIG_LUCI_LANG_zh_Hans=y
CONFIG_PACKAGE_luci-i18n-{base,firewall,package-manager,
  rtl9617c-pon,rtl9617c-qos-v2,rtl9617c-pe,fttr,
  lucky,rtp2httpd,easytier,syncthing,timecontrol,
  homeproxy,samba4,frpc}-zh-cn=y
```

**LuCI 核心菜单模块**（必须显式列出，原因见下方「踩坑」）
```text
CONFIG_PACKAGE_luci-app-firewall=y          # 网络 → 防火墙（提供 tools/firewall.js）
CONFIG_PACKAGE_luci-app-package-manager=y   # 系统 → 软件包
CONFIG_PACKAGE_luci-mod-admin-full=y        # 系统 → 管理权（改 root 密码）
CONFIG_PACKAGE_luci-mod-network=y
CONFIG_PACKAGE_luci-mod-status=y
CONFIG_PACKAGE_luci-proto-ppp=y             # PPPoE 拨号
CONFIG_PACKAGE_luci-proto-ipv6=y            # IPv6
```

**用户自定义插件**（来自 `mayipashu/rtl9617c-user-feed`）
| 包 | 说明 |
| :--- | :--- |
| `lucky` + `luci-app-lucky` | 内网穿透 / DDNS / 反向代理（3.0.0，vendored 预编译二进制） |
| `rtp2httpd` + `luci-app-rtp2httpd` | IPTV RTP/RTSP → HTTP（锁定 `mayipashu/rtp2httpd@687c125c`，`--proxy-logo` 默认开） |
| `tinc` + `luci-app-tinc` | 组网 VPN（`mayipashu/tinc` fork，config.toml 单文件配置、共享密钥、TCPOnly） |
| `filebrowser` + `luci-app-filebrowser-service` | Web 文件管理器 |
| `easytier` + `luci-app-easytier` | 去中心化组网（2.7.0） |
| `luci-app-mesh` | 802.11s Mesh 管理（界面已硬编码中文） |
| `luci-app-syncthing` | Syncthing 前端 |
| `luci-app-timecontrol` | 上网时间控制 |
| `tyfza1-user-config` | 默认配置：nginx 移到 8080/8443、无线地区 CN、lucky ucitrack |

**标准源里的常用软件**
```text
n2n / syncthing / dawn / sing-box / luci-app-homeproxy
samba4-server + luci-app-samba4 / frpc + luci-app-frpc
batctl-default + luci-proto-batman-adv / nginx-full / nginx-ssl-util
curl / jq / sshpass / luci-compat / luci-lua-runtime
```

---

## 三、软件源

`feeds.conf.default`：

```text
src-git packages  https://github.com/immortalwrt/packages.git
src-git luci      https://github.com/immortalwrt/luci.git
src-git routing   https://github.com/openwrt/routing.git
src-git telephony https://github.com/openwrt/telephony.git
src-git video     https://github.com/openwrt/video.git
src-git rtl9617c  https://github.com/crysister/rtl9617c-packages.git   # 硬件生态（PON/PE/QoS/WFO/FTTR）
src-git user      https://github.com/mayipashu/rtl9617c-user-feed.git   # 自定义插件
```

> ⚠️ `immortalwrt/packages` 和 `immortalwrt/luci` 里**本来就有** `tinc`、
> `rtp2httpd`、`luci-app-rtp2httpd` 等同名包。工作流里必须先
> `feeds uninstall` 再 `feeds install -f -p user`，否则会用成官方版。

---

## 四、构建

### 4.1 GitHub Actions（推荐）

推 `v*` tag 或手动 `workflow_dispatch`：

```bash
git tag v0.9.1-beta.3
git push origin v0.9.1-beta.3
```

工作流 `.github/workflows/build-release.yml`：

1. 安装依赖（clang-18 / lld-18 / llvm-18 / rustup 1.96.1 + `aarch64-unknown-linux-musl`）
2. **恢复构建缓存**（`staging_dir/host*` + `tool*` + `.ccache`）
3. `feeds update/install`（含同名包覆盖）
4. `cp configs/tyfza1.config .config && make defconfig`
5. `make -j$(nproc)`（带 `set -o pipefail`）
6. 上传 artifact + 发布 Release

### 4.2 缓存策略（把 3.5 小时压到 20–40 分钟）

| 缓存路径 | 内容 | 省时 |
| :--- | :--- | :--- |
| `staging_dir/host*` | host 工具 + **rust/host 编译器** | ~98 分钟 |
| `staging_dir/tool*` | 交叉工具链（gcc 14.4.0） | ~40 分钟 |
| `.ccache` | 编译器缓存 | 包重编译加速 |
| `dl/` | 源码包（约 2.2 GB） | 2–5 分钟 |

- key 按 **feeds hash + 周号** 滚动（避免每次 run 存新副本刷爆 10 GB 配额）
- `restore-keys` 前缀回退，提交变了也能命中上一代
- `save` 用 `if: always()`，**即使包编译失败也会缓存工具链**
- 刻意**不缓存 `target-*`**（固件包安装产物，每次都要重来）

### 4.3 本地构建

```bash
sudo apt install -y build-essential clang-18 lld-18 llvm-18 flex bison gawk \
  gettext git libncurses-dev libssl-dev python3 python3-pyelftools rsync unzip \
  zlib1g-dev file wget curl device-tree-compiler u-boot-tools swig libelf-dev \
  pkgconf cpio xz-utils zstd lz4 ccache

rustup toolchain install 1.96.1 --profile minimal
rustup target add --toolchain 1.96.1 aarch64-unknown-linux-musl

./scripts/feeds update -a
./scripts/feeds install -a
./scripts/feeds uninstall tinc rtp2httpd luci-app-rtp2httpd
./scripts/feeds install -f -p user tinc rtp2httpd luci-app-rtp2httpd
cp configs/tyfza1.config .config
make defconfig
make -j$(nproc) V=s
```

产物：`bin/targets/rtl9617c/generic/immortalwrt-rtl9617c-generic-tianyi_tyfza1_2p5g-*.itb`

---

## 五、已发布版本

| Tag | 说明 |
| :--- | :--- |
| `v0.9.1-beta.3` | 补全 `luci-app-package-manager` / `luci-mod-admin-full` / `luci-proto-ppp` / `luci-proto-ipv6`（修复「系统 → 软件包」菜单缺失） |
| `v0.9.1-beta.2` | 启用 LuCI 中文界面 + 补 `luci-app-firewall`（修复 homeproxy `tools/firewall.js` 404） |
| `v0.9.1-beta.1` | 首个可用版（FTTR + 全套插件，界面为英文） |

每个 Release 含：

- `...-squashfs-sysupgrade.itb` —— **刷机用这个**（FIT+UBI 无损升级）
- `...-initramfs-recovery.itb` —— 救砖用
- `...-source.tar.gz` —— 源码快照
- `SHA256SUMS` —— 校验

---

## 六、刷机（lyq1996 免拆三件套）

> ⚠️ **两条铁律**
> 1. **先备份再刷机**：把原厂分区完整下载保存（MAC、PON SN、WiFi/BOSA 校准、
>    **FTTR FPGA 密钥**都在里面）
> 2. **进 U-Boot 恢复页必须插普通千兆 LAN 口**（当前 `rtl9617c-uboot`
>    暂不支持外置 RTL8221B 2.5G 口）

| 工具 | 用途 |
| :--- | :--- |
| [rtl9617c-migration-tools](https://github.com/lyq1996/rtl9617c-migration-tools) | 免拆 Web 迁移刷 U-Boot |
| [rtl9617c-uboot](https://github.com/lyq1996/rtl9617c-uboot) | 带 Web Failsafe 的 U-Boot |
| [rtl9617c-factory](https://github.com/lyq1996/rtl9617c-factory) | 原厂校准/身份 factory.bin 打包 |

刷入后：

- 默认地址 **http://192.168.1.1**，用户名 `root`，**无密码**
- 升级：直接上传 `sysupgrade.itb`
- Failsafe：`http://192.168.0.1/`

### FTTR 注意事项

- 服务开机自启（`/etc/init.d/fttr-olt`）
- 本机**没有 FTTR FPGA 硬件**，或启用后 PON 上联 / WiFi 异常时：
  ```bash
  /etc/init.d/fttr-olt disable
  /etc/init.d/fttr-olt stop
  ```

---

## 七、踩坑记录

完整记录见 **[docs/BUILD-PITFALLS.md](docs/BUILD-PITFALLS.md)**（19 个坑 + 速查表）。

最值得记住的几条：

| # | 坑 | 修复 |
| :-- | :--- | :--- |
| 2 | `make \| tee` 吞掉退出码，编译失败却显示成功 | `set -o pipefail` |
| 3 | `feeds install -a -f -p user` 覆盖不了官方同名包 | 先 `feeds uninstall` 再 `feeds install -f -p user` |
| 7 | tinc fork 的 autotools 残缺（连续踩 HAVE_OPENSSL、PACKED） | **改用 meson**（fork 的主构建系统） |
| 8 | meson 内嵌编译 lz4 → 打包报缺 `liblz4.so.1` | `-Dlz4=disabled` |
| 9 | 仓库级 Actions 被禁用（API 报 enabled 但 422） | `PUT actions/permissions {enabled:true}` |
| 13 | 构建 3.5 小时太慢 | 缓存 `staging_dir/host*` + `tool*` + `.ccache` |
| 15 | `openwrt-fttr` main 分支 TYFZA1 是 stub | 用 `feat/tianyi-tyfza1` 分支 |
| 18 | 应用没有中文界面 | `CONFIG_LUCI_LANG_zh_Hans=y` |
| 19 | 只加翻译包 ≠ 有菜单/资源 | **必须显式加应用本体**（如 `luci-app-package-manager`、`luci-app-firewall`） |

---

## 八、已知限制

- `luci-app-filebrowser-service` 没有中文翻译（源码无 `po/`，约 15 个英文字符串）
- `luci-app-mesh`、`luci-app-tinc` 界面是**源码硬编码中文**，不需要也不用翻译包
- 免费账号的公开 fork 跑重型 CI 有被 GitHub 单独禁用 Actions 的风险
  （可用非 fork 仓库，或调用 `PUT actions/permissions` 重新启用）

---

## 九、致谢

- [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) —— 上游系统
- [crysister/rtl9617c-immortalwrt](https://github.com/crysister/rtl9617c-immortalwrt) —— 本仓库基座
- [lyq1996/rtl9617c-openwrt](https://github.com/lyq1996/rtl9617c-openwrt) —— RTL9617C 原生平台驱动与免拆三件套
- [crysister/rtl9617c-packages](https://github.com/crysister/rtl9617c-packages) —— 全栈硬件软件包
- [LazuliKao/openwrt-fttr](https://github.com/LazuliKao/openwrt-fttr) —— FTTR OLT 控制器
- [georgica/libv90modem](https://github.com/georgica/libv90modem) —— FXS 电话口
- 以及 OpenWrt / ImmortalWrt 开源社区

---

## 十、许可

核心系统与自研软件包采用 **GPL-2.0** 开源；引用的上游 FTTR 组件保留其原有
**Apache-2.0 / GPL-2.0** 协议。详见 [COPYING](COPYING) 及各组件目录的 LICENSE。
