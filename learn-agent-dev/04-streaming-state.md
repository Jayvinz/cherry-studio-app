# 04 流式与前端状态

> 目标：理解"token 到屏幕"这条链路，并知道为什么每个环节都要做取舍。
> 这一章是整套资料里最容易写出 bug 的地方，也是最容易体现工程质量的地方。

---

## 4.1 核心矛盾

流式带来两个互相冲突的需求：

1. **要实时**：字要一个字一个字地出现，否则用户以为卡住了；
2. **要便宜**：一秒钟可能到达几百个 delta，如果每个都触发一次 React 重渲染，帧率会崩。

再加上第三个需求：**不能丢字**。用户看到的文本必须和最终落库的文本完全一致。

三层解法：

```
网络 delta  →  [合并/节流]  →  UI 状态  →  [分段冻结]  →  Markdown 渲染
```

---

## 4.2 第一个决定：delta 不进查询缓存

项目里有一条原则，写得很直白：

> Streaming deltas stay out of React Query. They are composed over persisted rows by stable message
> id at the chat presentation boundary.

为什么？

React Query（相当于 Android 的"带缓存的 Repository + Paging"）假设数据是**离散的、可缓存的**。
把每个 token 写进缓存会导致：

- 缓存层做结构化比较/深拷贝的成本被放大几百倍；
- 任何一次 invalidate 都会丢掉中间态；
- 缓存条目带着"正在变化"的数据，语义就崩了。

所以最终架构是**双源合并**：

| 数据源 | 内容 | 谁负责 |
| --- | --- | --- |
| 持久化分页 | 已结算的历史消息（旧消息） | Data API + React Query 无限查询 |
| live 快照/事件 | 当前正在跑的这一轮（含正在流的消息） | `AgentSessionChatClient` |

合并规则：**按 message id 合并，持久化后丢弃 live 副本**。

```ts
// 伪代码，对应 useLocalConversation + AgentSessionChatClient
merged = merge(historyPages, liveMessages, /* key */ m => m.id)
```

这样即使事件在"历史查询返回"之前或之后到达，也不会出现重复行或丢行——因为 id 是同一个
（还记得第 03 章"ID 先分配"吗）。

---

## 4.3 客户端：一个很小的 store

`src/frontend/features/chat/runtime/AgentSessionChatClient.ts` 不依赖 React，是一个纯粹的类。
它维护每个 Session 的：

```ts
type AgentSessionChatState = {
  activeTurn: AgentTurnView | null
  queuedInputs: QueuedInput[]
  liveMessages: AgentMessageView[]
  pendingApprovals: AgentApprovalView[]
  pendingQuestion: PendingQuestion | null
  sessionId: string
  status: 'idle' | 'observing' | 'ready' | 'error'
  transcriptRevision: number
  …
}
```

React 侧用 `useSyncExternalStore` 订阅（`useLocalConversation.ts`）。这条模式很值得抄：

> **把"事件 → 状态"的逻辑写在纯 TS 类里，React 只做"读快照 + 订阅"。**

好处是：可单元测试（不需要渲染）、可被非 React 代码调用（比如提交流程里也需要读状态）、
不依赖组件生命周期。

---

## 4.4 订阅：先装快照，再消费事件

这是流式最容易出竞态的地方。错误写法：

```ts
// 反例
const unsubscribe = observe(listener)   // 先订阅
const snapshot = await getSnapshot()    // 再取快照 → 中间的事件丢了
```

正确顺序在 `observe()` 里：

```ts
.observeSession(sessionId, (event) => {
  // 事件先入队，等快照装上之后再依次应用
  if (!installed) pending.push(event)
  else this.applyEvent(entry, event)
})
.then((observation) => {
  this.installSnapshot(entry, observation.snapshot, isRefresh)  // 先装
  while (pending.length) this.applyEvent(entry, pending.shift()!)  // 再补
})
```

协议层保证了这个操作的原子性：

> `observeSession` registers the listener and captures the snapshot as one Host operation, so an
> event cannot fall into a snapshot/subscription gap.

也就是说：**订阅 + 取快照必须是一个原子操作**，不能拆成两步。

> Android 对照：`flow.onStart { emit(initial) }.stateIn(...)` 其实就是在做同一件事——把"初始值"
> 和"后续流"接上，避免中间空窗。自己手写 `callbackFlow` 时尤其容易漏。

---

## 4.5 三类 delta，三种处理

