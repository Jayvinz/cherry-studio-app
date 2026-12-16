# 03 一次对话的生命周期

> 目标：能完整说出"用户按下发送"到"第一段文字出现在屏幕上"之间发生的每一件事，以及为什么顺序不能换。

---

## 3.1 全景

```
用户点发送
   │
   ├─(1) 组装输入 —— composer 把文本、附件、（可能的）Skill 选择变成 AgentInputPart[]
   │
   ├─(2) 准入 —— Host.startSession / submitMessage
   │        │
   │        ├─(3) 准备（无写入）：附件落地 → 资源账本 → 模型 preflight → 工具快照 → 系统提示 → 历史
   │        │
   │        └─(4) 预留（一个事务）：user message + assistant 占位符 + inferenceSnapshot
   │
   ├─(5) 执行 —— conversations.submit(lane, …) → Pi 的 模型→工具→结果 循环
   │
   ├─(6) 投影 —— RuntimeEvent → AgentEvent → 前端 live state（节流后上屏）
   │
   └─(7) 终态 —— 先提交 message/turn 终态，再广播 terminal 事件
```

下面逐段看代码。

---

## 3.2 (1)(2) 输入与准入：Draft 边界

一个新手最容易忽略的设计是：**新会话不是一个空 Session**。

`AgentProtocol` 里有两个入口：

```ts
startSession(input: { sessionId; userMessageId; assistantMessageId; agentId; parts; … })
submitMessage(input: { sessionId; userMessageId; assistantMessageId; parts; … })
```

`startSession` 是 **Draft → Session 的唯一边界**。注释写得很清楚：

- 它先做和 `submitMessage` 一样的"无写入准备"；
- 准备成功后，才**在一个事务里**创建 Session、第一条用户消息、assistant 占位符；
- 所以**失败的 Draft 提交不会留下空会话**。

为什么重要？如果先建 Session 再准备，用户每次"发一句失败"都会在侧边栏多一条空对话。
这是产品级细节，但根因是事务边界。

还有一个细节：**ID 在 await 之前就分配好了**。

> The chat send action allocates UUID v7 message IDs, and a Session ID for a new conversation,
> before awaiting either operation. It immediately displays the submitted text, files, and assistant
> waiting row with those IDs.

这样做的效果是：用户点发送的瞬间，界面就能把"我发的那句话 + 一个等待中的气泡"渲染出来，
**不用等后端返回**；之后事件到达时用的是同一批 ID，可以无冲突合并。

> Android 对照：相当于你先自己生成 `messageId`，把本地行插入 Room（或用 Paging 的本地占位），
> 等到确认后再更新状态。ID 由客户端生成而不是数据库自增，是为了让"乐观 UI"和"服务端确认"对齐。

---

## 3.3 (3) 准备：一次 turn 的所有材料

入口是 `prepareResolvedTurn`（`src/backend/ai/agent/host/turnPreparation.ts`），它做五件事：

```ts
const { availableFiles, inputFiles, parts } = await resolveTurnManagedInput(…);
const resources = createTurnResourceLedger(inputFiles, historyRefs, availableFiles);
…
const modelPreflight = await preflightTurnModel(runtime, agent.model, signal);
const canUseTools =
  agent.mode === 'standard' &&
  runtime.descriptor.capabilities.tools &&
  modelPreflight.supportsTools;
…
systemTools    = await dependencies.systemCapabilities.getTools({ … resources … });
configuredTools = await dependencies.runtimeTools.resolve(agent.id, …);
```

拆开看：

**a) 附件先落地成"受管文件"**
用户选的图片/文档先进入应用文件存储，得到一个 `fileEntryId`；本次 turn 内能访问哪些文件由
`createTurnResourceLedger` 生成一个**单调账本**（当前输入 + 历史里引用过的）。工具的
`read_file` 之类只能读账本里的 id，**模型无法通过路径越权**。

这是"能力边界"而不是"参数校验"：它把"能访问什么"变成了一个**集合**，而不是一段可能被绕过的判断。

**b) 模型 preflight**
在真正花钱之前，先问清楚：支不支持工具调用？上下文多大？能不能吃图片？

```ts
const canUseTools =
  agent.mode === 'standard' &&          // 产品模式开关
  runtime.descriptor.capabilities.tools &&  // 引擎能力
  modelPreflight.supportsTools;         // 这个模型的能力
```

三个条件全满足才给工具。少一个就退化成纯聊天——**而不是给一堆模型用不了的工具**。

**c) 冻结工具快照**
注意 `getTools` 的入参里传了 `resources` 和 `model`。也就是说，同一个工具在不同 turn 里
可能是不同的（不同的文件账本、不同的模型能力、不同的系统权限）。快照一旦生成，**本轮不再变**。

> 配置改动对下一轮生效，对本轮无效。这条保证了"用户在你写文件写到一半时改了权限"不会把
> 当前 turn 弄成半残状态。

**d) 拼系统提示**
用本轮快照里**真实存在**的工具，决定写哪些能力说明（第 09 章）。

