# TYFZA1 固件构建踩坑记录

本文记录把 **FTTR + 用户自定义软件** 集成进 `crysister/rtl9617c-immortalwrt`
并跑通 GitHub Actions 构建的全过程中，实际遇到并修复的每一个坑。
按「现象 → 根因 → 修复」组织，方便后人直接抄答案。

---

## 一、编译环境类

### 坑 1：Rust 交叉编译 target 缺失

**现象**（`rtl9617c-pon-control` 编译失败）：

```text
error[E0463]: can't find crate for `core`
  = note: the `aarch64-unknown-linux-musl` target may not be installed
  = help: consider downloading the target with `rustup target add aarch64-unknown-linux-musl`
```

**根因**：`rtl9617c-pon-control` 不用 OpenWrt 的 `rust-package.mk`，而是直接用
`RTL9617C_CARGO` 找系统 cargo，再 `cargo build --target aarch64-unknown-linux-musl`。
宿主机的 rustup 只装了宿主 target，没有 aarch64-musl 的标准库。

**修复**：

```yaml
- name: Prepare Rust toolchain
  run: |
    rustup toolchain install 1.96.1 --profile minimal
    rustup target add --toolchain 1.96.1 aarch64-unknown-linux-musl
    echo "RTL9617C_CARGO=$(rustup which --toolchain 1.96.1 cargo)" >> "$GITHUB_ENV"
```

---

### 坑 2：`make ... | tee` 吞掉 make 的退出码

**现象**：编译明明失败了，Actions 里 `Build firmware` 步骤却显示 **success**，
直到后面的 `Publish release` 才报错——因为根本没有固件可上传。

**根因**：shell 管道的退出码取的是**最后一个命令**（`tee`）的退出码（0），
不是 `make` 的。

**修复**：

```yaml
- name: Build firmware
  run: |
    set -o pipefail          # ← 关键，让管道返回 make 的退出码
    make -j$(nproc) V=s 2>&1 | tee build.log
```

> 这个坑非常隐蔽：如果只看步骤颜色，会误以为编译成功。

---

## 二、feeds / 包覆盖类

### 坑 3：`feeds install -a -f -p user` 覆盖不了官方同名包

**现象**：日志里明明执行了覆盖命令，但实际编译的仍是官方版本：

```text
Installing package 'tinc' from packages        ← 官方版，不是我的 fork
Installing package 'rtp2httpd' from packages   ← 官方 3.16.0，不是我的 3.17.2
Installing package 'luci-app-rtp2httpd' from luci
```

后果：官方 `tinc` 会安装 `/etc/init.d/tinc`，和 `luci-app-tinc`（也装同名文件）
直接冲突：

```text
ERROR: luci-app-tinc-1.0-r1: trying to overwrite etc/init.d/tinc owned by tinc-1.1_pre18-r5.
```

**根因**：`immortalwrt/packages` 和 `immortalwrt/luci` 里**本来就有**同名包
（`tinc` / `rtp2httpd` / `luci-app-rtp2httpd` / `filebrowser` / `luci-app-syncthing`）。
`feeds install -a` 按 feeds.conf 顺序先装了官方版，`-a -f -p user` 没能把
已存在的符号链接替换掉。

**修复**：先显式 `uninstall`，再按包名强制装：

```bash
./scripts/feeds install -a
# 覆盖官方同名包：先删再强制装
./scripts/feeds uninstall tinc rtp2httpd luci-app-rtp2httpd
./scripts/feeds install -f -p user tinc rtp2httpd luci-app-rtp2httpd
```

**验证方法**：日志里搜 `Installing package '<pkg>' from`，必须是 `from user`。

---

### 坑 4：自定义 feed 里「有同名包」这件事本身要提前排查

**教训**：新建自定义 feed 前，先用 API 查一遍官方 feed 有没有同名包：

```bash
for p in tinc rtp2httpd luci-app-rtp2httpd filebrowser luci-app-syncthing; do
  curl -s -o /dev/null -w "$p -> %{http_code}\n" \
    "https://api.github.com/repos/immortalwrt/packages/contents/net/$p"
done
```

后来我直接从构建日志反查实际来源：

