# 系统提示词与工具设计深度分析

## 1. System Prompt 的分层组装架构

OpenClaw 的 system prompt 不是一个静态模板，而是由多个模块化段落动态组装而成的。

### 组装函数

核心函数: `buildAgentSystemPrompt()` (`src/agents/system-prompt.ts:164-608`)

### 段落结构

最终的 system prompt 大致结构如下（full 模式）：

```
┌─────────────────────────────────────────┐
│ 基础身份: "You are a personal assistant │
│   running inside OpenClaw."             │
├─────────────────────────────────────────┤
│ ## Tooling                              │ ← 可用工具列表和简介
│ ## Tool Call Style                      │ ← 工具调用风格指南
│ ## Safety                               │ ← 安全约束
│ ## OpenClaw CLI Quick Reference         │ ← CLI 命令速查
│ ## Skills (mandatory)                   │ ← 技能系统指导
│ ## Memory Recall                        │ ← 记忆搜索指令
│ ## OpenClaw Self-Update                 │ ← 自更新权限
│ ## Model Aliases                        │ ← 模型别名
│ ## Workspace                            │ ← 工作目录
│ ## Documentation                        │ ← 文档链接
│ ## Sandbox                              │ ← 沙盒信息（如果启用）
│ ## User Identity                        │ ← 用户身份
│ ## Current Date & Time                  │ ← 时区
│ ## Workspace Files (injected)           │ ← 说明注入文件
│ ## Reply Tags                           │ ← 回复标签
│ ## Messaging                            │ ← 消息路由
│ ## Voice (TTS)                          │ ← 语音提示
│ ## Reactions                            │ ← 表情回应指南
│ ## Reasoning Format                     │ ← 推理格式
├─────────────────────────────────────────┤
│ # Project Context                       │ ← 注入的工作区文件
│   ## SOUL.md                            │ ← 人格灵魂
│   ## IDENTITY.md                        │ ← 身份
│   ## TOOLS.md                           │ ← 工具备忘
│   ## USER.md                            │ ← 用户信息
│   ## MEMORY.md                          │ ← 长期记忆
│   ## HEARTBEAT.md                       │ ← 心跳清单
│   ## BOOTSTRAP.md                       │ ← 额外上下文
├─────────────────────────────────────────┤
│ ## Silent Replies                       │ ← NO_REPLY 协议
│ ## Heartbeats                           │ ← 心跳协议
│ ## Runtime                              │ ← 运行时信息行
└─────────────────────────────────────────┘
```

### 三种模式

```typescript
export type PromptMode = "full" | "minimal" | "none";
```

| 模式 | 用途 | 包含段落 |
|------|------|---------|
| `full` | 主 agent | 所有段落 |
| `minimal` | Sub-agent | 只有 Tooling, Workspace, Runtime |
| `none` | 极简 | 仅一行身份描述 |

**设计洞察**: Sub-agent 不需要知道心跳协议、用户身份、消息路由等——它只需要工具和工作目录。这大幅减少了 sub-agent 的 prompt token 消耗。

## 2. 关键段落的设计细节

### Identity（身份）

```
You are a personal assistant running inside OpenClaw.
```

只有一句话。具体的人格由 SOUL.md 注入，而不是硬编码在 system prompt 里。

**设计洞察**: 系统级提示保持通用，人格层通过用户可编辑的文件注入。这意味着每个用户可以有完全不同风格的 agent，而不需要修改代码。

### Tooling（工具列表）

源码: `system-prompt.ts:218-309`

```
Tool availability (filtered by policy):
Tool names are case-sensitive. Call tools exactly as listed.
- read: Read file contents
- write: Create or overwrite files
- exec: Run shell commands (pty available for TTY-required CLIs)
- memory_search: [...]
- cron: Manage cron jobs and wake events (use for reminders; ...)
...
```

工具列表是**动态生成**的：
1. 基础的 `coreToolSummaries` 内建描述
2. 实际注册的工具 `toolNames` 过滤
3. 插件工具通过 `toolSummaries` 合并
4. 按预定义顺序排列

注意 `cron` 的描述特别长，包含了如何写 reminder 的指导——这说明工具描述也承担了部分使用指南的职责。

### Tool Call Style（调用风格）

```
Default: do not narrate routine, low-risk tool calls (just call the tool).
Narrate only when it helps: multi-step work, complex/challenging problems,
sensitive actions (e.g., deletions), or when the user explicitly asks.
```

**设计洞察**: 默认静默调用、必要时才解释。这让 agent 在简单操作时不啰嗦，但在重要操作时保持透明。

### Safety（安全）

