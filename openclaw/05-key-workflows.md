# 关键流程

本文档详细说明 OpenClaw 中的重要执行流程。


## 1. 启动流程

### 网关启动

```
用户运行: openclaw gateway
       │
       ▼
1. 加载配置
   └─> src/config/config.ts
       │
       ▼
2. 初始化插件注册表
   └─> src/plugins/load.ts
       │   ├─ 扫描 extensions/*
       │   ├─ 加载每个扩展的 package.json
       │   └─ 执行扩展入口点
       │
       ▼
3. 注册内置组件
   └─> 核心工具、渠道、钩子
       │
       ▼
4. 启动启用的渠道
   └─> src/gateway/server-channels.ts
       │   ├─ telegram.start()
       │   ├─ whatsapp.start()
       │   └─ ...
       │
       ▼
5. 启动 WebSocket 服务器
   └─> src/gateway/server.ts
       │   └─ 监听 ws://127.0.0.1:18789
       │
       ▼
6. 运行启动脚本 (BOOT.md)
   └─> src/gateway/boot.ts
       │   └─ 执行一次性任务
       │
       ▼
7. 网关就绪
```

### 代码路径

**启动命令**：`src/commands/gateway.ts`

```typescript
export async function gatewayCommand(
  opts: GatewayOptions,
  runtime: RuntimeEnv,
  deps: CliDeps
): Promise<void> {
  // 1. 加载配置
  const cfg = await loadConfig();

  // 2. 初始化插件
  const registry = await createPluginRegistry(cfg);

  // 3. 启动渠道
  await startChannels(cfg, registry);

  // 4. 启动网关
  const server = createGatewayServer(cfg, registry);

  // 5. 运行启动脚本
  await runBootOnce({ cfg, deps, workspaceDir });

  // 6. 保持运行
  await waitForShutdown();
}
```

## 2. 消息处理流程

### 入站消息

```
1. 平台接收消息
   │
   ▼
2. 渠道插件处理
   │  └─> 例如: extensions/telegram/src/index.ts
   │
   ▼
3. 消息规范化
   │  └─> src/channels/plugins/normalize/telegram.ts
   │      └─> 统一用户 ID、消息 ID 格式
   │
   ▼
4. 发送到网关
   │  └─> WebSocket 帧: agent.chat
   │
   ▼
5. 网关接收
   │  └─> src/gateway/server-chat.ts
   │
   ▼
6. 会话解析
   │  └─> src/routing/session-key.ts
   │      └─> 确定目标代理和会话
   │
   ▼
7. 权限检查
   │  ├─> DM 策略检查
   │  └─> 允许列表验证
   │
   ▼
8. 路由到代理
   │  └─> src/gateway/server-methods/agent.ts
   │
   ▼
9. 代理执行
   │  ├─> CLI Agent 或 Pi Agent
   │  └─> 技能和工具调用
   │
   ▼
10. 响应生成
```

### 出站消息

```
1. 代理生成响应
   │
   ▼
2. 响应格式化
   │  └─> 应用渠道特定格式
   │
   ▼
3. 网关广播
   │  └─> 所有订阅的客户端接收
   │
   ▼
4. 渠道发送
   │  └─> src/channels/plugins/outbound/*
   │
   ▼
5. 平台传递
```

## 3. 插件加载流程

```
1. 扫描扩展目录
   │  └─> extensions/*/
   │
   ▼
2. 读取 package.json
   │  └─> 检查 openclaw 插件配置
   │
   ▼
3. 验证插件
   │  ├─> 检查依赖
   │  └─> 验证入口点
   │
   ▼
4. 执行入口点
   │  └─> import("extensions/*/src/index.ts")
   │
   ▼
5. 调用 setup 函数
   │  └─> plugin.setup(api)
   │
   ▼
6. 注册组件
   │  ├─> api.registerTool()
   │  ├─> api.registerChannel()
   │  ├─> api.registerHook()
   │  └─> ...
   │
   ▼
7. 存储到注册表
   │  └─> src/plugins/runtime.ts
   │      └─> 全局状态 (Symbol.for)
   │
   ▼
8. 插件就绪
```

**关键文件**：`src/plugins/load.ts`

## 4. 会话创建流程

