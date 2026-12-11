<div align="center">
  <h1>Flow · 多平台视频同步发布工具</h1>
  <p><strong>Create once. Flow everywhere.</strong></p>
  <p>一次创作，一键同步发布到抖音、小红书、微信视频号、快手</p>
  <p>
    <a href="https://www.flowone.top"><strong>官方网站 · https://www.flowone.top</strong></a>
  </p>
  <p>
    <a href="https://www.flowone.top"><img src="https://img.shields.io/badge/Website-flowone.top-2563eb?style=flat-square" alt="Website: flowone.top" /></a>
    <img src="https://img.shields.io/badge/Electron-33-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron 33" />
    <img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 18" />
    <img src="https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5.7" />
    <img src="https://img.shields.io/badge/Platforms-抖音%20%7C%20小红书%20%7C%20视频号%20%7C%20快手-7c3aed?style=flat-square" alt="Platforms: 抖音 | 小红书 | 视频号 | 快手" />
    <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License: MIT" />
  </p>
</div>

**Flow（`flow-publisher`）** 是一款面向个人创作者与内容团队的**开源多平台视频同步发布桌面客户端**，基于 **Electron 33 + React 18 + TypeScript** 构建，支持 **Windows** 与 **macOS**（x64 + arm64）。

区别于容易受页面改版或风控影响的传统浏览器填表工具，Flow 全面采用 **API / HTTP 直调发布架构**（无创作者后台表单自动化），在本地通过系统级 `safeStorage` 加密存储账号会话，提供**智能封面裁剪、各平台独立字段覆盖、字数交集校验、Cron 定时任务队列、安全签名策略以及四平台数据复盘中心**。

> **TL;DR (English Overview)**: **Flow (`flow-publisher`)** is an open-source, cross-platform desktop video publisher (Electron 33 + React 18 + TypeScript) for **Douyin (抖音)**, **Xiaohongshu (小红书)**, **WeChat Channels (微信视频号)**, and **Kuaishou (快手)**. Instead of fragile browser UI automation, it uses **direct API/HTTP publishing** with OS-level `safeStorage` encrypted cookies, isolated session partitions, explicit signing-policy safety prompts, FFmpeg cover extraction & cropping, Cron scheduled publishing, and a 4-platform analytics dashboard.

---

## 官网预览

