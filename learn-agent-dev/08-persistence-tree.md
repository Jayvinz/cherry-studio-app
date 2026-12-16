# 08 持久化：消息树、分支与恢复

> 目标：理解为什么"存一个 messages 数组"一定会失败，以及一张树表如何同时支持分支、重试、
> 多模型并答和进程恢复。

---

## 8.1 先看一个必然失败的方案

新手最常写的表：

```sql
CREATE TABLE messages (
  id TEXT PRIMARY KEY,
  session_id TEXT,
  role TEXT,
  content TEXT
);
```

一开始能用。然后你加了重试（同一条提问想再答一次），问题来了：旧答案删不删？

- 删了 → 用户想对比两个答案就没法了，而且旧答案里的工具调用真的执行过；
- 不删 → 顺序怎么排？模型看到的"历史"是哪一条？

再加"多模型并答"（同一个问题问三个模型），你就有三条 assistant 消息共享一条 user 消息——
用 `session_id + 顺序` 已经表达不了了。

**结论：对话是一棵树，不是一条线。** 每一次"重答""改写""换个模型"都是分叉。

---

## 8.2 树模型：四个字段撑起全部语义

`src/backend/data/db/schemas/agentSessionMessage.ts`：

```ts
export const agentSessionMessageTable = sqliteTable('agent_session_message', {
  id: uuidPrimaryKeyOrdered(),
  sessionId: text().notNull().references(() => agentSessionTable.id, { onDelete: 'cascade' }),
  // Previous message in the tree; NULL only for a Session's first question.
  parentId: text().references((): AnySQLiteColumn => agentSessionMessageTable.id, { onDelete: 'cascade' }),
  // 0 = ordinary branch; >0 = answers of one multi-model question under the same parent.
  siblingsGroupId: integer().notNull().default(0),
  // Correlation id for one question and its answers; nullable per protocol (system rows)
  turnId: text(),
  role: text().notNull(),
  status: text().notNull(),
  …
});
```

四个字段的职责：

| 字段 | 作用 | 类比 |
| --- | --- | --- |
| `parentId` | 树的上游 | 链表的 `prev`，但可以多个 `next` |
| `siblingsGroupId` | 标记"同一批并答" | 同一请求的多个 response 的分组号 |
| `turnId` | 把"一个提问 + 它的所有回答"绑在一起 | 一次事务 id |
| `id` | 稳定身份 | 前面说过的"ID 先分配"的基础 |

Session 表里还有两个关键列：

```ts
// Selected leaf of the message tree (Desktop's topic.activeNodeId).
// Display and model history walk parentId upward from it.
activeNodeId: text(),
/** Highest message position allocated in this session, including deleted positions. */
lastPos: integer('last_pos').notNull().default(0),
```

**`activeNodeId` 是整个设计的核心。**

- 显示哪条历史？从 `activeNodeId` 沿 `parentId` 往上走，得到的那条链。
- 下一次提问接在哪？接在 `activeNodeId` 后面。
- 切换到另一个分支？改 `activeNodeId` 就行，**一条消息都不用动**。

> Android 对照：这就是一个邻接表树（adjacency list），`activeNodeId` 是"当前选中的叶子"。
> 用 Room 实现时，一条递归 CTE 或者 N 次单行查询都能拿到链。

---

## 8.3 为什么没有 turn 表

```ts
* There is no turn table: `turnId` correlates one question with all of its answers, and the Host
* projects `AgentTurnView` from an assistant row plus its live in-memory state.
```

`Turn` 是一个**视图概念**，不是存储实体。这样做的好处：

- 不会出现"turn 行和 message 行不一致"的双写问题；
- 历史消息的 turn 状态是**推导**出来的（assistant 行的 `status` + `error`），不会腐坏；
- 少一张表，少一类事务边界。

代价是：想查"所有失败的 turn"要扫消息表。但项目接受这个代价，因为这种查询不是热路径。

> 设计启示：**不要为了"概念完整"建表**。只有当这个概念自己有独立生命周期、独立写入方、
> 独立查询需求时，才值得一张表。

