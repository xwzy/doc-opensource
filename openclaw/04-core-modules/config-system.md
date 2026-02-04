# 配置系统

配置系统提供分层配置管理，支持全局、代理、渠道和会话级别的覆盖。

## 配置层次

```
┌─────────────────────────────────────────────────────────────┐
│                    配置层次结构                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1. 全局配置 (Global)                                      │
│      │                                                       │
│      ├── 2. 代理配置 (Agent)                                │
│      │      │                                                │
│      │      └── 3. 会话配置 (Session)                       │
│      │                                                      │
│      └── 4. 渠道配置 (Channel)                              │
│              │                                              │
│              └── 5. 账户配置 (Account)                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 配置文件位置

### 主配置文件

| 平台 | 配置文件路径 |
|------|-------------|
| macOS/Linux | `~/.openclaw/config.json` |
| Windows | `%USERPROFILE%\.openclaw\config.json` |

### 工作区配置

```
~/.openclaw/workspaces/<workspace-name>/config.json
```

## 配置结构

### 根配置

```typescript
interface OpenClawConfig {
  // 全局设置
  gateway?: GatewayConfig;
  agents?: AgentsConfig;
  channels?: ChannelsConfig;
  skills?: SkillsConfig;
  hooks?: HooksConfig;

  // 其他设置
  timezone?: string;
  logLevel?: string;
}
```

### 网关配置

```typescript
interface GatewayConfig {
  port?: number;
  bind?: string;
  token?: string;
  password?: string;
  remote?: RemoteConfig;
}
```

### 代理配置

```typescript
interface AgentsConfig {
  default?: string;           // 默认代理 ID
  profiles?: Record<string, AgentProfile>;
}

interface AgentProfile {
  model?: string;
  provider?: string;
  thinking?: "low" | "medium" | "high";
  skills?: string[];
}
```

### 渠道配置

```typescript
interface ChannelsConfig {
  telegram?: TelegramConfig;
  whatsapp?: WhatsAppConfig;
  discord?: DiscordConfig;
  slack?: SlackConfig;
  // ...
}

interface ChannelConfigBase {
  enabled?: boolean;
  accounts?: Record<string, ChannelAccount>;
}

interface ChannelAccount {
  token?: string;
  dm?: DmSettings;
  allowFrom?: Array<string | number>;
}
```

### DM 策略配置

```typescript
interface DmSettings {
  policy?: "pairing" | "open";
  allowFrom?: Array<string | number>;
}
```

## 配置加载

**文件**：`src/config/config.ts`

### 加载流程

```
1. 读取用户配置文件
   │
   ▼
2. 应用默认值
   │
   ▼
3. 验证配置
   │
   ▼
4. 解析环境变量覆盖
   │
   ▼
5. 返回合并后的配置
```

## 环境变量

支持通过环境变量覆盖配置：

| 环境变量 | 用途 |
|---------|------|
| `OPENCLAW_PROFILE` | 活动配置文件 |
| `OPENCLAW_PORT` | 网关端口 |
| `OPENCLAW_TOKEN` | 认证令牌 |
| `OPENCLAW_LOG_LEVEL` | 日志级别 |
| `OPENCLAW_SKIP_CHANNELS` | 跳过渠道启动 |

## 会话配置

**文件**：`src/config/sessions/`

### 主会话

```typescript
// src/config/sessions/main-session.ts
function resolveMainSessionKey(cfg: OpenClawConfig): string;
// 返回: "main" 或配置的默认会话 ID
```

### 会话范围

```typescript
interface SessionScope {
  agentId: string;
  conversationId: string;
  lane?: string;
}
```

## 模型配置

**文件**：`src/config/models/`

### 模型目录

```typescript
interface ModelCatalog {
  anthropic?: {
    models: Record<string, ModelInfo>;
    authProfiles?: string[];
  };
  openai?: {
    models: Record<string, ModelInfo>;
    authProfiles?: string[];
  };
  // ...
}
```

### 模型选择优先级

1. 会话级模型配置
2. 代理配置文件
3. 全局默认
4. 系统默认

### 代理配置

```typescript
interface AgentsConfig {
  default?: string;  // 默认代理 ID
  profiles?: Record<string, AgentProfile>;
}

interface AgentProfile {
  // 模型选择（支持故障转移）
  model?: {
    primary: string;       // 主模型
    fallbacks?: string[];  // 备用模型列表
  };
  provider?: string;
  thinking?: "low" | "medium" | "high";
  skills?: string[];
}
```

### 故障转移配置示例

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-opus-4-5",
        "fallbacks": [
          "anthropic/claude-sonnet-4-5",
          "openai/gpt-5.2"
        ]
      },
      "thinking": "high"
    }
  }
}
```

### 模型引用格式

```typescript
// 完整引用
"anthropic/claude-opus-4-5"

// 简称（需配置别名）
"opus"

// 省略提供商（使用默认）
"claude-opus-4-5"
```

## 技能配置

**文件**：`src/config/skills/`

### 技能源

```typescript
interface SkillsConfig {
  bundled?: string[];      // 捆绑技能列表
  managed?: string[];      // 已安装技能
  workspace?: string[];    // 工作区技能
}
```

## 配置验证

**文件**：`src/config/validation.ts`

使用 Zod 进行配置验证：

```typescript
import { z } from "zod";

const OpenClawConfigSchema = z.object({
  gateway: z.object({
    port: z.number().optional(),
    // ...
  }).optional(),
  // ...
});
```

## 配置热重载

网关支持配置热重载：

1. 监视配置文件变化
2. 验证新配置
3. 广播更新到客户端
4. 组件响应变化

## 配置 CLI

### 查看配置

```bash
openclaw config get <key>
```

### 设置配置

```bash
openclaw config set <key> <value>
```

### 列出配置

```bash
openclaw config list
```

## 工作区

**位置**：`~/.openclaw/workspaces/`

每个工作区包含：
- `config.json` - 工作区配置
- `sessions/` - 会话数据
- `BOOT.md` - 启动脚本
- `skills/` - 工作区技能

## 关键文件

| 文件 | 用途 |
|------|------|
| `src/config/config.ts` | 主配置类型和加载器 |
| `src/config/sessions/` | 会话配置 |
| `src/config/models/` | 模型配置 |
| `src/config/skills/` | 技能配置 |
| `src/config/validation.ts` | 配置验证 |

## 延伸阅读

- **[LLM 调用详解](../09-llm-invocation.md)** - 模型选择、认证配置和故障转移
- **[代理系统](./agent-system.md)** - 代理配置详情
- **[渠道系统](./channel-system.md)** - 渠道配置详情
- **[网关](./gateway.md)** - 网关配置
