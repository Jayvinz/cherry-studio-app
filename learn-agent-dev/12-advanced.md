# 12 高级主题：子代理、Skills、不变量与后台执行

> 目标：看到产品级 Agent 的复杂度是怎么被"拆"掉的。
> 这一章不要求你全部实现，但要能判断"什么时候需要它"。

---

## 12.1 子代理：给"分头干活"一个隔离边界

### 问题

一个复杂任务（"调研这 5 个竞品并写成报告"）如果全在主对话里做，会出现：

- 上下文被大量中间结果污染（搜了 30 个页面，全在主历史里）；
- 主线程被阻塞（用户想插话都不行）；
- 失败后无法重试单个子任务。

### 方案

项目里有一个"私有会话"的概念。看 schema 的两个字段：

```ts
// Private conversations live until their parent session is deleted.
ownerSessionId: text().references((): AnySQLiteColumn => agentSessionTable.id, { onDelete: 'cascade' }),
spawnToolCallId: text(),
```

也就是说：子代理是**一个真正的 Session**，只不过：

- `ownerSessionId` 指向父会话，父删则子删（cascade）；
- `spawnToolCallId` 记录"它是被哪次工具调用创建出来的"；
- 它不出现在普通会话列表里（"private conversations"）。

### 交互形态

父代理通过一个工具（或 Runtime 端口）委派任务：

```ts
type RuntimeSubagentCall = { callId: string; taskId: number; sessionId: string; userId: string; answerId: string };
```

子代理跑完后返回一份报告。`SubagentCoordinator` 里有一段很值得注意的处理：

```ts
function report(message?: AgentMessageView | null) {
  if (!message) return;
  // Native citation IDs are scoped to the private transcript. Carry the verified URL
  // in the report so the parent can cite it even after a conversation is forked.
  const urls = new Map(
    message.parts.flatMap((part) =>
      part.type === 'source-url' ? [[part.sourceId, part.url] as const] : [],
    ),
  );
  return message.parts
    .flatMap((part) => (part.type === 'text' ? [part.text] : []))
    .join('\n')
    .replace(/\[cite:([\w-]+)\]/g, /* 替换成真实 URL */);
}
```

**为什么要把 cite id 换成 URL？** 因为子会话的引用 id 只在那个会话里有效。父会话如果直接引用
`[cite:abc]`，用户点开是找不到的。所以跨边界传递时必须**降级成自解释的形式**（URL）。

> 这是一个通用原则：**跨会话/跨进程传递数据，要传"自包含"的表示，不要传内部 id。**

### 一条硬限制

> Only standard, single-answer turns may delegate tasks.

并答（多模型）不允许再开子代理，否则并答 × 子代理 = 资源爆炸，而且只读约束会被绕过。

---

## 12.2 Skills：只有"说明书"，没有"权限"

Skills 常被误解为"插件"。项目的定义非常克制：

> A Skill is an instruction package, not an executable extension. Loading cannot add tools, change
> approval, grant OS access, expose credentials, expand MCP access or widen the conversation file ledger.

拆开说：

| Skill **能**做 | Skill **不能**做 |
| --- | --- |
| 提供一段工作流说明 | 增加工具 |
| 告诉模型"先查 A 再查 B" | 改变审批策略 |
| 携带参考资料 | 申请系统权限 |
| 被用户显式选择启用 | 执行脚本 |

### 为什么这么设计

因为"能执行代码的扩展"= 一个完整的供应链安全问题：签名、沙箱、权限、更新、回滚。
对一个移动端产品，成本极高。

而"只有指令"的扩展已经能带来大部分价值：**领域知识、流程规范、输出格式**。

### 包格式

- 一个目录 + `SKILL.md`（带 YAML frontmatter）；
- 限制：200 个文件、单包 8 MiB、单文件 2 MiB、入口指令 24,000 字符；
- 每个文件参与 SHA-256 清单，内容哈希用 `directory-sha256:` 算法（和桌面端一致）；
- 拒绝符号链接、路径逃逸、大小写/Unicode 归一化后的碰撞。

### 渐进加载

Skill 指令不是一次性全塞进上下文。流程是：

```
1. 用户/模型选择 Skill
2. 只加载入口指令（SKILL.md 的正文）
3. 需要细节时，用 read/list 工具读包内其他文件
```