---

## 8.4 六张表的分工

| 表 | 存什么 | 为什么单独 |
| --- | --- | --- |
| `agent` | Agent 定义（指令、模型、审批偏好） | 被多个 Session 引用，可编辑 |
| `agent_tool_binding` | 该 Agent 允许的 MCP 绑定与策略 | 需要独立增删，且 server 删除后要保留"悬空"身份 |
| `agent_session` | 会话元数据 + `activeNodeId` + 分支来源 | 树的根，生命周期单位 |
| `agent_session_message` | 消息节点（含 `inferenceSnapshot`、`contextCheckpoint`） | 树结构 |
| `agent_session_message_part` | 消息内的有序片段 | 一条消息可能几十个 part，独立行便于按需读 |
| `agent_session_tool_output` | 工具大结果 | 与消息分离，避免主表膨胀 |

最后一张表值得注意：**工具输出可能很大**（几 MB 的 JSON）。放到独立表，消息查询就不会被拖慢，
而且可以单独做保留策略（比如"30 天后只留摘要"）。

---

## 8.5 checkpoint：一个被误解的东西

`agent_session_message.contextCheckpoint` 存的是 Runtime 产出的"上下文检查点"：

```ts
export type RuntimeContextCheckpoint = {
  version: 1;
  anchorTurnId: string;
  payload: RuntimeJsonValue;   // Host 不解释，只校验
};
```

三个关键约束：

1. **Host 不解析 `payload`**。它只检查：版本是不是 1、`anchorTurnId` 是否属于这个 Session、
   序列化后是否 ≤ 256 KiB。
2. **它不是"会话状态"**，是"上下文产物"。丢了不影响正确性，只是下次要多喂点历史。
3. **校验失败就回退全量历史**。注释写得很明确：

> With no checkpoint—or an invalid, incompatible, oversized, or orphaned candidate—the Host supplies
> the entire grouped history.

这个设计非常重要：**checkpoint 是优化，不是真相来源**。真相永远是完整的消息树。

> 你如果抄这套，务必保留"回退全量"的路径。很多实现把 checkpoint 当成唯一来源，一旦版本升级
> 或者数据损坏，整个会话就打不开了。

---

## 8.6 分支的六种操作

协议里定义了六种改变树形状的操作，各有明确语义：

| 操作 | 做什么 | 关键约束 |
| --- | --- | --- |
| `retryMessage` | 同一问题再答一次 | 成功的答案 → 加兄弟；失败/中断的叶子 → 原地替换 |
| `editUserMessage` | 改写提问 | **不动原提问**，在它旁边加一个兄弟问题 |
| `editMessage` | 改答案的正文 | 只改文本片段，不动推理/工具记录 |
| `selectMessage` | 切换分支 | 改 `activeNodeId`，不调模型，不停止别处的执行 |
| `forkSession` | 复制一条链到新会话 | 源码会话必须空闲（clean cut） |
| `deleteTurn` | 删掉一轮 | 不是撤销，副作用不会回滚 |

两个反直觉但正确的决定：

**决定一：改写提问不覆盖，而是分叉。**

> The edit branches beside the original question. … The original question, its answers and all
> descendants remain unchanged.

理由：旧答案里的工具真的执行过，历史不能凭空消失。用户想对比，随时能切回去。

**决定二：删除不是撤销。**

> Deletion is not an undo. A turn's tool calls already changed the one real world, and erasing their
> record does not reverse them; the Agent simply no longer sees that it made them.

这句话应该贴在每个 Agent 产品的设计文档首页。**用户删掉一条"已发送邮件"的记录，邮件还在对方
邮箱里。**

---

## 8.7 恢复：进程死了怎么办

这是移动端和 Web 最大的差别。手机随时可能杀进程。

项目的三层处理：

### 第一层：启动对账

```ts
// On process restart, the Host reconciles unfinished local turns to `interrupted`,
// replaces their non-terminal tool parts with `interrupted` parts carrying normalized results,
// and removes live approvals; version 1 does not resume execution.
```

注意三个动作：

