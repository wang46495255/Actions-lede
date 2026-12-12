# Actions-lede - OpenWrt 固件自动构建系统（修正版）

![LICENSE](https://img.shields.io/github/license/wang46495255/Actions-lede?style=flat-square)
![Build status](https://github.com/wang46495255/Actions-lede/actions/workflows/BUILD-LEDE.yml/badge.svg)
![GitHub Stars](https://img.shields.io/github/stars/wang46495255/Actions-lede?style=flat-square&label=Stars&logo=github)

> 本目录是相对于 `wang46495255/Actions-lede` 的**修正版**，仅修改了 `.github/workflows/BUILD-LEDE.yml` 与本文档，未改动任何机型配置文件。

## 修正版改了什么

| 改动 | 原因 |
|------|------|
| 整理/发布/清理旧 Release 的步骤增加 `steps.compile.outputs.status == 'success'` 守卫 | 原版在编译失败时仍会发布只有 `*.buildinfo` 的空壳 Release |
| "删除工作流运行器"增加成功条件 | 原版失败时虽被跳过，但不显式；保留失败记录便于排查 |
| 新增"失败诊断"步骤 | 失败时输出磁盘、内存和内核日志尾部 |
| `workflow_dispatch` 增加机型选择输入框 | 原版 `workflow_dispatch` 为空，README 声称可在界面选机型但实际不能 |
| 所有第三方 Action 固定到 tag / 大版本 | 避免 `@main` / `@master` 可变分支带来的供应链风险 |
| 增加 `concurrency` 与 `permissions: contents: write` | 防止定时与手动触发并发冲突；显式声明创建 Release 所需权限 |
| `python2.7` 改为 `python2` | Ubuntu 22.04 上没有 `python2.7` 这个 apt 包名，会导致依赖安装步骤整体失败（实机验证） |
| 增加 `GOPROXY=https://proxy.golang.org,direct` | Go 依赖默认走的镜像对部分模块返回 500，导致 Go 类包编译失败（实机验证） |
| 同步 README 中的 badge、源码地址、默认机型和设备列表 | 原文与实际配置不一致 |

## 编译失败的实测结论（2026-12-12）

在一台 16 核 / 30 GB 的 Ubuntu 22.04 服务器上，用同一棵未打补丁的干净源码做了对照编译：

- **`nx30pro.config`（aarch64 / mediatek-filogic，`h3c_magic-nx30-pro`）：`make download -j8` 与 `make -j$(nproc)` 均一次通过，0 报错，成功产出 sysupgrade 与 initramfs 固件。**
- `newifiD2.config`（mipsel_24kc）：会稳定挂在 `frp`（Node 12 无法执行 `npm --workspace`）和 `xray-core`（MIPS GCC 不支持 cronet 需要的 `-fuse-ld=lld`）。这是 mipsel 平台特有的问题。

因此上游仓库"15 连败"的主因是**默认机型 `newifiD2.config` 的平台与当前 feeds 不兼容**，而非源码仓库整体不可编译。修正版已将默认机型改为验证通过的 `nx30pro.config`。若要继续用 mipsel 机型，需要另外给 `frp` 和 `xray-core` 打补丁（本修正版未包含）。

## 项目简介

本项目基于 GitHub Actions 实现了 OpenWrt 固件的自动化构建和发布系统。它拉取定制的 LEDE 源码，按预设的机型配置文件编译固件，并自动发布到 GitHub Releases。

本项目源于 [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt)。当前实际编译的源码是作者自己的定制仓库 [wang46495255/nx30pro-to-lede](https://github.com/wang46495255/nx30pro-to-lede)，**不是**原版 [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede)。

## 功能特性

- **自动化构建**：通过 GitHub Actions 实现固件的全自动构建
- **定时构建**：每周五 UTC 00:00（北京时间周五 08:00）自动执行
- **多设备支持**：手动触发时可选择机型配置
- **自动发布**：只有编译成功的固件才会发布到 GitHub Releases
- **自动清理**：保留最近 5 个发行版本；失败运行记录不会被清理
- **失败诊断**：构建失败时输出磁盘、内存和内核日志信息

## 支持的设备配置

| 配置文件 | 适用设备 |
|----------|----------|
| `nx30pro.config` | NX30 Pro |
| `newifiD2.config` | Newifi D2 |
| `m28k.config` | M28K |
| `ax6600.config` | AX6600 |
| `ax6600-01.config` | AX6600（配置 01） |

## 使用方法

### 方法一：使用此模板创建自己的仓库

点击 [Use this template](https://github.com/wang46495255/Actions-lede/generate) 创建一个新仓库，或将本修正版的 `.github/workflows/BUILD-LEDE.yml` 覆盖到你的仓库。

### 方法二：生成设备配置文件

通过 LEDE 源代码生成 `.config` 文件：

1. 克隆定制源码仓库（或你自己的源码仓库）
2. 运行 `./scripts/feeds update -a` 和 `./scripts/feeds install -a`
3. 运行 `make menuconfig` 配置固件
4. 保存配置文件为 `.config`

### 方法三：推送配置文件到仓库

将生成的机型配置文件推送到仓库根目录：

- 单机型：命名为 `.config`，并在工作流中设置 `CONFIG_FILE: .config`
- 多机型：命名为 `机型.config`，并加入 `workflow_dispatch` 的 `options` 列表

### 方法四：触发构建

1. 在 Actions 页面选择 "build lede os"
2. 点击 "Run workflow"，在下拉框中选择机型配置文件
3. 构建成功后，可在 Artifacts 下载二进制文件，或在 Releases 页面下载已发布的固件

定时构建固定使用 `nx30pro.config`；如需改动机型，请修改工作流中的 `CONFIG_FILE` 环境变量。

## 配置说明

在 `.github/workflows/BUILD-LEDE.yml` 中可以修改以下环境变量：

| 变量名 | 默认值 | 说明 |
|--------|--------|------|
| `REPO_URL` | `https://github.com/wang46495255/nx30pro-to-lede.git` | 源码仓库地址（原版模板为 coolsnowwolf/lede） |
| `REPO_BRANCH` | `master` | 源码分支 |
| `FEEDS_CONF` | `feeds.conf.default` | feeds 配置文件 |
| `CONFIG_FILE` | `nx30pro.config` | 手动触发时使用的机型配置；定时触发使用此默认值 |
| `UPLOAD_BIN_DIR` | `false` | 是否上传完整的 bin 目录 |
| `UPLOAD_FIRMWARE` | `true` | 是否上传固件目录 |
| `UPLOAD_RELEASE` | `true` | 是否发布到 GitHub Releases |
| `TZ` | `Asia/Shanghai` | 时区 |

## 构建流程

1. 初始化 Ubuntu 22.04 环境并安装编译依赖
2. 克隆定制 LEDE 源码
3. 更新和安装 feeds
4. 加载指定的机型配置（手动触发时来自输入框）
5. `make defconfig` 并下载编译所需软件包
6. 三级回退编译固件：`make -j$(nproc)` → `make -j1` → `make -j1 V=s`
7. 编译失败：输出诊断信息，终止后续步骤，**不发布 Release**
8. 编译成功：整理固件目录、上传 Artifacts、发布 Release
9. 清理旧的发行版本（保留 5 个）

## 自定义配置

### 添加新的设备支持

1. 获取目标设备的配置：

```bash
make menuconfig
make defconfig
cat .config > your_device.config
```

2. 将配置文件添加到仓库根目录
3. 在 `workflow_dispatch.inputs.config.options` 中加入新文件名，或在 `CONFIG_FILE` 中设为默认值

### 修改发布策略

- 保留的 Release 数量由 `dev-drprasad/delete-older-releases` 的 `keep_latest` 控制，默认 5 个
- 每周五构建使用 `Weekly_YYYYMMDD` 标签，其他时间使用 `YYYY.MM.DD-HHMM`
- 运行记录由 `Mattraks/delete-workflow-runs` 清理，`retain_days: 0` + `keep_minimum_runs: 2` 会在成功后清掉旧记录。如需保留历史排查，可改为 `retain_days: 30`

## 鸣谢

- [Microsoft Azure](https://azure.microsoft.com)
- [GitHub Actions](https://github.com/features/actions)
- [OpenWrt](https://github.com/openwrt/openwrt)
- [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede)
- [Mikubill/transfer](https://github.com/Mikubill/transfer)
- [softprops/action-gh-release](https://github.com/softprops/action-gh-release)
- [Mattraks/delete-workflow-runs](https://github.com/Mattraks/delete-workflow-runs)
- [dev-drprasad/delete-older-releases](https://github.com/dev-drprasad/delete-older-releases)

## 许可证

[麻省理工学院](https://github.com/P3TERX/Actions-OpenWrt/blob/main/LICENSE) © [P3TERX](https://p3terx.com)