访问官方网站下载安装包或查看产品介绍：[https://www.flowone.top](https://www.flowone.top)

<p align="center">
  <a href="https://www.flowone.top">
    <img src="./docs/images/website-hero.png" alt="Flow 官网主视觉与桌面端发布界面" width="100%" />
  </a>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/images/website-workflow.png" alt="四个平台，一条工作流" width="100%" /><br />
      <sub>四个平台，一条桌面工作流</sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/images/website-features.png" alt="三步完成从授权到发布" width="100%" /><br />
      <sub>从账号授权、内容编辑到立即/定时发布</sub>
    </td>
  </tr>
</table>

---

## 为什么选择 Flow？与常见多平台分发工具对比

| 维度 | 传统浏览器自动化分发工具 | Flow（`flow-publisher`） |
| --- | --- | --- |
| **发布稳定性** | 依赖模拟点击后台表单，平台页面一改版即大面积失效 | **全面 API / HTTP 直调发布**（ByteDance VOD/ImageX、Tencent COS 分片上传、CP REST API 等），无创作者后台 UI 自动化 |
| **账号与会话安全** | 明文保存 Cookie 或共享浏览器环境，易串号或泄露凭证 | **Electron `safeStorage` 操作系统级加密** + 原生 `BrowserWindow` 分区隔离扫码登录 + 日志敏感字段脱敏 |
| **签名安全边界** | 静默回退本地脚本执行，风险不透明 | **外部签名优先 + 明确风险策略（`SignPolicy`）**：回退本地 Playwright 签名需弹窗手动确认，定时任务自动禁用本地签名 |
| **多平台内容适配** | 只能所有平台发完全一样的文案，常因字数或标签超限失败 | 支持**按平台独立字段覆盖**（标题、描述、话题标签、@提及、POI 地点、内容声明）与**多平台字数交集智能校验** |
| **定时与复盘** | 发布后缺少追踪，或仅靠单次脚本运行 | 内置 **Cron 调度引擎**（30 秒轮询 + 顺序执行 + 重试）与 **四平台数据中心**（播放、点赞、评论、分享、收藏对比与趋势图） |
| **桌面端安全性** | 常关闭沙箱或暴露全量 Node 能力给渲染进程 | 启用 `contextIsolation`、`sandbox: true`、Preload IPC 白名单、`local-file:` 白名单协议与 Cookie 域名合法性校验 |

---

## 支持平台与核心能力

### 支持平台

| 平台 | 登录方式 | 发布模式 | 数据采集 | 状态 |
| :---: | :---: | :---: | :---: | :---: |
| 抖音 | 扫码登录（隔离分区） | API 直调 | ✅ | ✅ |
| 小红书 | 扫码登录（隔离分区） | API 直调 | ✅ | ✅ |
| 微信视频号 | 扫码登录（隔离分区） | API 直调 | ✅ | ✅ |
| 快手 | 扫码登录（隔离分区） | API 直调 | ✅ | ✅ |

### 核心能力

- **API 直调发布**：直接调用平台 HTTP API 上传视频与提交内容，速度快、稳定性高，包含断点元数据持久化与进度恢复。
- **安全登录与状态检测**：原生 Electron `BrowserWindow` 扫码登录（Session 分区隔离）；启动时与手动触发 API 验证会话有效性，失效及时提醒。
- **智能封面与视频预览**：FFmpeg 自动提取推荐帧，支持 `react-easy-crop` 横版 / 竖版自由裁剪与本地预览。
- **精细化内容定制**：支持话题标签、@提及、POI 地点搜索、内容声明与各平台独立字段覆盖，自动按目标平台取字数限制交集。
- **定时发布队列**：基于 `node-cron` 的本地调度引擎，每 30 秒轮询待执行任务并顺序执行与重试。
- **四平台数据中心**：支持列表全量采集与单条视频按需采集，自动分组汇总跨平台柱状图、数据表与日/周/月趋势分析。

#### 支持采集的数据指标

| 平台 | 播放量 | 点赞 | 评论 | 分享 | 收藏 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 抖音 | ✅ | ✅ | ✅ | ✅ | ✅ |
| 快手 | ✅ | ✅ | ✅ | - | ✅ |
| 小红书 | ✅ | ✅ | ✅ | ✅ | ✅ |
| 视频号 | ✅ | ✅ | ✅ | ✅ | ✅* |

> *微信视频号无独立收藏字段，使用红心数作为收藏统计口径。

---

## 架构与安全加固

Flow 采用主进程 / 渲染进程严格隔离的 Electron 双层架构：

```text
┌──────────────────────────────────────────────────────────┐
│                     Renderer (React 18)                  │
│   AccountPage  PublishPage  RecordsPage  DataPage        │
│                          │  IPC (Preload 白名单)          │
├──────────────────────────┼───────────────────────────────┤
│                  Main Process (Electron 33)              │
│   IPC Handlers (account / publish / scheduler / analytics)│
│   Service Layer:                                         │
│     PlatformAdapter · SignService (SignPolicy) · FFmpeg  │
│     TaskQueue (Cron) · AnalyticsCollector · SQLite       │
│     HttpClient (Cookie 域名校验) · LogRedaction           │
└──────────────────────────────────────────────────────────┘
```

### 安全与稳定性设计
- **进程与通信安全**：渲染进程开启 `contextIsolation` 与 `sandbox: true`，Preload 脚本仅暴露授权 IPC 通道；自定义 `local-file:` 协议执行路径白名单校验，防止符号链接与目录穿越。
- **凭证与日志脱敏**：Cookie 经系统 `safeStorage` 加密保存，HTTP 客户端在写回 Cookie 时校验证书与域名合法性；敏感 Token 与凭证在日志输出前自动脱敏（`log-redaction`）。
- **签名策略守卫**：外部签名不可用时通过 `SignPolicy` 弹窗告知风险并由用户手动确认后方可使用本地签名；后台定时发布任务严格禁止弹窗与本地签名。

---

## 快速开始与构建打包

### 环境要求
- **Node.js** >= 18
- **FFmpeg**（需在系统 `PATH` 中，或在应用设置中指定路径）

### 安装与本地开发

```sh
# 1. 克隆仓库
git clone https://github.com/lt2236465917-design/flow-publisher.git
cd flow-publisher

# 2. 安装依赖
npm install

# 3. 启动开发模式
npm run dev
```

### 测试、检查与打包

```sh
npm test          # 运行 Vitest 单元测试
npm run lint      # 运行 ESLint 检查
npm run build     # 构建 Electron 与前端产物
npm run build:win # 打包 Windows NSIS 安装包
npm run build:mac # 打包 macOS DMG（支持 x64 + arm64）
```

---

## 常见问题（FAQ）

1. **发布视频使用的是模拟点击浏览器吗？**
   不是。四个平台均已全面切换为 API / HTTP 直调发布，浏览器上下文仅用于隔离扫码登录与必要的请求签名，不执行创作者后台表单自动化。
2. **账号 Cookie 和登录态保存在哪里？**
   全部保存在本地设备，并通过 Electron `safeStorage` 进行操作系统级加密存储，不上传至第三方服务器。
3. **如何获取安装包或查看官网介绍？**
   可直接访问官方网站 [https://www.flowone.top](https://www.flowone.top)，或克隆本仓库执行 `npm run build:win` / `npm run build:mac` 自行构建。

---

## License

[MIT](LICENSE)