协议只允许四种增量操作（`AgentMessageDelta`）：

```ts
type AgentMessageDelta =
  | { op: 'part.add'; index: number; part: AgentMessagePart }
  | { op: 'text.append'; partId: string; text: string }
  | { op: 'tool.input.preview'; partId: string; preview: AgentToolInputPreview }
  | { op: 'part.replace'; part: AgentMessagePart }
```

前端用一个纯函数应用它们：

```ts
function applyMessageDelta(message: AgentMessageView, delta: AgentMessageDelta): AgentMessageView {
  switch (delta.op) {
    case 'part.add': {
      const parts = [...message.parts];
      parts.splice(Math.min(delta.index, parts.length), 0, delta.part);
      return { ...message, parts };
    }
    case 'text.append': {
      let changed = false;
      const parts = message.parts.map((part) => {
        if (part.id !== delta.partId || (part.type !== 'text' && part.type !== 'reasoning')) {
          return part;
        }
        changed = true;
        return { ...part, text: `${part.text}${delta.text}` };
      });
      return changed ? { ...message, parts } : message;
    }
    case 'part.replace': {
      /* 按 id 替换整个 part */
    }
    case 'tool.input.preview':
      return message;   // 预览单独路由，不进消息投影
  }
}
```

三个细节值得注意：

1. **`text.append` 只作用于 text / reasoning**。工具卡片的文案不会因为 append 被改。
2. **找不到 part 就返回原对象**（`changed` 标志）。这保证引用相等，React 不会白白重渲染。
3. **`tool.input.preview` 不进消息投影**。它走独立 store（`ToolInputPreviewStore`），
   因为"正在生成的参数"是高频的、可丢弃的，没必要污染消息状态。

---

## 4.6 节流：一行公式背后的取舍

即使有增量合并，每个 delta 都触发一次状态更新还是太贵。所以 `queueTextDelta` 把同一 part 的
chunk 攒起来，按长度决定下次 flush 的时间：

```ts
// src/shared/utils/scheduling.ts
const MIN_TEXT_INTERVAL_MS = 32;
const MAX_TEXT_INTERVAL_MS = 48;
const TEXT_CHARS_PER_MS = 150;

export function getStreamingTextIntervalMs(previousLength: number): number {
  if (previousLength === 0) return 0;          // 首字立即上屏
  return Math.min(
    MAX_TEXT_INTERVAL_MS,
    Math.max(MIN_TEXT_INTERVAL_MS, previousLength / TEXT_CHARS_PER_MS),
  );
}
```

翻译成人话：

| 已显示长度 | 下次刷新间隔 | 体感 |
| --- | --- | --- |
| 0 | 立即 | 点了就有反应，不焦虑 |
| 短（< 4800 字符） | 32ms | 接近两帧一次，流畅 |
| 中（~4800） | 32ms | 同上 |
| 长（> 7200） | 48ms | 越长的回答刷得越慢 |

**为什么越长的回答刷得越慢？** 因为重排/布局成本随文本增长，固定频率会让长回答越来越卡。
这是一个"自适应"而不是"固定 FPS"的策略——比 `debounce(16ms)` 高明得多。

> Android 对照：Compose 里可以用 `snapshotFlow { text.length }.sample(33)` 做类似的事，
> 但更好的是**只让正在变的那一小段进入重组**（用 `derivedStateOf` + key 分段）。

---

## 4.7 分段冻结：为什么还要第二层

节流解决"多久刷新一次"，但不解决"每次刷新渲染多少"。

一个 5000 字的 Markdown 回答，如果每次 delta 都重新解析整段 Markdown，CPU 会被吃满。
项目的策略是**把已完成的段落冻结成稳定视图**：

> In a streamed chat reply, keep completed prose in stable native views. After 4,096 UTF-16 code
> units, wait for a blank line after plain prose or a closed top-level code fence and the start of
> the next block. Skip the entire fence when looking for boundaries. Leave possible references, HTML,
> formulas and ambiguous or open fences together with the remaining text.

要点：

1. 每 4096 个 UTF-16 单元考虑切一刀；
2. **切点必须安全**：空行（段落边界）或"已闭合的顶层代码块之后"；
3. 找不到安全切点就不切——宁可慢，不要渲染出半个代码块；
4. 只有**尾部**继续以流式模式渲染，前面的段变成静态视图（不参与重组）。

