# 扩展性

OpenClaw 的设计强调可扩展性，提供多个扩展点供开发者定制和扩展功能。

## 扩展点概览

```
┌─────────────────────────────────────────────────────────────┐
│                      OpenClaw 扩展点                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌───────────────────────────────────────────────────┐     │
│  │                   插件系统                        │     │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐│     │
│  │  │ 渠道    │ │ 工具    │ │ 钩子    │ │ 提供商  ││     │
│  │  │ 插件    │ │ 插件    │ │ 插件    │ │ 插件    ││     │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘│     │
│  └───────────────────────────────────────────────────┘     │
│                                                             │
│  ┌───────────────────────────────────────────────────┐     │
│  │                   技能系统                        │     │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐             │     │
│  │  │ 捆绑    │ │ 托管    │ │ 工作区  │             │     │
│  │  │ 技能    │ │ 技能    │ │ 技能    │             │     │
│  │  └─────────┘ └─────────┘ └─────────┘             │     │
│  └───────────────────────────────────────────────────┘     │
│                                                             │
│  ┌───────────────────────────────────────────────────┐     │
│  │                   配置系统                        │     │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐             │     │
│  │  │ 全局    │ │ 代理    │ │ 渠道    │             │     │
│  │  │ 配置    │ │ 配置    │ │ 配置    │             │     │
│  │  └─────────┘ └─────────┘ └─────────┘             │     │
│  └───────────────────────────────────────────────────┘     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 添加新渠道

### 渠道插件模板

```typescript
// extensions/my-channel/src/index.ts
import type { OpenClawPlugin, ChannelPlugin } from "openclaw/plugin-sdk";

const channel: ChannelPlugin = {
    id: "my-channel",
    name: "My Channel",
    capabilities: {
        chatTypes: ["direct", "group"],
        nativeCommands: true,
        blockStreaming: false,
    },

    // 启动渠道
    start: async () => {
        console.log("Starting My Channel");
        // 初始化连接
    },

    // 停止渠道
    stop: async () => {
        console.log("Stopping My Channel");
        // 清理资源
    },

    // 发送消息
    send: async (message) => {
        // 发送到平台
    },
};

const plugin: OpenClawPlugin = {
    id: "my-channel",
    name: "My Channel Plugin",
    version: "1.0.0",
    setup: (api) => {
        api.registerChannel(channel);
    },
};

export default plugin;
```

### 完整渠道插件示例

以下是一个完整的渠道插件示例，包含消息接收和发送：

```typescript
// extensions/my-channel/src/index.ts
import type { OpenClawPlugin, ChannelPlugin } from "openclaw/plugin-sdk";

// 渠道状态
let isConnected = false;

// 消息处理函数
async function handleMessage(from: string, text: string) {
    // 通过网关发送消息到代理
    const gateway = await getGatewayClient();
    await gateway.send({
        type: "req",
        id: generateId(),
        method: "agent.send",
        params: {
            to: from,
            message: text,
            channel: "my-channel",
            idempotencyKey: generateId(),
        },
    });
}

// 响应处理函数
async function handleResponse(to: string, text: string) {
    // 发送响应到平台
    await sendToPlatform(to, text);
}

const channel: ChannelPlugin = {
    id: "my-channel",
    name: "My Custom Channel",
    version: "1.0.0",

    capabilities: {
        chatTypes: ["direct", "group"],
        nativeCommands: true,
        blockStreaming: false, // 支持流式输出
        polls: false,
        reactions: true,
        media: true,
        threads: false,
    },

    // 启动渠道
    start: async (api) => {
        api.logger.info("Starting My Channel");

        try {
            // 初始化平台客户端
            await initializeClient();

            // 监听消息事件
            client.on("message", async (msg) => {
                api.logger.debug("Received message", { from: msg.from });
                await handleMessage(msg.from, msg.text);
            });

            isConnected = true;
            api.logger.info("My Channel started successfully");
        } catch (error) {
            api.logger.error("Failed to start My Channel", { error });
            throw error;
        }
    },

    // 停止渠道
    stop: async (api) => {
        api.logger.info("Stopping My Channel");

        // 断开客户端连接
        await client.disconnect();
        isConnected = false;

        api.logger.info("My Channel stopped");
    },

    // 发送消息
    send: async (message, api) => {
        if (!isConnected) {
            throw new Error("Channel not connected");
        }

        api.logger.debug("Sending message", { to: message.to });

        try {
            // 处理不同类型的内容
            if (message.type === "text") {
                await client.sendText(message.to, message.content);
            } else if (message.type === "media") {
                await client.sendMedia(message.to, message.mediaUrl);
            } else if (message.type === "reaction") {
                await client.sendReaction(message.to, message.emoji);
            }

            api.logger.debug("Message sent successfully");
        } catch (error) {
            api.logger.error("Failed to send message", { error });
            throw error;
        }
    },

    // 健康检查
    healthCheck: async () => {
        return {
            healthy: isConnected,
            details: {
                connected: isConnected,
                lastMessage: client.lastMessageTime,
            },
        };
    },
};

