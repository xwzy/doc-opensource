# 工程质量

OpenClaw 遵循严格的工程标准，确保代码质量和系统可靠性。

## 测试策略

### 测试类型

```
┌─────────────────────────────────────────────────────────────┐
│                      测试金字塔                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                    ┌─────────────┐                          │
│                    │   E2E 测试   │  少量、关键流程          │
│                    └─────────────┘                          │
│                  ┌─────────────────────┐                    │
│                  │    集成测试          │  中等数量            │
│                  └─────────────────────┘                    │
│                ┌─────────────────────────────┐              │
│                │        单元测试              │  大量、快速      │
│                └─────────────────────────────┘              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 测试覆盖率

**目标**：70% 覆盖率（行、分支、函数、语句）

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    coverage: {
      provider: "v8",
      reporter: ["text", "lcov"],
      thresholds: {
        lines: 70,
        functions: 70,
        branches: 70,
        statements: 70,
      },
    },
  },
});
```

### 测试文件组织

```
src/
├── agents/
│   ├── cli-runner.ts
│   ├── cli-runner.test.ts       # 单元测试
│   └── cli-runner.e2e.test.ts   # E2E 测试
```

### 运行测试

```bash
# 单元测试
pnpm test

# 覆盖率报告
pnpm test:coverage

# E2E 测试
pnpm test:e2e

# 实时服务测试
pnpm test:live
```

## 错误处理

### 错误分类

```typescript
interface OpenClawError {
  code: string;
  message: string;
  details?: unknown;
  stack?: string;
}

type ErrorCode =
  | "UNKNOWN_ERROR"
  | "CONFIG_INVALID"
  | "CHANNEL_NOT_FOUND"
  | "AGENT_ERROR"
  | "AUTH_FAILED"
  | "NETWORK_ERROR";
```

### 错误处理模式

**1. 结构化错误**

```typescript
class OpenClawError extends Error {
  constructor(
    public code: string,
    message: string,
    public details?: unknown
  ) {
    super(message);
    this.name = "OpenClawError";
  }
}
```

**2. 故障转移**

```typescript
// 代理失败时的故障转移
async function executeWithFailover(
  agents: Agent[]
): Promise<AgentResult> {
  for (const agent of agents) {
    try {
      return await agent.execute();
    } catch (err) {
      // 记录并尝试下一个
      logger.warn("Agent failed", { agentId: agent.id, error: err });
    }
  }
  throw new OpenClawError("ALL_AGENTS_FAILED", "All agents failed");
}
```

**3. 重试策略**

```typescript
async function withRetry<T>(
  fn: () => Promise<T>,
  maxRetries = 3
): Promise<T> {
  let lastError;
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (err) {
      lastError = err;
      const delay = Math.pow(2, i) * 1000; // 指数退避
      await sleep(delay);
    }
  }
  throw lastError;
}
```

## 日志系统

### 结构化日志

**文件**：`src/logging/subsystem.ts`

```typescript
interface LogEntry {
  level: "info" | "warn" | "error" | "debug";
  subsystem: string;
  message: string;
  data?: Record<string, unknown>;
  timestamp?: string;
}
```

### 子系统日志

```typescript
const log = createSubsystemLogger("gateway/boot");

log.info("Gateway starting", { port: 18789 });
log.warn("Channel unstable", { channelId: "telegram" });
log.error("Connection failed", { error: err.message });
```

### 日志级别配置

```typescript
interface LoggingConfig {
  level?: "debug" | "info" | "warn" | "error";
  subsystems?: Record<string, string>;
}
```

## 代码质量工具

### Linting

**工具**：Oxlint

```bash
# 运行 lint
pnpm lint

# 自动修复
pnpm lint:fix
```

**配置**：`.oxlintrc`

### 格式化

**工具**：Oxfmt

```bash
# 检查格式
pnpm format

# 修复格式
pnpm format:fix
```

### 类型检查

```bash
# TypeScript 类型检查
pnpm tsgo
```

### 文件长度限制

```bash
# 检查文件长度（最大 500 行）
pnpm check:loc
```

## 性能优化

### 1. 流式处理

```typescript
async function* streamResponse(agent: Agent, message: string) {
  for await (const chunk of agent.streamExecute(message)) {
    yield chunk;
  }
}
```

### 2. 连接池

```typescript
// HTTP 连接复用
const agent = new undici.Agent({
  connections: 100,
  pipelining: 10,
});
```

### 3. 延迟加载

```typescript
// 按需加载渠道
async function loadChannel(id: string) {
  const channel = await import(`./channels/${id}.js`);
  return channel.default;
}
```

### 4. 缓存

```typescript
// 简单内存缓存
const cache = new Map<string, { value: unknown; expiry: number }>();

function get(key: string) {
  const entry = cache.get(key);
  if (entry && entry.expiry > Date.now()) {
    return entry.value;
  }
  cache.delete(key);
}
```

## 安全措施

### 1. 输入验证

```typescript
import { z } from "zod";

const MessageSchema = z.object({
  to: z.string(),
  message: z.string().max(4000),
});

function validateMessage(input: unknown) {
  return MessageSchema.parse(input);
}
```

### 2. 清理输出

**文件**：`src/gateway/chat-sanitize.ts`

```typescript
function sanitizeOutput(output: string): string {
  // 移除敏感信息
  return output
    .replace(/api[_-]?key/i, "***")
    .replace(/token/i, "***");
}
```

### 3. 权限检查

```typescript
function checkPermission(
  sender: string,
  allowList: string[]
): boolean {
  return allowList.includes("*") || allowList.includes(sender);
}
```

## CI/CD

### 预提交钩子

```bash
# .git/hooks/pre-commit
pnpm check  # 运行所有检查
```

### CI 工作流

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - run: pnpm install
      - run: pnpm check
      - run: pnpm test:coverage
```

## 监控与诊断

### 健康检查

```typescript
// src/gateway/server-methods/health.ts
async function healthCheck(): Promise<HealthStatus> {
  return {
    status: "healthy",
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    channels: await getChannelStatus(),
  };
}
```

### 诊断插件

**位置**：`extensions/diagnostics-otel/`

OpenTelemetry 诊断支持。

## 代码审查标准

1. **功能正确性**：代码是否实现预期功能
2. **错误处理**：是否妥善处理错误情况
3. **类型安全**：TypeScript 类型是否正确
4. **性能影响**：是否考虑性能影响
5. **安全性**：是否存在安全漏洞
6. **测试覆盖**：是否有足够的测试
7. **文档**：代码是否需要注释

## 技术债务

### 已知限制

1. **单用户设计**：不支持多用户隔离
2. **状态管理**：部分状态仍存储在内存中
3. **测试速度**：E2E 测试较慢

### 改进方向

1. **更好的类型推断**：减少 `any` 使用
2. **异步优化**：减少阻塞操作
3. **内存优化**：改进会话内存使用

## 关键文件

| 文件 | 用途 |
|------|------|
| `vitest.config.ts` | 测试配置 |
| `.oxlintrc` | Lint 配置 |
| `src/logging/` | 日志系统 |
| `src/gateway/chat-sanitize.ts` | 输出清理 |

## 延伸阅读

- **[架构设计](../02-architecture.md)** - 系统架构
- **[LLM 调用详解](../09-llm-invocation.md)** - 调试技巧和诊断
- **[关键流程](../05-key-workflows.md)** - 执行流程
