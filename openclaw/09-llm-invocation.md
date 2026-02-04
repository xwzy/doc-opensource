# LLM 调用详解

本文档详细说明 OpenClaw 中大语言模型（LLM）的调用流程，这是整个系统的核心功能。

## 概览

OpenClaw 的 LLM 调用基于 **Pi Agent** 框架，通过 `@mariozechner/pi-ai` 和 `@mariozechner/pi-coding-agent` 实现。

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         LLM 调用架构                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   用户消息                                                                   │
│      │                                                                      │
│      ▼                                                                      │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                    runEmbeddedPiAgent                              │   │
│   │                  src/agents/pi-embedded-runner/run.ts              │   │
│   └─────────────────────────────────────────┬─────────────────────────────┘   │
│                                              │                             │             │
│      ┌─────────────────────────────────┴──────────────┐       ┌───────▼──────┐ │
│      ▼                                  ▼              │       │   认证解析    │ │
│ ┌───────────────────┐          ┌──────────────────┐│       │               │ │
│ │   模型选择与解析    │          │   会话管理        ││       │ model-auth.ts │ │
│ │  model-selection.ts│          │ SessionManager  ││       │               │ │
│ └─────────┬─────────┘          └─────────┬────────┘│       └───────┬──────┘ │
│           │                            │       │               │             │
│           ▼                            ▼       ▼               ▼             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                    认证配置文件轮换                                │   │
│   │                    auth-profiles/                                     │   │
│   │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  │   │
│   │  │Profile 1│  │Profile 2│  │Profile 3│  │Profile 4│  │Profile 5│  │   │
│   │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘  │   │
│   │       │            │            │            │            │       │   │
│   │       ▼            ▼            ▼            ▼            ▼       │   │
│   │    ┌────────────────────────────────────────────────────────────┐│   │
│   │    │              API Key 解析优先级                          ││   │
│   │    │  1. auth-profiles.json (存储的配置)                      ││   │
│   │    │  2. 环境变量 (ANTHROPIC_API_KEY, OPENAI_API_KEY, ...)    ││   │
│   │    │  3. models.json (配置的提供商)                          ││   │
│   │    └────────────────────────────────────────────────────────────┘│   │
│   └───────────────────────────────────────┬───────────────────────────────┘   │
│                                           │                             │             │
│                                           ▼                             ▼             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                     runEmbeddedAttempt                              │   │
│   │                src/agents/pi-embedded-runner/run/attempt.ts          │   │
│   └─────────────────────────────────────────┬─────────────────────────────┘   │
│                                               │                             │             │
│       ┌───────────────────────────────────┼────────────────────┐       │             │
│       ▼                                   ▼                    ▼       ▼             │
│   ┌─────────────┐                 ┌─────────────┐      ┌─────────────┐      │             │
│   │ 工具准备    │                 │ 会话准备    │      │  提示构建    │      │             │
│   │ pi-tools.ts  │                 │ SessionMgr   │      │ system-prompt│      │             │
│   └─────────────┘                 └─────────────┘      └─────────────┘      │             │
│       │                                   │                    │       │             │
│       ▼                                   ▼                    ▼       ▼             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                     createAgentSession                                │   │
│   │                     @mariozechner/pi-coding-agent                     │   │
│   └─────────────────────────────────────────┬─────────────────────────────┘   │
│                                               │                             │             │
│                                               ▼                             ▼             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                      Pi AI SDK 调用                                   │   │
│   │                    streamSimple()                                     │   │
│   │  ┌──────────────────────────────────────────────────────────────┐  │   │
│   │  │  HTTP 请求 → LLM 提供商                                       │  │   │
│   │  │  ├─> Anthropic: https://api.anthropic.com/v1/messages       │  │   │
│   │  │  ├─> OpenAI: https://api.openai.com/v1/chat/completions      │  │   │
│   │  │  ├─> Google: https://generativelanguage.googleapis.com/      │  │   │
│   │  │  └─> 其他: 自定义 endpoint                                      │  │   │
│   │  └──────────────────────────────────────────────────────────────┘  │   │
│   └─────────────────────────────────────────┬─────────────────────────────┘   │
│                                               │                             │             │
│                                               ▼                             ▼             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                        流式响应处理                                    │   │
│   │  ┌───────────────────────────────────────────────────────────────┐ │   │
│   │  │ onPartialReply      →  文本片段                                  │ │   │
│   │  │ onBlockReply        →  工具调用 (<tool>...</tool>)              │ │   │
│   │  │ onReasoningStream   →  推理内容 (thinking)                     │ │   │
│   │  │ onToolResult        →  工具执行结果                             │ │   │
│   │  └───────────────────────────────────────────────────────────────┘ │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 一、模型选择与解析

