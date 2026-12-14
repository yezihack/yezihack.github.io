---
title: "双系统架构：傲梅分区助手 + Tiny11 Builder 安装精简版 Windows 11 26H2"
date: 2026-12-11T10:00:00+08:00
lastmod: 2026-12-11T10:00:00+08:00
draft: true
tags: ["windows", "win11", "双系统", "tiny11", "分区"]
categories: ["工具软件", "系统"]
author: "百里"
comment: false
toc: true
reward: true
---

> 目标：在一台机器上保留原有系统的同时，用 Tiny11 Builder 制作精简版 Windows 11 26H2 并作为第二套系统安装。本文只定架构与分区方案，具体步骤按此展开。

## 1. 关键前提

动手前先确认三个事实，避免按老经验踩坑。

### 1.1 Windows 11 26H2 已正式发布

- 正式版于 2026-09-29 进入正式发布频道，ISO 于 2026-10-01 放出，版本号 `26300.9457`（x64 / ARM64）。
- 最新月度更新为 `26300.10075`（2026-11-19）。
- 家庭版 / 专业版支持到 2028-10-10，企业版 / 教育版到 2029-10-09。
- 26H2 是 enablement 版本，基于 24H2 / 25H2 代码库，可用启用包 `eKB5121794` 原地升级；全新安装则直接用 ISO。

### 1.2 Tiny11 Builder WinUI 0.2.0 兼容 26H2

- 2026-10-30 发布，GUI 版本为 `Tiny11Builder.exe`，x64 / ARM64 两个包，需管理员权限运行，包体自包含但可能需要兼容的 Microsoft 镜像工具（DISM）。
- **0.2.0 专门修复了 enablement 版本构建号变化导致的误判问题**（如 22621 变成 22631），因此对 26H2 这类版本是适配的。
- 提供 Tiny11 / Core / Custom 三种模式；支持按依赖顺序集成离线 CAB / MSU 并校验哈希；Custom 可用 JSON 配方精细控制移除项。
- 官方警告：受保护的移除项可能破坏启动、应用、输入法和设备，**务必先在隔离 VM 验证输出**。

### 1.3 傲梅分区助手负责分区层

- 官网：<https://www.disktool.cn/>
- 无损调整大小、移动、合并、拆分分区，MBR ↔ GPT 互转，支持 Windows 11。
- 可制作 WinPE 启动盘，在 PE 下管理分区，用于系统无法启动时的补救。

## 2. 总体架构

```text
[Win11 26H2 官方 ISO] ──▶ [Tiny11 Builder 0.2.0] ──▶ [精简 ISO] ──▶ [Rufus 写盘] ──▶ [安装到分区 A]
                                  ▲
                          [离线 CAB/MSU 更新包]      [傲梅分区助手] ──▶ [GPT 分区结构]
                                                                            │
                                                                    [UEFI → BCD 双启动]
```

四层职责：

1. **分区层**：傲梅分区助手完成 GPT 转换、系统分区预留、共享数据区划分。
2. **精简层**：Tiny11 Builder 在隔离环境处理 ISO，先集成离线更新，再执行组件移除。
3. **安装层**：精简 ISO 写入 U 盘，UEFI 启动安装到指定系统分区。
4. **引导层**：UEFI 固件读取 ESP 分区，BCD 注册两套系统的引导项。

## 3. 分区方案

### 3.1 分区表（UEFI/GPT，单盘 1TB 示例）

| 顺序 | 分区 | 大小 | 文件系统 | 用途 |
|---|---|---|---|---|
| 1 | EFI 系统分区 (ESP) | 300 MB | FAT32 | 两套系统引导加载器共用 |
| 2 | MSR 保留分区 | 16 MB | — | Windows 必需 |
| 3 | 系统 A：精简 26H2 | 80–120 GB | NTFS | 精简版 Win11 26H2 |
| 4 | 系统 B | 120–150 GB | NTFS | 另一套 Windows；Linux 则改为 ext4 + 2–4 GB swap |
| 5 | 共享数据区 | 剩余空间 | NTFS / exFAT | 两系统互通文件 |
| 6 | WinRE 恢复分区 | 300 MB | NTFS | 仅 Tiny11 标准模式需要；Core 模式可省略 |

### 3.2 分区原则

- **ESP 只保留一个**：两个 Windows 共用同一个 EFI 分区。若各建一个，后装系统会覆盖前者的引导项，导致无法双启动。
- **共享区独立**：用户文件、下载、游戏统一放共享区，避免跨系统读取时出现 NTFS 权限问题。
- **操作顺序**：备份重要数据 → 确认磁盘为 GPT（MBR 则先转换）→ 压缩出未分配空间 → 按上表新建分区 → 提交并重启确认。

