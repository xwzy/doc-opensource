# 渠道系统

渠道系统提供统一接口与各种消息平台通信，是 OpenClaw 多平台能力的核心。

## 架构概览

```
┌─────────────────────────────────────────────────────────────┐
│                      渠道系统架构                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────────────────────────────────────┐      │
│   │              渠道停靠 (Channel Dock)             │      │
│   │            src/channels/dock.ts                  │      │
│   └────────────────────┬────────────────────────────┘      │
│                        │                                    │
│         ┌──────────────┼──────────────┐                    │
│         ▼              ▼              ▼                    │
│   ┌──────────┐   ┌──────────┐   ┌──────────┐              │
│   │ 核心     │   │ 核心     │   │ 插件     │              │
│   │ 渠道     │   │ 渠道     │   │ 渠道     │              │
│   └────┬─────┘   └────┬─────┘   └────┬─────┘              │
│        │              │              │                     │
│        ▼              ▼              ▼                     │
│   ┌──────────┐   ┌──────────┐   ┌──────────┐              │
│   │WhatsApp  │   │Telegram  │   │Discord   │              │
│   │ Slack    │   │Signal    │   │Matrix    │              │
│   └──────────┘   └──────────┘   └──────────┘              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 核心渠道

### 内置渠道列表

| 渠道 ID | 名称 | 实现位置 | 协议/库 |
|---------|------|----------|---------|
| `telegram` | Telegram | `src/telegram/` | grammY |
| `whatsapp` | WhatsApp | `src/web/` | Baileys |
| `discord` | Discord | `src/discord/` | discord.js |
| `slack` | Slack | `src/slack/` | Bolt |
| `signal` | Signal | `src/signal/` | signal-cli |
| `imessage` | iMessage | `src/imessage/` | Apple APIs |
| `googlechat` | Google Chat | `src/googlechat/` | Chat API |

## 渠道停靠模式

**文件**：`src/channels/dock.ts`

渠道停靠是轻量级的元数据系统，为每个渠道定义：

### ChannelDock 接口

```typescript
interface ChannelDock {
  id: ChannelId;
  capabilities: ChannelCapabilities;
  commands?: ChannelCommandAdapter;
  outbound?: {
    textChunkLimit?: number;
  };
  streaming?: ChannelDockStreaming;
  elevated?: ChannelElevatedAdapter;
  config?: {
    resolveAllowFrom?: (params: DockConfigParams) => string[];
    formatAllowFrom?: (params: DockConfigParams) => string[];
  };
  groups?: ChannelGroupAdapter;
  mentions?: ChannelMentionAdapter;
  threading?: ChannelThreadingAdapter;
  agentPrompt?: ChannelAgentPromptAdapter;
}
```

### 渠道能力

```typescript
interface ChannelCapabilities {
  chatTypes: Array<"direct" | "group" | "channel" | "thread">;
  nativeCommands?: boolean;
  blockStreaming?: boolean;
  polls?: boolean;
  reactions?: boolean;
  media?: boolean;
  threads?: boolean;
}
```

## 渠道注册表

**文件**：`src/channels/registry.ts`

渠道注册表负责：
- 渠道 ID 规范化
- 渠道元数据管理
- 别名解析

### 渠道顺序

```typescript
export const CHAT_CHANNEL_ORDER = [
  "telegram",
  "whatsapp",
  "discord",
  "googlechat",
  "slack",
  "signal",
  "imessage",
] as const;
```

## 消息流

### 入站消息处理

```
平台接收消息
       │
       ▼
规范化（src/channels/plugins/normalize/*）
       │
       ▼
渠道插件处理
       │
       ▼
发送到网关
       │
       ▼
路由到代理
```

### 出站消息处理

```
代理响应
       │
       ▼
网关格式化
       │
       ▼
渠道发送（src/channels/plugins/outbound/*）
       │
       ▼
平台传递
```

## 插件渠道

**位置**：`extensions/*/`

### 扩展渠道结构

```typescript
// 插件必须实现的接口
interface ChannelPlugin {
  id: string;
  name: string;
  capabilities: ChannelCapabilities;
  start?: () => Promise<void>;
  stop?: () => Promise<void>;
  send?: (message: OutboundMessage) => Promise<void>;
  // ...
}
```

### 示例扩展渠道

- **Matrix** (`extensions/matrix/`) - Matrix 协议支持
- **Microsoft Teams** (`extensions/msteams/`) - Teams Bot 框架
- **Zalo** (`extensions/zalo/`) - 越南 Zalo 平台
- **Line** (`extensions/line/`) - Line Messaging API

## 渠道安全

### DM 配对策略

默认行为：未知发送者需要配对

```typescript
type DMPolicy = "pairing" | "open";

// 配置示例
{
  channels: {
    telegram: {
      dm: {
        policy: "pairing"  // 需要配对批准
      }
    }
  }
}
```

### 允许列表

```typescript
{
  channels: {
    whatsapp: {
      allowFrom: ["1234567890", "*"]  // 允许的号码
    }
  }
}
```

## 群组路由

**文件**：`src/channels/plugins/group-mentions.ts`

群组消息处理：
- 提及门控（需要 @bot 才响应）
- 工具策略（群组中可用工具）
- 回复标签

### 群组工具策略

```typescript
type GroupToolPolicy =
  | "all"        // 所有工具可用
  | "none"       // 无工具可用
  | "mention";   // 仅 @bot 时可用
```

## 线程支持

### 支持线程的渠道

- Discord
- Slack
- Google Chat
- Telegram

### 线程模式

```typescript
type ReplyToMode = "off" | "first" | "last" | "all";
```

## 渠道状态

**文件**：`src/channels/plugins/status.ts`

状态报告系统：
- 连接状态
- 错误诊断
- 健康检查

## 规范化

**位置**：`src/channels/plugins/normalize/`

每个渠道有规范化器处理：
- 用户 ID 格式
- 消息 ID 格式
- 频道/群组 ID 格式

### 示例

```typescript
// WhatsApp 规范化
function normalizeWhatsAppTarget(phone: string): string {
  return phone.replace(/\D/g, "") + "@s.whatsapp.net";
}
```

## 关键文件

| 文件 | 用途 |
|------|------|
| `src/channels/dock.ts` | 渠道元数据 |
| `src/channels/registry.ts` | 渠道注册表 |
| `src/channels/session.ts` | 渠道会话处理 |
| `src/channels/plugins/` | 插件系统 |
| `src/channels/*/` | 核心渠道实现 |

## 延伸阅读

- **[关键流程](../05-key-workflows.md)** - 消息处理流程
- **[LLM 调用详解](../09-llm-invocation.md)** - 消息如何路由到 LLM
- **[插件系统](./plugin-system.md)** - 如何创建渠道插件
- **[网关](./gateway.md)** - 网关如何管理渠道
- **[扩展性](../06-extensibility.md)** - 添加新渠道