### 1.1 模型引用格式

**文件**：`src/agents/model-selection.ts`

OpenClaw 支持多种模型引用格式：

```typescript
// 完整引用
"anthropic/claude-opus-4-5"
"openai/gpt-5.2"
"google/gemini-2.5-pro"

// 简称（需配置别名）
"opus"
"gpt-5"
"gemini"

// 省略提供商（使用默认）
"claude-opus-4-5"  // 默认 anthropic
```

### 1.2 模型解析流程

```typescript
// 解析函数
function parseModelRef(raw: string, defaultProvider: string): ModelRef | null {
  const slash = raw.indexOf("/");
  if (slash === -1) {
    // 无斜杠：provider/model 或 简称
    return { provider: defaultProvider, model: raw };
  }
  // 有斜杠：完整格式
  return {
    provider: raw.slice(0, slash),
    model: raw.slice(slash + 1)
  };
}
```

### 1.3 模型目录

**文件**：`src/agents/model-catalog.ts`

模型目录从以下来源构建：
1. Pi SDK 的模型注册表
2. `~/.openclaw/models.json` - 用户配置的模型
3. 内联配置的提供商模型

#### 模型目录条目

```typescript
interface ModelCatalogEntry {
  id: string;                      // 模型 ID
  name: string;                    // 显示名称
  provider: string;                // 提供商
  contextWindow?: number;          // 上下文窗口大小
  reasoning?: boolean;             // 是否支持推理
  input?: Array<"text" | "image">; // 输入类型
}
```

#### 模型目录加载流程

```
调用 loadModelCatalog()
        │
        ▼
检查缓存
        │
   ├─ 有缓存 ──▶ 返回缓存结果
   │
   └─ 无缓存 ──▶ 加载配置
        │
        ▼
确保 models.json 存在
        │
        ▼
加载 Pi SDK
        │
        ▼
创建 ModelRegistry
   ├─ auth.json 路径
   └─ models.json 路径
        │
        ▼
获取所有模型条目
        │
        ▼
过滤和规范化数据
   ├─ 过滤空 ID
   ├─ 过滤空 provider
   └─ 规范化名称
        │
        ▼
排序（按 provider 和 name）
        │
        ▼
缓存结果
        │
        ▼
返回模型目录
```

#### 模型目录缓存

模型目录在内存中缓存，避免重复加载：

```typescript
// 首次加载
const catalog = await loadModelCatalog();

// 使用缓存
const cached = await loadModelCatalog();

// 强制重新加载
const fresh = await loadModelCatalog({ useCache: false });
```

#### 视觉能力检查

```typescript
// 检查模型是否支持图像输入
import { modelSupportsVision, findModelInCatalog } from "openclaw/agents";

const catalog = await loadModelCatalog();
const model = findModelInCatalog(catalog, "anthropic", "claude-opus-4-5");
if (modelSupportsVision(model)) {
  // 可以发送图片
}
```

## 二、认证系统

### 2.1 认证配置文件

**文件**：`src/agents/auth-profiles/`

认证配置文件存储在 `~/.openclaw/auth-profiles.json`：

```json
{
  "profiles": {
    "claude-pro": {
      "type": "oauth",
      "provider": "anthropic",
      "email": "user@example.com",
      "oauthToken": "...",
      "lastUsed": 1704067200000,
      "failures": 0
    },
    "gpt-key": {
      "type": "api_key",
      "provider": "openai",
      "apiKey": "sk-..."
    }
  }
}
```

### 2.2 API 密钥解析优先级

**文件**：`src/agents/model-auth.ts`

```
1. auth-profiles.json (存储配置)
   │
   ├─> OAuth token
   └─> API key
   │
   ▼ (未找到)
2. 环境变量
   │
   ├─> ANTHROPIC_API_KEY / ANTHROPIC_OAUTH_TOKEN
   ├─> OPENAI_API_KEY
   ├─> GEMINI_API_KEY
   └─> ...
   │
   ▼ (未找到)
3. models.json (提供商配置)
   │
   └─> 自定义 apiKey
   │
   ▼ (未找到)
4. AWS SDK (Bedrock)
   │
   └─> AWS_BEARER_TOKEN / AWS_ACCESS_KEY_ID + AWS_SECRET_ACCESS_KEY
```