**e) 取历史**
按 turn 分组、带 checkpoint（第 08、09 章）。

---

## 3.4 (4) 预留：一个事务解决"身份"问题

准备完成后才进入 `reserveSubmission`。它在一个事务里写入：

- 用户消息（`userParts` 已规范化）
- assistant 占位符（`status: 'pending'`）
- `inferenceSnapshot`：本轮用的模型、参数、工具身份与策略的**冻结副本**

```ts
const reservation = {
  sessionId,
  userMessageId: input.userMessageId,
  assistantMessageId: primary.input.assistantMessageId,
  userParts: primary.plan.userParts,
  modelId: primary.plan.inferenceSnapshot.model.uniqueModelId,
  inferenceSnapshot: primary.plan.inferenceSnapshot,
  …(others.length ? { additionalReplies: … } : {}),
};
```

为什么要把 `inferenceSnapshot` 存进消息里？因为**历史必须是自解释的**。用户三个月后回看这条回答，
即使当时的 Agent 已经被改得面目全非，也要能显示"这条是用 GPT-X、带了哪些工具、审批策略是什么"。

> 这是一个很值得抄的设计：**不要用"当前配置"去解释"历史内容"**。凡是渲染历史需要的信息，
> 都应该在写入时快照下来。

---

## 3.5 (5) 执行：把活交给 Runtime

真正启动执行的是这段（`DurableAgentHost.submitTargets`）：

```ts
const state = await this.attach(target.lane);
plan.usageAttribution.bindMessage({ id: assistant.id, kind: 'agent-session' });
…
const submitted = await this.conversations.submit(target.lane, {
  requestId: assistant.id,     // 幂等键：同一请求重复提交不会执行两次
  turnId,
  userMessageId: input.userMessageId,
  assistantMessageId: assistant.id,
  createdAt: Date.parse(assistant.updatedAt),
  input: toRuntimeInputParts(plan.inputParts, plan.resources, attachments[index]!),
  metadata: { … inferenceSnapshot, workspaceFolderId, referencedFileEntryIds … },
});
```

几个点：

- **`requestId` 是 assistant 消息 id**。这让"重发"变成幂等操作：Pi 侧看到同一个 requestId 就知道
  这是同一次请求。
- **`lane` 不是 sessionId**。`RuntimeLane = { sessionId, slot }`，slot 表示"第几份工作副本"。
  一个 Session 可以有多份副本（多模型并答、分支），最多 8 份。
- **Host 不执行模型**。它只是把材料递过去，然后开始监听事件。真正的
  `模型 → 工具 → 结果 → 模型` 循环在 Pi 内部。

---

## 3.6 (6) 投影：RuntimeEvent → AgentEvent

Runtime 吐出的是**引擎语义**的事件：

```ts
type RuntimeEvent =
  | { type: 'part.add'; index: number; part: RuntimeOutputPart }
  | { type: 'text.delta'; partId: string; text: string }
  | { type: 'part.replace'; part: RuntimeOutputPart }
  | { type: 'approval.requested'; approval: RuntimeApproval }
  | { type: 'context.compaction'; compaction: RuntimeContextCompaction }
  | { type: 'usage'; … }
  | { type: 'completed'; contextTokens?: number }
  | { type: 'failed'; error: RuntimeError }
  | { type: 'cancelled' };
```

Host 把它翻译成**产品语义**：

```ts
type AgentEvent =
  | { type: 'message.created'; message }
  | { type: 'message.delta'; delta }
  | { type: 'message.finalized'; message }
  | { type: 'turn.updated'; turn }
  | { type: 'approval.requested' | 'approval.resolved' }
  | { type: 'context.updated' | 'context.usage.updated' }
  | { type: 'session.updated' } …
```

差别在哪？

| RuntimeEvent | AgentEvent | 为什么变 |
| --- | --- | --- |
| `text.delta` | `message.delta{op:'text.append'}` | UI 只关心"哪条消息的哪个片段追加了什么" |
| `part.add` | `message.delta{op:'part.add'}` | 同上，附带稳定 partId |
| `usage` | **不出现** | 用量是记账，不是 UI 事件 |
| `failed` | `turn.updated{status:'failed', error}` | UI 需要的是"这轮失败了"这个状态 |

**关键规则：并不是所有 Runtime 事件都该被 UI 看到。** 这是"翻译"而不是"透传"的意义。

---

## 3.7 (7) 终态：三条不可违反的顺序

```ts
// 1. 先把 message/turn 的终态写进库
// 2. 再 publish message.finalized / turn.updated
// 3. 之后再也不会出现任何内容事件
```

协议里的不变量是这么写的：

1. 一个 Session 最多一个活动 turn；
2. 准入必须先预留 user message 和 assistant 占位符；
3. 每个被接受的 turn 恰好到达一个终态；
4. 终态之后不再接受任何内容事件；
5. **终态消息与 turn 状态先提交，终态事件后发布**；
6. 取消是幂等的，且以 `cancelled` / `interrupted` 结束，**不是 `failed`**。