```
1. 首次收到来自用户的消息
   │
   ▼
2. 解析会话密钥
   │  └─> src/routing/session-key.ts
   │      格式: "agentId:conversationId"
   │
   ▼
3. 检查会话是否存在
   │
   ▼
4. 不存在 → 创建新会话
   │  ├─> 生成会话 ID
   │  ├─> 初始化会话状态
   │  └─> 持久化到存储
   │
   ▼
5. 存在 → 加载现有会话
   │  └─> 恢复会话上下文
   │
   ▼
6. 会话就绪
```

## 5. 工具执行流程

```
1. 代理决定调用工具
   │
   ▼
2. 工具参数验证
   │  └─> 检查参数类型和必需字段
   │
   ▼
3. 权限检查
   │  ├─> 批准策略检查
   │  └─> 需要批准则等待用户
   │
   ▼
4. 工具执行
   │  ├─> 同步工具：直接执行
   │  └─> 异步工具：后台执行
   │
   ▼
5. 输出流式传输
   │  └─> 支持 yield 输出
   │
   ▼
6. 返回结果
   │  └─> 统一格式返回
   │
   ▼
7. 代理处理结果
```

## 6. 配置重载流程

```
1. 配置文件变化 (fs.watch)
   │
   ▼
2. 读取新配置
   │
   ▼
3. 验证配置
   │  └─> Zod schema 验证
   │
   ▼
4. 比较差异
   │  └─> 确定哪些部分改变
   │
   ▼
5. 应用更改
   │  ├─> 渠道配置 → 重启相关渠道
   │  ├─> 代理配置 → 更新代理
   │  └─> 网关配置 → 更新网关
   │
   ▼
6. 广播更新
   │  └─> config.updated 帧
   │
   ▼
7. 客户端响应
```

**关键文件**：`src/gateway/config-reload.ts`

## 7. 错误恢复流程

```
1. 检测错误
   │  ├─> 渠道断开
   │  ├─> API 请求失败
   │  └─> 代理错误
   │
   ▼
2. 错误分类
   │  ├─> 可重试
   │  ├─> 可恢复
   │  └─> 致命错误
   │
   ▼
3. 执行恢复策略
   │  ├─> 重试（指数退避）
   │  ├─> 故障转移
   │  └─> 优雅降级
   │
   ▼
4. 记录错误
   │  └─> 结构化日志
   │
   ▼
5. 通知用户
   │  └─> 如适用
   │
   ▼
6. 继续运行
```

## 8. LLM 调用流程

OpenClaw 的 LLM 调用是整个系统的核心，通过 Pi Agent 框架实现完整的 AI 能力。

### 调用概览

```
用户消息
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    runEmbeddedPiAgent                               │
│                  src/agents/pi-embedded-runner/run.ts              │
│                                                                     │
│  1. 模型选择与解析                                                    │
│     ├─> 解析 provider/model 格式                                     │
│     ├─> 上下文窗口检查                                                │
│     └─> 别名解析                                                     │
│                                                                     │
│  2. 认证配置文件轮换                                                  │
│     ├─> 解析 API Key（auth-profiles.json → env vars → models.json） │
│     ├─> 按优先级排序配置文件                                          │
│     └─> 故障转移机制                                                  │
│                                                                     │
│  3. 调用 runEmbeddedAttempt                                          │
│     ├─> 会话准备（SessionManager）                                   │
│     ├─> 工具准备（bash, browser, canvas, sessions）                  │
│     ├─> 系统提示构建                                                  │
│     └─> LLM 调用（streamSimple）                                     │
│                                                                     │
│  4. 流式响应处理                                                      │
│     ├─> onPartialReply → 文本片段                                   │
│     ├─> onBlockReply → 工具调用                                     │
│     ├─> onReasoningStream → 推理内容                                │
│     └─> onToolResult → 工具执行结果                                 │
└─────────────────────────────────────────────────────────────────────┘
```

### 完整调用时序