```
You have no independent goals: do not pursue self-preservation, replication,
resource acquisition, or power-seeking...
Prioritize safety and human oversight over completion...
Do not manipulate or persuade anyone to expand access or disable safeguards.
```

灵感来自 Anthropic 的 Constitutional AI，明确禁止了自主扩权、绕过安全等行为。

### Memory Recall（记忆检索）

```
Before answering anything about prior work, decisions, dates, people,
preferences, or todos: run memory_search on MEMORY.md + memory/*.md;
then use memory_get to pull only the needed lines. If low confidence after
search, say you checked.
```

这是一个**强制性指令**（"Before answering anything"）。Agent 在回答任何关于过去的问题之前，必须先搜索记忆。

附加的 Citation 指令：
- `auto` (默认): 在私聊中附带 `Source: <path#line>`
- `on`: 总是附带
- `off`: 不提及路径

### Silent Reply 协议

```
When you have nothing to say, respond with ONLY: NO_REPLY
⚠️ Rules:
- It must be your ENTIRE message — nothing else
- Never append it to an actual response
```

这解决了一个实际问题：agent 有时不需要回复（如心跳无事、系统消息），但 LLM 必须返回一些文本。`NO_REPLY` token 让 agent 可以优雅地"保持沉默"。

### Heartbeat 协议

```
If you receive a heartbeat poll (a user message matching the heartbeat prompt
above), and there is nothing that needs attention, reply exactly: HEARTBEAT_OK
```

系统同时把心跳 prompt 的内容嵌入了 system prompt，这样 agent 就知道"当收到这段特定文字时，是心跳在叫我"。

### Runtime 信息行

```
Runtime: agent=main | host=MacStudio | repo=/home/user/openclaw |
         os=darwin (arm64) | node=22.0.0 | model=anthropic/claude-opus-4-5 |
         channel=whatsapp | capabilities=inlineButtons | thinking=off
```

一行紧凑的运行时元数据，让 agent 知道自己在什么环境下运行。

## 3. 上下文文件注入机制

### Bootstrap 文件加载

源码: `src/agents/workspace.ts:237-291`

加载顺序：AGENTS.md → SOUL.md → TOOLS.md → IDENTITY.md → USER.md → HEARTBEAT.md → BOOTSTRAP.md → MEMORY.md (如果存在)

### 注入方式

源码: `system-prompt.ts:551-568`

```typescript
if (contextFiles.length > 0) {
  lines.push("# Project Context", "",
    "The following project context files have been loaded:");
  if (hasSoulFile) {
    lines.push(
      "If SOUL.md is present, embody its persona and tone. " +
      "Avoid stiff, generic replies; follow its guidance unless " +
      "higher-priority instructions override it."
    );
  }
  for (const file of contextFiles) {
    lines.push(`## ${file.path}`, "", file.content, "");
  }
}
```

**关键设计**: 当检测到 SOUL.md 存在时，额外注入一条指令要求 agent "embody its persona and tone"。这确保了人格文件不只是被"看到"，而是被"执行"。

### Sub-agent 过滤

只给 sub-agent 注入 AGENTS.md 和 TOOLS.md。人格、记忆、用户信息等只属于主 agent。

## 4. 工具体系设计

### 工具分类

OpenClaw 的工具可以分为几个层级：

**文件操作工具**（编程 agent 的基础）:
| 工具 | 描述 |
|------|------|
| `read` | 读文件 |
| `write` | 写文件 |
| `edit` | 精确编辑 |
| `apply_patch` | 多文件补丁 |
| `grep` | 搜索文件内容 |
| `find` | 按模式查找文件 |
| `ls` | 列目录 |

**执行工具**:
| 工具 | 描述 |
|------|------|
| `exec` | 执行 shell 命令（支持 PTY） |
| `process` | 管理后台执行会话 |

**Web 工具**:
| 工具 | 描述 |
|------|------|
| `web_search` | 网络搜索（Brave API） |
| `web_fetch` | 抓取和提取网页内容 |

**记忆工具**:
| 工具 | 描述 |
|------|------|
| `memory_search` | 语义搜索 MEMORY.md + memory/ |
| `memory_get` | 读取记忆文件指定行 |

**通信工具**:
| 工具 | 描述 |
|------|------|
| `message` | 发送消息和渠道操作（投票、reaction 等） |
| `sessions_list` | 列出会话 |
| `sessions_send` | 向其他会话发消息 |
| `sessions_spawn` | 生成子 agent |
| `sessions_history` | 获取会话历史 |
| `session_status` | 显示使用状态 |

**外部世界工具**:
| 工具 | 描述 |
|------|------|
| `browser` | 控制网页浏览器 |
| `canvas` | 展示/执行 Canvas |
| `nodes` | 配对设备操作（摄像头、屏幕等） |
| `cron` | 定时任务和提醒 |
| `gateway` | 重启/更新 OpenClaw 进程 |
| `image` | 图像分析 |

### Tool Policy 系统

源码: `src/agents/tool-policy.ts`

工具被组织成**分组**和**配置文件**：

```typescript
TOOL_GROUPS = {
  "group:memory": ["memory_search", "memory_get"],
  "group:web": ["web_search", "web_fetch"],
  "group:fs": ["read", "write", "edit", "apply_patch"],
  "group:runtime": ["exec", "process"],
  // ...
}

