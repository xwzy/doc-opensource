# 仓库结构

本文档详细说明了 OpenClaw 仓库的结构，解释每个主要目录的用途和组织方式。

## 顶层目录结构

```
openclaw/
├── src/                    # 主要 TypeScript 源代码
├── extensions/             # 插件扩展（workspace 包）
├── apps/                   # 移动和桌面应用
├── skills/                 # 默认代理技能
├── scripts/                # 构建和工具脚本
├── tests/                  # E2E 和集成测试
├── docs/                   # 用户和 API 文档
├── ui/                     # Web UI（控制 UI + WebChat）
├── git-hooks/              # Git 预提交检查钩子
├── dist/                   # 编译的 JavaScript 输出（生成）
└── openclaw.mjs            # CLI 入口点
```

## 核心源码：`src/`

`src/` 目录包含 OpenClaw 的 Gateway 和 CLI 的主要实现。

### 入口点

| 文件 | 用途 |
|------|------|
| `src/index.ts` | 库导出的主入口点 |
| `src/plugin-sdk/index.ts` | 扩展的插件 SDK |
| `src/cli/program/` | CLI 程序定义（Commander） |

### 关键模块

```
src/
├── agents/              # 代理实现
│   ├── pi-embedded-*   # Pi 代理变体（编码、推理、TUI）
│   ├── cli-runner.ts   # 直接 CLI 代理
│   ├── auth-profiles/  # 认证配置文件管理
│   ├── tools/          # 代理工具（浏览器、画布等）
│   └── skills/         # 技能加载和执行
│
├── channels/            # 渠道系统
│   ├── plugins/        # 渠道插件类型和工具
│   ├── dock.ts         # 渠道元数据注册表
│   ├── registry.ts     # 渠道 ID 规范化和元数据
│   ├── telegram/       # Telegram 机器人实现
│   ├── discord/        # Discord 机器人实现
│   ├── slack/          # Slack 机器人实现
│   ├── signal/         # Signal 实现
│   ├── imessage/       # iMessage 实现
│   ├── web/            # WhatsApp Web 实现
│   └── ...
│
├── gateway/             # 网关控制平面
│   ├── server.ts               # 主 WebSocket 服务器
│   ├── server-channels.ts      # 渠道生命周期
│   ├── server-chat.ts          # 消息路由
│   ├── server-methods/         # 网关 RPC 方法
│   ├── protocol/               # 协议架构定义
│   ├── hooks.ts                # 钩子系统集成
│   └── boot.ts                 # 启动脚本执行
│
├── plugins/             # 插件系统
│   ├── registry.ts      # 插件注册
│   ├── runtime.ts       # 运行时状态管理
│   ├── load.ts          # 插件加载逻辑
│   └── types.ts         # 插件类型定义
│
├── routing/             # 消息路由
│   ├── session-key.ts   # 会话密钥解析
│   └── resolve-route.ts # 路由确定
│
├── config/              # 配置系统
│   ├── config.ts        # 主配置类型
│   ├── sessions/        # 会话配置
│   └── ...
│
├── commands/            # CLI 命令
│   ├── agent.ts         # `openclaw agent` 命令
│   ├── gateway.ts       # `openclaw gateway` 命令
│   ├── channels/        # 渠道管理命令
│   └── ...
│
├── cli/                 # CLI 基础设施
│   ├── program/         # 命令程序结构
│   ├── deps.ts          # 依赖注入
│   └── progress.ts      # 进度指示器
│
├── hooks/               # 钩子系统
│   ├── types.ts         # 钩子类型定义
│   ├── internal-hooks.ts# 内部钩子注册
│   └── ...
│
├── providers/           # 模型提供商集成
├── acp/                 # Agent Client Protocol
├── auto-reply/          # 自动回复功能
├── browser/             # 浏览器自动化
├── canvas-host/         # 画布渲染主机
├── infra/               # 基础设施工具
├── media/               # 媒体处理管道
└── utils/               # 共享工具
```

### 模块层级分类

**稳定层**（极少更改）：
- `src/config/` - 配置类型和加载器
- `src/routing/` - 路由逻辑
- `src/plugins/` - 插件系统核心
- `src/gateway/protocol/` - 协议定义

**活跃层**（定期更新）：
- `src/agents/` - 代理实现
- `src/channels/` - 渠道实现
- `src/commands/` - CLI 命令
- `src/tools/` - 代理工具

**实验层**（频繁更改）：
- `src/agents/pi-embedded-*/` - Pi 代理变体
- `src/experiments/` - 实验性功能

## 扩展：`extensions/`

扩展是 workspace 包，用于扩展 OpenClaw 的新渠道、提供商或功能。

```
extensions/
├── telegram/            # Telegram 渠道插件
├── discord/             # Discord 渠道插件
├── slack/               # Slack 渠道插件
├── signal/              # Signal 渠道插件
├── imessage/            # iMessage 渠道插件
├── whatsapp/            # WhatsApp 渠道插件
├── googlechat/          # Google Chat 渠道插件
├── msteams/             # Microsoft Teams 插件
├── matrix/              # Matrix 插件
├── zalo/                # Zalo 插件
├── zalouser/            # Zalo Personal 插件
├── line/                # Line 插件
├── bluebubbles/         # BlueBubbles 插件
├── mattermost/          # Mattermost 插件
├── nextcloud-talk/      # Nextcloud Talk 插件
├── nostr/               # Nostr 插件
├── twitch/              # Twitch 插件
├── voice-call/          # 语音通话插件
├── copilot-proxy/       # GitHub Copilot 代理
├── google-antigravity-auth/    # Google 认证提供商
├── google-gemini-cli-auth/     # Google Gemini CLI 认证
├── minimax-portal-auth/        # MiniMax 认证提供商
├── llm-task/            # LLM 任务工具
├── lobster/             # UI 框架
├── open-prose/          # Prose 生成
├── tlon/                # Tlon 集成
├── memory-core/         # 记忆核心系统
├── memory-lancedb/      # LanceDB 记忆后端
└── diagnostics-otel/    # OpenTelemetry 诊断
```

