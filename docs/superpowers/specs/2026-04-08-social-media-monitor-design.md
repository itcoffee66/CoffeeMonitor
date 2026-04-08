# 自媒体多平台数据监控工具 - 设计文档

## 概述

一个 Web 应用，自动采集并展示用户在 B站、抖音、小红书、视频号、YouTube 五个平台上发布的视频数据（播放、点赞、收藏、转发、评论）以及账号整体数据（粉丝数等）。

## 需求决策

| 项目 | 决定 |
|------|------|
| 用户范围 | MVP 个人版，预留多用户扩展 |
| 产品形态 | Web 应用 |
| 数据采集 | 自动采集，服务端定时抓取 |
| 采集频率 | 每小时一次 |
| 技术栈 | 全栈 TypeScript |
| 部署 | 本地开发优先 |
| 通知 | MVP 暂不需要 |
| 平台 | B站、抖音、小红书、视频号、YouTube |

## 架构方案：单体全栈应用

前后端在一个 Next.js 项目中，SQLite 本地存储，进程内定时任务跑采集。

## 项目结构

```
dongjian/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── layout.tsx
│   │   ├── page.tsx            # 首页仪表盘
│   │   ├── videos/             # 视频管理页
│   │   ├── platforms/          # 各平台概览页
│   │   └── api/                # API Routes
│   │       ├── videos/
│   │       ├── stats/
│   │       └── platforms/
│   ├── components/             # UI 组件
│   │   ├── dashboard/          # 仪表盘组件
│   │   ├── charts/             # 图表组件
│   │   └── ui/                 # 通用 UI 组件
│   ├── lib/
│   │   ├── db/                 # 数据库层（Drizzle ORM + SQLite）
│   │   ├── collectors/         # 各平台采集器
│   │   │   ├── base.ts         # 采集器基类/接口
│   │   │   ├── bilibili.ts
│   │   │   ├── douyin.ts
│   │   │   ├── xiaohongshu.ts
│   │   │   ├── wechat-video.ts
│   │   │   └── youtube.ts
│   │   ├── scheduler.ts        # 定时任务调度
│   │   └── types.ts            # 共享类型定义
│   └── hooks/                  # React hooks
├── data/                       # SQLite 数据库文件目录
├── package.json
├── drizzle.config.ts
├── next.config.ts
└── tsconfig.json
```

## 技术选型

| 层级 | 技术 | 理由 |
|------|------|------|
| 框架 | Next.js 15 (App Router) | 全栈能力，API Routes 做后端 |
| UI | TailwindCSS + shadcn/ui | 快速搭建好看的界面 |
| 图表 | Recharts | React 生态主流，轻量够用 |
| ORM | Drizzle ORM | TypeScript 原生，类型安全，轻量 |
| 数据库 | SQLite (better-sqlite3) | 零配置本地运行，单文件 |
| 采集调度 | node-cron | 进程内定时任务，无需额外进程 |
| HTTP | 内置 fetch | 采集器用原生 fetch，无需额外依赖 |

---

> 后续设计段落将追加至此文档。
