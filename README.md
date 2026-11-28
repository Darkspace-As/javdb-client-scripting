<div align="center">

# JavDB Client for Scripting

**轻量化的 iOS 资料查询与个人收藏管理客户端**

![Platform](https://img.shields.io/badge/Platform-iOS-000000?style=flat-square)
![Runtime](https://img.shields.io/badge/Runtime-Scripting-A54C72?style=flat-square)
![Language](https://img.shields.io/badge/Language-TypeScript-3178C6?style=flat-square)
![Version](https://img.shields.io/badge/Version-0.1.0-A54C72?style=flat-square)
![Status](https://img.shields.io/badge/Status-Early%20Development-orange?style=flat-square)

[项目介绍](#项目介绍) · [功能概览](#功能概览) · [快速开始](#快速开始) · [开发记录](docs/CHANGELOG.md)

</div>

---

## 项目介绍

JavDB Client for Scripting 是一个运行在 iOS Scripting 环境中的非官方客户端，围绕公开影视元数据查询、本地收藏和个人记录管理构建。

项目采用 TypeScript、原生风格界面组件和模块化服务设计，无需独立 IPA，不依赖自建后端。个人收藏、浏览记录与备注由本地 Storage 管理。

> 本项目仅面向符合当地法定年龄要求的用户。它是资料管理工具，不提供视频播放、资源下载、付费内容获取或访问限制绕过。

## 功能概览

| 模块 | 主要功能 | 状态 |
| --- | --- | --- |
| 首页与目录 | 卡片布局、公开分类、刷新、分页及失败重试 | 已实现，部分分类受网站限制 |
| 搜索 | 公开影视元数据查询 | 已实现 |
| 详情 | 基础信息、评分、标签与关联资料 | 已实现 |
| 个人资料库 | 收藏、想看、看过、评分、备注与浏览历史 | 已实现 |
| 演员目录 | 公开目录、分类及关联资料 | 部分实现，当前仅首页数据 |
| 收藏管理 | 分栏、批量标记、删除确认 | 已实现，待完整真机验收 |
| 数据备份 | JSON 校验、导入预览、合并、覆盖确认及导出 | 已接入，文件操作待真机验收 |
| 设置 | 隐私提示、缓存与本地数据管理 | 已接入 |
| 账号与云同步 | 账号登录、多设备数据同步 | 未实现 |

状态依据现有开发与验收记录整理，不代表本次文档更新重新执行了测试。详细限制见 [验收清单](INTERACTION_CHECKLIST.md)。

## 快速开始

### 环境要求

- iPhone 或 iPad，已安装 Scripting。
- 可正常运行 TypeScript / TSX 脚本的 Scripting 环境。
- 本地资料管理所需的存储权限；联网查询需要正常的网络环境。

### 项目运行

本项目以 Scripting 脚本目录为运行单位。项目入口为 `index.tsx`，配置文件为 `script.json`。应保留完整目录结构，避免单独移动入口文件或遗漏 services 模块。

项目不需要独立 IPA 签名、自建服务器或账号密码配置。

## 界面与架构

项目使用四个主要导航区域组织功能：首页、搜索/探索、收藏和个人中心。页面与服务逻辑分离，使用统一导航栈、本地状态管理和独立数据服务。

```mermaid
flowchart TD
    A[Scripting Runtime] --> B[index.tsx]
    B --> C[界面组件]
    B --> D[服务与状态层]
    D --> E[公开元数据]
    D --> F[本地 Storage]
    F --> G[JSON 数据备份]
```

## 项目结构

```text
javdb-client-scripting/
├── index.tsx                # 主入口与导航
├── script.json              # Scripting 配置
├── Home.tsx                 # 首页
├── Explore.tsx              # 探索界面
├── Collection.tsx           # 收藏界面
├── DataView.tsx             # 数据管理
├── Controls.tsx             # 通用控件
├── PortraitCover.tsx         # 封面组件
├── services/
│   ├── javdb.ts             # 请求与解析
│   ├── actors.ts            # 演员资料
│   ├── catalog.ts           # 目录服务
│   ├── store.ts             # 本地存储
│   ├── state.ts             # 状态管理
│   └── backup.ts            # 备份与校验
├── docs/
│   └── CHANGELOG.md         # 开发记录与历史存档
├── regression.ts            # 逻辑回归测试
├── network-smoke.ts         # 网络冒烟测试
├── actors-smoke.ts          # 目录冒烟测试
├── INTERACTION_CHECKLIST.md # 验收记录
└── README.md
```

## 数据与隐私

- 个人收藏、备注和浏览记录保存在本地 Storage；目前没有云端同步。
- 网络请求受目标网站的访问政策、页面结构和网络条件影响。
- 不保存网站账号密码，不实现自动登录，不绕过年龄确认或访问验证。
- JSON 备份可能含个人记录，请妥善保管。导入前建议保留原始备份；多键 Storage 写入不具备系统级原子事务保证。

## 开发与维护

项目目前仍处于早期迭代阶段。后续工作以完善本地资料管理、提高解析稳定性、优化界面交互和完成真机验收为主。

| 文档 | 内容 |
| --- | --- |
| [CHANGELOG.md](docs/CHANGELOG.md) | 开发历史、修复记录及初版 README 存档 |
| [INTERACTION_CHECKLIST.md](INTERACTION_CHECKLIST.md) | 测试结果、已知限制及待验收事项 |
| [Issues](../../issues) | 问题反馈与功能建议 |

## 免责声明

本项目为非官方独立项目，与 JavDB 及 Scripting 官方无隶属关系。第三方资料及相关权利归原权利人所有。使用者应遵守当地法律、年龄限制、版权要求及相关服务条款。

仓库目前未声明开源许可证，不应将公开可见视为无限制再分发授权。

---

<div align="center">

**JavDB Client for Scripting**

TypeScript · iOS · Local-first

</div>