### 扩展结构

每个扩展遵循以下模式：

```
extensions/<name>/
├── src/                 # 源代码
│   └── index.ts         # 入口点
├── package.json         # 包配置
└── README.md            # 扩展文档
```

## 应用：`apps/`

原生移动和桌面应用。

```
apps/
├── macos/               # macOS 菜单栏应用
│   ├── Sources/         # Swift 源代码
│   └── OpenClaw.xcodeproj# Xcode 项目
├── ios/                 # iOS 应用
│   ├── Sources/         # Swift 源代码
│   └── OpenClaw.xcodeproj
├── android/             # Android 应用
│   ├── app/src/main/    # Kotlin 源代码
│   └── build.gradle.kts
└── shared/              # 共享代码（Kotlin Multiplatform）
    └── OpenClawKit/
```

### macOS 应用结构

```
apps/macos/
├── Sources/
│   ├── OpenClaw/                # 主应用
│   ├── OpenClawGateway/         # 网关进程包装器
│   ├── OpenClawProtocol/        # 协议定义
│   ├── OpenClauSettings/        # 设置 UI
│   └── OpenClawCanvas/          # 画布渲染
└── OpenClaw.xcodeproj
```

## 脚本：`scripts/`

构建、开发和部署脚本。

| 脚本 | 用途 |
|------|------|
| `build-docs-list.mjs` | 生成文档索引 |
| `bundle-a2ui.sh` | 打包 A2UI 画布资源 |
| `check-ts-max-loc.ts` | 检查文件长度限制 |
| `committer` | 创建格式化的 git 提交 |
| `copy-hook-metadata.ts` | 复制钩子元数据 |
| `package-mac-app.sh` | 构建 macOS 应用 |
| `restart-mac.sh` | 重启 macOS 网关 |
| `run-node.mjs` | 直接运行 TypeScript |
| `test-parallel.mjs` | 并行运行测试 |
| `ui.js` | Web UI 构建/开发 |
| `write-build-info.ts` | 写入构建元数据 |

## 测试：`tests/`

E2E 测试和测试工具。

```
tests/
├── fixtures/            # 测试夹具
├── e2e/                 # 端到端测试脚本
├── vitest.config.ts     # Vitest 配置
├── vitest.e2e.config.ts # E2E 测试配置
└── vitest.live.config.ts# 实时服务测试配置
```

**注意**：单元测试与源文件并置为 `*.test.ts`。

## 技能：`skills/`

与 OpenClaw 捆绑的默认代理技能。

```
skills/
├── browser/             # 浏览器控制技能
├── canvas/              # 画布交互技能
├── sessions/            # 会话管理技能
├── cron/                # 调度技能
└── ...
```

## 文档：`docs/`

由 Mintlify 提供服务的面向用户的文档。

```
docs/
├── channels/            # 渠道特定文档
├── cli/                 # CLI 命令参考
├── concepts/            # 概念指南
├── gateway/             # 网关文档
├── platforms/           # 平台特定指南
├── providers/           # 模型提供商文档
├── tools/               # 工具文档
├── start/               # 入门指南
├── index.md             # 文档主页
└── technical/           # 本技术文档
```

## Web UI：`ui/`

基于 Web 的控制 UI 和 WebChat 界面。

```
ui/
├── src/                 # TypeScript/React 源代码
├── public/              # 静态资源
├── package.json         # UI 依赖
└── dist/                # 构建输出
```

## 配置文件

| 文件 | 用途 |
|------|------|
| `package.json` | 主包配置 |
| `pnpm-lock.yaml` | 依赖锁定文件 |
| `tsconfig.json` | TypeScript 配置 |
| `vitest.config.ts` | 测试配置 |
| `.swiftformat` | Swift 格式化规则 |
| `.swiftlint.yml` | Swift 代码检查规则 |
| `.oxlintrc` | Oxlint 配置 |

## 文件命名约定

### TypeScript 文件

- `*.ts` - 主要实现
- `*.test.ts` - 单元测试（并置）
- `*.e2e.test.ts` - E2E 测试
- `*.live.test.ts` - 需要实时服务的测试

### 配置文件

- `*.config.ts` - 配置模块
- `*.schema.ts` - 架构/类型定义
- `types.ts` - 类型定义

### 渠道文件

- `accounts.ts` - 账户配置
- `normalize.ts` - ID/值规范化
- `handlers.ts` - 事件处理器

## 导入路径

### `src/` 内部

对同级模块使用相对导入：

```typescript
import { foo } from "./foo.js";
import { bar } from "../bar/bar.js";
```

### 从 `src/` 到 `extensions/`

扩展通过以下方式从核心导入：

```typescript
import { PluginAPI } from "openclaw/plugin-sdk";
```

### 扩展到扩展

扩展应避免直接相互导入。

## 构建产物

生成的目录（不在版本控制中）：

```
dist/                    # 编译的 JavaScript
dist/OpenClaw.app/       # 打包的 macOS 应用
extensions/*/dist/       # 扩展构建输出
ui/dist/                 # Web UI 构建输出
node_modules/            # 依赖
```

## 延伸阅读

- **[核心模块](./04-core-modules/README.md)** - 详细模块文档
- **[架构设计](./02-architecture.md)** - 系统设计
- **[LLM 调用详解](./09-llm-invocation.md)** - 大模型调用完整流程
- **[项目概述](./01-project-overview.md)** - 介绍