第 6 条特别值得品：用户主动停止不是错误。如果把它记成 `failed`，UI 会弹重试、统计会算失败率、
模型下次会看到一条"错误"，全错。

---

## 3.8 失败分类：一张必须记住的表

协议定义了封闭的 `reasonCode` 词表。你不需要背，但要知道**为什么要分类**：

| reasonCode | 用户该看到什么 | 该做什么 |
| --- | --- | --- |
| `auth` / `permission` | "密钥/权限有问题" | 跳设置页 |
| `region` | "该地区不可用" | 换服务商 |
| `model_not_found` | "模型不存在或不可用" | 重新选择模型 |
| `quota` / `rate_limit` | "额度/频率" | 稍后重试，或换 key |
| `context_length` | "上下文太长" | 触发压缩，或新建会话 |
| `payload_too_large` | "附件太大" | 换文件 |
| `network` / `proxy_tls` / `stream_interrupted` | "网络中断" | 可重试 |
| `content_filter` | "内容被拦截" | 改写 |
| `timeout` / `provider_unavailable` | "服务超时/不可用" | 稍后重试 |
| `invalid_input` / `tool_limit` | "参数不合法 / 工具调用超限" | 调整请求或模型 |
| `tool_failed` / `mcp` | "工具执行失败" | 看工具详情 |
| `parse` / `internal` / `unknown` | "解析或内部错误" | 报障，附诊断信息 |

上面是常用项，完整词表共 21 个 `reasonCode`（`AgentFailureSnapshot`）。

还有两个**外层 `code`** 不属于 `reasonCode`：`INTERRUPTED`（用户取消/被中断）和
`MESSAGE_UNREADABLE`（消息无法读取）。前端的做法是：错误卡片按 `failure.reasonCode` 取标题，
这两种情况回退到外层 `code`。所以不要把"取消"塞进 `reasonCode` 表里。

> 项目里明确写了：错误的 `message` 字段是**给日志和测试用的英文诊断文本**，UI 上展示的文案
> 必须由 `code` 翻译得到。这是个很实用的规矩：不要让后端随便拼用户可见的句子。

---

## 3.9 一次"不顺利"的时序：用户中途点停止

这是最能体现设计功力的路径：

```
用户点停止
   │
   ├─ 如果还没预留（正在准备：读附件、发现工具、preflight）
   │     → cancelSubmission：中止准入，composer 恢复草稿，不显示错误
   │
   └─ 如果已经预留
         → cancelTurn：中止模型请求 + 审批等待 + 工具 signal
              → 未完成的 tool part 全部终结为 interrupted（附带规范化结果）
              → turn 落库为 cancelled
              → 广播终态
```

注意中间那句：**未完成的 tool part 必须被终结**。如果留着 `running`，下次打开会话会看到一个
永远转圈的卡片；更糟的是，重放历史时会出现"没有结果的 tool call"，模型会直接报错。

协议里对此有一条硬约束：

> No finalized message contains a tool left in `input-streaming`, `input-available`,
> `awaiting-approval`, or `running`.

---

## 3.10 Android 视角

| 这一步 | 你会怎么写 | 差异点 |
| --- | --- | --- |
| 准入 | `viewModelScope.launch { repo.send() }` | 这里必须在**应用级** scope，不是页面 scope |
| 预留 | Room 事务插入两条 | 这里多存了一个 `inferenceSnapshot` JSON |
| 执行 | 一个 `Flow<Event>` 的 SSE 循环 | 循环要能被外部 `cancel()`，且要 dup 保护 |
| 投影 | `Flow` → `StateFlow<UiState>` | 中间要做**节流合并**（第 04 章） |
| 终态 | 先 `dao.update()` 再 `_state.emit()` | 顺序反了就有幽灵消息 |

一个具体的坑：如果你用 `viewModelScope` 启动发送，用户旋转屏幕或返回上一页，协程就被取消，
模型请求断在半路，但数据库里已经有一条 `pending` 的 assistant 消息——下次进会话就是一个
永远 loading 的气泡。

正确做法是把执行放在一个**生命周期长于页面**的容器里（Application 级单例、或前台 Service），
页面只订阅。

---

## 练习

1. 在 `DurableAgentHost.ts` 里搜 `reserveSubmission`，看看它在 catch 分支里做了什么
   （提示：`reconcileUnsettled`）。思考为什么"准入失败也要对账"。
2. 找到 `cancelSubmission` 与 `cancelTurn` 的分界点，用一个词概括它们的区别。
   （答案方向：有没有 `turnId`）
3. 假设你要加一个"发送前检查余额"的步骤，它应该放在 (3) 准备 还是 (4) 预留 之前？为什么？

---

## 小结

- 顺序是设计：**无写入准备 → 事务预留 → 执行 → 投影 → 先落库后广播**。
- ID 由客户端先生成，是为了乐观 UI 与事件合并。
- `inferenceSnapshot` 让历史自解释。
- 停止不是失败；未完成的工具必须被终结。

下一章：[04 流式与前端状态](./04-streaming-state.md)