```bash
grep -m1 "Installing package 'tinc' from" build.log
```

---

## 三、tinc fork 构建类（最大的坑区）

`mayipashu/tinc` 是 gsliepen/tinc 1.1 的重写版 fork，**主构建系统是 meson**，
autotools 只是"为 Android 恢复的"不完整构建。围绕它踩了 4 个坑。

### 坑 5：autotools 不定义 `HAVE_OPENSSL`

**现象**：

```text
cipher.h:36:2: error: #error Incorrect cryptographic library, please reconfigure.
```

**根因**：fork 的 `configure.ac` 调了 `tinc_OPENSSL` 做检测，但**从不**
`AC_DEFINE(HAVE_OPENSSL)`；`cipher.h` 却用 `#ifdef HAVE_OPENSSL` 判断。
宏永远为空 → 走 `#error`。

**修复**：fork 的新协议不依赖 OpenSSL，只有「兼容 tinc 1.0 的 legacy 协议」才需要：

```text
--disable-legacy-protocol
```

### 坑 6：autotools 的 `PACKED` 宏未定义

**现象**：

```text
have.h:62:2: warning: #warning Your compiler does not support __packed__
sptps.h:50:1: error: type defaults to 'int' in declaration of 'PACKED'
```

**根因有两层**：

1. 旧提交 `91a118aa` 的 `have.h` 是 `#ifdef HAVE_ATTR_PACKED`（只认这个宏），
   而 `tinc_ATTRIBUTE(__packed__)` 这个 m4 宏**只定义 `__packed__`、不定义
   `HAVE_ATTR_PACKED`**，所以条件永远为假，`#else` 分支只有 warning、**忘了
   `#define PACKED`**。
2. 我一开始 pin 的是旧提交；而 fork 作者后来在 `7de8843` 已把 `have.h` 改成
   `#if defined(HAVE_ATTR_PACKED) || defined(__GNUC__)`（加了 gcc 兜底）。

**修复**：把 `PKG_SOURCE_REF` 更新到 `7de8843`，并用 sed 兜底：

```makefile
sed -i 's/#if defined(HAVE_ATTR_PACKED) || defined(__GNUC__)/#if 1/' \
    $(PKG_BUILD_DIR)/src/have.h
```

### 坑 7：**根本性错误——用错了构建系统**

**现象**：修完 OpenSSL 又冒出 PACKED，修完 PACKED 又可能冒出别的。

**根因**：fork 的 `INSTALL.md` 白纸黑字写着：

> **meson is considered to be the main way of building tinc**

它的 `configure.ac` / `Makefile.am` 是为 Android（tincapp）恢复的，**长期不完整**。

**修复**：整个包改用 meson：

```makefile
PKG_BUILD_DEPENDS:=meson/host
include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/meson.mk

MESON_ARGS += \
	-Dcrypto=nolegacy \
	-Dcurses=disabled \
	-Dreadline=disabled \
	-Ddocs=disabled \
	-Dtests=disabled \
	-Dminiupnpc=disabled \
	-Dsystemd=disabled \
	-Dlz4=disabled
```

> **教训**：拿到一个 fork，先看它的 `INSTALL.md` / CI 用什么构建系统，
> 别想当然地套用官方包的老 Makefile。

### 坑 8：meson 内嵌编译 lz4 导致打包依赖缺失

**现象**：

```text
Package tinc is missing dependencies for the following libraries: liblz4.so.1
```

**根因**：`-Dlz4=auto` 在 staging 里找不到系统 lz4，meson 就从
`subprojects/lz4-1.10.0.wrap` 内嵌编译了一份，`tinc` 链接到它，
但这个内嵌 `.so` 没有被 `Package/tinc/install` 收进包。

**修复**：`-Dlz4=disabled`（lzo / zlib 仍然启用，压缩能力不受影响）。

**另一个选项**：`DEPENDS` 加 `+liblz4` 并保持 `-Dlz4=enabled`，让 meson 用系统库。

---

## 四、GitHub Actions 平台类

### 坑 9：仓库级 Actions 被禁用（API 报 enabled，实际不通）

**现象**：