## 4. 引导架构

```text
UEFI 固件
   └── ESP:\EFI\Microsoft\Boot\bootmgfw.efi  (Windows Boot Manager)
          └── BCD 存储
                 ├── 引导项 1 → 精简版 26H2 (分区 3)
                 └── 引导项 2 → 系统 B (分区 4)

若系统 B 为 Linux：
   └── ESP:\EFI\ubuntu\grubx64.efi (GRUB) → 链式加载 Windows Boot Manager
```

- **双 Windows**：用 `bcdboot` 或傲梅引导修复重建 BCD，两条引导项都指向同一 ESP。
- **Windows + Linux**：建议先装 Windows 再装 Linux，让 GRUB 自动识别 Windows；或反向操作后用 `bcdboot` 添加 Linux 项。
- **BitLocker**：架构中默认不启用。若任一系统开启 BitLocker，会影响双系统引导和共享区访问。

## 5. 构建与安装流水线

### 阶段 1：准备

- 下载官方 `Windows11_Client_x64_zh-cn_26300_9457.iso`（微软官网或媒体创建工具）。
- 下载 Tiny11 Builder 0.2.0 **x64** 包，核对 SHA-256。
- 准备 8 GB 以上 U 盘，以及兼容的 DISM 镜像工具。

### 阶段 2：分区（傲梅分区助手）

- 备份 → 检查磁盘为 GPT → 划分第 3 节的分区结构 → 提交并重启验证。

### 阶段 3：精简（先在 VM 中做）

- 管理员身份运行 `Tiny11Builder.exe`，加载 26H2 ISO。
- 按需选择模式（见第 6 节）。
- 可选：先集成离线 CAB / MSU，工具会按依赖顺序暂存并校验哈希。
- 输出精简 ISO，**先在隔离 VM 中验证启动与驱动**。

### 阶段 4：写盘安装

- Rufus 选择 GPT / UEFI 写入精简 ISO。
- 从 U 盘启动，安装时**手动选择分区 3**，不要选错覆盖系统 B。

### 阶段 5：引导配置与验收

- 重建或修复 BCD，确认两个引导项都出现。
- 验收清单：两系统均能启动、网卡与显卡驱动正常、共享区可读写、精简系统更新可用（Core 模式除外）。

## 6. 精简模式怎么选

| 模式 | 特点 | 适用场景 |
|---|---|---|
| Tiny11 | 保留更新 / 恢复 / Defender，体积适中 | **推荐**，日常使用 |
| Core | 极致精简，移除更新、恢复和杀毒，不可服务 | 离线 / 测试环境 |
| Custom | JSON 配方精细控制移除项 | 需要定制，0.2.0 新增 6 组 Custom-only 选项 |

0.2.0 的 Custom 可细调 32 位支持、桌面 .NET、IME、语音 / OCR、打印机 / 扫描仪驱动、捆绑媒体等；另有 `recipes/cd700-custom.json` 极限配方（37 组移除 + 700 MB ISO 限制），但它只是可移植配置，不是第四种构建模式。

## 7. 风险与约束

1. **必须先在 VM 测试精简 ISO**：官方明确警告受保护的移除项可能破坏启动、应用、输入法和设备。
2. **Core 模式不可逆地牺牲可维护性**：没有更新、恢复和杀毒，生产环境不建议。
3. **26H2 已知 Bug**：USB 音频设备失灵、企业域登录失败、Azure 虚拟桌面黑屏；24H2 / 25H2 同样存在。
4. **执行环境**：Tiny11 Builder 需管理员权限；0.2.0 已修复 DISM 权限继承导致的 1314 错误。
5. **数据无价**：傲梅调整分区前务必备份，跨系统写共享区注意 NTFS 权限。

## 8. 待确认项

架构落地前还需确认两点：

- 系统 B 具体是什么：现有 Windows / Win10 / Linux。这决定分区 4 的文件系统（NTFS 还是 ext4 + swap）和引导方式。
- 磁盘数量与容量：本文按单盘 1TB 示例，多盘场景可把两套系统分开放在不同物理盘，引导项更清晰。

## 9. 参考

- Tiny11 Builder 0.2.0：<https://github.com/ntdevlabs/tiny11builder/releases/tag/winui-v0.2.0>
- Windows 11 版本信息：<https://learn.microsoft.com/zh-cn/windows/release-health/windows11-release-information>
- Win11 26H2 ISO 发布消息：<https://www.ithome.com/>
- 傲梅分区助手：<https://www.disktool.cn/>
