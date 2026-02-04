# 插件系统

插件系统是 OpenClaw 可扩展性的核心，允许添加新渠道、工具、钩子和其他功能而无需修改核心代码。

## 架构概览

```
┌─────────────────────────────────────────────────────────────┐
│                      插件系统架构                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌───────────────────────────────────────────────┐        │
│   │            插件注册表 (Registry)              │        │
│   │          src/plugins/registry.ts              │        │
│   └───────────────────┬───────────────────────────┘        │
│                       │                                    │
│       ┌───────────────┼───────────────┐                    │
│       ▼               ▼               ▼                    │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                │
│  │ 渠道    │    │ 工具    │    │ 钩子    │                │
│  │插件     │    │插件     │    │插件     │                │
│  └─────────┘    └─────────┘    └─────────┘                │
│       │               │               │                    │
│       ▼               ▼               ▼                    │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                │
│  │提供商   │    │服务     │    │命令     │                │
│  │插件     │    │插件     │    │插件     │                │
│  └─────────┘    └─────────┘    └─────────┘                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 插件类型

### 1. 渠道插件

添加新的消息平台支持。

```typescript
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

### 2. 工具插件

为代理添加新工具。

```typescript
interface OpenClawPluginToolFactory {
  (context: OpenClawPluginToolContext): AnyAgentTool;
}
```

### 3. 钩子插件

添加生命周期钩子。

```typescript
interface PluginHookOptions {
  name?: string;
  description?: string;
  entry?: HookEntry;
  register?: boolean;
}
```

#### 可用的钩子事件

**命令钩子**：
- `command:new` - 新会话创建
- `command:reset` - 会话重置
- `command:stop` - 会话停止

**会话钩子**：
- `session:start` - 会话开始
- `session:end` - 会话结束

**代理钩子**：
- `agent:beforeExecution` - 代理执行前
- `agent:afterExecution` - 代理执行后
- `agent:bootstrap` - 代理初始化

**网关钩子**：
- `gateway:started` - 网关启动
- `gateway:stopped` - 网关停止

**渠道钩子**：
- `channel:beforeSend` - 发送消息前
- `channel:afterSend` - 发送消息后

**配置钩子**：
- `config:changed` - 配置更改

#### 钩子插件示例

```typescript
// extensions/my-hook/src/index.ts
import type { OpenClawPlugin } from "openclaw/plugin-sdk";

const plugin: OpenClawPlugin = {
  id: "my-hook",
  name: "My Hook",
  version: "1.0.0",

  setup: (api) => {
    // 代理执行前钩子
    api.registerHook(
      "agent:beforeExecution",
      async (context) => {
        api.logger.info("代理即将执行", {
          agentId: context.agentId,
          message: context.message?.slice(0, 100)
        });
      },
      {
        name: "log-agent-execution",
        description: "记录代理执行事件"
      }
    );

    // 消息发送前钩子
    api.registerHook(
      "channel:beforeSend",
      async (context) => {
        api.logger.info("即将发送消息", {
          channelId: context.channelId,
          target: context.target
        });
      },
      {
        name: "log-outbound-messages",
        description: "记录出站消息"
      }
    );
  },
};

export default plugin;
```

### 4. 提供商插件

添加新的 AI 模型提供商。

```typescript
interface ProviderPlugin {
  id: string;
  name: string;
  models: string[];
  authenticate?: () => Promise<void>;
}
```

### 5. 服务插件

添加后台服务。

```typescript
interface OpenClawPluginService {
  id: string;
  start: () => Promise<void>;
  stop?: () => Promise<void>;
}
```

## 插件注册表

**文件**：`src/plugins/registry.ts`

注册表是插件系统的核心：

```typescript
interface PluginRegistry {
  plugins: PluginRecord[];
  tools: PluginToolRegistration[];
  hooks: PluginHookRegistration[];
  typedHooks: TypedPluginHookRegistration[];
  channels: PluginChannelRegistration[];
  providers: PluginProviderRegistration[];
  gatewayHandlers: GatewayRequestHandlers;
  httpHandlers: PluginHttpRegistration[];
  httpRoutes: PluginHttpRouteRegistration[];
  cliRegistrars: PluginCliRegistration[];
  services: PluginServiceRegistration[];
  commands: PluginCommandRegistration[];
  diagnostics: PluginDiagnostic[];
}
```

## 插件 API

**文件**：`src/plugins/types.ts`

插件通过 API 与系统交互：

