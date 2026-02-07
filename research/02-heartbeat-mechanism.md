# 心跳机制深度分析

## 1. 设计目标

心跳机制的核心目标是让 agent 能**主动行动**，而不只是被动回复消息。

传统聊天机器人的模式是：用户发消息 → agent 回复。心跳打破了这个模式，让 agent 每隔一段时间"醒来"审视当前状态，决定是否需要主动联系用户或执行任务。

这是"活人感"最关键的实现机制。

## 2. 架构概览

```
Gateway 启动
  └── startHeartbeatRunner()
         ├── 解析配置，确定哪些 agent 需要心跳
         ├── 为每个 agent 维护 state (lastRunMs, nextDueMs, intervalMs)
         └── setTimeout → 到期触发 requestHeartbeatNow()
                              └── runHeartbeatOnce()
                                    ├── 前置检查 (是否启用? 活跃时间? 队列忙?)
                                    ├── 读取 HEARTBEAT.md
                                    ├── 构建 prompt → 调用 LLM
                                    ├── 解析回复 (HEARTBEAT_OK vs 有内容)
                                    ├── 去重 / 可见性过滤
                                    └── 投递到目标渠道
```

## 3. HEARTBEAT.md 的内容和设计

### 默认模板

源码: `docs/reference/templates/HEARTBEAT.md`

```markdown
# HEARTBEAT.md

# Keep this file empty (or with only comments) to skip heartbeat API calls.

# Add tasks below when you want the agent to check something periodically.
```

### 实际使用示例（文档中）

```markdown
# Heartbeat checklist

- Quick scan: anything urgent in inboxes?
- If it's daytime, do a lightweight check-in if nothing else is pending.
- If a task is blocked, write down _what is missing_ and ask Peter next time.
```

### 什么时候/由谁写入？

**HEARTBEAT.md 是一个用户管理的文件**，跟代码里的 TODO list 类似：

1. **用户手动编辑**: 在工作区直接修改
2. **用户指示 agent 修改**: "Update HEARTBEAT.md to add a daily calendar check"
3. **Agent 自主修改**（如果被授权）: 心跳提示中可以包含 "If the checklist becomes stale, update HEARTBEAT.md with a better one"

**设计洞察**: HEARTBEAT.md 不是 agent 写给自己的备忘录，而是**用户给 agent 的"定期检查清单"**。但 agent 也可以被授权更新它，形成一种双向协作。

### 空文件优化

源码: `src/auto-reply/heartbeat.ts:22-52`

```typescript
export function isHeartbeatContentEffectivelyEmpty(content: string): boolean {
  // 只有空行、标题行(# ...)、空列表项(- [ ]) → 视为有效空
  // 跳过心跳 API 调用，节省成本
}
```

如果 HEARTBEAT.md 只有 headers 和空 checkbox，系统直接跳过，不调用 LLM。这是一个成本优化：不浪费 API token 在"没事可做"的心跳上。

## 4. 心跳运行的完整流程

### 步骤 1: 定时器触发

源码: `src/infra/heartbeat-runner.ts:845-871`

```typescript
const scheduleNext = () => {
  // 找出所有 agent 中最近的下次心跳时间
  let nextDue = Number.POSITIVE_INFINITY;
  for (const agent of state.agents.values()) {
    if (agent.nextDueMs < nextDue) nextDue = agent.nextDueMs;
  }
  const delay = Math.max(0, nextDue - now);
  state.timer = setTimeout(() => {
    requestHeartbeatNow({ reason: "interval", coalesceMs: 0 });
  }, delay);
  state.timer.unref?.(); // 不阻止进程退出
};
```

默认间隔 30 分钟。`unref()` 确保心跳定时器不会阻止 Node.js 进程正常退出。

### 步骤 2: 前置检查（8 项）

源码: `src/infra/heartbeat-runner.ts:483-571`