const plugin: OpenClawPlugin = {
    id: "my-channel",
    name: "My Channel Plugin",
    version: "1.0.0",

    setup: (api) => {
        // 注册渠道
        api.registerChannel(channel);

        // 注册自定义工具
        api.registerTool({
            name: "my_channel_custom",
            description: "执行 My Channel 特定操作",
            parameters: {
                type: "object",
                properties: {
                    action: { type: "string", enum: ["status", "stats"] },
                },
            },
            execute: async (params) => {
                if (params.action === "status") {
                    return { connected: isConnected };
                } else if (params.action === "stats") {
                    return { messages: client.messageCount };
                }
            },
        });

        // 注册钩子
        api.registerHook("agent:beforeExecution", async (context) => {
            api.logger.info("Agent executing", {
                channel: context.channel,
                user: context.user,
            });
        });
    },
};

export default plugin;

// 辅助函数
function generateId(): string {
    return `${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
}

async function initializeClient() {
    // 初始化平台客户端
    // ...
}

async function sendToPlatform(to: string, text: string) {
    // 发送到平台
    // ...
}
```

### 渠道元数据

在 `src/channels/registry.ts` 中添加渠道元数据：

```typescript
const CHAT_CHANNEL_META: Record<ChatChannelId, ChannelMeta> = {
    // ...
    mychannel: {
        id: "mychannel",
        label: "My Channel",
        detailLabel: "My Channel",
        docsPath: "/channels/mychannel",
        docsLabel: "mychannel",
        blurb: "My custom channel integration.",
        systemImage: "message",
    },
};
```

### 配置架构

定义渠道配置类型：

```typescript
interface MyChannelConfig {
    enabled?: boolean;
    accounts?: Record<
        string,
        {
            token: string;
            dm?: {
                policy: "pairing" | "open";
                allowFrom?: string[];
            };
        }
    >;
}
```

## 添加新工具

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
            name: "my_custom_tool",
            description: "执行自定义操作",
            parameters: {
                type: "object",
                properties: {
                    input: {
                        type: "string",
                        description: "输入数据",
                    },
                    options: {
                        type: "object",
                        description: "可选参数",
                    },
                },
                required: ["input"],
            },
            execute: async (params) => {
                // 工具实现
                return {
                    success: true,
                    output: `处理结果: ${params.input}`,
                };
            },
        });
    },
};

export default plugin;
```

## 添加新钩子

### 钩子插件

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
                    message: context.message?.slice(0, 100),
                });
            },
            {
                name: "log-agent-execution",
                description: "记录代理执行事件",
            },
        );

        // 消息发送前钩子
        api.registerHook(
            "channel:beforeSend",
            async (context) => {
                api.logger.info("即将发送消息", {
                    channelId: context.channelId,
                    target: context.target,
                });
            },
            {
                name: "log-outbound-messages",
                description: "记录出站消息",
            },
        );
    },
};

export default plugin;
```

### 可用钩子事件

| 事件                    | 触发时机   |
| ----------------------- | ---------- |
| `agent:beforeExecution` | 代理执行前 |
| `agent:afterExecution`  | 代理执行后 |
| `channel:beforeSend`    | 发送消息前 |
| `channel:afterSend`     | 发送消息后 |
| `config:changed`        | 配置更改   |
| `gateway:started`       | 网关启动   |
| `gateway:stopped`       | 网关停止   |

## 添加新模型提供商

### 提供商插件