```text
workflow_dispatch → 422
{"message":"Actions has been disabled for this repository."}

但 GET /repos/{owner}/{repo}/actions/permissions → {"enabled": true}
```

同时 `rerun` 返回 201，但 `jobs total_count = 0`，永远不产生作业；
`git push` 新 tag 也不产生新 run。

**对照验证**：同账号其他仓库 `workflow_dispatch` 返回 404（说明 Actions 正常）
→ 这是**单仓库**被禁用，不是账号问题。

**修复**：

```bash
curl -X PUT -H "Authorization: token $TOKEN" \
  "https://api.github.com/repos/{owner}/{repo}/actions/permissions" \
  -d '{"enabled":true,"allowed_actions":"all"}'
```

然后重新 `workflow_dispatch`，返回 204 即成功。

> ⚠️ 不是每次都灵。若 `enabled` 写成功、dispatch 仍 422，只能去网页
> `Settings → Actions` 手动重新启用，或改用**非 fork** 仓库构建。

### 坑 10：fork 跑重型 CI 容易被单独禁用

**观察**：免费账号的**公开 fork** 连续跑多次数小时的重型构建后，
该仓库的 Actions 会被单独禁用；同账号其他仓库不受影响。

**规避**：

- 用**非 fork** 仓库构建（fork 有额外的 Actions 限制）
- 加缓存把构建时间压下来（见坑 13），减少触发风控的概率

### 坑 11：删除重建同名 tag 不一定触发新 run

**现象**：`git push --delete` 再 `git push` 同一 tag，有时不产生新 run。

**修复**：换个新 tag 名（如 `v0.9.1-beta.2`），或直接 `workflow_dispatch`。

### 坑 12：失败的构建会留下 draft release，挡住下次构建

**现象**：下次构建在 `Check release source` 步骤失败：

```text
Release v0.9.1-beta.1 already exists. Enable replace_release to rebuild.
```

**根因**：上一次构建的 `Publish release` 已 `gh release create` 了 draft，
但上传资产失败，留下了 draft。

**修复**：先删掉 draft release：

```bash
curl -X DELETE -H "Authorization: token $TOKEN" \
  "https://api.github.com/repos/{owner}/{repo}/releases/{release_id}"
```

### 坑 13：构建 2.5~3.5 小时，太慢且容易被回收

**现象**：每次 `make world` 都要重编 `rust/host`（约 **98 分钟**）和交叉工具链
（约 **40 分钟**），整条流水线 3 小时以上；期间 runner 偶尔被回收
（`cancelled`，日志为空）。

**修复**：参考 [Actions-PONWRT-HM2004] 的缓存策略：

```yaml
- name: Restore build cache (toolchain + rust/host)
  uses: actions/cache/restore@v5
  with:
    path: |
      staging_dir/host*
      staging_dir/tool*
      .ccache
    key: immortalwrt-build-${{ runner.os }}-${{ steps.ck.outputs.feeds }}-${{ steps.ck.outputs.week }}
    restore-keys: |
      immortalwrt-build-${{ runner.os }}-${{ steps.ck.outputs.feeds }}-
      immortalwrt-build-${{ runner.os }}-
```

要点：

| 要点 | 说明 |
| :--- | :--- |
| 缓存 `staging_dir/host*` | 含 host 工具 + **rust/host 编译器** |
| 缓存 `staging_dir/tool*` | 交叉工具链 |
| 缓存 `.ccache` | 编译器缓存（需 `CONFIG_CCACHE=y`） |
| **不缓存 `target-*`** | 固件包安装产物，每次都要重来 |
| key 用 **feeds hash + 周号** | 避免每次 run 存新副本刷爆 10 GB 配额 |
| `restore-keys` 前缀回退 | 提交变了也能命中上一代 |
| `save` 用 `if: always()` | **即使包编译失败也缓存工具链** |

**效果**：首次冷缓存 ~3.5 小时，之后 **20–40 分钟**。

> ⚠️ 缓存作用域**按仓库隔离**：A 仓库建立的热缓存，B 仓库用不上。

### 坑 14：GitHub fork API 对同一父仓库只会返回已有 fork