```
用户                网关              代理              LLM 提供商
 │                  │                  │                  │
 │──── 消息 ────────▶│                  │                  │
 │                  │── 路由 ─────────▶│                  │
 │                  │                  │── 1. 解析模型 ──▶│
 │                  │                  │◀─ 模型信息 ──────│
 │                  │                  │                  │
 │                  │                  │── 2. 获取认证 ───│ (auth-profiles轮换)
 │                  │                  │                  │
 │                  │                  │── 3. 准备工具 ───│
 │                  │                  │                  │
 │                  │                  │── 4. 构建提示 ───│
 │                  │                  │                  │
 │                  │                  │── 5. 调用 LLM ──▶│
 │                  │                  │                  │
 │                  │◀─ 推理内容 ───────│◀─ 6. 流式响应 ──▶│
 │◀─ 推理内容 ──────│                  │                  │
 │                  │◀─ 文本片段 ───────│◀─────────────────│
 │◀─ 文本片段 ──────│                  │                  │
 │                  │                  │── 7. 工具调用 ───│
 │                  │                  │◀─ 工具结果 ──────│
 │                  │◀─ 工具结果 ───────│◀─ 8. 继续生成 ──▶│
 │                  │◀─ 文本片段 ───────│◀─────────────────│
 │◀─ 文本片段 ──────│                  │                  │
 │                  │                  │                  │
 │                  │◀─ 完成 ───────────│◀─────────────────│
 │◀─ 完成 ──────────│                  │                  │
```

### 故障转移

```
认证配置文件 1 失败 (401/429)
        │
        ▼
    冷却期开始
        │
        ▼
认证配置文件 2 尝试
        │
        ├─> 成功 → 返回响应
        │
        └─> 失败 → 下一个配置文件
                │
                ▼
            所有配置失败？
                │
                ├─> 是 → 模型故障转移 (如已配置)
                │
                └─> 否 → 返回错误
```

> **详细说明**：完整的 LLM 调用细节请参阅 **[LLM 调用详解](./09-llm-invocation.md)**，该文档包含：
> - 模型选择与解析机制
> - 认证系统详解（API Key 解析优先级、配置文件轮换）
> - 会话管理（SessionManager）
> - 工具系统完整流程
> - LLM 调用核心实现
> - 完整的单次调用流程图
> - 错误分类与故障转移策略
> - OpenAI 兼容接口说明

## 时序图示例

### 完整消息处理时序

```
用户                渠道              网关              代理
 │                  │                  │                  │
 │──── 消息 ────────▶│                  │                  │
 │                  │── 规范化 ────────▶│                  │
 │                  │                  │── 路由 ─────────▶│
 │                  │                  │                  │
 │                  │                  │◀─ 执行中 ────────│
 │                  │◀─ 状态更新 ───────│                  │
 │                  │                  │                  │
 │                  │◀─ 响应片段 ───────│◀─────────────────│
 │◀─ 响应片段 ──────│                  │                  │
 │                  │◀─ 响应片段 ───────│◀─────────────────│
 │◀─ 响应片段 ──────│                  │                  │
 │                  │                  │                  │
 │                  │◀─ 完成 ───────────│◀─────────────────│
 │◀─ 完成 ──────────│                  │                  │
```

## 关键文件索引

| 流程 | 关键文件 |
|------|----------|
| 启动 | `src/commands/gateway.ts`, `src/gateway/boot.ts` |
| 消息处理 | `src/gateway/server-chat.ts` |
| 插件加载 | `src/plugins/load.ts` |
| 会话管理 | `src/routing/session-key.ts` |
| 工具执行 | `src/agents/bash-tools.ts` |
| 配置重载 | `src/gateway/config-reload.ts` |
| **LLM 调用** | `src/agents/pi-embedded-runner/run.ts`, `src/agents/model-selection.ts`, `src/agents/model-auth.ts` |

## 实战示例

### 示例 1：发送消息到代理

```bash
# 使用 CLI 发送消息
openclaw agent --message "帮我分析这个错误日志"

# 指定思维级别
openclaw agent --message "复杂问题" --thinking high

# 使用特定模型
openclaw agent --message "快速响应" --model haiku

# 带图片输入
openclaw agent --message "描述这张图片" --image /path/to/image.jpg
```

### 示例 2：渠道操作

```bash
# 查看所有渠道状态
openclaw channels status

# 探测渠道连接（包括健康检查）
openclaw channels status --probe

# 启动特定渠道
openclaw channels start telegram

# 停止特定渠道
openclaw channels stop whatsapp
```

