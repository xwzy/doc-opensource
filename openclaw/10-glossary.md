# 术语表

本文档定义了 OpenClaw 项目中使用的术语及其标准含义。

## 核心概念

### Agent（代理）

**定义**：AI 代理是 OpenClaw 的核心组件，负责处理用户消息并生成响应。

**类型**：
- **Pi Agent**：基于 Mario Zechner 的 Pi Agent 框架的完整代理，支持编码、推理和工具调用
- **CLI Agent**：轻量级命令行代理，用于快速交互
- **Auth Agent**：认证代理，管理 API 密钥和 OAuth 令牌

**相关术语**：代理、AI 助手、机器人

### Channel（渠道）

**定义**：渠道是 OpenClaw 与外部消息平台之间的接口抽象。

**核心渠道**：Telegram、WhatsApp、Discord、Slack、Signal、iMessage、Google Chat

**扩展渠道**：Matrix、Microsoft Teams、Zalo、Line 等

**区分**：不要与 "Provider"（模型提供商）混淆

### Provider（提供商）

**定义**：提供商是 AI 模型服务的供应商。

**常见提供商**：
- Anthropic (Claude)
- OpenAI (GPT)
- Google (Gemini)
- 自定义提供商

### Session（会话）

**定义**：会话是用户与代理之间的一系列交互记录。

**会话密钥格式**：`agentId:conversationId`

**示例**：
- `main:telegram-123456789` - 主代理与 Telegram 用户的会话
- `coder:whatsapp-987654321` - 编码代理与 WhatsApp 用户的会话

**相关概念**：
- **Conversation（对话）**：与渠道相关的对话标识
- **Run（运行）**：单次代理执行

### Gateway（网关）

**定义**：WebSocket 控制平面，协调所有系统组件。

**默认端口**：18789

**协议**：自定义 WebSocket 协议，版本 3

### Plugin（插件）

**定义**：插件是扩展 OpenClaw 功能的模块化组件。

**插件类型**：
- **渠道插件**：添加新的消息平台支持
- **工具插件**：为代理添加新工具
- **钩子插件**：响应生命周期事件
- **提供商插件**：添加新的 AI 模型提供商
- **服务插件**：后台服务

### Skill（技能）

**定义**：技能是可执行的文件，包含元数据和实现逻辑。

**技能类型**：
- **Bundled**：与核心捆绑的技能
- **Managed**：通过管理器安装的技能
- **Workspace**：用户工作区中的技能

### Tool（工具）

**定义**：工具是代理可以调用的函数，遵循标准的输入/输出接口。

**内置工具**：
- `bash.exec` - Shell 命令执行
- `browser.navigate` - 浏览器导航
- `canvas.push` - 画布操作
- `sessions.switch` - 会话切换

## 技术术语

### Auth Profile（认证配置文件）

**定义**：存储 API 密钥或 OAuth 令牌的配置。

**位置**：`~/.openclaw/auth-profiles.json`

**用途**：支持多账户管理和故障转移

### Context Window（上下文窗口）

**定义**：模型可以处理的最大令牌数。

**单位**：Tokens（令牌）

**保护机制**：
- 令牌计数估算
- 消息修剪
- 旧消息压缩

### Failover（故障转移）

**定义**：当主服务失败时自动切换到备用服务。

**层级**：
1. 认证配置文件层
2. 模型层
3. 提供商层

### Hook（钩子）

**定义**：在特定事件发生时执行的回调函数。

**事件类型**：
- `command:*` - 命令事件
- `session:*` - 会话事件
- `agent:*` - 代理事件
- `gateway:*` - 网关事件

### WebSocket Frame（WebSocket 帧）

**定义**：WebSocket 协议中的数据单元。

**帧类型**：
- `req` - 请求帧（客户端 → 服务器）
- `res` - 响应帧（服务器 → 客户端）
- `event` - 事件帧（服务器 → 客户端）

### Streaming（流式）

**定义**：数据在生成时逐步传输，而不是等待全部完成后一次性返回。

**流类型**：
- `assistant` - 文本响应片段
- `reasoning` - 推理内容
- `tool` - 工具调用
- `toolResult` - 工具结果

## 配置术语

### Workspace（工作区）

**定义**：包含配置和数据的独立工作目录。

**位置**：`~/.openclaw/workspaces/<name>/`

**包含**：
- `config.json` - 工作区配置
- `sessions/` - 会话数据
- `BOOT.md` - 启动脚本
- `skills/` - 工作区技能

### DM Policy（私聊策略）

**定义**：控制未知发送者如何与代理交互的策略。

**类型**：
- `pairing` - 需要配对批准（默认）
- `open` - 允许所有消息

### Allow List（允许列表）

**定义**：被允许与代理交互的用户/群组列表。

**通配符**：`*` 表示允许所有

## 开发术语

### Pi Agent Framework

**定义**：由 Mario Zechner 开发的 AI 代理框架。

**包**：
- `@mariozechner/pi-agent-core`
- `@mariozechner/pi-coding-agent`
- `@mariozechner/pi-ai`

### OpenClaw Plugin SDK

**定义**：用于开发 OpenClaw 插件的 SDK。

**导入**：`import type { OpenClawPlugin } from "openclaw/plugin-sdk"`

### Channel Dock（渠道停靠）

**定义**：渠道元数据注册系统，用于声明渠道能力而不包含实现。

**文件**：`src/channels/dock.ts`

## 术语对照表

| 中文 | 英文 | 备注 |
|------|------|------|
| 代理 | Agent | AI 代理 |
| 渠道 | Channel | 消息平台接口 |
| 提供商 | Provider | AI 模型提供商 |
| 会话 | Session | 对话会话 |
| 网关 | Gateway | WebSocket 控制平面 |
| 插件 | Plugin | 扩展模块 |
| 技能 | Skill | 可执行脚本 |
| 工具 | Tool | 代理可调用的函数 |
| 钩子 | Hook | 事件回调 |
| 认证配置文件 | Auth Profile | API 密钥配置 |
| 上下文窗口 | Context Window | 模型令牌限制 |
| 故障转移 | Failover | 自动切换备用 |
| 流式 | Streaming | 逐步传输数据 |
| 工作区 | Workspace | 独立工作目录 |

## 延伸阅读

- **[架构设计](./02-architecture.md)** - 系统架构
- **[核心模块](./04-core-modules/README.md)** - 模块详情
