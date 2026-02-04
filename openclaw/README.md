# OpenClaw 技术文档

欢迎阅读 OpenClaw 技术文档。本文档集从系统和架构视角深入分析了 OpenClaw 个人 AI 助手项目。

## 文档说明

本文档适用于：
- **新贡献者** - 快速理解代码库
- **架构师和工程师** - 评估系统集成的可行性
- **维护者** - 设计决策的参考指南

## 阅读顺序

首次阅读建议按以下顺序进行：

1. **[01 项目概述](./01-project-overview.md)** - OpenClaw 是什么及其设计目标
2. **[02 架构设计](./02-architecture.md)** - 高层系统设计
3. **[03 仓库结构](./03-repo-structure.md)** - 代码组织方式
4. **[04 核心模块](./04-core-modules/README.md)** - 组件详细分析
5. **[05 关键流程](./05-key-workflows.md)** - 重要执行流程
6. **[09 LLM 调用详解](./09-llm-invocation.md)** - 大模型调用完整流程（核心）
7. **[06 扩展性](./06-extensibility.md)** - 如何扩展系统
8. **[07 工程质量](./07-engineering-quality.md)** - 测试、日志、错误处理
9. **[08 设计总结](./08-takeaways.md)** - 设计经验与见解
10. **[10 术语表](./10-glossary.md)** - 项目术语定义

## 快速参考

| 方面 | 说明 |
|------|------|
| **项目类型** | 支持多渠道的个人 AI 助手 |
| **主要语言** | TypeScript (Node.js 22+) |
| **架构模式** | 基于 Gateway 的插件系统 |
| **核心技术** | Pi Agent、WebSocket、插件架构 |
| **用户文档** | [docs.openclaw.ai](https://docs.openclaw.ai) |
| **仓库地址** | [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw) |

## 文档结构

```
docs/technical/
├── README.md                      # 本文件
├── 01-project-overview.md         # 问题陈述与设计目标
├── 02-architecture.md             # 系统架构与设计模式
├── 03-repo-structure.md           # 目录结构与文件组织
├── 04-core-modules/
│   ├── README.md                  # 模块索引
│   ├── agent-system.md            # AI 代理实现
│   ├── channel-system.md          # 消息平台集成
│   ├── plugin-system.md           # 扩展架构
│   ├── gateway.md                 # WebSocket 控制平面
│   ├── config-system.md           # 配置层次结构
│   └── tools-and-skills.md        # 工具与技能框架
├── 05-key-workflows.md            # 启动、消息处理、插件加载、LLM 调用流程
├── 06-extensibility.md            # 扩展点与 API
├── 07-engineering-quality.md      # 测试、日志、错误处理
├── 08-takeaways.md                # 设计经验与教训
├── 09-llm-invocation.md           # LLM 调用详解（核心）
└── 10-glossary.md                 # 项目术语表
```

## 文档约定

- **文件路径** 相对于仓库根目录（如 `src/gateway/server.ts`）
- **代码片段** 使用 TypeScript 语法高亮
- **架构图** 使用 ASCII 艺术以保证清晰度
- **[文档链接](https://docs.openclaw.ai)** 引用官方用户文档

## 贡献本文档

添加新功能或进行重大架构更改时，请更新相关章节。遵循以下原则：

1. **具体明确** - 引用实际的文件路径和函数名
2. **解释原因** - 记录设计决策，而不仅仅是现状
3. **保持最新** - 代码更改时同步更新文档
4. **避免假设** - 不要假设读者对代码库有先验知识