| 检查项 | 跳过原因 | 说明 |
|--------|---------|------|
| 全局开关 | `disabled` | `heartbeatsEnabled` 为 false |
| Agent 开关 | `disabled` | 该 agent 未启用心跳 |
| 间隔配置 | `disabled` | 间隔解析失败或为 0 |
| 活跃时间 | `quiet-hours` | 当前时间不在配置的活跃窗口内 |
| 队列繁忙 | `requests-in-flight` | 主消息队列中有待处理的用户消息 |
| 文件为空 | `empty-heartbeat-file` | HEARTBEAT.md 存在但内容为空 |
| 可见性 | `alerts-disabled` | 所有可见性标志都是 false |
| 渠道就绪 | 渠道特定原因 | 目标渠道未就绪（如认证问题） |

**设计洞察**:
- "队列繁忙时跳过"确保心跳不会打断正在进行的用户对话
- "活跃时间"避免半夜打扰用户
- "文件为空时跳过"节省 API 成本

### 步骤 3: 构建心跳 prompt

默认 prompt（`src/auto-reply/heartbeat.ts:5-6`）:

```
Read HEARTBEAT.md if it exists (workspace context). Follow it strictly.
Do not infer or repeat old tasks from prior chats. If nothing needs attention,
reply HEARTBEAT_OK.
```

这个 prompt 作为 **用户消息** 发送给 agent。也就是说，从 LLM 的视角看，心跳就像用户发了一条消息。

**特殊情况 — Exec Event**:

当异步命令执行完成时，使用不同的 prompt（`heartbeat-runner.ts:94-97`）:

```typescript
const EXEC_EVENT_PROMPT =
  "An async command you ran earlier has completed. " +
  "The result is shown in the system messages above. " +
  "Please relay the command output to the user in a helpful way.";
```

### 步骤 4: 调用 LLM

```typescript
const replyResult = await getReplyFromConfig(ctx, { isHeartbeat: true }, cfg);
```

心跳本质上就是**用预设 prompt 触发一次完整的 agent turn**。Agent 在这次 turn 中可以使用所有工具（读文件、搜索记忆、发消息等）。

### 步骤 5: 处理回复

回复有三种情况：

**情况 A: HEARTBEAT_OK（一切正常）**

源码: `heartbeat-runner.ts:632-663`

```typescript
const normalized = normalizeHeartbeatReply(replyPayload, responsePrefix, ackMaxChars);
// 如果回复是 HEARTBEAT_OK + 少于 300 字的附加文字 → 视为"没事"
if (normalized.shouldSkip) {
  // 发出 "ok-token" 事件，不投递消息
}
```

HEARTBEAT_OK token 的处理非常鲁棒（`src/auto-reply/heartbeat.ts:61-94`）:
- 检测消息开头或结尾的 HEARTBEAT_OK
- 处理 HTML/Markdown 包裹的情况（`<b>HEARTBEAT_OK</b>`, `**HEARTBEAT_OK**`）
- 剥离后如果剩余文字 ≤ 300 字（`ackMaxChars`），视为 ack 直接丢弃

**情况 B: 有实质内容（需要通知用户）**

Agent 决定有重要的事情需要告知用户。系统会：
1. 检查是否为重复内容（24 小时内相同文本 → 跳过，防止唠叨）
2. 检查目标渠道的可见性设置
3. 如果通过所有检查 → 投递到目标渠道

**情况 C: 空回复**

Agent 什么都没说。发送可选的 HEARTBEAT_OK 确认（如果配置了 `showOk`）。

### 步骤 6: 去重防唠叨

源码: `heartbeat-runner.ts:668-697`

```typescript
const isDuplicateMain =
  !shouldSkipMain &&
  Boolean(prevHeartbeatText.trim()) &&
  normalized.text.trim() === prevHeartbeatText.trim() &&
  startedAt - prevHeartbeatAt < 24 * 60 * 60 * 1000; // 24 小时窗口
```

如果 agent 连续两次心跳返回完全相同的内容，第二次会被静默吞掉。这防止了 agent 对同一件事反复提醒。

### 步骤 7: 会话时间戳恢复

源码: `heartbeat-runner.ts:428-457`

```typescript
// 心跳不应该让会话保持"活跃"
// 恢复 updatedAt 到心跳之前的值
await restoreHeartbeatUpdatedAt({ storePath, sessionKey, updatedAt: previousUpdatedAt });
```

