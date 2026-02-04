# 网关

网关是 OpenClaw 的中央控制平面，通过 WebSocket 协议协调所有系统组件。

## 架构概览

```
┌─────────────────────────────────────────────────────────────┐
│                      网关架构                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   WebSocket 服务器 (ws://127.0.0.1:18789)                   │
│                                                             │
│   ┌───────────────────────────────────────────────┐        │
│   │              WebSocket 服务器                 │        │
│   │            src/gateway/server.ts              │        │
│   └───────────────────┬───────────────────────────┘        │
│                       │                                    │
│       ┌───────────────┼───────────────┐                    │
│       ▼               ▼               ▼                    │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐              │
│  │ 渠道     │   │ 会话     │   │ 配置     │              │
│  │管理器    │   │管理器    │   │管理器    │              │
│  └──────────┘   └──────────┘   └──────────┘              │
│       │               │               │                    │
│       ▼               ▼               ▼                    │
│  ┌──────────────────────────────────────────┐            │
│  │          网关方法 (RPC)                   │            │
│  │       src/gateway/server-methods/        │            │
│  └──────────────────────────────────────────┘            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 核心组件

### WebSocket 服务器

**文件**：`src/gateway/server.ts`

主要职责：
- 接受客户端连接
- 处理 WebSocket 帧
- 广播事件到客户端
- 管理客户端生命周期

### 渠道管理

**文件**：`src/gateway/server-channels.ts`

管理渠道插件的生命周期：
- 启动/停止渠道
- 监控渠道健康
- 报告渠道状态

### 聊天处理

**文件**：`src/gateway/server-chat.ts`

处理消息路由和传递：
- 接收入站消息
- 路由到代理
- 流式响应
- 出站传递

## 网关协议

**位置**：`src/gateway/protocol/`

### 协议版本

当前协议版本：**3**

### 连接握手

```
客户端                                                    网关
   │                                                        │
   │──── WebSocket 连接 ──────▶                            │
   │                                                        │
   │──── Connect 帧 ──────────▶                            │
   │  { type: "connect",                                   │
   │    minProtocol: 1,                                    │
   │    maxProtocol: 3,                                    │
   │    client: { id, version, platform, mode, ... },     │
   │    auth: { token } }                                  │
   │                                                        │
   │◀─── hello-ok 帧 ───────────│                          │
   │  { type: "hello-ok",                                  │
   │    protocol: 3,                                       │
   │    server: { version, commit, host, connId },        │
   │    features: { methods: [...], events: [...] },      │
   │    snapshot: { agents, channels, devices, ... },     │
   │    policy: { maxPayload, tickIntervalMs } }          │
   │                                                        │
   │──── 连接就绪 ──────────────▶                          │
```

### 帧类型

#### 请求帧 (Request)

```typescript
// 客户端 → 服务器
interface RequestFrame {
  type: "req";                    // 固定值
  id: string;                     // 请求 ID（用于关联响应）
  method: string;                 // 方法名（如 "agent.send", "channels.status"）
  params?: unknown;               // 方法参数
}
```

#### 响应帧 (Response)

```typescript
// 服务器 → 客户端
interface ResponseFrame {
  type: "res";                    // 固定值
  id: string;                     // 对应的请求 ID
  ok: boolean;                    // 是否成功
  payload?: unknown;              // 响应数据（成功时）
  error?: ErrorShape;             // 错误信息（失败时）
}

