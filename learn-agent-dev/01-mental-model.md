# 01 心智模型：从 App 开发者到 Agent 开发者

> 目标：在写第一行代码之前，先接受五个"和传统 App 不一样"的事实。
> 这一章没有代码，但决定了你后面所有的设计选择。

---

## 1.1 普通 App vs Agent App

你在 Android 上写的绝大多数界面，本质是一个**确定性函数**：

```
用户操作 → 状态变更 → 渲染
```

输入空间是有限的（几个按钮、几个输入框），输出是你写死的，副作用是可枚举的。

Agent App 多了一层完全不同的东西：

```
用户自然语言 → 外部模型（你无法预测）→ 可能要求调工具 → 工具改变真实世界 → 再推理 → 文本
```

把这句话拆开，就是五个新问题。

---

## 1.2 五个新问题

### 问题一：输出是"流"，不是"结果"

一次网络请求不再是 `load() → 拿到结果 → 渲染`。模型会先吐 1 个字，再吐 2 个字，中间可能停顿
几秒，可能先输出"思考过程"再输出正文，可能输出到一半去调工具，然后回来接着写。

**影响**：你的状态层必须接受"同一时刻，消息正在被增量修改"这件事。传统的
`loading / success / error` 三态不够用。

本项目里的对应物：`AgentMessagePart` 的 `state: 'streaming' | 'done'`，以及整个
`AgentSessionChatClient` 的增量合并逻辑（第 04 章）。

### 问题二：模型没有记忆，记忆在你这

模型 API 是无状态的。所谓"对话"，是你每次把历史重新塞回去。

**影响**：

- 你要自己设计"历史怎么存、怎么取、怎么裁剪"；
- 一旦历史被裁剪错了（比如把 tool call 和它的结果拆散），模型会直接报错或开始胡说；
- 上下文有硬上限，几百轮之后必须压缩，而压缩本身要用模型，是一次**额外的、可能失败的**调用。

本项目里的对应物：`RuntimeHistoryTurn`（按 turn 分组）、`RuntimeContextCheckpoint`（压缩产物）、
compaction 流程（第 09 章）。

### 问题三：模型会"动手"

传统 App 里，能改数据的是你的代码。这里，模型会主动说"我要调用 `delete_note(id=42)`"。

**影响**：

- 每个工具都是一个**潜在的事故点**，需要授权、超时、取消、幂等、审计；
- 工具一旦执行，副作用是真实的，**不能因为对话回滚就当作没发生**；
- 工具的描述文本是给模型看的"UI"，写得含糊，模型就会用错。

本项目里对应物：`RuntimeTool` 的 `approval` / `effect` / `failureGroup` 字段，
以及 `BUILT_IN_TOOL_DESCRIPTORS` 里的默认策略（第 05、06 章）。

### 问题四：一次"任务"可能比一次"请求"长得多

模型调工具 → 等 30 秒 → 再推理 → 再调工具，可能持续几分钟。用户可能中途退出页面，
可能切后台，可能直接杀掉进程。

**影响**：执行的生命周期**不能绑定在页面/ViewModel 上**。页面只是观察者。

本项目里的对应物：`MobileAgentHost` 是 app 级单例，注释写得很直白：

```ts
/** App lifetime and composition over business intents. The only production loop belongs to Pi. */
@Injectable('MobileAgentHost')
@ServicePhase(Phase.PostReady)
@AppStatePolicy('continue')
export class MobileAgentHost extends BaseService implements AgentProtocol {
```

路由卸载只移除"观察"，不取消执行。这条规则在 `docs/references/chat/streaming-and-rendering.md`
里被反复强调。

### 问题五：失败是常态，而且失败会分层

一次传统请求失败，就是 `IOException`。这里失败可能来自：网络、provider 限流、模型不支持工具、
工具执行超时、工具被用户拒绝、上下文超限、进程被杀、审批等待超时……

**影响**：错误必须被**分类**，因为不同的错误对应完全不同的 UI 动作（重试？换模型？压缩上下文？
让用户重新授权？还是告诉用户"这次结果不确定，请先检查现状"）。

本项目里对应物：`AgentFailureSnapshot.reasonCode` 的封闭词表（第 03 章末尾），
以及 `RuntimeError` 的 `origin: 'provider' | 'runtime' | 'host' | 'tool'`。

---

## 1.3 Agent 应用的最小闭环

抛开所有工程细节，一个 Agent 应用的最小闭环只有五个盒子：

```
   ┌──────────┐   历史+工具   ┌──────────┐
   │  输入     │ ───────────► │  模型     │
   └──────────┘              └────┬─────┘
                                  │ 文本 / 工具调用请求
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
              ┌──────────┐               ┌──────────┐
              │ 渲染文本  │               │ 执行工具  │
              └──────────┘               └────┬─────┘
                                              │ 结果
                                              └──► 回到模型（循环）
```

三个必须记住的性质：