```typescript
interface OpenClawPluginApi {
  // 元数据
  id: string;
  name: string;
  version?: string;
  description?: string;

  // 配置
  config: OpenClawConfig;
  pluginConfig?: Record<string, unknown>;

  // 运行时
  runtime: PluginRuntime;
  logger: PluginLogger;

  // 注册方法
  registerTool: (tool, opts?) => void;
  registerHook: (events, handler, opts?) => void;
  registerChannel: (registration) => void;
  registerProvider: (provider) => void;
  registerGatewayMethod: (method, handler) => void;
  registerHttpHandler: (handler) => void;
  registerHttpRoute: (params) => void;
  registerCli: (registrar, opts?) => void;
  registerService: (service) => void;
  registerCommand: (command) => void;

  // 工具
  resolvePath: (input: string) => string;
  on: (hookName, handler, opts?) => void;
}
```

## 插件加载

**文件**：`src/plugins/load.ts`

### 加载流程

```
1. 扫描扩展目录 (extensions/*)
         │
         ▼
2. 读取每个扩展的 package.json
         │
         ▼
3. 执行扩展入口点
         │
         ▼
4. 调用插件注册函数
         │
         ▼
5. 存储到全局注册表
```

### 运行时状态

**文件**：`src/plugins/runtime.ts`

使用全局 Symbol 存储注册表：

```typescript
const REGISTRY_STATE = Symbol.for("openclaw.pluginRegistryState");

// 全局状态，跨模块共享
const state: RegistryState = globalThis[REGISTRY_STATE] || {
  registry: createEmptyRegistry(),
  key: null,
};
```

## 扩展目录结构

```
extensions/
├── my-channel/
│   ├── src/
│   │   └── index.ts          # 入口点
│   ├── package.json          # 扩展元数据
│   └── README.md
└── my-tool/
    ├── src/
    │   └── index.ts
    ├── package.json
    └── README.md
```

## 插件开发示例

### 渠道插件

```typescript
// extensions/my-channel/src/index.ts
import type { OpenClawPlugin } from "openclaw/plugin-sdk";

const plugin: OpenClawPlugin = {
  id: "my-channel",
  name: "My Channel",
  version: "1.0.0",

  setup: (api) => {
    api.registerChannel({
      id: "my-channel",
      name: "My Channel",
      capabilities: {
        chatTypes: ["direct", "group"],
        nativeCommands: true,
      },
      start: async () => {
        api.logger.info("My channel started");
      },
      send: async (message) => {
        // 发送消息逻辑
      },
    });
  },
};

export default plugin;
```

### 工具插件

```typescript
// extensions/my-tool/src/index.ts
import type { OpenClawPlugin } from "openclaw/plugin-sdk";

const plugin: OpenClawPlugin = {
  id: "my-tool",
  name: "My Tool",
  version: "1.0.0",

  setup: (api) => {
    api.registerTool({
      name: "my_tool",
      description: "My custom tool",
      parameters: {
        type: "object",
        properties: {
          input: { type: "string" }
        }
      },
      execute: async (params) => {
        return { result: `Processed: ${params.input}` };
      },
    });
  },
};

export default plugin;
```

### 钩子插件

```typescript
// extensions/my-hook/src/index.ts
import type { OpenClawPlugin } from "openclaw/plugin-sdk";

const plugin: OpenClawPlugin = {
  id: "my-hook",
  name: "My Hook",
  version: "1.0.0",

  setup: (api) => {
    api.registerHook(
      "agent:beforeExecution",
      async (context) => {
        api.logger.info("Agent executing", { sessionId: context.sessionId });
      },
      {
        name: "log-agent-execution",
        description: "Log agent execution events",
      }
    );
  },
};

export default plugin;
```

## 诊断系统

插件可以报告诊断信息：

```typescript
interface PluginDiagnostic {
  level: "info" | "warn" | "error";
  pluginId: string;
  source: string;
  message: string;
}
```

## 插件配置

插件可以定义配置架构：

```typescript
interface PluginConfigUiHint {
  type: "text" | "number" | "boolean" | "select";
  label: string;
  description?: string;
  default?: unknown;
  options?: Array<{ value: string; label: string }>;
}
```

## 热重载

开发模式下支持插件热重载：

```bash
pnpm gateway:watch
```

## 安全考虑

1. **依赖隔离**：插件依赖应独立于核心
2. **权限控制**：插件通过 API 访问系统功能
3. **错误隔离**：插件错误不影响核心稳定性

## 关键文件

| 文件 | 用途 |
|------|------|
| `src/plugins/registry.ts` | 插件注册表 |
| `src/plugins/runtime.ts` | 运行时状态 |
| `src/plugins/load.ts` | 插件加载 |
| `src/plugins/types.ts` | 类型定义 |
| `src/plugin-sdk/` | 插件 SDK |

## 延伸阅读

- **[LLM 调用详解](../09-llm-invocation.md)** - 提供商插件如何添加新的 LLM
- **[渠道系统](./channel-system.md)** - 渠道插件详情
- **[扩展性](../06-extensibility.md)** - 如何扩展系统
