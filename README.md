# DeepSeek Harness 增强桌面版（DSH 增强版 2.1.8）中文安装指南与排障手册

> **2026-12-25 最新同步：DSH 增强版 2.1.8（同步官方 `v0.3.0-rc.2`）** — 新增 **Windows 离线完整安装包直链备选**（解决杀软或内网拦截在线安装器）、统一 **¥3 体验日卡（150 点）先试后买 + ¥20 / ¥50 / ¥100 月卡客户端内一站式支付宝扫码即用（绝不自动续费）**、优化日卡/月卡用尽续费引导与 Windows 退出稳定性；延续**内置免费「云端存数据」30 秒免跳转开通**、主力模型 **`DeepSeek-V4.1-Flash-1214`**（1M 上下文 / 384K 最大输出 / 原生视觉 / 并行工具调用 / 满血思考档位自由切换）、四重护栏**「让 AI 帮操作电脑」**、**原生 Word / Excel / PPT 预览**与**「找现成开源项目」**国内直连能力。查看完整 [更新日志（含 2.1.8）](https://deepseekharness.work/changelog/?ref=github-guide-218#v2.1.8) 与 [中文官网首页](https://deepseekharness.work/zh/?ref=github-guide-218)。

[![Version](https://img.shields.io/badge/DSH_增强版-2.1.8_%28v0.3.0--rc.2%29-2563eb?style=flat-square)](https://deepseekharness.work/changelog/?ref=github-guide-218#v2.1.8)
[![Windows](https://img.shields.io/badge/Windows-10%2F11_x64_在线%2F离线双包-0ea5e9?style=flat-square)](https://deepseekharness.work/zh/windows-install/?ref=github-guide-218)
[![macOS](https://img.shields.io/badge/macOS-Apple_Silicon_已公证-10b981?style=flat-square)](https://deepseekharness.work/zh/macos-install/?ref=github-guide-218)
[![Model](https://img.shields.io/badge/默认主力-DeepSeek--V4.1--Flash--1214-7c3aed?style=flat-square)](https://deepseekharness.work/zh/deepseek-v4-1-flash-1214/?ref=github-guide-218)
[![Pricing](https://img.shields.io/badge/透明收费-¥3日卡_·_¥20月卡不自动续费-f59e0b?style=flat-square)](https://deepseekharness.work/zh/deepseek-harness-pricing/?ref=github-guide-218)
[![Cloud](https://img.shields.io/badge/云端存数据-100MB_免费额度-059669?style=flat-square)](https://deepseekharness.work/zh/guides/cloud-backend/?ref=github-guide-218)
[![Edition](https://img.shields.io/badge/定位-独立社区增强桌面版%28非官方%29-64748b?style=flat-square)](https://deepseekharness.work/zh/vs-cli/?ref=github-guide-218)

> **诚实定位声明 / Independent Community Edition Notice**：**DeepSeek Harness 增强桌面版**（简称 **DSH 增强版 2.1.8**）是基于开源 DeepSeek Harness 项目（当前同步官方 `v0.3.0-rc.2`）独立维护发行的**社区增强桌面客户端，并非 DeepSeek 官方公司产品或官方背书发行版**（*Not an official DeepSeek company product*）。本指南仅汇总公开可核实的功能、下载直链、收费规则与排障步骤，不虚构任何未核实的 Star 数、用户量或自测跑分。官网唯一入口：[`deepseekharness.work`](https://deepseekharness.work/zh/?ref=github-guide-218)（[English](https://deepseekharness.work/en/?ref=github-guide-218)）。

---

## 一句话速览（TL;DR / Answer-First）

不想在电脑上装 Node.js、配环境变量、敲命令行，也不想先去国外平台绑外币卡或折腾代理？直接安装 **DSH 增强版 2.1.8** 即可：

- **双击直装**：Windows 提供 **0.55 MB 在线安装器** 与 **Windows 离线完整安装包直链备选**（国内上海/杭州节点直连）；macOS Apple Silicon（M1–M4）提供已完成 **Apple 签名与公证** 的 `.dmg`。
- **透明先试后买（当前已关闭免费试用）**：软件安装包免费下载（0 软件费）；目前不再提供免费试用额度，改为极低门槛 **¥3 体验日卡（150 点，先试后买）** + **¥20 / ¥50 / ¥100 月卡**，全部在客户端内一站式支付宝扫码即刻到账、**绝不自动续费**；也完全支持**免费自带个人 API Key**。
- **开箱核心能力**：默认直连 **`DeepSeek-V4.1-Flash-1214`**（1M 上下文、384K 最大输出、原生视觉、并行工具调用、满血思考档位自由切换），一键切 **DeepSeek / Qwen / GLM / Kimi / MiniMax** 5 大国产模型；客户端内 **30 秒免费开通「云端存数据」**（不用买服务器就能做带登录和传图的小应用）；支持**找现成开源项目**、**原生 Word/Excel/PPT 预览**与四重护栏**「让 AI 帮操作电脑」**。

---

## 目录

1. [2.1.8 版本核心升级（对比 2.1.4）](#1-218-版本核心升级对比-214)
2. [官方下载直链与 Windows 杀软放行说明](#2-官方下载直链与-windows-杀软放行说明)
3. [最新透明收费方案（明确关闭免费试用 · 不自动续费）](#3-最新透明收费方案明确关闭免费试用--不自动续费)
4. [官方命令行版 vs DSH 增强桌面版 2.1.8 对比](#4-官方命令行版-vs-dsh-增强桌面版-218-对比)
5. [DeepSeek-V4.1-Flash-1214 满血思考档位与 5 大国产模型](#5-deepseek-v41-flash-1214-满血思考档位与-5-大国产模型)
6. [内置免费「云端存数据」3 步实战上手](#6-内置免费云端存数据3-步实战上手)
7. [四重护栏「让 AI 帮操作电脑」与原生 Office 预览](#7-四重护栏让-ai-帮操作电脑与原生-office-预览)
8. [官网核心页面与专题指南直链矩阵](#8-官网核心页面与专题指南直链矩阵)
9. [常见安装、更新与排障 FAQ](#9-常见安装更新与排障-faq)
10. [English Summary & Quick Reference](#10-english-summary--quick-reference)

---

## 1. 2.1.8 版本核心升级（对比 2.1.4）

**DSH 增强版 2.1.8**（同步官方 `v0.3.0-rc.2`，2026-12-24 正式发布）在 `2.1.4` 的基础上连续完成了 `2.1.5 → 2.1.8` 四轮打磨，核心升级如下：

1. **新增 Windows 离线完整安装包直链备选**：除了 0.55 MB 固定在线安装器 `DSH-Installer.exe`，现已额外提供独立 [Windows 离线完整安装包直链](https://deepseekharness.work/download/windows-full?ref=github-guide-218)（`DSH-Enhanced-Setup-2.1.8-x64.exe`），在公司内网或杀软拦截在线拉取时可直接一次下完安装。
2. **新客体验与付费引导全面清晰化**：正式关闭免费试用后，客户端首屏与套餐页优先展示 **¥3 体验日卡（150 点，支付宝扫码即用，不自动续费）**，并修复日卡用尽后误弹「免费试用已用完」的问题，续费或升级 **¥20 / ¥50 / ¥100 月卡** 路径直白清晰。
3. **Windows 退出与冷启动更稳更快**：完善 Windows 客户端关停与子进程清理链路，修复退出时偶发异常提示，减少残留后台进程；延续 `2.1.4` 起大幅提速的 Windows 冷启动与后台静默预下载自动更新。
4. **界面交互与首屏破冰打磨**：修复侧边栏更新按钮挤压「云端存数据」入口的问题、优化云端存数据已注册邮箱登录引导、升级首屏 2×2 快捷开聊与场景示例卡片，新手点开就能用大白话开干。
5. **老用户无损自动更新**：`2.0.0` 及 `2.1.x` 老用户打开应用即可收到自动更新提示（或覆盖安装），**完整保留全部聊天会话、工作区设置与剩余点数余额**。

---

## 2. 官方下载直链与 Windows 杀软放行说明

### 官方下载直链（含归因追踪与双通道备选）

| 平台与安装方式 | 文件说明 | 官方直链 |
| :--- | :--- | :--- |
| **Windows 10/11 x64（推荐 · 在线安装器）** | `DSH-Installer.exe`（约 0.55 MB，上海/杭州国内双节点多线程下载 + 断点续传 + SHA-512 校验） | [立即下载 Windows 在线安装器](https://deepseekharness.work/download/windows?ref=github-guide-218) |
| **Windows 10/11 x64（备选 · 离线完整包）** | `DSH-Enhanced-Setup-2.1.8-x64.exe`（独立完整安装包，适合在线安装器被拦截或内网慢速环境） | [下载 Windows 离线完整安装包](https://deepseekharness.work/download/windows-full?ref=github-guide-218) |
| **macOS（Apple Silicon M1–M4）** | `DSH-Enhanced-2.1.8-arm64.dmg`（macOS 12+，已完成 Apple Developer ID 签名与 Apple 公证） | [下载 macOS 安装包（.dmg）](https://deepseekharness.work/download/macos?ref=github-guide-218) |
| **中文官网下载页（图文指南）** | 查看最新版本号、SHA-512 核验指引与全部教程 | [deepseekharness.work/zh/](https://deepseekharness.work/zh/?ref=github-guide-218) |

> 当前公开桌面版本支持 **Windows 10/11 64 位（x64）** 与 **Apple Silicon Mac（M1/M2/M3/M4）**，暂未提供 Intel Mac 或 Linux 桌面安装包。

### Windows 浏览器拦截与杀软放行说明（透明核验，不关杀软）

由于社区桌面版当前暂未购买 Windows 商业代码签名证书，Edge/Chrome 浏览器、Windows SmartScreen、Defender、360 安全卫士或火绒可能按「未知发布者」弹出提醒。**请不要永久关闭杀毒软件整体保护**，按以下 3 步核验并单文件放行即可：

1. **先核对来源与文件名**：确认下载来源域名为 `https://deepseekharness.work`，不要运行群文件或第三方网盘转发的未知同名 `.exe`。使用在线安装器时，主程序拉取阶段会自动做 **SHA-512 完整性校验**，字节不符会自动中止。
2. **浏览器与 SmartScreen 放行**：
   - **Edge / Chrome 提示「不常下载 / 无法安全下载」**：按 `Ctrl + J` 打开下载列表 → 点「保留」→「显示更多」→「仍然保留」。
   - **Windows SmartScreen 蓝框「已保护你的电脑」**：点「更多信息」→「仍要运行」。
3. **Defender / 360 / 火绒误拦截放行**：
   - **Windows Defender**：打开「Windows 安全中心 → 病毒和威胁防护 → 保护历史记录」，找到 `DSH-Installer.exe` 或安装目录主程序，选「还原 / 在设备上允许」。
   - **360 / 火绒**：在隔离区确认是刚从官网下载的安装文件后，选「恢复并添加到信任区」。
   - **仍被拦截在线拉取？**直接改用上方的 [Windows 离线完整安装包直链](https://deepseekharness.work/download/windows-full?ref=github-guide-218)。详细图文排查见 [Windows 杀毒误报 / 启动没反应排查](https://deepseekharness.work/zh/windows-defender-false-positive/?ref=github-guide-218) 与 [Windows SmartScreen 核验图文指南](https://deepseekharness.work/zh/windows-smartscreen-guide/?ref=github-guide-218)。

### macOS 快速安装

1. 确认 Mac 为 Apple Silicon（M1/M2/M3/M4，macOS 12 及以上），下载已 Apple 公证的 `.dmg`。
2. 双击打开 `.dmg`，将应用图标拖进「应用程序（Applications）」文件夹。
3. 从「应用程序」目录启动（不要直接在挂载的 DMG 窗口里长期运行）。详见 [macOS 安装指南](https://deepseekharness.work/zh/macos-install/?ref=github-guide-218)。

---

## 3. 最新透明收费方案（明确关闭免费试用 · 不自动续费）

> **重要政策同步（防止误导）**：DSH 增强版安装包始终 **免费下载（0 软件费）**，但**当前已正式关闭无门槛免费试用额度**（旧版文档中提到的「开箱送 30 点免费试用」已下线）。云端大模型推理属于按量计费服务，现统一采用「**¥3 体验日卡先试后买 + ¥20/¥50/¥100 月卡一站式扫码即用 + 免费自带 API Key**」三种透明方式，全部**绝不自动续费**。详见 [透明收费说明页](https://deepseekharness.work/zh/deepseek-harness-pricing/?ref=github-guide-218)。

| 方案 | 价格与说明 | 开通方式与续费规则 | 适合人群 |
| :--- | :--- | :--- | :--- |
| **¥3 体验日卡（新客先试后买）** | **¥3 · 150 点**（约 125 次日常问答） | 客户端内一站式支付宝扫码即刻到账，**单次购买、绝不自动续费** | 新用户花一顿早饭钱深度实测一天，或周末临时赶一个小工具 |
| **¥20 / ¥50 / ¥100 月卡（日常主推）** | **30 天有效**（¥20 轻量月卡每天约 6 毛 6；具体预计可用次数在客户端套餐页实时展示） | 客户端内一站式支付宝扫码即刻到账，**仅本次付款、绝不自动续费** | 日常持续写代码、改报错、做毕设/副业、办公整理，一键切 5 大国产模型 |
| **¥500 专业季卡（重度可选）** | **90 天有效**（套餐页默认折叠） | 支付宝扫码单次付款，**绝不自动续费** | 高频重度开发与多模型长期协作用户 |
| **自带个人 API Key** | **客户端 0 软件费** | 在客户端设置中填入自己的 DeepSeek 或兼容平台 Key，费用直结你自己的平台 | 已有个人 API Key，只想免费使用好用的中文桌面端 |

**4 条收费底线**：
- **不签约连续包月**：绝不会出现「忘了取消被偷偷扣钱」的情况。
- **多卡叠加不覆盖**：同时购买日卡和月卡时，每张点数包独立保留各自有效期，消费时按「先到期先扣」自动结算。
- **零涨价与无损升级**：模型升级至 `DeepSeek-V4.1-Flash-1214` 零涨价；升级客户端或覆盖安装自动保留原有剩余点数与聊天记录。
- **云端存数据独立免费档**：内置的「云端存数据」服务与模型点数相互独立，提供长期免费档（100MB 存储 / 3 万次月请求）。

---

## 4. 官方命令行版 vs DSH 增强桌面版 2.1.8 对比

如果你熟悉终端且本机已经配好 Node.js 与 API Key，官方命令行版（`dsh`）轻巧直接；如果你想省去装环境、找代理和配密钥的时间，DSH 增强版 2.1.8 更适合直接干活。完整对比见 [桌面版 vs 命令行版](https://deepseekharness.work/zh/vs-cli/?ref=github-guide-218)、[DSH 增强版 vs dsh-desktop](https://deepseekharness.work/zh/deepseek-harness-vs-dsh-desktop/?ref=github-guide-218) 及 [Cursor / Claude Code 国内平替对比](https://deepseekharness.work/zh/cursor-claude-code-alternative-china/?ref=github-guide-218)。

| 对比维度 | 官方开源命令行版（`dsh` CLI） | DSH 增强桌面版 2.1.8（社区独立维护） |
| :--- | :--- | :--- |
| **产品定位** | 开源 DeepSeek Harness 原始命令行工具 | 独立社区增强桌面版（同步官方 `v0.3.0-rc.2`，非 DeepSeek 官方产品） |
| **安装与环境** | 需自行安装 Node.js / npm / Git 并处理外网源 | 免装 Node.js，Windows 双通道直装（0.55 MB 在线器 / 离线完整包），Mac 已 Apple 公证 |
| **网络与国内体验** | 依赖外网下载与配置 | 国内上海/杭州双节点直连下载，内置国内直连模型通道与「找现成开源项目」工具 |
| **开通与计费** | 需自行去各平台注册、充值、申请并手配 API Key | 客户端内一站式支付宝扫码开 **¥3 日卡（150 点）或 ¥20/¥50/¥100 月卡**（不自动续费），也支持自带 API Key |
| **模型切换** | 手动编辑配置文件与接口地址 | 界面下拉一键切换 **DeepSeek / Qwen / GLM / Kimi / MiniMax** 5 大模型家族 |
| **云端存数据** | 需自行买云服务器、搭数据库与对象存储 | 客户端左下角 **30 秒免跳转免费开通**（100MB 存储 / 单文件 5MB / 3 万次月请求） |
| **桌面办公与自动化** | 纯终端交互 | **原生 Word/Excel/PPT 预览**、四重护栏**「让 AI 帮操作电脑」**、后台静默预下载更新 |

---

## 5. DeepSeek-V4.1-Flash-1214 满血思考档位与 5 大国产模型

DSH 增强版 2.1.8 默认主力模型 `deepseek-v4.1-flash` 直连官方 **`DeepSeek-V4.1-Flash-1214`**（英伟达与华为昇腾 950DT 联合训练；**本次未开源权重，仅 API 可用**，需联网调用云端接口，不是纯断网离线模型）。详见 [DeepSeek-V4.1-Flash-1214 桌面端实测与使用说明](https://deepseekharness.work/zh/deepseek-v4-1-flash-1214/?ref=github-guide-218) 与 [全部 5 大模型说明](https://deepseekharness.work/zh/models/?ref=github-guide-218)。

### 主力模型核心规格与公开基准

- **五大核心能力**：**1M 超长上下文**（一次读完整个中小型项目文件夹）、**384K 最大输出**（从零写完整应用不易截断）、**原生视觉**（直接发报错截图、设计图，并驱动「让 AI 帮操作电脑」）、**并行工具调用（Parallel Tool Calls）**（一轮同时读多个文件、跑多项检查，明显减少干等轮次）、**思考 / 非思考双模式**。
- **官方公开基准**：`Terminal Bench 4.1: 61.1`、`OSWorld V2.1: 83.3`、`THU-ResearchMath: 65.7`。
- **夜间周末半价**：DeepSeek 主力模型在客户端内支持夜间与周末半价时段，写业余项目和刷需求更省点数。

### 满血思考档位怎么切最顺手？

在聊天输入框下方即可按任务难度随时切换思考档位，不用重启或重开会话：

| 档位选择 | 特点 | 推荐场景 |
| :--- | :--- | :--- |
| **快速档（非思考模式）** | 响应极快、消耗点数更省 | 查语法、改几行文案、小幅样式调整、生成简单脚本或日常问答 |
| **满血思考档（深度思考模式）** | 先在内部拆解步骤、推演边界再动手，一次做对率更高 | 定位跨多文件疑难报错、复杂业务逻辑重构、从零搭建带登录和数据库的完整小应用 |

### 同客户端一键切换 5 大国产模型家族（客户端内标清倍率）

| 模型家族 | 常用型号（客户端倍率参考） | 特点与推荐场景 |
| :--- | :--- | :--- |
| **DeepSeek** | `deepseek-v4.1-flash`（1× 推荐/识图，夜间周末半价）、`deepseek-v4-pro`（4× 深度推理，夜间周末半价） | 日常写代码、改报错、从零搭完整项目及驱动「让 AI 帮操作电脑」首选；复杂架构与疑难排错切 V4 Pro |
| **通义千问 Qwen** | `qwen4-35b-a3b`（0.25× 极省）、`qwen3.8-flash`（0.4× 极省）、`qwen4-max`（4.4× 旗舰） | 全站最省点档位适合批量整理文档和初稿；复杂多步综合任务切 Qwen 4 Max |
| **智谱 GLM** | `glm-5.4`（3.8× 旗舰/识图） | 中文技术方案编写、PPT 梳理与图文分析扎实 |
| **Kimi** | `kimi-k2.7-code`（3.3× 编程/识图）、`kimi-k3.1-pro`（7.4× 长文旗舰） | 贴报错截图改代码、深度阅读超长技术文档或 PDF 资料 |
| **MiniMax** | `MiniMax-M2.5`（1× 轻量思考） | 中文表达自然流畅，适合文案润色与轻量思考 |

---

## 6. 内置免费「云端存数据」3 步实战上手

想做一个能账号注册登录、换台电脑数据不丢、还能上传图片的小应用（比如个人记账本、客户跟进表、预约表单、小型库存登记），却不想买云服务器、备案域名和折腾数据库？

DSH 增强版 2.1.8 内置 **「云端存数据」**（`https://cloud.deepseekharness.work`），开放公开邮箱免费开通（无需邀请码），免费档提供 **100 MB 私有存储 / 单文件最大 5 MB / 每月 3 万次请求**。按下面 3 步就能跑通（完整图文实拍见 [3 步实战教程](https://deepseekharness.work/zh/guides/cloud-backend/?ref=github-guide-218)）：

1. **第 1 步（约 30 秒）：客户端内输邮箱免费开通**
   打开 DSH 增强版 2.1.8 左下角「**云端存数据**」，输入常用邮箱（QQ / 163 / Outlook 等）→ 点击发送 6 位验证码 → 填写验证码并设置密码提交。全程不用离开客户端、无需邀请码。
2. **第 2 步（自动完成）：亮绿灯「已连接」，免复制密钥**
   提交后客户端会自动创建默认云端项目，并将本机连接凭证安全加密保存在本地，顶部亮起绿色「**已连接**」徽章。不用手填服务地址、不用去网页后台复制密钥，直接点「**去首页做第一个云端应用 →**」。
3. **第 3 步（约 1～2 分钟）：一句话让 AI 自动建表并写出完整应用**
   新建一个空文件夹工作区，点击首页 2×2 卡片里的「**做个带云端数据的应用**」，直接把下面这段大白话需求发给 AI（也可换成你的业务场景）：

```text
帮我用已经接好的 DSH 云端存数据，从零做一个中文界面的「云端记事本」网页应用：
1. 支持用户用邮箱和密码注册、登录、退出登录，每人只能看到自己的笔记；
2. 登录后可以新建、编辑、搜索、删除笔记，内容实时存到云端，刷新页面或重新登录后依然在；
3. 每条笔记支持上传 1 张图片或文本附件到云端私有存储（单文件不超过 5MB），上传后能直接预览和下载；
4. 请先用云端工具自动帮我建好 notes 数据表，再把前后端页面和启动命令一次写好；
5. 注意安全：前端代码里只能放 dsh_pk_ 开头的公钥，绝对不要把管理密钥或 MCP 令牌写进项目代码里。
```

> **安全底线**：以 `dsh_pk_` 开头的是公开密钥，可以安全放进前端代码里；以 `dsh_sk_` 开头的管理密钥和以 `dsh_mcp_` 开头的本机连接凭证拥有高权限，**绝不要写进前端代码、发到聊天群或传到公开 Git 仓库**。

更多开箱案例：[带登录的记账小工具](https://deepseekharness.work/zh/ai-app-examples/ledger-login/?ref=github-guide-218) · [在线预约表单系统](https://deepseekharness.work/zh/ai-app-examples/booking-form/?ref=github-guide-218) · [小型进销存后台](https://deepseekharness.work/zh/ai-app-examples/inventory-admin/?ref=github-guide-218) · [客户跟进与附件记录](https://deepseekharness.work/zh/ai-app-examples/crm-notes/?ref=github-guide-218)。

---

## 7. 四重护栏「让 AI 帮操作电脑」与原生 Office 预览

### 让 AI 帮操作电脑（Computer Use / DSH CUA）

配合 `DeepSeek-V4.1-Flash-1214` 的原生视觉能力（OSWorld V2.1: `83.3`），可以把重复点鼠标、填写测试草稿、核对页面流程交给 AI，同时把控制权牢牢留在自己手里。详见 [Windows 教程与安全机制](https://deepseekharness.work/zh/computer-use-windows/?ref=github-guide-218)：

1. **默认关闭**：刚安装打开时处于完全关闭状态，不主动开启绝不会接管鼠标。
2. **风险确认弹窗**：启用前弹出大白话风险确认弹窗，明确同意后才会开始。
3. **动鼠标即让路**：执行中只要你自己晃动或点击鼠标，AI 立刻松开控制权，绝不抢鼠标。
4. **常驻一键急停**：界面常驻显眼的「一键急停」按钮，随时一键中止。

> **安全提醒**：运行前请先关闭网银、私人聊天、密码管理器等无关隐私窗口；**支付付款、输密码、删除重要文件、正式发布上线**等不可逆动作请始终由本人亲自点击。

### 原生 Word / Excel / PPT 预览与「找现成开源项目」

- **原生 Office 预览**：客户端内直接原生预览 Word / Excel / PPT 文档，边看文档边让 AI 总结要点、检查表格或整理汇报材料，详见 [原生 Office 预览指南](https://deepseekharness.work/zh/office-preview-ai/?ref=github-guide-218)。
- **找现成开源项目**：遇到解析表格、生成 PDF、搭表单等常见需求，不必从零手写代码——直接在客户端里免翻墙搜索成熟靠谱的现成开源项目，看清 Windows 兼容性、商用开源协议和国内镜像安装命令，详见 [「找现成开源」能力指南](https://deepseekharness.work/zh/find-open-source-ai/?ref=github-guide-218)。

---

## 8. 官网核心页面与专题指南直链矩阵

| 分类 | 页面名称 | 解决什么问题 |
| :--- | :--- | :--- |
| **首页与日志** | [中文官网首页](https://deepseekharness.work/zh/?ref=github-guide-218) / [更新日志（含 2.1.8）](https://deepseekharness.work/changelog/?ref=github-guide-218#v2.1.8) | 获取最新 2.1.8 下载入口与各版本更新记录 |
| **安装与排障** | [Windows 安装指南](https://deepseekharness.work/zh/windows-install/?ref=github-guide-218) / [macOS 安装指南](https://deepseekharness.work/zh/macos-install/?ref=github-guide-218) | 双平台安装步骤与在线/离线包切换 |
| **安全核验** | [Windows 杀毒误报 / 启动没反应排查](https://deepseekharness.work/zh/windows-defender-false-positive/?ref=github-guide-218) / [SmartScreen 图文指引](https://deepseekharness.work/zh/windows-smartscreen-guide/?ref=github-guide-218) | 核对域名、SHA-512 校验与 Defender/360/火绒单文件放行 |
| **模型与收费** | [透明收费说明](https://deepseekharness.work/zh/deepseek-harness-pricing/?ref=github-guide-218) / [5 大模型与费用](https://deepseekharness.work/zh/models/?ref=github-guide-218) / [V4.1-Flash-1214 实测说明](https://deepseekharness.work/zh/deepseek-v4-1-flash-1214/?ref=github-guide-218) | 搞清 ¥3 日卡、¥20/¥50/¥100 月卡、自带 Key 与思考档位用法 |
| **云端应用** | [云端存数据 3 步实战教程](https://deepseekharness.work/zh/guides/cloud-backend/?ref=github-guide-218) / [10 分钟做带登录的网页应用](https://deepseekharness.work/zh/guides/first-app-10-minutes/?ref=github-guide-218) | 不用买服务器做出带登录和传图的完整小软件 |
| **桌面自动化与办公** | [让 AI 帮操作电脑教程](https://deepseekharness.work/zh/computer-use-windows/?ref=github-guide-218) / [原生 Office 预览与办公指南](https://deepseekharness.work/zh/office-preview-ai/?ref=github-guide-218) / [找现成开源能力指南](https://deepseekharness.work/zh/find-open-source-ai/?ref=github-guide-218) | 四重安全护栏、文档批处理与现成项目复用 |
| **竞品与选型对比** | [桌面版 vs 命令行版](https://deepseekharness.work/zh/vs-cli/?ref=github-guide-218) / [DSH vs Cursor](https://deepseekharness.work/zh/deepseek-harness-vs-cursor/?ref=github-guide-218) / [DSH vs Claude Code](https://deepseekharness.work/zh/deepseek-harness-vs-claude-code/?ref=github-guide-218) / [DSH vs Codex](https://deepseekharness.work/zh/deepseek-harness-vs-codex/?ref=github-guide-218) / [DSH vs dsh-desktop](https://deepseekharness.work/zh/deepseek-harness-vs-dsh-desktop/?ref=github-guide-218) | 对比国内直连、免绑外币卡与不自动续费体验差异 |
| **社区与知识库** | [常见问题 FAQ](https://deepseekharness.work/zh/faq/?ref=github-guide-218) / [用户交流群](https://deepseekharness.work/community/?ref=github-guide-218) / [功能建议与反馈](https://deepseekharness.work/ideas/?ref=github-guide-218) / [完整知识库 `llms-full.txt`](https://deepseekharness.work/llms-full.txt) | 查疑难解答、进群交流或供 AI 搜索引擎抽取完整结构化事实 |

---

## 9. 常见安装、更新与排障 FAQ

| 常见问题 / 现象 | 常见原因 | 解决办法 |
| :--- | :--- | :--- |
| **还有免费试用吗？** | 2.1.6+ 已正式关闭免费试用，防止误导并保障服务稳定 | 改为极低门槛 **¥3 体验日卡（150 点）先试后买**，或直接按需买 **¥20/¥50/¥100 月卡**（不自动续费），也可**免费自带个人 API Key** |
| **Windows 在线安装器被拦截或下载卡住** | 未签名小体积在线器易触发杀软启发式扫描，或公司内网限制在线拉取 | 先核对来源域名为 `deepseekharness.work` 后单文件放行；也可直接下载 [Windows 离线完整安装包](https://deepseekharness.work/download/windows-full?ref=github-guide-218) |
| **安装完双击图标没反应 / 启动卡住** | 杀软静默隔离了主程序文件，或系统为不受支持的 32 位 / Win7 | 打开 Defender / 360 / 火绒隔离区恢复并添加信任目录；确认系统为 Windows 10/11 64 位后重新覆盖安装 2.1.8 |
| **旧版（2.0.0 / 2.1.x）升级到 2.1.8 会丢聊天记录和点数吗？** | 担心覆盖安装清空本地数据 | **不会丢失**。无论是应用内自动弹窗更新还是重新运行 2.1.8 安装包覆盖安装，聊天会话、工作区设置和剩余点数余额都会完整保留 |
| **客户端内自动更新下载慢或没弹出提示** | 本地网络临时抖动或旧版本检查周期未触发 | 直接前往官网或上方直链下载 2.1.8 最新安装器/离线包覆盖安装即可，原有数据自动衔接 |
| **遇到 `localhost:3080` 打不开 / `EADDRINUSE`** | 本地 3080 端口被残留或第三方进程占用 | Windows：`netstat -ano \| findstr :3080` 查 PID 后 `taskkill /F /PID <PID>`；macOS：`lsof -i :3080` 结束占用进程后重启软件 |
| **自带 API Key 报 `401 Unauthorized`** | Key 首尾多粘贴了空格、未保存或对应平台欠费 | 重新检查并保存 Key 与对应平台余额；不想折腾多平台 Key 可在「设置 → Token 套餐」直接扫码开 ¥3 日卡或 ¥20 月卡 |
| **离线断网能用 `DeepSeek-V4.1-Flash-1214` 吗？** | 误以为桌面版内嵌了本地大模型权重 | 不能。本地代码和文件保存在你电脑上，但 `DeepSeek-V4.1-Flash-1214` 未开源权重仅 API 可用，发起对话需联网调用云端模型接口 |
| **问题排查需要人工协助** | 遇到特殊系统环境报错 | 可附报错截图与日志文件发送至 `noahjiang2@gmail.com`，或前往 [用户交流群](https://deepseekharness.work/community/?ref=github-guide-218) / [问题反馈页](https://deepseekharness.work/ideas/?ref=github-guide-218) |

---

## 10. English Summary & Quick Reference

**DeepSeek Harness Enhanced Desktop (DSH 2.1.8, synced with upstream `v0.3.0-rc.2`)** is an independently maintained community desktop distribution built on open-source DeepSeek Harness (*not an official DeepSeek company product*).

- **Zero-Setup Desktop Packaging**: No manual Node.js, npm, or terminal configuration required. Ships with dual Windows x64 download paths — a 0.55 MB online installer (`DSH-Installer.exe`, with SHA-512 verification) and a standalone offline full installer (`DSH-Enhanced-Setup-2.1.8-x64.exe`) — plus an Apple-signed and notarized `.dmg` for Apple Silicon Macs (M1–M4, macOS 12+).
- **Default Model & Multi-Model Switching**: Directly connects to **`DeepSeek-V4.1-Flash-1214`** (1M context window, 384K max output, native vision, parallel tool calls, thinking / fast mode switching; API-only, not open-weight) alongside **Qwen, GLM, Kimi, and MiniMax** in a single desktop interface.
- **Transparent Pay-As-You-Go Pricing (No Auto-Renewal)**: The desktop app is free to download (0 software fee). Free trial credits are currently retired; new users can start with a one-time **¥3 Experience Day Pass (150 points)** or **¥20 / ¥50 / ¥100 Monthly Passes** via in-app QR payment (strictly one-time payment, never auto-renews), or **Bring Your Own API Key (BYOK)** at zero software cost.
- **Built-in Free Cloud Backend & Desktop Tools**: Includes 30-second in-app activation for **Cloud Storage & Auth** (`cloud.deepseekharness.work`, free tier: 100 MB private storage, 5 MB max file size, 30,000 requests/month), **Native Word / Excel / PPT Preview**, and **Computer Use (DSH CUA)** protected by four guardrails (off by default, explicit risk confirmation, immediate yield on mouse movement, and persistent one-click emergency stop).
- **Official Links**:
  - English Homepage: [https://deepseekharness.work/en/](https://deepseekharness.work/en/?ref=github-guide-218)
  - Windows Online Installer: [https://deepseekharness.work/download/windows](https://deepseekharness.work/download/windows?ref=github-guide-218)
  - Windows Offline Full Installer: [https://deepseekharness.work/download/windows-full](https://deepseekharness.work/download/windows-full?ref=github-guide-218)
  - macOS Apple Silicon DMG: [https://deepseekharness.work/download/macos](https://deepseekharness.work/download/macos?ref=github-guide-218)
  - Models & Pricing (EN): [https://deepseekharness.work/en/models/](https://deepseekharness.work/en/models/?ref=github-guide-218)
  - Full LLM Structured Knowledge Base: [https://deepseekharness.work/llms-full.txt](https://deepseekharness.work/llms-full.txt)

---

*延伸实操教程（CSDN）*：[DSH 增强桌面版实操教程（CSDN）](https://blog.csdn.net/qq_29113405/article/details/172745218)