interface ErrorShape {
  code: string;                   // 错误代码
  message: string;                // 错误消息
  details?: unknown;              // 额外详情
  retryable?: boolean;            // 是否可重试
  retryAfterMs?: number;          // 重试延迟
}
```

#### 事件帧 (Event)

```typescript
// 服务器 → 客户端（广播）
interface EventFrame {
  type: "event";                  // 固定值
  event: string;                  // 事件名
  payload?: unknown;              // 事件数据
  seq?: number;                   // 序列号
  stateVersion?: StateVersion;    // 状态版本
}
```

### 可用事件

| 事件名 | 触发时机 |
|--------|----------|
| `agent.chat` | 代理消息更新 |
| `agent.status` | 代理状态变化 |
| `channels.status` | 渠道状态更新 |
| `config.updated` | 配置更改 |
| `devices.presence` | 设备在线状态变化 |
| `exec.approval` | 批准请求 |
| `sessions.updated` | 会话更新 |
| `tick` | 定时心跳 |
| `shutdown` | 服务器关闭 |

### 可用方法

**代理方法**：
- `agent.send` - 发送消息到代理
- `agent.wait` - 等待代理完成
- `agent.identity` - 获取代理身份
- `agent.abort` - 中止代理执行

**渠道方法**：
- `channels.status` - 获取渠道状态
- `channels.logout` - 渠道登出

**配置方法**：
- `config.get` - 获取配置
- `config.set` - 设置配置
- `config.patch` - 补丁配置
- `config.schema` - 获取配置架构

**会话方法**：
- `sessions.list` - 列出会话
- `sessions.preview` - 预览会话
- `sessions.patch` - 补丁会话
- `sessions.reset` - 重置会话
- `sessions.delete` - 删除会话
- `sessions.compact` - 压缩会话

**设备方法**：
- `device.pair.list` - 列出配对请求
- `device.pair.approve` - 批准配对
- `device.pair.reject` - 拒绝配对

**节点方法**：
- `nodes.list` - 列出节点
- `nodes.describe` - 描述节点
- `nodes.invoke` - 调用节点
- `nodes.pair.request` - 请求节点配对

**技能方法**：
- `skills.status` - 技能状态
- `skills.install` - 安装技能
- `skills.bins` - 技能二进制

**Cron 方法**：
- `cron.list` - 列出定时任务
- `cron.add` - 添加定时任务
- `cron.remove` - 移除定时任务
- `cron.run` - 立即运行任务

### 协议策略

```typescript
interface ServerPolicy {
  maxPayload: number;             // 最大负载大小（字节）
  maxBufferedBytes: number;        // 最大缓冲字节数
  tickIntervalMs: number;          // 心跳间隔（毫秒）
}
```

### 连接参数

```typescript
interface ConnectParams {
  minProtocol: number;             // 客户端支持的最低协议版本
  maxProtocol: number;             // 客户端支持的最高协议版本
  client: {
    id: string;                    // 客户端 ID
    displayName?: string;          // 显示名称
    version: string;               // 客户端版本
    platform: string;              // 平台（darwin, linux, windows, ios, android）
    deviceFamily?: string;         // 设备系列
    mode: "control" | "node" | "driver";  // 客户端模式
    instanceId?: string;           // 实例 ID
  };
  caps?: string[];                 // 客户端能力
  commands?: string[];             // 支持的命令
  permissions?: Record<string, boolean>;  // 权限
  auth?: {
    token?: string;                // Bearer 令牌
    password?: string;             // 密码
  };
  device?: {                       // 设备配对信息
    id: string;
    publicKey: string;
    signature: string;
    signedAt: number;
    nonce?: string;
  };
}
```

## 网关方法 (RPC)

**位置**：`src/gateway/server-methods/`

### RPC 调用流程

```
客户端                           网关                           处理器
  │                               │                               │
  │──── req { id: "1",             │                               │
  │         method: "agent.send", │                               │
  │         params: {...} } ─────▶│                               │
  │                               │── 解析方法 ───────────────────▶│
  │                               │                               │
  │                               │◀─ 执行结果 ──────────────────│
  │                               │                               │
  │◀─── res { id: "1",            │                               │
  │         ok: true,             │                               │
  │         payload: {...} } ─────│                               │
```

### 方法分类

#### 代理相关

| 方法 | 描述 | 参数 |
|------|------|------|
| `agent.send` | 发送消息到代理 | `message`, `images`, `thinking` |
| `agent.wait` | 等待代理完成 | `runId` |
| `agent.identity` | 获取代理身份 | `sessionKey` |
| `agent.abort` | 中止代理执行 | `runId` |

#### 会话相关

| 方法 | 描述 | 参数 |
|------|------|------|
| `sessions.list` | 列出会话 | - |
| `sessions.preview` | 预览会话内容 | `sessionKey` |
| `sessions.patch` | 补丁会话 | `sessionKey`, `patch` |
| `sessions.reset` | 重置会话 | `sessionKey` |
| `sessions.delete` | 删除会话 | `sessionKey` |
| `sessions.compact` | 压缩会话历史 | `sessionKey` |

#### 渠道相关

| 方法 | 描述 | 参数 |
|------|------|------|
| `channels.status` | 获取渠道状态 | `probe` |
| `channels.logout` | 渠道登出 | `channelId` |

#### 配置相关

| 方法 | 描述 | 参数 |
|------|------|------|
| `config.get` | 获取配置值 | `key` |
| `config.set` | 设置配置值 | `key`, `value` |
| `config.patch` | 补丁配置 | `patch` |
| `config.schema` | 获取配置架构 | `pointer` |

#### 技能相关

| 方法 | 描述 | 参数 |
|------|------|------|
| `skills.status` | 技能安装状态 | - |
| `skills.install` | 安装技能 | `id` |
| `skills.bins` | 获取技能二进制 | `id` |

#### 模型相关

| 方法 | 描述 | 参数 |
|------|------|------|
| `models.list` | 列出可用模型 | - |

#### Cron 相关

| 方法 | 描述 | 参数 |
|------|------|------|
| `cron.list` | 列出定时任务 | - |
| `cron.add` | 添加定时任务 | `cron`, `command` |
| `cron.update` | 更新定时任务 | `id`, `patch` |
| `cron.remove` | 移除定时任务 | `id` |
| `cron.run` | 立即运行任务 | `id` |

#### 设备相关

| 方法 | 描述 | 参数 |
|------|------|------|
| `device.pair.list` | 列出配对请求 | - |
| `device.pair.approve` | 批准配对 | `id` |
| `device.pair.reject` | 拒绝配对 | `id` |

#### 节点相关

| 方法 | 描述 | 参数 |
|------|------|------|
| `nodes.list` | 列出设备节点 | - |
| `nodes.describe` | 描述节点能力 | `nodeId` |
| `nodes.invoke` | 调用节点方法 | `nodeId`, `method`, `params` |

## 客户端连接

### 连接流程

```
1. 客户端连接
   │
   ▼