**设计洞察**: 心跳是"系统级"活动，不应该影响会话的空闲超时判断。如果不恢复时间戳，心跳会不断"续命"会话，导致它永不过期。

## 5. 配置体系

### 全局配置

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",           // 间隔
        model: "...",           // 可选：用更便宜的模型跑心跳
        target: "last",         // 投递目标: last|none|<channel>
        to: "+1555...",         // 可选：指定收件人
        prompt: "...",          // 自定义心跳 prompt
        ackMaxChars: 300,       // HEARTBEAT_OK 后允许的最大字符数
        includeReasoning: false, // 是否发送推理过程
        activeHours: {
          start: "08:00",
          end: "24:00",
          timezone: "user"      // user|local|<IANA>
        },
        session: "main"         // 在哪个会话中运行心跳
      }
    }
  }
}
```

### 可见性控制（per-channel）

```yaml
channels:
  defaults:
    heartbeat:
      showOk: false        # 不发送 HEARTBEAT_OK 确认
      showAlerts: true      # 发送实质内容
      useIndicator: true    # 发出 UI 指示器事件
```

**设计洞察**: 分层覆盖（per-account > per-channel > channel defaults > built-in）让用户精细控制不同渠道的心跳行为。比如 Telegram 上显示所有，WhatsApp 工作号上只显示紧急的。

## 6. Wake 请求与合并

源码: `src/infra/heartbeat-wake.ts`

```typescript
export function requestHeartbeatNow(opts?: {
  reason?: string;
  coalesceMs?: number; // 默认 250ms
})
```

多个 wake 请求在 250ms 窗口内会被合并成一次运行。这防止了并发事件（比如多个异步命令同时完成）触发多次心跳。

Wake 原因类型：
- `interval` — 定时器到期
- `requested` — 手动触发（CLI `openclaw system event --mode now`）
- `exec-event` — 异步命令完成
- `retry` — 上次因队列繁忙跳过，重试

## 7. 事件系统

源码: `src/infra/heartbeat-events.ts`

每次心跳运行都会发出事件：

```typescript
type HeartbeatEventPayload = {
  ts: number;
  status: "sent" | "ok-empty" | "ok-token" | "skipped" | "failed";
  to?: string;
  preview?: string;        // 内容预览（200 字截断）
  durationMs?: number;
  channel?: string;
  indicatorType?: "ok" | "alert" | "error";
};
```

UI 层可以订阅这些事件来显示心跳状态指示器。

## 8. 关键设计洞察

### 心跳 ≠ Cron

心跳和 cron 虽然都是定期执行，但有本质区别：

| 特性 | 心跳 | Cron |
|------|------|------|
| 目的 | Agent 自主审视状态 | 执行特定的预定任务 |
| Prompt | 通用的"检查一下" | 具体的任务指令 |
| 会话 | 在主会话中运行 | 独立的系统事件 |
| 回复 | 可能没有（HEARTBEAT_OK） | 通常有结果 |
| 上下文 | 完整的会话历史 | 只有 cron 指令 |

### 为什么用"发用户消息"而不是"系统调用"？

心跳的核心实现是**给 agent 发一条用户消息**。这比设计一个特殊的"心跳 API"简单得多，而且：
- Agent 可以用所有已有的工具来响应
- 心跳回复会自然地加入会话历史
- 不需要任何特殊的 agent 侧逻辑

### HEARTBEAT_OK 协议的优雅

这是一个简单但有效的协议设计：
- Agent 回复 `HEARTBEAT_OK` = "一切正常，不需要打扰用户"
- Agent 回复其他内容 = "有事情需要通知用户"
- 系统负责剥离 token、去重、可见性过滤

这让 agent 可以用自然语言做决策，系统只负责简单的模式匹配。

### 成本意识设计

1. 空 HEARTBEAT.md → 直接跳过，不调用 LLM
2. 可以用更便宜的 model 跑心跳
3. target: "none" 可以只跑内部状态更新
4. 去重防止重复投递
5. 活跃时间窗口避免无效调用

### 不影响会话活跃度

恢复 `updatedAt` 时间戳是一个关键细节。它确保心跳是"观察者"而非"参与者"——心跳运行不会阻止会话因空闲而过期。
