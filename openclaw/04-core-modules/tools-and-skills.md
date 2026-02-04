# 工具与技能

工具和技能是 OpenClaw 代理能力的扩展机制，允许代理执行各种操作。

## 工具系统

工具是代理可以调用的函数，遵循标准的输入/输出接口。

### 工具接口

```typescript
interface AgentTool {
  name: string;
  description: string;
  parameters?: Schema;
  execute: (params: unknown) => Promise<ToolResult>;
}

interface ToolResult {
  success: boolean;
  output?: string;
  data?: unknown;
  error?: string;
}
```

## 内置工具

### 1. Bash 工具

**文件**：`src/agents/bash-tools.ts`

执行 shell 命令：

| 子工具 | 功能 |
|--------|------|
| `bash.exec` | 执行命令并等待结果 |
| `bash.process.sendKeys` | 向运行中的进程发送按键 |
| `bash.process.abort` | 中止运行中的进程 |

**特性**：
- PTY（伪终端）支持
- 流式输出
- 后台进程管理
- 超时控制

### 2. 浏览器工具

**位置**：`src/agents/tools/browser/`

浏览器自动化：

| 工具 | 功能 |
|------|------|
| `browser.navigate` | 导航到 URL |
| `browser.snapshot` | 获取页面快照 |
| `browser.click` | 点击元素 |
| `browser.type` | 输入文本 |
| `browser.evaluate` | 执行 JavaScript |

**实现**：使用 Playwright Core

### 3. 画布工具

**位置**：`src/agents/tools/canvas/`

画布操作：

| 工具 | 功能 |
|------|------|
| `canvas.push` | 推送内容到画布 |
| `canvas.reset` | 重置画布 |
| `canvas.snapshot` | 获取画布快照 |
| `canvas.eval` | 评估画布代码 |

### 4. 会话工具

**位置**：`src/agents/tools/sessions/`

会话管理：

| 工具 | 功能 |
|------|------|
| `sessions.switch` | 切换会话 |
| `sessions.list` | 列出会话 |
| `sessions.prune` | 修剪旧会话 |

### 5. 渠道工具

**文件**：`src/agents/channel-tools.ts`

渠道操作：

| 工具 | 功能 |
|------|------|
| `channel.send` | 发送消息到渠道 |
| `channel.react` | 添加反应 |
| `channel.typing` | 发送输入状态 |

### 6. Cron 工具

**位置**：`src/agents/tools/cron/`

调度任务：

| 工具 | 功能 |
|------|------|
| `cron.schedule` | 安排任务 |
| `cron.list` | 列出计划任务 |
| `cron.remove` | 移除任务 |

### 7. 节点工具

**位置**：`src/agents/tools/nodes/`

设备节点操作：

| 工具 | 功能 |
|------|------|
| `nodes.camera.snap` | 拍照 |
| `nodes.camera.clip` | 复制到剪贴板 |
| `nodes.screen.record` | 录屏 |
| `nodes.location.get` | 获取位置 |

## 技能系统

技能是包含元数据的可执行文件，可以被代理发现和调用。

### 技能类型

1. **Bundled** - 与核心捆绑的技能
2. **Managed** - 通过管理器安装的技能
3. **Workspace** - 用户工作区中的技能

### 技能位置

```
skills/                  # 捆绑技能
~/.openclaw/skills/      # 托管技能
~/.openclaw/workspaces/<name>/skills/  # 工作区技能
```

### 技能元数据

技能文件包含 frontmatter 元数据：

```yaml
---
skillKey: my-skill
emoji: 🔧
description: My custom skill
primaryEnv: node
requires:
  bins: [node]
  env: [OPENAI_API_KEY]
install:
  - command: npm install
    env: node
---

# 技能说明

这个技能执行...
```

### 元数据字段

| 字段 | 说明 |
|------|------|
| `skillKey` | 技能唯一标识符 |
| `emoji` | 显示图标 |
| `description` | 技能描述 |
| `primaryEnv` | 主要运行环境 |
| `os` | 支持的操作系统 |
| `requires.bins` | 需要的二进制文件 |
| `requires.env` | 需要的环境变量 |
| `install` | 安装指令 |

### 技能执行

技能通过以下方式执行：

1. **Node.js** - 直接执行 `.js` / `.mjs` 文件
2. **Shell** - 通过 `sh` / `bash` 执行
3. **Python** - 通过 `python` / `python3` 执行
4. **Go** - 编译后执行二进制文件

## 技能开发

### 技能模板

```javascript
#!/usr/bin/env node
/**
 * @name My Skill
 * @description 我的自定义技能
 * @emoji 🔧
 * @skillKey my-skill
 */

// 技能实现
const input = process.argv[2];
console.log(`处理输入: ${input}`);
```

### Shell 技能示例

```bash
#!/usr/bin/env bash
#
# @name Check Weather
# @description 检查天气
# @emoji 🌤️
#

weather=$(curl -s "wttr.in/?format=3")
echo "$weather"
```

### Python 技能示例

```python
#!/usr/bin/env python3
"""
@name Data Process
@description 处理数据
@emoji 📊
"""

import sys

def process(data):
    return data.upper()

if __name__ == "__main__":
    print(process(sys.stdin.read()))
```

## 工具注册

### 核心工具

核心工具在代理初始化时自动注册：

**文件**：`src/agents/cli-runner.ts`

```typescript
const tools = {
  "bash.exec": bashExecTool,
  "browser.navigate": browserNavigateTool,
  // ...
};
```

### 插件工具

插件通过 API 注册工具：

```typescript
api.registerTool({
  name: "my_tool",
  description: "My custom tool",
  parameters: { /* ... */ },
  execute: async (params) => { /* ... */ }
});
```

## 工具批准

某些工具需要用户批准：

### 批准策略

```typescript
type ApprovalPolicy =
  | "always"     // 总是需要批准
  | "never"      // 从不需要批准
  | "auto"       // 自动决定
  | "whitelist"; // 白名单命令
```

### 配置

```typescript
{
  agents: {
    cli: {
      tools: {
        approval: {
          policy: "whitelist",
          whitelist: ["ls", "cat", "echo"]
        }
      }
    }
  }
}
```

## 工具流式输出

支持工具输出流式传输：

```typescript
interface StreamingTool {
  name: string;
  execute: async function* (params) {
    yield "部分输出 1";
    yield "部分输出 2";
    yield "部分输出 3";
  };
}
```

## 关键文件

| 文件 | 用途 |
|------|------|
| `src/agents/bash-tools.ts` | Bash 工具 |
| `src/agents/tools/browser/` | 浏览器工具 |
| `src/agents/tools/canvas/` | 画布工具 |
| `src/agents/tools/sessions/` | 会话工具 |
| `src/agents/channel-tools.ts` | 渠道工具 |
| `src/agents/skills/` | 技能系统 |

## 延伸阅读

- **[LLM 调用详解](../09-llm-invocation.md)** - 工具在 LLM 调用中的使用
- **[代理系统](./agent-system.md)** - 代理如何使用工具
- **[插件系统](./plugin-system.md)** - 创建工具插件
- **[扩展性](../06-extensibility.md)** - 添加自定义工具