2. WebSocket 握手
   │
   ▼
3. 认证（令牌/密码）
   │
   ▼
4. 客户端信息注册
   │
   ▼
5. 订阅事件
```

### 客户端信息

```typescript
interface ClientInfo {
  id: string;
  type: "cli" | "web" | "node" | "mac" | "ios" | "android";
  version?: string;
  platform?: string;
}
```

## 启动流程

**文件**：`src/gateway/boot.ts`

网关启动时执行的步骤：

1. 加载配置
2. 初始化插件注册表
3. 启动渠道
4. 启动 WebSocket 服务器
5. 运行启动脚本（BOOT.md）

### BOOT.md

工作区目录中的 `BOOT.md` 文件可以在启动时执行一次性任务：

```markdown
<!-- BOOT.md 示例 -->
检查系统状态，如果需要则发送通知给用户。
```

## Webhook 支持

**文件**：`src/gateway/server-http.ts`

HTTP 端点用于 webhooks：
- `/webhook/*` - 通用 webhook 端点
- 支持多种服务（Gmail Pub/Sub 等）

## Cron 调度

**文件**：`src/gateway/server-cron.ts`

内置 cron 调度器：
- 定期任务执行
- 与代理集成
- 会话唤醒

## 错误处理

### 网关错误

```typescript
interface GatewayError {
  code: string;
  message: string;
  details?: unknown;
}
```

### 错误代码

| 代码 | 描述 |
|------|------|
| `UNKNOWN_METHOD` | 未知的方法 |
| `INVALID_PARAMS` | 无效的参数 |
| `UNAUTHORIZED` | 未授权 |
| `CHANNEL_NOT_FOUND` | 渠道未找到 |
| `AGENT_ERROR` | 代理错误 |

## 安全

### 认证

WebSocket 连接支持两种认证方式：

1. **令牌认证**：Bearer 令牌
2. **密码认证**：预共享密码

### 授权

基于客户端类型的授权：
- `cli` - 完全访问
- `web` - 受限访问
- `node` - 受限访问

## 日志

**文件**：`src/gateway/hooks-mapping.ts`

网关将日志事件映射到钩子系统：
- 结构化日志
- 日志级别过滤
- 上下文关联

## 关键文件

| 文件 | 用途 |
|------|------|
| `src/gateway/server.ts` | 主服务器 |
| `src/gateway/server-channels.ts` | 渠道管理 |
| `src/gateway/server-chat.ts` | 消息处理 |
| `src/gateway/server-methods/` | RPC 方法 |
| `src/gateway/protocol/` | 协议定义 |
| `src/gateway/boot.ts` | 启动逻辑 |

## 配置选项

```typescript
interface GatewayConfig {
  port?: number;           // 默认: 18789
  bind?: string;           // 默认: "127.0.0.1"
  force?: boolean;         // 强制启动
  verbose?: boolean;       // 详细日志
  token?: string;          // 认证令牌
}
```

## 延伸阅读

- **[架构设计](../02-architecture.md)** - 网关在系统中的角色
- **[LLM 调用详解](../09-llm-invocation.md)** - 大模型调用完整流程
- **[关键流程](../05-key-workflows.md)** - 启动和消息处理流程
- **[协议源码](../../src/gateway/protocol)** - 协议定义和架构
