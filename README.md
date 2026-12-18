# ImmortalWrt 25.12 构建

用 GitHub Actions 从官方源码编译 ImmortalWrt 25.12，官方源 + iStoreOS 的第三方 feeds（istore / nas / nas_luci），固件内置 iStore 应用商店；除此之外不加其它第三方插件。

- 源码：`https://github.com/immortalwrt/immortalwrt`，分支 `openwrt-25.12`（对应 25.12.x 稳定版；2026-11-22 核实：25.12.0 已发布，分支最新在 25.12.2 之后，构建时取分支最新提交）
- 内核 6.12，工具链 gcc 14.3
- 目标：`x86_64`（generic）与 `rockchip/armv8` 的 `friendlyarm_nanopi-r2s`（NanoPi R2S，RK3328）
- 源：官方 feeds 全量 + iStoreOS 的第三方 feeds（istore / nas / nas_luci）；固件内置 iStore 应用商店；除此之外不装 passwall / helloworld / adguardhome / docker 等第三方包；只含官方 LuCI + 中文语言包、官方网卡驱动与少量常用工具
- 默认 LAN IP 保持官方默认 `192.168.1.1`，首次登录 `root` 无密码

## 25.12 最大的变化：opkg 换成 apk

- 包管理器由 `opkg` 换成 `apk`（Alpine Package Keeper）：`apk update` / `apk add <包>` / `apk del <包>`，旧的 `opkg` 命令在 25.12 上不存在
- LuCI 里的软件管理由 `luci-app-opkg` 改为 `luci-app-package-manager`（已装在固件里，界面用法一样）
- 从 24.10 升级上来请先备份配置再刷机：opkg 的旧软件状态带不过来，配置本身一般能保留，但备份了才稳妥

## 功能清单：纯净，但功能完整

除 iStoreOS 的 feeds 外不加第三方 feeds 和插件，不是指阉割。seed config 不删任何官方默认功能，`make defconfig` 会保留 target 的全部默认包。下面这份清单是按官方 25.12.0 镜像的装机清单（`.manifest`）逐项对过的：

- **路由 / 防火墙 / 上网**：firewall4（nftables + fullcone）、dnsmasq-full、DHCP、IPv6（odhcpd / odhcp6c）、PPPoE 拨号（ppp / ppp-mod-pppoe）——都是官方默认，直接可用
- **管理**：LuCI + 中文、软件管理（apk）、在线升级（luci-app-attendedsysupgrade + owut）、SSH（dropbear）
- **x86 网卡**：Intel 千兆 / 2.5G（igc，N100 小主机常见的 I225/I226）/ 万兆、Realtek 8125 / 8126 / 8168 / 8169、虚拟机 vmxnet3 / virtio-net、USB 网卡（RTL8152 vendor 版、ASIX）
- **R2S**：原生千兆 + USB3 转千兆（RTL8152，设备官方驱动）、CPU 变频（luci-app-cpufreq）
- **USB 存储**：自动挂载（automount / block-mount），ext4 / vfat / exfat / ntfs3 / f2fs 都能读
- **装包**：`apk update` / `apk add`，官方源里的包都能装；LuCI 软件页正常用

不在固件里的（要用的话刷完机自己 `apk add`，不塞进编译）：passwall、OpenClash、AdGuardHome、SmartDNS、Docker、iStore 之外的各类第三方插件。R2S 只有 1G 内存，重插件建议只装 x86 上。

## iStore 应用商店

- feeds：`istore`（linkease/istore，main 分支）、`nas`（linkease/nas-packages，master 分支）、`nas_luci`（linkease/nas-packages-luci，main 分支），与 iStoreOS 自身的 `feeds.conf.default` 一致
- 固件内置 `luci-app-store`，刷机后在 LuCI 里打开 iStore 就能装插件；nas / nas_luci 里的 quickstart、unishare 等包没编进固件，需要时在 iStore 里装或从 feeds 里选
- iStore 只支持 x86_64 与 arm64，两个目标都符合；istore feed 没有发版 tag，构建时取 main 分支最新提交
- 坑：ImmortalWrt 25.12 上 `luci-app-store` 依赖 tar 的 xz 支持，上游有 bug，须先显式启用 `xz-utils` 才能在 menuconfig 里看到它（config 里已加，见 istoreos/istore issue #223）；另按 istore README 选了 `luci-compat`

## 怎么构建

1. 打开仓库的 **Actions → Build ImmortalWrt 25.12 (Pure) → Run workflow**
2. `target` 选 `all`（两个都编）、`x86_64` 或 `rockchip-r2s`
3. 等构建完成（首次每目标约 1.5–3 小时，取决于 GitHub 排队与缓存），在构建页的 **Artifacts** 下载固件

推 `v*` tag（如 `v25.12.0-1`）会两个目标都编，并自动创建一个同名 GitHub Release，挂上全部镜像。

## 产物

### x86_64

- `immortalwrt-*-x86-64-generic-squashfs-combined-efi.img.gz`：UEFI 启动，推荐，写盘即用
- `immortalwrt-*-x86-64-generic-ext4-combined-efi.img.gz`：UEFI + ext4
- `immortalwrt-*-x86-64-generic-squashfs-combined.img.gz` / `ext4-combined.img.gz`：传统 BIOS 启动
- `*.qcow2` / `*.vmdk`：虚拟机（PVE / ESXi / VirtualBox 等）直接导入
- `generic-image-efi.iso` / `generic-image.iso`：光盘安装

### NanoPi R2S

- `immortalwrt-*-rockchip-armv8-friendlyarm_nanopi-r2s-ext4-sysupgrade.img.gz`：ext4，可扩容
- `immortalwrt-*-rockchip-armv8-friendlyarm_nanopi-r2s-squashfs-sysupgrade.img.gz`：squashfs，可一键恢复出厂

首次用 SD 卡烧录任一镜像启动；之后升级在 LuCI「系统 → 备份/升级」里刷对应的 `*-sysupgrade.img.gz`，勾选保留配置即可。

每个目标的 artifact 里还带 `*.manifest`（已装包清单）、`sha256sums`、`config.buildinfo`、`config.seed`（本次用的 seed config）与 `source-commit.txt`（本次编译的 ImmortalWrt 提交号）。

## 文件结构

```text
.github/workflows/build.yml   # 构建流程：清磁盘 → 装依赖 → 拉源码 → 官方 feeds → 读 config → 编译 → 上传
config/x86_64.config           # x86_64 的 seed config
config/rockchip-r2s.config     # R2S 的 seed config
```

## 改配置

改 `config/*.config` 后重新 Run workflow 即可。不想改工作流就能加包：往对应 config 里加一行 `CONFIG_PACKAGE_<包名>=y`，只加官方 feed 或 iStoreOS feeds 里有的包。25.12 上装包用 `apk`，别再写 `opkg` 相关包名。

## 注意

- GitHub 免费 runner 单次构建限 6 小时，两个目标是并行跑的，各自计时
- 首次构建无缓存最慢，`openwrt/dl` 已做缓存，后续会快一些
- 固件 artifact 只保留 30 天，需要长期保存请推 tag 发 Release