### 2.3 认证模式

```typescript
type AuthMode =
  | "api-key"     // 标准 API 密钥
  | "oauth"       // OAuth 令牌 (Anthropic, OpenAI ChatGPT)
  | "token"       // 令牌 (某些提供商专用)
  | "aws-sdk";    // AWS Bedrock
```

### 2.4 配置文件轮换

当有多个认证配置文件时：

```typescript
// 轮换顺序
function resolveAuthProfileOrder(params: {
  cfg: OpenClawConfig;
  store: AuthProfileStore;
  provider: string;
  preferredProfile?: string;
}): string[] {
  // 1. 用户指定的配置（如果未在冷却期）
  // 2. 配置文件配置的顺序
  // 3. 最后使用时间排序
  // 4. 过滤冷却期内的配置
}
```

## 三、会话管理

### 3.1 SessionManager

**来源**：`@mariozechner/pi-coding-agent`

SessionManager 负责：
- 持久化会话历史
- 管理消息树结构
- 处理工具调用和结果

### 3.2 会话文件

```
~/.openclaw/sessions/
├── main.json              # 主代理会话
├── main:telegram-123.json # Telegram 特定会话
└── ...
```

### 3.3 历史消息处理

**文件**：`src/agents/pi-embedded-runner/run/attempt.ts`

```typescript
// 1. 加载会话
const session = createAgentSession({
  sessionManager,
  model,
  tools,
  customTools,
});

// 2. 应用系统提示
applySystemPromptOverrideToSession(session, systemPromptText);

// 3. 清理历史消息
const sanitized = sanitizeSessionHistory({
  messages: session.messages,
  modelApi: model.api,
  provider,
  sessionManager,
});

// 4. 限制历史轮数
const limited = limitHistoryTurns(
  sanitized,
  getDmHistoryLimitFromSessionKey(sessionKey, config)
);

// 5. 应用到会话
session.agent.replaceMessages(limited);
```

## 四、工具系统

### 4.1 工具定义

**文件**：`src/agents/pi-tools.ts`

```typescript
function createOpenClawCodingTools(params: ToolParams): ToolDefinition[] {
  return [
    // Bash 命令执行
    {
      name: "bash.exec",
      description: "Execute shell commands",
      parameters: {
        type: "object",
        properties: {
          command: { type: "string" },
          cwd: { type: "string" },
        },
      },
    },
    // 浏览器操作
    {
      name: "browser.navigate",
      description: "Navigate to a URL",
      parameters: { /* ... */ },
    },
    // 画布操作
    {
      name: "canvas.push",
      description: "Push content to canvas",
      parameters: { /* ... */ },
    },
    // 会话管理
    {
      name: "sessions.switch",
      description: "Switch to another session",
      parameters: { /* ... */ },
    },
    // ... 更多工具
  ];
}
```

### 4.2 工具调用流程

```
LLM 返回 <tool>...</tool>
       │
       ▼
┌─────────────────────────────────────────┐
│     解析工具调用                           │
│  - 工具名称                               │
│  - 参数（JSON）                           │
└─────────────────┬───────────────────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  权限检查       │
         │  - exec 批准    │
         │  - 沙箱限制    │
         └─────┬─────────────┘
               │
               ▼
      ┌──────────────────┐
      │   执行工具        │
      │                   │
      │ ┌─────────────┐ │
      │ │ bash.exec   │ │
      │ │ browser.*   │ │
      │ │ canvas.*    │ │
      │ │ ...         │ │
      │ └─────────────┘ │
      └──────────────────┘
               │
               ▼
      ┌──────────────────┐
      │   返回结果        │
      │  (toolResult)    │
      └───────┬──────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│     将结果注入回 LLM 上下文                │
│  <result>...</result>                      │
└─────────────────────────────────────────┘
                  │
                  ▼
            LLM 继续生成
```

## 五、LLM 调用核心

### 5.1 调用入口

**文件**：`src/agents/pi-embedded-runner/run/attempt.ts`

```typescript
// 设置流式函数
activeSession.agent.streamFn = streamSimple;

// 发送提示（支持图片）
if (images.length > 0) {
  await abortable(activeSession.prompt(prompt, { images }));
} else {
  await abortable(activeSession.prompt(prompt));
}
```