**现象**：想 fork 两次（`rtl9617c-immortalwrt` 和 `tyfza1`），
第二次带 `{"name":"tyfza1"}` 仍返回**已有的** `rtl9617c-immortalwrt`。

**修复**：新建**独立仓库** + `git clone --mirror` + `git push`：

```bash
curl -X POST .../user/repos -d '{"name":"tyfza1",...}'
git clone --mirror https://github.com/mayipashu/rtl9617c-immortalwrt.git tyfza1-mirror.git
git push --force https://github.com/mayipashu/tyfza1.git refs/heads/master:refs/heads/master
```

---

## 五、上游代码本身的问题

### 坑 15：`LazuliKao/openwrt-fttr` 的 main 分支里 TYFZA1 只是 stub

**现象**：按官方写法编译出来的 FTTR 根本不能用。

**根因**：`LazuliKao/openwrt-fttr` **main 分支**的 Kconfig：

```text
config FTTR_PLATFORM_TIANYI_TYFZA1
    bool "Compile Tianyi TYFZA1 platform stub (hardware support pending)"
    default n        ← stub！默认关闭
```

真正的 TYFZA1 后端在 **`feat/tianyi-tyfza1` 分支**：

```text
config FTTR_PLATFORM_TIANYI_TYFZA1
    bool "Compile Tianyi TYFZA1 platform backend (Cane 2.5G FPGA)"
    default y if TARGET_rtl9617c     ← 真正实现
```

**修复**：用 `feeds.conf` 指向该分支，或直接 pin 提交：

```text
src-git rtl9617c https://github.com/crysister/rtl9617c-packages.git
```

并确认 `rtl9617c-packages` 的 `.gitmodules` 里 `openwrt-fttr` 是
`branch = feat/tianyi-tyfza1`。

### 坑 16：fengUi 的 FTTR 预编译包比真正后端早一代

**现象**：`fengUi/PonWRT-TYFZA1-FTTR` 的 `2026.11.29-5` ipk 装上后 FTTR 不可用。

**根因**：那个预编译快照**早于** `feat/tianyi-tyfza1` 的 TYFZA1 后端实现
（后端是 2026-12-01 才落地的），而且它用的是 `tyfza1-fttr-ni.ko` 一体式桥驱动
+ `devmem` 裸写 `/dev/mem`，而新版是 `kmod-tyfza1-cane-fpga` + 零 `/dev/mem`。

**修复**：改用 `feat/tianyi-tyfza1` 的源码构建，不要用旧 ipk。

### 坑 17：`tinc_ATTRIBUTE` m4 宏定义错了宏名

**现象**：`HAVE_ATTR_PACKED` 永远未定义。

**根因**：`m4/attribute.m4` 里：

```m4
if test ${tinc_cv_attribute_$1} = no; then
  AC_DEFINE([$1], [], [...])     # 定义的是 __packed__，不是 HAVE_ATTR_PACKED
fi
```

而 `have.h` 检查的是 `HAVE_ATTR_PACKED`——两边对不上。

**修复**：同坑 7/8，直接换 meson（meson.build 自己会正确定义 `HAVE_OPENSSL` 等）。

---

## 六、LuCI 界面类

### 坑 18：很多应用没有中文界面

**现象**：lucky / rtp2httpd / easytier / syncthing / homeproxy 等全是英文。

**根因**：LuCI 的 `luci-i18n-<app>-zh-cn` 包是由各应用的 `po/zh_Hans/*.po`
**自动生成**的，但 `luci.mk` 里：

```make
DEFAULT:=LUCI_LANG_$(2)||(ALL&&m)
```

只有设了 `CONFIG_LUCI_LANG_zh_Hans=y`，这些语言包才默认参与构建。
之前没设 → 语言包没生成 → 应用没翻译。

**修复**：

