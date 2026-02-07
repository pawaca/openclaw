# 记忆系统深度分析

## 1. 总体设计哲学

OpenClaw 的记忆系统有一个非常明确的设计哲学：**记忆 = 磁盘上的 Markdown 文件**。

引用源码中 SOUL.md 模板的话：

> Each session, you wake up fresh. These files _are_ your memory. Read them. Update them. They're how you persist.

这意味着：
- LLM 的上下文窗口会被压缩/清空，但文件不会
- Agent 需要自己学会在文件里记录和检索信息
- 用户可以直接编辑记忆文件，记忆是完全透明的

## 2. 工作区文件层级

Agent 的工作区默认在 `~/.openclaw/workspace/`，包含以下记忆相关文件：

```
~/.openclaw/workspace/
├── SOUL.md           # 人格/灵魂 - 定义 agent 的性格和行为准则
├── IDENTITY.md       # 身份 - 名字、人设、签名 emoji、头像
├── USER.md           # 用户信息 - 记录主人的偏好和信息
├── TOOLS.md          # 工具备忘 - SSH 主机、相机名称等环境信息
├── AGENTS.md         # 多 agent 清单 - 已知的其他 agent 列表
├── MEMORY.md         # 长期记忆 - 策划性的持久知识
├── BOOTSTRAP.md      # 额外的系统提示上下文
├── HEARTBEAT.md      # 心跳检查清单
└── memory/
    ├── 2025-01-15.md          # 日记 - 当天的事件和笔记
    ├── 2025-01-16.md          # 每天一个文件，追加写入
    └── 2025-01-16-config-refactor.md  # 会话摘要（session-memory hook 生成）
```

源码位置: `src/agents/workspace.ts:20-29`

```typescript
export const DEFAULT_SOUL_FILENAME = "SOUL.md";
export const DEFAULT_TOOLS_FILENAME = "TOOLS.md";
export const DEFAULT_IDENTITY_FILENAME = "IDENTITY.md";
export const DEFAULT_USER_FILENAME = "USER.md";
export const DEFAULT_HEARTBEAT_FILENAME = "HEARTBEAT.md";
export const DEFAULT_BOOTSTRAP_FILENAME = "BOOTSTRAP.md";
export const DEFAULT_MEMORY_FILENAME = "MEMORY.md";
```

## 3. 每个文件的设计意图

### SOUL.md — 人格灵魂

这是最核心的文件。它定义了 agent "是谁"。

**设计要点**:
- 不是指令列表，而是**性格描述**
- 鼓励 agent 有自己的观点："Have opinions. You're allowed to disagree"
- 强调主动性："Be resourceful before asking. Try to figure it out"
- 设立信任边界："Remember you're a guest"
- **允许 agent 自我修改**："This file is yours to evolve"

> 源码: `docs/reference/templates/SOUL.md`

**关键洞察**: SOUL.md 之所以叫"灵魂"而不是"规则"，是因为它的目标不是让 agent 遵守规则，而是让 agent 有一个可以进化的"人格基底"。

### IDENTITY.md — 身份元数据

结构化的身份信息：
- Name（名字）
- Creature（什么物种/实体）
- Vibe（气质/调性）
- Emoji（签名符号）
- Avatar（头像路径）

**设计要点**: 模板的注释写着 "This isn't just metadata. It's the start of figuring out who you are."  把身份认同的建立交给 agent 自己。

### MEMORY.md — 长期策划记忆

- 存储**决策、偏好、持久事实**
- 只在私聊主会话中加载（不在群聊上下文中暴露）
- 由 agent 主动管理，而非自动生成

**设计逻辑**: 区分"每日流水"和"持久知识"的两层记忆结构。MEMORY.md 是 agent 自己策划的精华记忆。

### memory/YYYY-MM-DD.md — 日记系统

- 每天一个文件，追加写入
- 记录日常笔记、进行中的事件、临时上下文
- 在会话开始时读取今天和昨天的日记

**设计逻辑**: 日记是 append-only 的，模拟人类的"短期记忆"和"日记习惯"。

### USER.md — 用户画像

记录关于用户（主人）的信息和偏好。让 agent 逐步了解用户。

### TOOLS.md — 环境备忘录

不控制工具的可用性，而是记录用户环境的细节：SSH 主机名、相机位置、TTS 偏好等。相当于 agent 的"环境认知地图"。

## 4. 记忆写入的触发机制

记忆的写入有三种触发路径：

### 触发路径 1: Agent 自主写入

Agent 在对话中通过 `write` / `edit` 工具直接修改工作区文件。这是最主要的路径。

System prompt 中的 Memory Recall 段落（`src/agents/system-prompt.ts:40-66`）这样指导 agent：

```
Before answering anything about prior work, decisions, dates, people,
preferences, or todos: run memory_search on MEMORY.md + memory/*.md;
then use memory_get to pull only the needed lines.
```

而 SOUL.md 中则说：

```
Each session, you wake up fresh. These files _are_ your memory.
Read them. Update them. They're how you persist.
```

### 触发路径 2: Pre-compaction Memory Flush（压缩前记忆冲刷）

**这是最精巧的设计之一。**

当会话 token 数接近上下文窗口限制时（即将触发自动压缩），系统会在压缩之前自动注入一个**静默的 agent turn**，提醒 agent 把重要信息写入磁盘。

源码: `src/auto-reply/reply/memory-flush.ts`

```typescript
export const DEFAULT_MEMORY_FLUSH_PROMPT = [
  "Pre-compaction memory flush.",
  "Store durable memories now (use memory/YYYY-MM-DD.md; create memory/ if needed).",
  "If nothing to store, reply with NO_REPLY.",
].join(" ");
```