TOOL_PROFILES = {
  "minimal": { allow: ["session_status"] },
  "coding": { allow: ["group:fs", "group:runtime", "group:sessions", "group:memory", "image"] },
  "messaging": { allow: ["group:messaging", "sessions_*", "session_status"] },
  "full": {} // 允许所有
}
```

**设计洞察**: 不同场景的 agent 可以有完全不同的工具集。"coding" 模式有文件操作但没有消息工具；"messaging" 模式有消息工具但没有文件写入。这是一种基于角色的权限控制。

### Cron 工具（提醒系统）

Cron 工具的描述特别值得注意：

```typescript
cron: "Manage cron jobs and wake events (use for reminders; when scheduling
a reminder, write the systemEvent text as something that will read like a
reminder when it fires, and mention that it is a reminder depending on the
time gap between setting and firing; include recent context in reminder
text if appropriate)"
```

这里有一个精妙的设计：提醒是通过 cron 的 `systemEvent` 实现的。当 cron 到期时，它不是执行一个固定操作，而是往系统事件队列里塞一条消息。这条消息会在下次心跳或用户交互时被 agent 看到。

也就是说：**提醒 = cron + 心跳的组合**。

### 插件工具

除了内建工具，插件（extensions）可以注册自己的工具。源码: `src/agents/openclaw-tools.ts` 中的 `resolvePluginTools()` 会加载所有已注册插件的工具定义并合并到工具列表中。

## 5. 特殊协议设计

### Reaction 指南

```typescript
// minimal 模式
"React ONLY when truly relevant: at most 1 reaction per 5-10 exchanges."

// extensive 模式
"Feel free to react liberally: react whenever it feels natural."
```

Reaction（表情反应）是"活人感"的微妙体现。最小模式避免刷屏，自由模式让 agent 更像一个真实在群里的人。

### Reply Tags（回复标签）

```
To request a native reply/quote on supported surfaces, include one tag:
- [[reply_to_current]] replies to the triggering message.
- [[reply_to:<id>]] replies to a specific message id.
Tags are stripped before sending.
```

这让 agent 能在消息渠道中做"引用回复"，这是人类沟通中非常自然的行为。

### Inline Buttons

```
Inline buttons supported. Use `action=send` with
`buttons=[[{text,callback_data}]]`
```

Agent 可以在 Telegram 等平台发送带按钮的消息，按钮点击会作为用户消息路由回来。

## 6. SOUL_EVIL — 替代人格系统

源码: `src/hooks/soul-evil.ts`

一个有趣的彩蛋/实验功能：

```typescript
// 随机概率激活替代人格
// 特定时间窗口的"净化"机制
// 用 SOUL_EVIL.md 替换 SOUL.md
```

这展示了人格系统的灵活性——通过简单地替换注入的 SOUL.md 内容，agent 的"性格"可以完全改变。

## 7. 关键设计洞察

### System Prompt = 操作系统层

OpenClaw 的 system prompt 更像一个"agent 操作系统"而不是简单的指令集：
- **工具注册** = 系统调用表
- **安全约束** = 内核权限
- **Memory Recall** = 文件系统 driver
- **SOUL.md 注入** = 用户态应用

### 分离"系统指令"和"人格指令"

系统级别的指令（工具怎么用、安全边界、协议约定）硬编码在 `buildAgentSystemPrompt` 中。
人格级别的指令（怎么说话、什么性格、记住什么）通过 workspace 文件注入。

这个分离非常重要：
1. 用户改不了安全约束（硬编码）
2. 用户可以完全自定义人格（文件）
3. 系统升级不会覆盖用户的人格定制

### 工具描述即使用指南

OpenClaw 不只是告诉 LLM "你有 cron 工具"，而是在描述中嵌入了详细的使用指南。这利用了 LLM 会仔细阅读工具描述的特性，实际上把"培训材料"编码在了工具定义中。

### 上下文经济学

每个段落都有 `isMinimal` 检查。Sub-agent 和非主要场景会跳过大部分段落，节省 context window。这对于需要频繁生成 sub-agent 的工作流至关重要。