```text
CONFIG_LUCI_LANG_zh_Hans=y
CONFIG_PACKAGE_luci-i18n-base-zh-cn=y
CONFIG_PACKAGE_luci-i18n-firewall-zh-cn=y
CONFIG_PACKAGE_luci-i18n-fttr-zh-cn=y
CONFIG_PACKAGE_luci-i18n-lucky-zh-cn=y
CONFIG_PACKAGE_luci-i18n-rtp2httpd-zh-cn=y
CONFIG_PACKAGE_luci-i18n-easytier-zh-cn=y
CONFIG_PACKAGE_luci-i18n-syncthing-zh-cn=y
CONFIG_PACKAGE_luci-i18n-timecontrol-zh-cn=y
CONFIG_PACKAGE_luci-i18n-homeproxy-zh-cn=y
CONFIG_PACKAGE_luci-i18n-samba4-zh-cn=y
CONFIG_PACKAGE_luci-i18n-frpc-zh-cn=y
# PON / QoS / PE 的中文包由设备 profile 带入，也可显式写
```

**例外**：

- `luci-app-mesh` / `luci-app-tinc` —— 源码里**已硬编码中文**，不需要 po
- `luci-app-filebrowser-service` —— 约 15 个英文字符串，暂无翻译

### 坑 19：homeproxy 报 `tools/firewall.js` 404

**现象**：

```text
HTTP error 404 while loading class file
"/luci-static/resources/tools/firewall.js?v=26.328.10257~r10-35226"
```

**根因**：`tools/firewall.js` 由 **`luci-app-firewall`** 提供，而该包没装。
为什么没装？因为设备 profile 里只有 `luci-i18n-firewall-zh-cn`（翻译包），
它本该通过 `DEPENDS:=luci-app-firewall` 把 app 拉进来——但坑 18 导致
这个 i18n 包根本没生成，于是 app 也没被拉进来。

**修复**：

```text
CONFIG_PACKAGE_luci-app-firewall=y
```

（需要 `tools/firewall.js` 的应用还可能有 `firewall4`、`luci-mod-network` 等依赖。）

---

## 七、速查表

| # | 坑 | 一行修复 |
| :-- | :--- | :--- |
| 1 | Rust target 缺失 | `rustup target add aarch64-unknown-linux-musl` |
| 2 | `make\|tee` 吞退出码 | `set -o pipefail` |
| 3 | feed 覆盖失效 | `feeds uninstall` 后 `feeds install -f -p user` |
| 4 | 同名包冲突 | 建 feed 前先查官方有没有同名包 |
| 5 | tinc HAVE_OPENSSL | `--disable-legacy-protocol` |
| 6 | tinc PACKED | 更新到 `7de8843` + sed 兜底 |
| 7 | 用错构建系统 | **改 meson** |
| 8 | tinc 内嵌 lz4 | `-Dlz4=disabled` |
| 9 | 仓库 Actions 被禁 | `PUT actions/permissions {enabled:true}` |
| 10 | fork 被风控 | 用非 fork 仓库 |
| 11 | tag 重建不触发 | 换新 tag 名或 dispatch |
| 12 | draft release 阻塞 | 先删 draft release |
| 13 | 构建太慢 | 缓存 `staging_dir/host*` + `tool*` + `.ccache` |
| 14 | fork API 不新建 | 建独立仓库 + mirror push |
| 15 | FTTR 是 stub | 用 `feat/tianyi-tyfza1` 分支 |
| 16 | 旧 ipk 不可用 | 用源码构建，别用旧预编译包 |
| 17 | m4 宏名错 | 换 meson |
| 18 | 无中文界面 | `CONFIG_LUCI_LANG_zh_Hans=y` + i18n 包 |
| 19 | `tools/firewall.js` 404 | `CONFIG_PACKAGE_luci-app-firewall=y` |

---

## 八、经验总结

1. **先读 `INSTALL.md` / CI 文件**，确认上游用什么构建系统，别照搬官方包的老 Makefile。
2. **看日志要看到具体包名**：`ERROR: package/xxx failed to build` 才是真凶，
   `make: *** [world] Error 2` 只是聚合报错。
3. **失败会级联**：出现在 `Publish release` 的失败，往往是前面编译失败被 `tee` 吞掉了。
4. **feeds 覆盖一定要验证**：`grep "Installing package '<pkg>' from" build.log`。
5. **缓存是刚需**：不缓存的话每次 3 小时，缓存后 20-40 分钟。
6. **免费的公开 fork 跑重型 CI 有风险**，优先用独立仓库。