### 5.2 流式响应处理

```typescript
// 订阅会话事件
const subscription = subscribeEmbeddedPiSession({
  session: activeSession,
  runId,
  onPartialReply: (text) => {
    // 文本片段
    emitAgentEvent({ runId, stream: "assistant", data: { delta: text } });
  },
  onBlockReply: (block) => {
    // 工具调用块
    // <tool>...</tool>
  },
  onReasoningStream: (text) => {
    // 推理内容（thinking）
    emitAgentEvent({ runId, stream: "reasoning", data: { text } });
  },
  onToolResult: (result) => {
    // 工具执行结果
  },
});
```

#### 代理事件架构

```typescript
interface AgentEvent {
  runId: string;                  // 运行 ID
  seq: number;                    // 序列号
  stream: string;                 // 流名称
  ts: number;                     // 时间戳
  data: Record<string, unknown>;  // 事件数据
}
```

#### 流类型

| 流名称 | 描述 | 数据结构 |
|---------|------|----------|
| `assistant` | 文本响应片段 | `{ delta: string }` |
| `reasoning` | 推理内容 | `{ text: string }` |
| `status` | 状态更新 | `{ status: string }` |
| `error` | 错误信息 | `{ error: string }` |
| `tool` | 工具调用 | `{ tool: string, params: unknown }` |
| `toolResult` | 工具结果 | `{ result: unknown }` |

#### WebSocket 事件流

```
网关                           客户端
 │                               │
 │── event: agent.chat ──────────▶│
 │  { runId, seq, stream: "status",  │
 │    data: { status: "started" } } │
 │                               │
 │── event: agent.chat ──────────▶│
 │  { runId, seq, stream: "reasoning",  │
 │    data: { text: "..." } }    │
 │                               │
 │── event: agent.chat ──────────▶│
 │  { runId, seq, stream: "assistant",  │
 │    data: { delta: "Hello" } } │
 │                               │
 │── event: agent.chat ──────────▶│
 │  { runId, seq, stream: "assistant",  │
 │    data: { delta: " world" } } │
 │                               │
 │── event: agent.chat ──────────▶│
 │  { runId, seq, stream: "status",  │
 │    data: { status: "done" } }  │
```

### 5.3 提供商适配

Pi SDK 通过 `Api` 接口适配不同提供商：

```typescript
// Anthropic
interface Api {
  chat(params: ChatParams): AsyncGenerator<ChatChunk>;
  // ...
}

// 实现
// - @mariozechner/pi-ai 包含 Anthropic、OpenAI、Google 等适配
// - 自定义提供商可通过 models.json 配置
```

