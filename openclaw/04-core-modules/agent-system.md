# 代理系统

代理系统是 OpenClaw AI 能力的核心，支持多种代理类型和执行模式。

## 代理类型

### 1. Pi Agent

**位置**：`src/agents/pi-embedded-*`

**特点**：
- 基于 Mario Zechner 的 Pi Agent 框架
- 支持 RPC 模式执行
- 嵌入式实现以获得更好性能
- 支持编码、推理和 TUI 交互

**变体**：
- `pi-embedded-coding` - 代码生成和审查
- `pi-embedded-reasoning` - 推理任务
- `pi-embedded-tui` - 终端 UI 交互

### 2. CLI Agent

**位置**：`src/agents/cli-runner.ts`

**特点**：
- 直接命令行界面
- 快速执行，开销最小
- 适合快速交互

**使用场景**：
```bash
openclaw agent --message "帮我写一个函数" --thinking high
```

### 3. Auth Agent

**位置**：`src/agents/auth-profiles/`

**职责**：
- 管理认证配置文件
- 处理模型提供商认证
- 支持 OAuth 和 API 密钥轮换

**关键组件**：
- `profiles.ts` - 配置文件管理
- `oauth.ts` - OAuth 流程
- `store.ts` - 持久化存储
- `usage.ts` - 使用量跟踪

## 核心组件

### 会话管理

**文件**：`src/agents/cli-session.ts`

会话管理负责：
- 会话创建和解析
- 会话状态维护
- 会话隔离和路由

```typescript
type SessionKey = `${string}:${string}`;
// 格式: "agentId:conversationId"
```

### 模型选择

**文件**：`src/agents/model-selection.ts`

模型选择负责：
- 根据配置选择模型
- 故障转移处理
- 认证配置文件解析

### 工具系统

**文件**：`src/agents/tools/`

代理可用的工具：
- `bash-tools.ts` - Shell 命令执行
- `channel-tools.ts` - 渠道操作
- `browser/` - 浏览器自动化
- `canvas/` - 画布操作
- `sessions/` - 会话管理

## 代理执行流程