**触发条件**（`memory-flush.ts:77-105`）:
```
totalTokens >= contextWindow - reserveTokensFloor - softThresholdTokens
```

默认参数：
- `softThresholdTokens`: 4000（在距离压缩还有 4000 token 时触发）
- `reserveTokensFloor`: 20000
- 每个压缩周期只触发一次（通过 `memoryFlushCompactionCount` 跟踪）

**设计洞察**: 这就像人类在睡觉前（类比上下文压缩）把当天重要的事情记到日记里。系统不是自动抽取记忆，而是给 agent 一个"快写日记"的机会，由 agent 自己决定什么值得记录。

### 触发路径 3: Session Memory Hook（/new 命令触发）

当用户执行 `/new` 命令开始新会话时，`session-memory` hook 会自动：

1. 读取上一个会话的最近 15 条消息
2. 使用 LLM 生成一个描述性的 slug
3. 创建 `memory/YYYY-MM-DD-<slug>.md` 文件
4. 写入会话元数据和对话摘要

源码: `src/hooks/bundled/session-memory/handler.ts`

```typescript
// 文件名格式: 2025-01-16-config-refactor.md
const filename = `${dateStr}-${slug}.md`;
```

**设计洞察**: 这是自动化的"会话记忆快照"，确保切换会话时不会丢失上下文。

## 5. 记忆检索：向量搜索系统

记忆不只是写入，还需要高效检索。OpenClaw 实现了一个完整的向量搜索引擎。

### 架构概览

```
Markdown 文件 → Chunking（分块）→ Embedding（向量化）→ SQLite 存储
                                                          ↕
用户查询 → Query Embedding → Vector Search + BM25 → 混合排序 → 返回片段
```

### 核心组件

**MemoryIndexManager**（`src/memory/manager.ts`）:
- 单例缓存（per agent + workspace + settings 组合）
- 文件监听器（chokidar）实时追踪变化
- SQLite 数据库存储（含 sqlite-vec 向量扩展）
- 多 embedding 提供者（OpenAI / Gemini / 本地 GGUF）
- 混合搜索（BM25 关键词 + 向量语义）

**Chunking 策略**:
- 目标 ~400 token/chunk，80 token 重叠
- Markdown 感知的分块（保留结构）

**搜索过程**:
1. 查询文本 → embedding 向量
2. 同时跑 vector search 和 BM25 keyword search
3. 混合排序：`finalScore = vectorWeight × vectorScore + textWeight × textScore`
4. 默认权重：vector 0.7, text 0.3

### 同步触发时机

源码: `src/memory/manager.ts`

| 触发时机 | 条件 | 源码位置 |
|---------|------|---------|
| 文件变化 | chokidar 监听 MEMORY.md + memory/ | `ensureWatcher()` |
| 会话开始 | `sync.onSessionStart = true` | `warmSession()` |
| 搜索时 | `sync.onSearch = true` 且有脏数据 | `search()` |
| 定时 | `sync.intervalMinutes` | `ensureIntervalSync()` |
| 会话 transcript 更新 | delta 阈值（100KB 或 50 行） | `processSessionDeltaBatch()` |

### Agent 工具接口

Agent 有两个记忆工具：

**memory_search** — 语义搜索
```typescript
// src/agents/tools/memory-tool.ts
description: "Mandatory recall step: semantically search MEMORY.md + memory/*.md"
parameters: { query, maxResults?, minScore? }
// 返回: snippets with path + line ranges
```

**memory_get** — 精确读取
```typescript
description: "Safe snippet read from MEMORY.md or memory/*.md with optional from/lines"
parameters: { path, from?, lines? }
```

**设计洞察**: search 先粗筛，get 再精读。避免一次性把大量记忆塞进上下文。

## 6. 关键设计洞察

### 为什么用文件而不是数据库？

1. **透明性**: 用户可以直接打开 Markdown 文件查看和编辑 agent 的记忆
2. **可移植性**: 记忆可以通过 git 管理、备份、在设备间同步
3. **LLM 友好**: LLM 天然擅长读写 Markdown 格式
4. **调试友好**: 出问题时可以直接检查文件内容

### 为什么有两层记忆（MEMORY.md vs memory/）？

模拟人类的记忆分层：
- `memory/YYYY-MM-DD.md` = 短期记忆/工作记忆（详细但会堆积）
- `MEMORY.md` = 长期记忆（精炼的、策划过的知识）

Agent 需要自己学会从日记中提炼重要信息到 MEMORY.md。

### Pre-compaction Flush 的巧妙之处

这解决了一个根本性问题：**LLM 的上下文窗口是有限的**。当窗口满了需要压缩时，很多细节会丢失。

Flush 机制在压缩前给 agent 一个"最后机会"来保存重要信息，就像：
- 人类睡前记日记
- 考试前最后几分钟把答案写下来
- 系统关机前的 buffer flush

### 为什么记忆要 agent 自己管理？

OpenClaw 选择让 agent 自主决定"什么值得记住"，而不是自动提取记忆。这有几个好处：

1. Agent 会发展出自己的记忆风格（符合 SOUL.md 的人格设定）
2. 避免自动化系统不知道什么重要，什么不重要
3. 让 agent 对自己的记忆负责，增强"自我意识感"

### Sub-agent 的记忆隔离

源码: `src/agents/workspace.ts:293-303`

```typescript
const SUBAGENT_BOOTSTRAP_ALLOWLIST = new Set([
  DEFAULT_AGENTS_FILENAME,
  DEFAULT_TOOLS_FILENAME
]);
```

子 agent 只能看到 AGENTS.md 和 TOOLS.md，看不到 SOUL.md、MEMORY.md 等。这确保了记忆的私密性——只有主 agent 拥有完整的人格和记忆。