这条策略解决的是 Markdown 的"渐进解析"问题：代码块、公式、表格在未闭合时解析结果是错的，
一旦你按错误的解析结果布局，用户会看到内容突然跳变。

---

## 4.8 前后台与重连

移动端特有的问题：应用切后台，JS 线程被挂起，事件停了；回到前台，状态可能已经过期。

项目的处理：

```ts
// MobileAgentHost.onInit
this.registerAppStateListener((state) => {
  if (state === 'active') void this.host.resumeSuspended().catch(…)
})
```

前端侧则是：**回到前台时丢弃旧观察，用新快照替换**。

> On route remount or foreground transition, the client creates a new observation and replaces its
> live projection with the returned snapshot.

注意这里没有"补事件"的逻辑——因为快照本身就是"当前完整状态"。这是**快照优先**设计的红利：
你不需要担心漏了哪些事件，只要重新拿一次快照就行。

> Android 对照：这正是 `StateFlow`（有当前值）优于纯 `SharedFlow`（无当前值）的地方。任何时刻
> 新订阅者都能拿到完整状态，而不是从"现在开始"。

---

## 4.9 Android 视角：一份对照实现

| 环节 | RN 版本 | Kotlin/Compose 版本 |
| --- | --- | --- |
| 事件源 | `AgentProtocol.observeSession` 回调 | `callbackFlow { }` 包 SSE / WebSocket |
| 合并 | `applyMessageDelta` 纯函数 | `Message.reduce(delta)` 纯函数 |
| 节流 | `getStreamingTextIntervalMs` 定时器 | `channelFlow` + `conflate()` 或 `sample(33)` |
| 状态 | `useSyncExternalStore` | `StateFlow<ChatUiState>` + `collectAsStateWithLifecycle` |
| 渲染 | Text 分段冻结 | `LazyColumn` 每条消息一个 item；代码块用独立 item |
| 前后台 | AppState 监听 + 重拿快照 | `LifecycleEventObserver` + 重新 collect |

关键差异：Compose 的重组粒度更细，理论上比 React 更容易做到"只重组变化部分"，但
**列表 item 的 key 必须稳定**。如果你用 index 当 key，一条消息的 parts 增加会让所有 item 重建，
效果比 React 还差。

---

## 4.10 三个真实会踩的坑

**坑 1：把 delta 直接写数据库**
看起来"更安全"，实际上：每秒几百次事务，SQLite 会锁死（项目文档甚至专门提到
`BEGIN IMMEDIATE` 锁 + Fast Refresh 会导致假死）。正确做法是只在终态写一次。

**坑 2：finalize 之后还有 delta 到达**
网络乱序或重试时可能出现。协议规定"终态后不接受内容事件"，所以客户端必须**忽略**而不是合并，
否则用户会看到一条"已完成"的消息内容还在变。

**坑 3：定时器泄漏**
`AgentSessionChatClient` 在 `dispose` 时必须取消所有待触发的 flush，否则会在已销毁的
Session 上触发状态更新。项目还专门为这条写了不变量测试（`I6`）：

> Finalizing a message or disposing the client cancels pending coalesced flush timers so advancing
> clocks triggers no phantom state updates.

> Android 对照：这就是 `Handler.postDelayed` 没 `removeCallbacks` 的经典泄漏，只不过在 JS 里
> 表现为"幽灵 setState"。用 `CoroutineScope` 记得 `cancel()`。

---

## 练习

1. 把 `getStreamingTextIntervalMs` 里的 `MAX_TEXT_INTERVAL_MS` 改成 200，跑一次长回答，
   观察"每 200ms 跳一大块"的观感。再改回 48，体会差异。
2. 在 `applyMessageDelta` 里，如果 `text.append` 找不到对应 partId 会发生什么？
   进入代码确认它是"静默忽略"还是"抛错"，并解释为什么这么选。
3. 想一想：为什么 `tool.input.preview` 要单独存，而不是作为 part 的一个字段？
   （提示：频率 / 持久化 / 订阅粒度）

---

## 小结

- delta 不进查询缓存；按 id 合并"持久化历史 + live 快照"。
- 订阅 + 快照必须原子；前台恢复用"重拿快照"而不是"补事件"。
- 三层性能策略：合并 → 自适应节流 → 分段冻结。
- 终态之后的内容事件必须丢弃；定时器必须可取消。

下一章：[05 工具契约](./05-tool-contract.md)