```
┌─────────────────────────────────────────────────────────────┐
│                      代理执行流程                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 接收消息                                                │
│     └─> Gateway WebSocket 接收                             │
│                                                             │
│  2. 会话解析                                                │
│     └─> 确定目标代理和会话                                  │
│                                                             │
│  3. 模型选择                                                │
│     └─> 选择 LLM 提供商和模型                               │
│                                                             │
│  4. 技能加载                                                │
│     └─> 加载所需技能和工具                                  │
│                                                             │
│  5. 上下文构建                                              │
│     └─> 构建对话上下文和记忆                                │
│                                                             │
│  6. 代理执行                                                │
│     └─> 运行 Pi 或 CLI 代理                                 │
│                                                             │
│  7. 响应处理                                                │
│     └─> 格式化并传递响应                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Bash 工具

**文件**：`src/agents/bash-tools.ts`

Bash 工具允许代理执行 shell 命令：

**特性**：
- PTY（伪终端）支持
- 后台进程管理
- 流式输出
- 批准策略

**关键函数**：
```typescript
interface BashTool {
  exec: (command: string) => Promise<ExecResult>;
  process: {
    sendKeys: (pid: string, keys: string) => Promise<void>;
    abort: (pid: string) => Promise<void>;
  };
}
```

## 认证配置文件系统

**位置**：`src/agents/auth-profiles/`

### 配置文件结构

```typescript
interface AuthProfile {
  id: string;
  provider: string;        // 'anthropic' | 'openai' | ...
  apiKey?: string;
  oauthData?: OAuthData;
  lastUsed?: number;
  failures?: number;
}
```

### 故障转移

系统支持自动故障转移：
1. 尝试主配置文件
2. 失败时切换到备用配置文件
3. 冷却期避免频繁切换

## 技能系统

**位置**：`src/agents/skills/`

技能是可执行的文件，用于扩展代理能力：

### 技能类型

- **Bundled** - 与核心捆绑的技能
- **Managed** - 通过管理器安装的技能
- **Workspace** - 用户工作区中的技能

### 技能元数据

```typescript
interface OpenClawSkillMetadata {
  always?: boolean;
  skillKey?: string;
  primaryEnv?: string;
  emoji?: string;
  homepage?: string;
  os?: string[];
  requires?: {
    bins?: string[];
    anyBins?: string[];
    env?: string[];
    config?: string[];
  };
  install?: SkillInstallSpec[];
}
```

## 钩子系统

**位置**：`src/hooks/internal-hooks.ts`

钩子系统提供事件驱动的扩展机制，允许在特定事件发生时执行自定义逻辑。

### 钩子事件类型

```typescript
type InternalHookEventType = "command" | "session" | "agent" | "gateway";
```

### 钩子事件结构

```typescript
interface InternalHookEvent {
  type: InternalHookEventType;     // 事件类型
  action: string;                   // 具体操作
  sessionKey: string;               // 关联的会话密钥
  context: Record<string, unknown>; // 额外上下文
  timestamp: Date;                  // 事件时间戳
  messages: string[];               // 钩子可以添加的消息
}
```

### 可用事件

| 事件类型 | 动作 | 触发时机 |
|----------|------|----------|
| `command` | `new` | 创建新会话 |
| `command` | `reset` | 重置会话 |
| `command` | `stop` | 停止会话 |
| `session` | `start` | 会话开始 |
| `session` | `end` | 会话结束 |
| `agent` | `bootstrap` | 代理初始化 |
| `agent` | `beforeExecution` | 代理执行前 |
| `agent` | `afterExecution` | 代理执行后 |
| `gateway` | `started` | 网关启动 |
| `gateway` | `stopped` | 网关停止 |

### 注册钩子

```typescript
import { registerInternalHook } from "openclaw/hooks";

// 监听所有命令事件
registerInternalHook("command", async (event) => {
  console.log("Command:", event.action, event.sessionKey);
});

// 仅监听新会话创建
registerInternalHook("command:new", async (event) => {
  // 自定义逻辑
  await saveToDatabase(event);
});
```

### 钩子执行流程

```
事件触发
   │
   ▼
获取通用类型处理器 (如 "command")
   │
   ▼
获取特定动作处理器 (如 "command:new")
   │
   ▼
按注册顺序执行所有处理器
   │
   ├─> 处理器 1
   ├─> 处理器 2
   └─> 处理器 N
   │
   ▼
收集 messages 数组
   │
   ▼
返回给调用者
```

### 错误处理

钩子处理器中的错误会被捕获并记录，但不会阻止其他处理器执行。

### 外部钩子 (插件)

插件也可以注册钩子，详见 **[插件系统](./plugin-system.md)**。

## 上下文窗口保护

**文件**：`src/agents/context-window-guard.ts`

防止消息超过模型的上下文窗口限制：

- 令牌计数估算
- 消息修剪
- 旧消息压缩

## 关键接口

### AgentScope

```typescript
interface AgentScope {
  agentId: string;
  sessionKey?: string;
  lane?: string;
  thinking?: "low" | "medium" | "high";
}
```

### ModelSelection

```typescript
interface ModelSelection {
  provider: string;
  model: string;
  authProfile?: string;
}
```

## 延伸阅读

- **[LLM 调用详解](../09-llm-invocation.md)** - 大模型调用的完整流程详解（模型选择、认证、会话、工具、故障转移）
- **[工具与技能](./tools-and-skills.md)** - 工具和技能框架详情
- **[插件系统](./plugin-system.md)** - 钩子插件开发
- **[网关](./gateway.md)** - 网关如何路由到代理
- **[配置系统](./config-system.md)** - 代理配置