1. **循环有终止条件，但不是"步数上限"**。本项目明确不设固定步数：
   > Cherry imposes no fixed tool-call count or tool-loop step limit. Pi owns continuation
   > and context compaction.
   终止靠模型自己说"我说完了"，或者用户点停止，或者上下文/错误终止。

2. **循环里的每一步都要能被打断**，且打断后状态必须合法（不能留下"正在执行"的工具）。

3. **循环的中间状态必须可观察**。用户要能看见"正在搜索…""正在写文件…"，否则等待体验极差。

---

## 1.4 三条铁律

这三条在本项目里被写进了契约类型，几乎是"物理定律"级别。

### 铁律一：先落库，再广播

> Terminal message and turn state commit before the Host publishes terminal protocol events.
> —— `docs/references/agent/agent-protocol.md`

原因：如果先发事件再落库，UI 可能显示一条数据库里不存在的消息；一旦进程在这一瞬间被杀，
下次启动就会出现"幽灵消息"（用户看到了，但没存下来）。

### 铁律二：一切值必须 JSON-safe

协议层不允许出现 `AbortSignal`、回调函数、类实例、`Date` 对象、`undefined`。

```ts
type JsonValue = null | boolean | number | string | JsonValue[] | { [k: string]: JsonValue }
```

原因：可序列化 = 可持久化 = 可跨进程 = 可测试。项目里甚至在 `types.ts` 顶部写死了一句警告：

```ts
// Tool callbacks and `AbortSignal` are permitted here precisely because this
// contract never crosses the JSON-safe application protocol boundary.
```

也就是说：**Runtime 契约可以有回调（进程内）；Protocol 契约不可以（要落库/跨端）。**

### 铁律三：不确定就关闭（fail closed）

- 模型不支持工具 → 整轮不给工具，而不是"给了让它自己试"；
- provider 端点不认识 → 执行前直接失败，而不是降级；
- 工具从目录里消失了 → 执行时报"不可用"，而不是按名字重新找；
- 审批状态不明 → 拒绝。

`src/backend/ai/agent/tools/builtInToolSource.ts` 开头的注释是这条律令最好的注解：

```ts
* Everything it returns is executable; a capability that fails any gate is absent rather than
* present and broken.
```

---

## 1.5 Android 视角对照表

这张表后面每章都会细化，先建立直觉。

| Agent 应用里的东西 | 你熟悉的对应物 | 关键差异 |
| --- | --- | --- |
| Host（编排器） | 一个 app 级 Repository + UseCase 组合 | 生命周期跟随进程，不跟随页面 |
| Runtime（Pi） | 一个纯逻辑的第三方 SDK | 它不知道你的数据库、UI、权限 |
| Protocol（事件流） | `LiveData` / `StateFlow` 的 UI State | 先落库后发射；有终态不可逆约束 |
| 消息表 | Room 里一张自引用树表 | 不是线性列表，有 `parentId` |
| 工具 | 一个带权限注解的 AIDL 方法 | 每次调用都可能被用户拒绝 |
| 审批 | 运行时权限弹窗 | 粒度是"这一次调用 + 这组参数" |
| 上下文压缩 | 无 | 新增的一类"必须做对"的逻辑 |
| 前台服务 | `dataSync` 前台服务 | 这里用来保活一次模型循环 |

---

## 1.6 一个反直觉的结论

很多人以为做 Agent 应用的难点是"接模型 API"。本项目的代码量分布会告诉你不是：

- 真正调用 provider 的代码，只是 `pi/` 目录下的一层适配；
- 剩下的 90% 都在处理：**状态机、边界、恢复、授权、渲染**。

`DurableAgentHost.ts` 有 5680 行，`SqliteAgentSessionStore.ts` 有 2056 行，两者加起来
远超任何一个 provider 适配文件。这不是过度设计，是因为"会话"这件事一旦允许分支、重试、
多模型并答、进程恢复，复杂度就是指数级的。

**所以学习顺序也应该是**：先学状态与边界（03/05/08），再学模型接入（11）。

---

## 练习

1. 打开 `src/backend/ai/agent/runtime/types.ts`，数一数 `RuntimeTool` 有多少个字段，
   然后猜每一个字段是为了解决上面五个问题里的哪一个。猜完再看第 05 章对答案。
2. 在 `docs/references/agent/agent-protocol.md` 里找到 `Invariants` 小节（14 条），
   挑三条你觉得"不写会出 bug"的，用一句话说明为什么。
3. 想一下你手上如果要做同类产品，哪一层最容易偷懒？大概率是"错误分类"和"恢复"。

---

## 小结

- Agent 应用 = 传统 App + 一个会调工具的外部推理服务；难点在状态、边界、恢复，不在 HTTP。
- 五个新问题：流式、无状态模型、副作用、长任务、分层失败。
- 三条铁律：先落库再广播、JSON-safe、fail closed。

下一章：[02 项目地图与环境](./02-project-map.md)
