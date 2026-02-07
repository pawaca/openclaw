# OpenClaw "活人感" 实现机制研究

## 研究背景

OpenClaw 是一个能在多种消息渠道（WhatsApp、Telegram、Discord、Signal、iMessage 等）上运行的 AI 个人助手。它最核心的差异化特征是 **"活人感"（Liveness）** — 即用户会觉得这个 agent 不只是在被动回复消息，而是像一个有自己记忆、有主动意识、持续存在的"人"一样在运行。

本研究从源码层面分析实现这种活人感的三大核心机制：

## 文档索引

| 文档 | 内容 |
|------|------|
| [01-memory-system.md](./01-memory-system.md) | 记忆系统：文件层级、写入触发、向量搜索 |
| [02-heartbeat-mechanism.md](./02-heartbeat-mechanism.md) | 心跳机制：定期唤醒、HEARTBEAT.md、响应协议 |
| [03-system-prompt-and-tools.md](./03-system-prompt-and-tools.md) | 系统提示词和工具设计 |
| [04-design-insights.md](./04-design-insights.md) | 设计洞察总结：自己实现"活人感 agent"的关键要点 |

## 核心洞察速览

1. **记忆 = 纯 Markdown 文件**：不依赖任何魔法数据库，agent 的记忆就是工作区里的 `.md` 文件。这意味着记忆是可审计的、可编辑的、可版本控制的。
2. **心跳 = 定时注入用户消息**：守护进程每隔 N 分钟向 agent 发送一条"心跳消息"，本质就是把一条预设的 prompt 当作用户输入发过去，让 agent 有机会主动行动。
3. **System Prompt = 分层组装**：身份人格（SOUL.md）、工具说明、记忆指令、心跳协议、安全约束等被模块化组装成最终的系统提示词。
4. **一切皆文件**：workspace 里的每个 `.md` 文件都有明确的职责分工，agent 通过读写这些文件来实现持久化的"自我意识"。