## 六、完整调用流程图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      单次 LLM 调用完整流程                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. 收到用户请求                                                              │
│     │                                                                        │
│     ▼                                                                        │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ 2. runEmbeddedPiAgent 入口                                           │  │
│  │    src/agents/pi-embedded-runner/run.ts                               │  │
│  │                                                                          │  │
│  │    ├─> 解析 provider/model                                            │  │
│  │    │   - resolveModel() → Model 对象                                 │  │
│  │    │                                                                  │  │
│  │    ├─> 上下文窗口检查                                                  │  │
│  │    │   - resolveContextWindowInfo()                                   │  │
│    │   │   - 小于最小值则拒绝                                           │  │
│  │    │                                                                  │  │
│  │    ├─> 认证配置文件轮换开始                                          │  │
│  │    │   - resolveAuthProfileOrder()                                  │  │
│  │    │   - 按优先级排序                                               │  │
│  │    │   │                                                          │  │
│  │    │   ▼                                                          │  │
│  │    │   ┌─────────────────────────────────────────────────────┐   │  │
│  │    │   │  对每个配置文件（按顺序）:                            │   │  │
│  │    │   │                                                         │   │  │
│  │    │   │  1. 检查冷却期 ────────┐                                │   │  │
│  │    │   │                         │                                │   │  │
│  │    │   │  2. 解析 API Key        ▼                                │   │  │
│    │   │   │    ├─> auth-profiles.json │                               │   │  │
│  │    │   │    ├─> 环境变量         │                               │   │  │
│  │   │   │    └─> models.json      │                               │   │  │
│  │    │   │                         │                                │   │  │
│  │    │   │  3. 设置运行时密钥        ▼                                │   │  │
│  │   │   │    authStorage.setRuntimeApiKey(provider, apiKey)          │   │  │
│  │    │   │                                                         │   │  │
│  │    │   │  4. 调用 runEmbeddedAttempt()│                                │   │  │
│  │   │   │                         │                                │   │  │
│  │    │   │  5. 处理结果 ┌─────────────┴─┐                             │   │  │
│  │   │   │            │                 │                             │   │  │
│  │   │   │            ▼                 ▼                             │   │  │
│  │   │   │       ┌─────────┐      ┌─────────┐                            │   │  │
│  │   │   │       │ 成功   │      │ 失败    │                            │   │  │
│   │   │   │       └────┬───┘      └────┬───┘                            │   │  │
│   │   │   │            │                 │                                │   │  │
│   │   │   │            ▼                 ▼                                │   │  │
│   │   │   │      返回响应        标记失败 + 下一个                        │   │  │
│   │   │   │                       重新开始                            │   │  │
│  │   │   └─────────────────────────────────────────────────────────┘   │  │
│  │    └─────────────────────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────┘
```

## 七、故障转移与错误处理

### 7.1 错误分类

**文件**：`src/agents/pi-embedded-helpers/errors.ts`

| 错误类型 | 检测方式 | 处理 |
|---------|----------|------|
| **认证错误** | 401, "unauthorized" | 切换认证配置文件 |
| **速率限制** | 429, "rate limit" | 冷却 + 切换 |
| **上下文溢出** | "context overflow" | 会话压缩 |
| **超时** | 请求超时 | 切换配置文件 |
| **不支持的功能** | 错误消息匹配 | 降低功能级别 |

### 7.2 故障转移流程

```typescript
// 简化的故障转移逻辑
while (profileIndex < profileCandidates.length) {
  const profile = profileCandidates[profileIndex];

  try {
    // 尝试使用此配置
    apiKeyInfo = await resolveApiKeyForProfile(profile);
    await applyApiKeyInfo(profile);

    // 调用 LLM
    result = await runLLM(model, apiKeyInfo, prompt);

    // 成功 - 标记配置为良好
    await markAuthProfileGood(profile);
    break;

  } catch (error) {
    const reason = classifyError(error);

    if (reason === "auth" || reason === "rate_limit") {
      // 标记配置失败
      await markAuthProfileFailure(profile, reason);

      // 尝试下一个配置
      profileIndex++;
      continue;
    }

    // 其他错误直接抛出
    throw error;
  }
}
```

### 7.3 模型级故障转移

```typescript
// 配置示例
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-opus-4-5",
        fallbacks: [
          "anthropic/claude-sonnet-4-5",
          "openai/gpt-5.2"
        ]
      }
    }
  }
}

// 执行
try {
  result = await runWithModel(primaryModel);
} catch (error) {
  if (isFailoverError(error) && fallbacks.length > 0) {
    for (const fallback of fallbacks) {
      try {
        result = await runWithModel(fallback);
        break;
      } catch (e) {
        continue;
      }
    }
  }
}
```

## 八、OpenAI 兼容接口

**文件**：`src/gateway/openai-http.ts`

OpenClaw 提供 OpenAI 兼容的 HTTP 接口：

```
POST /v1/chat/completions
Authorization: Bearer <gateway-token>
Content-Type: application/json

{
  "model": "gpt-4",
  "messages": [
    {"role": "system", "content": "You are..."},
    {"role": "user", "content": "Hello"}
  ],
  "stream": true
}
```

**转换流程**：
1. OpenAI 格式消息 → OpenClaw 内部格式
2. 调用 `agentCommand` 执行
3. OpenClaw 响应 → OpenAI 格式流式响应

## 九、关键文件索引

| 功能 | 文件路径 |
|------|----------|
| **模型选择** | `src/agents/model-selection.ts` |
| **模型目录** | `src/agents/model-catalog.ts` |
| **认证解析** | `src/agents/model-auth.ts` |
| **认证配置文件** | `src/agents/auth-profiles/` |
| **主运行器** | `src/agents/pi-embedded-runner/run.ts` |
| **单次尝试** | `src/agents/pi-embedded-runner/run/attempt.ts` |
| **模型解析** | `src/agents/pi-embedded-runner/model.ts` |
| **工具定义** | `src/agents/pi-tools.ts` |
| **会话管理** | Pi SDK `SessionManager` |
| **OpenAI 接口** | `src/gateway/openai-http.ts` |
| **故障转移** | `src/agents/failover-error.ts` |
| **错误分类** | `src/agents/pi-embedded-helpers/` |

## 十、调试技巧

### 查看 LLM 调用详情

```bash
# 启用详细日志
openclaw gateway --verbose

