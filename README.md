# Evermore

> 一个属于两个人的私密桌面空间，用照片、情书与时间线收藏相爱的日常。

**Evermore** 是一款本地优先（Local-First）的跨端私密数字博物馆，基于 **Tauri 2 + Next.js 14 + Express + SQLite** 构建，同时支持 Windows 独立桌面安装包与 Web 双模式运行。数据默认保存于本机，可按需接入自有 S3 兼容对象存储实现跨设备同步。

---

## 核心功能

- **恋爱首页与时光轴**：自定义纪念日与封面，按时间线和地图足迹整理共同回忆。
- **照片博物馆与回忆馆**：管理照片标签、收藏瞬间，并归档情书、礼物与票根记录。
- **愿望清单与时光胶囊**：记录共同计划，封存面向未来开启的时光胶囊。
- **成就与年度报告**：基于 ECharts 可视化回顾里程碑与年度共同数据。
- **本地音乐与主题切换**：支持明暗主题切换与本地音乐文件夹播放。
- **本地优先 + 按需云同步**：内置 SQLite 持久化与 S3 兼容对象存储同步，支持签名手动更新。

---

## 工程与架构亮点

- **Tauri 2 + Node Sidecar 一体化打包**：前端 Next.js 14 静态导出并由系统 WebView2 渲染，后端 Express API、生产依赖与 Node.js 22（内置 `node:sqlite`）打包为 Sidecar 随 NSIS 安装包分发，终端用户无需安装 Node 或数据库即可开箱即用。
- **本地优先与 S3 混合存储**：接入 `@aws-sdk/client-s3`，照片与视频直传私有桶，本机按需下载并维护可配置上限（默认 **500 MB**）的自动淘汰媒体缓存目录；同步凭据仅本地加密保存，不随快照上传。
- **快照冲突保护与数据安全**：SQLite 采用显式快照同步策略，双端并发修改时交由用户明确选择保留版本（拒绝静默覆盖），云端恢复前自动留存 `sync-recovery/` 本地恢复副本。
- **平滑迁移与稳定性保障**：自动识别并无痛迁移旧版桌面应用数据目录；支持单会话防重复拉起、异常残留进程清理与非对称密钥签名手动更新，配套后端数据层测试与桌面启动恢复测试。

---

## 技术栈与目录结构

| 层级 | 技术 |
| :--- | :--- |
| 前端 | Next.js 14、React 18、TypeScript、Tailwind CSS、Framer Motion、ECharts |
| 桌面容器 | Tauri 2、Rust、Windows WebView2、Tauri Updater |
| 本地后端 | Node.js 22、Express、JWT / bcryptjs、Multer |
| 存储与同步 | Node 内置 `node:sqlite`、AWS S3 SDK（S3 兼容对象存储） |

```text
Evermore/
├── app/              # Next.js 页面路由与布局
├── components/       # UI 组件、音乐播放与同步状态管理
├── lib/              # API 客户端、状态封装与桌面能力桥接
├── backend/          # Express API、SQLite 数据层、上传与 S3 同步服务
├── scripts/          # 桌面启动器、打包、发布与启动恢复测试脚本
├── src-tauri/        # Tauri 2 配置与 Rust 桌面入口
└── DESKTOP.md        # 桌面构建、更新签名、S3 同步与数据备份详述
```

---

## 快速开始

### 环境要求

- Node.js ≥ **22.13.0**（使用内置 `node:sqlite`）
- 打包桌面端需额外安装 Rust（`x86_64-pc-windows-msvc`）、MSVC C++ Build Tools 与 WebView2 Runtime

```bash
# 安装前后端依赖
npm ci
npm ci --prefix backend
```

### 方式一：Windows 桌面端开发与打包

```powershell
# 启动桌面开发环境（自动拉起前端、本地 API 与桌面窗口）
npm run desktop

# 构建 Windows x64 NSIS 安装包
npm run dist:win
```

### 方式二：Web 本地运行

1. 在 `backend/.env` 中配置 `HOST=127.0.0.1`、`PORT=3001`、`JWT_SECRET` 与管理员凭据；
2. 分别启动后端与前端：

```bash
npm start --prefix backend
npm run dev -- --hostname 127.0.0.1
```

> **安全边界说明**：当前内置本机会话认证面向个人桌面或受控私网使用；如需公网远程访问，请通过 VPN 或带独立鉴权的反向代理网关保护，并保持后端仅监听 `127.0.0.1`。

### 自动化测试

```powershell
# 后端与本地数据层测试
npm run test:desktop-api

# 桌面端重复拉起与异常恢复集成测试
node --test scripts/test/desktop-startup.test.js
```

更多关于**签名更新发布、S3 同步细节与数据备份恢复**的说明，请参阅 [DESKTOP.md](./DESKTOP.md)。