这和第 10 章的 `deferred` 思路一致：**先给目录，再按需读内容。**

### 一个边界要记住

> Package acceptance, instruction access and step execution are separate: a valid package can be
> installed and read even when some steps need unavailable tools or a script runtime.

也就是：**装得上 ≠ 跑得通**。UI 上要能表达"这个 Skill 需要的能力你还没配"。

---

## 12.3 不变量：把"不能发生的事"写成测试

这是这个项目最值得学、也最少人做的一件事。

### 两类测试

| 类型 | 做法 | 例子 |
| --- | --- | --- |
| 随机化模型检查 | 生成随机事件序列，断言不变式恒成立 | `AgentSessionChatClient.invariants.test.ts` |
| 穷举状态空间 | 枚举所有输入组合，断言策略恒定 | `agentToolApproval.invariants.test.ts` |

### 四条流式不变量（节选）

| ID | 要求 | 禁止的状态 |
| --- | --- | --- |
| `I1` | 交错的 `text.append`、flush、`part.add`、`part.replace`、`finalized` 必须保序不丢 | 丢字/重复/乱序 |
| `I2` | turn 终态必须清空审批与提问 | 已结束的 turn 还挂着一个可点的审批卡 |
| `I3` | 重复的 `approval.requested` 要 upsert；resolve 只删自己 | 同一调用两张卡 / 误删兄弟 |
| `I6` | finalize 或 dispose 必须取消所有 flush 定时器 | 已销毁会话收到"幽灵"更新 |

为什么用"随机化"而不是"用例"？因为流式的 bug 几乎都藏在**时序交错**里：
事件 A 在快照之前/之后到达，flush 在 finalize 之前/之后触发。手写用例很难覆盖，
随机化 + 不变式能。

> 你可以从一条开始：**"任何时刻，消息的 parts 里不存在处于 running 的 tool part 且 turn 已终态"**。

### 四条审批不变量

第 06 章列过（A1-A4）。这里补一句实现建议：

```kotlin
// Kotlin 版穷举
val approvals = listOf(AUTO, ASK, DENY)
val modes = listOf(DEFAULT, AUTO)
val eligibles = listOf(true, false)
for (a in approvals) for (m in modes) for (e in eligibles) {
    val r = applyToolApprovalMode(a, m, e)
    assert(!(a == DENY && r != DENY))
    assert(!(m == AUTO && e == false && a == ASK && r == AUTO))
    assert(r == applyToolApprovalMode(r, m, e))   // 幂等
}
```

12 种组合，20 行代码，覆盖一个高风险模块。**性价比极高。**

---

## 12.4 可观测性：只记"能解释问题"的东西

`src/backend/ai/observability/` 提供的 `TraceSpan`：

```ts
type TraceSpan = {
  // 显式子 span、有界元数据属性、终态状态
};
```

三条设计约束（来自文档）：

1. **方法永不向执行路径抛异常**——埋点不能影响主流程；
2. **Host 拥有根 span 和存储**，Runtime 不解析存储服务、不 import 原生 tracing SDK；
3. **凭据、请求体、URL、header、堆栈永不进入**，错误信息要先脱敏。

记录什么？

> Pi records provider requests, including context-compaction requests. Tool and approval timing stay in
> message runtime statistics, and token usage stays in the invocation ledger.

也就是分三处：

| 数据 | 存在哪 | 用途 |
| --- | --- | --- |
| provider 请求（含压缩） | trace | 排查延迟/失败 |
| 工具与审批耗时 | 消息的 `stats.runtimeTiming` | 展示"这步花了多久" |
| token 用量 | 独立的 invocation ledger | 计费/统计 |

**不要把三者混在一张表里。** 它们的生命周期、查询模式、保留策略都不同。

---

## 12.5 Android 后台执行：一个必须面对的硬约束

这是 Android 开发者最关心的部分。

### 方案

项目用 `react-native-background-actions`（打了 patch）+ `dataSync` 类型的前台服务：

> Android continues user-started chat and image generation with react-native-background-actions and
> reuses per-destination numeric notification identities through SystemIntegration. … The app declares
> `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`, `WAKE_LOCK`, and `POST_NOTIFICATIONS`.

为什么是 `dataSync`？因为语义是"用户发起的请求/响应传输"，这是官方文档里对应的类别。

### 三个必须知道的时间限制