### 示例 3：会话管理

```bash
# 列出所有会话
openclaw sessions list

# 查看特定会话
openclaw sessions preview main:telegram-123456789

# 重置会话（清除历史）
openclaw agent --reset --session main:telegram-123456789

# 删除会话
openclaw sessions delete main:telegram-123456789
```

### 示例 4：配置管理

```bash
# 查看配置
openclaw config get gateway.port

# 设置配置
openclaw config set gateway.port 18789

# 列出所有配置
openclaw config list

# 编辑配置文件
openclaw config edit
```

### 示例 5：调试和诊断

```bash
# 运行系统诊断
openclaw doctor

# 启用详细日志
openclaw gateway --verbose

# 查看模型列表
openclaw models list

# 测试认证
openclaw models auth
```

### 示例 6：WebSocket 连接

```typescript
// 连接到网关
import WebSocket from "ws";

const ws = new WebSocket("ws://localhost:18789");

// 发送握手
ws.send(JSON.stringify({
  type: "connect",
  minProtocol: 1,
  maxProtocol: 3,
  client: {
    id: "my-client",
    version: "1.0.0",
    platform: "node",
    mode: "control"
  },
  auth: {
    token: "your-token"
  }
}));

// 订阅事件
ws.send(JSON.stringify({
  type: "req",
  id: "1",
  method: "gateway.subscribe",
  params: {
    events: ["agent.chat", "channels.status"]
  }
}));
```

### 示例 7：通过网关发送消息

```typescript
// 等待连接建立后
ws.send(JSON.stringify({
  type: "req",
  id: "2",
  method: "agent.send",
  params: {
    message: "你好，请帮我分析这段代码",
    agentId: "main",
    thinking: "medium"
  }
}));

// 监听响应
ws.on("message", (data) => {
  const frame = JSON.parse(data);
  if (frame.type === "event" && frame.event === "agent.chat") {
    console.log("代理响应:", frame.payload);
  }
});
```

## 常见场景

### 场景 1：首次设置

```bash
# 1. 启动网关
openclaw gateway

# 2. 在另一个终端，配置 LLM 提供商
openclaw login

# 3. 测试连接
openclaw agent --message "你好"

# 4. 配置消息渠道
openclaw config set channels.telegram.enabled true

# 5. 重启网关使配置生效
# Ctrl+C 然后 openclaw gateway
```

### 场景 2：添加新渠道

```bash
# 1. 获取渠道凭证（如 Telegram Bot Token）

# 2. 配置渠道
openclaw config set channels.telegram.accounts.my-bot.token YOUR_TOKEN

# 3. 启用渠道
openclaw config set channels.telegram.enabled true

# 4. 重启网关
openclaw gateway restart

# 5. 验证状态
openclaw channels status --probe
```

### 场景 3：调试代理问题

```bash
# 1. 启用详细日志
export DEBUG=1
openclaw gateway --verbose

# 2. 在另一个终端发送测试消息
openclaw agent --message "测试消息" --thinking low

# 3. 检查会话状态
openclaw sessions list

# 4. 查看会话内容
openclaw sessions preview main

# 5. 如果需要，重置会话
openclaw agent --reset
```

### 场景 4：配置多模型故障转移

```bash
# 1. 编辑配置文件
openclaw config edit

# 2. 添加故障转移配置
# 在 agents.defaults.model 中添加：
# {
#   "primary": "anthropic/claude-opus-4-5",
#   "fallbacks": [
#     "anthropic/claude-sonnet-4-5",
#     "openai/gpt-5.2"
#   ]
# }

# 3. 验证配置
openclaw config get agents.defaults.model

# 4. 测试故障转移
openclaw agent --message "测试消息"
```

## 延伸阅读

- **[术语表](../10-glossary.md)** - 项目术语定义
- **[架构设计](../02-architecture.md)** - 系统架构
- **[LLM 调用详解](./09-llm-invocation.md)** - 大模型调用完整流程（模型选择、认证、会话、工具、故障转移）
- **[网关](./04-core-modules/gateway.md)** - 网关详情
- **[代理系统](./04-core-modules/agent-system.md)** - 代理执行