1. `running` 的 turn → `interrupted`；
2. `running` / `awaiting-approval` 的 tool part → `interrupted` + 规范化结果；
3. 清空 pending approvals。

**为什么必须终结 tool part？** 因为历史重放时，一个"没有结果的 tool call"会让模型报错。
第 03 章说过，这里再强调一次：这是硬约束，不是优化。

### 第二层：不自动恢复执行（v1）

Version 1 明确不 resume。用户看到的是"已中断，可重试"。

这是**诚实**的做法：进程死的时候，你不知道那个 HTTP 请求发出去没有、文件写了一半没有。
自动重发可能导致重复扣款。

### 第三层：可恢复的持久运行时（Pi Durable）

新版本引入了"可恢复"的能力：Pi 自己维护一份**可丢弃的工作副本**（`pi-agent.db`），
Cherry 的 `cherry.db` 仍然是唯一真相：

```text
Mobile Agent Host → AgentSessionStore → cherry.db (complete transcript)
    ↕ DurableAgentRuntime contract
Pi Harness → pi-agent.db (disposable after settlement)
```

"disposable" 这个词很关键：**副本丢了不要紧，可以从主历史重建**。重建时用 checkpoint + 完整
历史尾部，不需要重新调模型。

> 这是一个很好的分层：**真相只有一个（应用库），执行状态可以丢、可以重建。**
> 反过来（把执行状态当真相）会导致数据库里塞满引擎私有格式，永远无法迁移。

---

## 8.8 Android 特有的坑：CursorWindow

这是本项目里唯一一段"专门为 Android 写的错误识别"代码：

```ts
/** Storage exhaustion can be wrapped by Expo, a transaction rollback, or Pi. */
export function isStorageOutOfMemoryError(error: unknown): boolean {
  const pattern =
    /\b(?:SQLITE_NOMEM|(?:SQLite)?OutOfMemory(?:Error|Exception)|WindowTooLarge(?:Exception)?|CursorWindowAllocationException)\b|(?:could not allocate|row too big to fit).*CursorWindow|…/is;
  …
}
```

`CursorWindowAllocationException` 是 Android 独有：SQLite 查询结果要装进一个 2MB 左右的
共享内存窗口，**一行太大就会 OOM**。

一个"工具输出 3MB JSON"的设计，在 iOS 上可能只是慢，在 Android 上直接崩。

所以要做的不是"捕获异常"，而是**从源头限制单行大小**：

- 工具结果上限（第 07 章）；
- 大结果单独放 `agent_session_tool_output`；
- 消息 parts 按需分页读。

> 如果只记一句话：**Android 上"一条记录能有多大"是必须显式设计的东西。**

---

## 8.9 事务边界

三条规则：

1. **预留是一个事务**：user message + assistant 占位符 + snapshot，要么全有要么全无。
2. **终态是一个事务**：message 状态 + turn 状态 + usage 一起提交。
3. **事件在提交之后发**。

为什么 2 要一起提交？因为"消息已完成但用量没记"会导致统计缺失；"用量记了但消息没完成"会让
用户看到一条永远 pending 的消息带着费用。

---

## 练习

1. 画出这样一次操作后的树：提问 Q1 → 回答 A1 → 提问 Q2 → 回答 A2，然后用户改写 Q1 为 Q1'。
   （提示：`activeNodeId` 指向谁？Q1 和 Q1' 是什么关系？）
2. 在 `agentSessionMessage.ts` 里找到 `siblingsGroupId` 相关的注释，说明它和 `turnId` 的区别。
3. 假设你的工具返回 4MB JSON，在 Android 上会发生什么？列出三种修法。

---

## 小结

- 对话是树：`parentId` + `activeNodeId` + `siblingsGroupId` + `turnId`。
- 没有 turn 表，turn 是投影。
- checkpoint 是优化，真相是完整消息树；校验失败必须能回退。
- 恢复要终结未完成的工具；v1 不 resume 是诚实，不是缺陷。
- Android 上要主动限制单行大小。

下一章：[09 上下文工程](./09-context-engineering.md)