| 限制 | 数值 | 应对 |
| --- | --- | --- |
| Android 15+ `dataSync` 后台总时长 | 6 小时 | 提前 1 分钟中断，最多 30 秒排空 |
| 服务只能在应用可见时启动 | — | 后台唤醒不能"新起"服务 |
| 通知权限被拒 | — | 服务仍可跑，但通知被隐藏 |

具体实现：

> The adapter interrupts work one minute before that boundary, drains normal cancellation for at most 30
> seconds, and stops the library service.

**提前中断**是关键设计：不是等系统杀你，而是自己优雅收尾。系统杀进程时你没有任何机会写库，
自己中断还能把 turn 标记成 `interrupted`。

### 一组"不要做"

文档明确列了：

> There are no timer-triggered background restarts, direct battery-exemption requests, boot restarts,
> exact alarms, or full-screen intents.

也就是：不要用 `AlarmManager` 定时拉起、不要申请电池白名单、不要 `BOOT_COMPLETED` 重启、
不要精确闹钟、不要全屏 Intent。

这些都是"看起来能续命"的手段，实际上要么违反 Play 政策，要么严重伤害用户体验。

### 结束时会发生什么

> Whole-process termination still requires reconciliation at the next process start.

前台服务能保护"应用在后台但不被杀"的窗口，但**不能对抗 force-stop 和厂商杀进程**。
所以第 08 章的"启动对账"是最后一道防线。

---

## 12.6 队列与"引导"（Steering）

一个 Session 同时只能有一个活动 turn。用户在这期间又发了一条怎么办？

三种产品选择：

| 选择 | 行为 |
| --- | --- |
| 拒绝 | 提示"正在生成"，输入框禁用 |
| 排队 | 存进 inbox，本轮结束后自动跑 |
| 引导（steer） | 在当前执行边界插入，和后续输出合并 |

项目三者都支持，而且区分得很细：

```ts
cancelQueuedInput(input): Promise<'withdrawn' | 'already-started' | 'not-found'>
```

`already-started` 是一个很诚实的返回值：**你想撤回，但它已经开始跑了**。这时不能假装撤回成功，
只能让客户端去对账（reconcile snapshot）。

引导的实现细节：

> Pi uses `steeringMode: 'all'` and `followUpMode: 'one-at-a-time'`, so a final boundary can take that
> prefix and one follow-up without reversing the transcript.

也就是说：多个引导可以一起进，但 follow-up 一次只取一个，保证顺序和对话记录一致。

> 产品建议：**先做"排队"，再做"引导"**。引导涉及执行边界的语义，做错会导致消息顺序错乱，
> 而顺序错乱在对话产品里是致命的。

---

## 12.7 复杂度分级：什么时候该加什么

按投入产出排序，给你一个现实的上线路径：

| 阶段 | 必须有 | 可以没有 |
| --- | --- | --- |
| MVP | 流式、持久化、1-2 个只读工具、错误分类 | 压缩、分支、MCP、并答 |
| 可用 | 审批、工具失败处理、恢复对账、上下文预算 | 子代理、Skills、Code Mode |
| 好用 | 压缩、分支/重试、多模型、MCP、后台执行 | 并答、引导、Code Mode |
| 强大 | 并答、子代理、Skills、不变量测试、可观测性 | — |

**不要跳过"恢复对账"去做"多模型"。** 前者是地基，后者是装饰。

---

## 练习

1. 读 `SubagentCoordinator.ts` 里 `report()` 的实现，说明为什么要把 `[cite:id]` 换成 URL。
2. 给你的项目写三条不变量（不用写测试），要求：每条都能明确说出"禁止什么状态"。
3. 计算：如果你的用户平均一次任务 8 分钟，Android 15+ 的 6 小时限制意味着什么场景会出问题？
   你会怎么提示用户？

---

## 小结

- 子代理 = 私有 Session + 自包含报告；跨边界传自解释数据，不传内部 id。
- Skills 只有指令，没有权限；装得上不等于跑得通。
- 不变量测试是流式与审批模块的最优投资。
- 可观测性分三处存：trace / 消息统计 / 用量账本。
- Android 后台：`dataSync` 前台服务 + 提前 1 分钟自中断 + 启动对账兜底。
- 队列先做，引导后做。

下一章：[13 用 Kotlin 复刻一个最小 Agent](./13-kotlin-rebuild.md)