# 检查认证配置
openclaw models auth

# 检查模型状态
openclaw models list

# 测试 LLM 调用
openclaw agent --message "测试" --thinking high
```

### 日志位置

- **Gateway 日志**：`tail -f ~/.openclaw/gateway.log`
- **Payload 日志**：设置 `ANTHROPIC_LOG_PAYLOAD=1`
- **会话文件**：`~/.openclaw/agents/<agentId>/sessions/*.jsonl`
- **认证配置**：`~/.openclaw/auth-profiles.json`
- **模型配置**：`~/.openclaw/models.json`

### 常见问题排查

#### 1. 认证失败 (401)

**症状**：
```
Error: 401 Unauthorized
```

**排查步骤**：
```bash
# 检查认证配置文件
cat ~/.openclaw/auth-profiles.json

# 检查环境变量
echo $ANTHROPIC_API_KEY
echo $OPENAI_API_KEY

# 测试认证配置
openclaw models auth
```

**解决方案**：
1. 确认 API 密钥有效
2. 运行 `openclaw login` 重新认证
3. 检查 `auth-profiles.json` 中的 `failures` 字段

#### 2. 速率限制 (429)

**症状**：
```
Error: 429 Rate limit exceeded
```

**排查步骤**：
```bash
# 查看配置文件冷却状态
cat ~/.openclaw/auth-profiles.json | jq '.profiles'
```

**解决方案**：
1. 等待冷却期结束（通常 5-10 分钟）
2. 配置多个认证配置文件实现轮换
3. 降低请求频率

#### 3. 上下文溢出

**症状**：
```
Error: Context length exceeded
```

**解决方案**：
```json
{
  "agents": {
    "defaults": {
      "dmHistoryLimit": 50,
      "groupHistoryLimit": 20
    }
  }
}
```

#### 4. 模型不可用

**症状**：
```
Error: Model not found: xxx
```

**排查步骤**：
```bash
# 列出所有可用模型
openclaw models list

# 检查模型目录
cat ~/.openclaw/models.json
```

### 性能优化

#### 1. 减少历史消息

```json
{
  "agents": {
    "defaults": {
      "dmHistoryLimit": 10,
      "groupHistoryLimit": 5
    }
  }
}
```

#### 2. 使用更快的模型

```json
{
  "agents": {
    "fast": {
      "model": "anthropic/claude-haiku-4-5"
    }
  }
}
```

#### 3. 调整思维级别

```bash
# 使用低思维级别（更快）
openclaw agent --message "简单问题" --thinking low

# 使用高思维级别（更深入但更慢）
openclaw agent --message "复杂问题" --thinking high
```

### 高级调试

#### 查看原始 LLM 请求

```bash
# 启用请求日志
export ANTHROPIC_LOG_PAYLOAD=1
openclaw gateway --verbose

# 查看发送到 LLM 的原始提示
cat ~/.openclaw/agents/main/sessions/*.jsonl | jq '.messages[-1]'
```

#### 检查会话状态

```bash
# 列出所有会话
ls -la ~/.openclaw/agents/main/sessions/

# 查看最新会话
tail -n 1 ~/.openclaw/agents/main/sessions/*.jsonl | jq '.'
```

#### 监控网关连接

```bash
# 检查网关状态
openclaw channels status --probe

# 查看 WebSocket 连接
ss -ltnp | rg 18789
```

### 调试命令速查表

| 命令 | 用途 |
|------|------|
| `openclaw models list` | 列出可用模型 |
| `openclaw models auth` | 检查认证状态 |
| `openclaw channels status` | 查看渠道状态 |
| `openclaw config get <key>` | 获取配置值 |
| `openclaw sessions list` | 列出所有会话 |
| `openclaw doctor` | 系统健康检查 |

## 延伸阅读

- **[术语表](../10-glossary.md)** - 项目术语定义
- **[架构设计](../02-architecture.md)** - 系统架构
- **[代理系统](./04-core-modules/agent-system.md)** - 代理详情
- **[配置系统](./04-core-modules/config-system.md)** - 配置说明