```typescript
// extensions/my-provider/src/index.ts
import type { OpenClawPlugin, ProviderPlugin } from "openclaw/plugin-sdk";

const provider: ProviderPlugin = {
    id: "my-provider",
    name: "My Provider",
    models: ["my-model-1", "my-model-2"],

    authenticate: async () => {
        // 认证逻辑
    },
};

const plugin: OpenClawPlugin = {
    id: "my-provider",
    name: "My Provider Plugin",
    version: "1.0.0",
    setup: (api) => {
        api.registerProvider(provider);
    },
};

export default plugin;
```

## 创建自定义技能

### Shell 技能

```bash
#!/usr/bin/env bash
#
# @name Check Weather
# @description 检查当前位置的天气
# @emoji 🌤️
# @skillKey weather-check
#

location="${1:-}"
if [ -z "$location" ]; then
  location="?format=3"
else
  location="$location?format=3"
fi

curl -s "wttr.in/$location"
```

### Node.js 技能

```javascript
#!/usr/bin/env node
/**
 * @name Data Summarizer
 * @description 总结输入的数据
 * @emoji 📊
 * @skillKey data-summarizer
 * @primaryEnv node
 */

const input = process.argv[2] || "";

// 简单的字数统计
const words = input.split(/\s+/).filter((w) => w.length > 0);
const lines = input.split("\n").filter((l) => l.trim().length > 0);

console.log(`统计结果:`);
console.log(`- 字符数: ${input.length}`);
console.log(`- 单词数: ${words.length}`);
console.log(`- 行数: ${lines.length}`);
```

## 添加网关方法

### 自定义 RPC 方法

```typescript
// extensions/my-method/src/index.ts
import type { OpenClawPlugin } from "openclaw/plugin-sdk";

const plugin: OpenClawPlugin = {
    id: "my-method",
    name: "My Gateway Method",
    version: "1.0.0",
    setup: (api) => {
        api.registerGatewayMethod("my.customMethod", async (params) => {
            // 方法实现
            return {
                success: true,
                data: "结果",
            };
        });
    },
};

export default plugin;
```

## 添加 HTTP 路由

### 自定义 HTTP 端点

```typescript
// extensions/my-route/src/index.ts
import type { OpenClawPlugin } from "openclaw/plugin-sdk";

const plugin: OpenClawPlugin = {
    id: "my-route",
    name: "My HTTP Route",
    version: "1.0.0",
    setup: (api) => {
        api.registerHttpRoute({
            path: "/my-custom-endpoint",
            handler: async (req) => {
                return {
                    status: 200,
                    headers: { "Content-Type": "application/json" },
                    body: JSON.stringify({ message: "Hello" }),
                };
            },
        });
    },
};

export default plugin;
```

## 不建议修改的核心路径

以下部分不建议直接修改，应使用扩展机制：

| 组件         | 原因       | 扩展方式   |
| ------------ | ---------- | ---------- |
| 核心协议     | 破坏兼容性 | 使用插件   |
| WebSocket 帧 | 破坏兼容性 | 添加新方法 |
| 渠道注册表   | 核心稳定性 | 渠道插件   |
| 代理类型     | 核心稳定性 | 自定义技能 |

## 扩展最佳实践

1. **使用插件系统**：优先创建插件而非修改核心
2. **保持隔离**：插件不应直接依赖其他插件
3. **错误处理**：插件错误不应导致核心崩溃
4. **配置驱动**：通过配置暴露可定制选项
5. **文档齐全**：为扩展编写清晰的文档

## 扩展开发工具

### 插件 SDK

```bash
npm install openclaw/plugin-sdk
```

### 类型定义

```typescript
import type {
    OpenClawPlugin,
    OpenClawPluginApi,
    ChannelPlugin,
    ProviderPlugin,
} from "openclaw/plugin-sdk";
```

## 测试扩展

```bash
# 开发模式启动网关（支持热重载）
pnpm gateway:watch

# 测试插件
pnpm test -- extensions/my-plugin
```

## 延伸阅读

- **[术语表](../10-glossary.md)** - 插件相关术语定义
- **[LLM 调用详解](./09-llm-invocation.md)** - 提供商插件开发
- **[插件系统](./04-core-modules/plugin-system.md)** - 插件系统详情
- **[渠道系统](./04-core-modules/channel-system.md)** - 渠道插件
- **[工具与技能](./04-core-modules/tools-and-skills.md)** - 工具和技能
