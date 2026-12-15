# 13 用 Kotlin 复刻一个最小 Agent

> 目标：把前面 12 章的知识落到一套 Android 工程结构上。这不是"翻译代码"，
> 而是"用你熟悉的技术栈实现同样的约束"。
> 下面的代码是骨架级示意，重点在**边界与状态**，不在编译通过。

---

## 13.1 模块划分

```
:app                 组装、导航、DI
:core:contract       JSON-safe 的协议类型（无 Android 依赖，纯 Kotlin）
:core:agent          运行时契约 + 事件流 + 状态机（纯 Kotlin）
:feature:chat        Compose UI + ViewModel
:data                Room / DataStore / 文件存储
:provider            各家模型适配（OkHttp + kotlinx.serialization）
:native:sandbox      （可选）QuickJS/JNI
```

依赖方向：

```
:app → :feature:chat → :core:agent → :core:contract
  ↓                        ↓
:data ←────────────────────┘
:provider ←── :core:agent（通过接口，不反向依赖）
```

和 RN 版本一一对应：

| RN 版本 | Kotlin 版本 | 规则 |
| --- | --- | --- |
| `shared/contracts` | `:core:contract` | 只有数据类，没有逻辑 |
| `backend/ai/agent/runtime` | `:core:agent` | 不认识 Room、不认识 Compose |
| `backend/ai/agent/host` | `:core:agent` 的 `AgentHost` | 唯一同时认识协议与运行时 |
| `backend/data` | `:data` | 不 import Compose |
| `frontend/features/chat` | `:feature:chat` | 不 import Room |

**一条可以写进 CI 的规则**：`:core:agent` 的 build.gradle 里不许出现 `androidx.room`、
`androidx.compose`、`retrofit`。

---

## 13.2 协议类型：先定契约

```kotlin
@JvmInline value class MessageId(val value: String)
@JvmInline value class SessionId(val value: String)

@Serializable
data class MessagePart(
    val id: String,
    val type: PartType,            // TEXT, REASONING, TOOL, FILE, SOURCE
    val text: String = "",
    val state: PartState = PartState.DONE,
    val tool: ToolPart? = null,
)

@Serializable
enum class ToolState { INPUT_STREAMING, INPUT_AVAILABLE, AWAITING_APPROVAL,
                       RUNNING, OUTPUT_AVAILABLE, DENIED, ERROR, INTERRUPTED }

@Serializable
data class ToolPart(
    val toolCallId: String,
    val toolRef: ToolRef,
    val state: ToolState,
    val inputJson: String? = null,     // 原始 JSON 字符串，避免多态
    val outputJson: String? = null,
    val approvalId: String? = null,
)
```

三个刻意的选择：

1. **不用 `Any`**。所有"可能是任意结构"的字段都存 JSON 字符串，读取时再解析。
   （对应 RN 的 `RuntimeJsonValue`）
2. **状态用 enum 且穷举**。这样 `when(state)` 能强制处理所有分支。
3. **id 用 value class**。防止把 `sessionId` 传进 `messageId` 参数（本项目用
   `RuntimeLane` 对象而不是字符串，是同一个思路）。

---

## 13.3 运行时契约

```kotlin
interface AgentRuntime {
    val capabilities: RuntimeCapabilities
    suspend fun preflight(model: ModelRef): ModelPreflight
    suspend fun open(): AgentRuntimeSession
}

interface AgentRuntimeSession {
    fun execute(request: TurnRequest): Flow<RuntimeEvent>
    suspend fun cancel(turnId: String)
    suspend fun respondApproval(turnId: String, approvalId: String, approve: Boolean)
    suspend fun close()
}

sealed interface RuntimeEvent {
    data class TextDelta(val partId: String, val text: String) : RuntimeEvent
    data class PartAdd(val index: Int, val part: MessagePart) : RuntimeEvent
    data class PartReplace(val part: MessagePart) : RuntimeEvent
    data class ApprovalRequested(val approval: Approval) : RuntimeEvent
    data class Usage(val report: UsageReport) : RuntimeEvent
    data object Completed : RuntimeEvent
    data class Failed(val error: RuntimeError) : RuntimeEvent
    data object Cancelled : RuntimeEvent
}
```

关键：`execute` 返回 `Flow`，所以：

- 用 `flow { }` + `callbackFlow` 包 SSE；
- 取消通过协程取消传播（对应 RN 的 `AbortSignal`）；
- **每个 turn 恰好一个终止事件**——这条要用测试保证。

---

## 13.4 SSE 流式：OkHttp 的正确姿势

```kotlin
fun streamChat(request: TurnRequest): Flow<RuntimeEvent> = callbackFlow {
    val call = client.newCall(buildHttpRequest(request))
    val reader = call.execute().body?.source()

    val job = launch(Dispatchers.IO) {
        while (isActive) {
            val line = reader?.readUtf8Line() ?: break
            when {
                line.startsWith("data: ") -> parse(line.removePrefix("data: "))
                    .forEach { trySend(it) }
                line.startsWith("event:") -> Unit
                line.isBlank() -> Unit
            }
        }
        close()
    }

    awaitClose { job.cancel(); call.cancel() }   // ← 关键：取消要真的断开连接
}
```

四个容易错的地方：

1. **`awaitClose` 里必须 `call.cancel()`**。只 cancel 协程不会断开 socket，
   服务端还会继续生成（继续计费）。
2. **不要在主线程 `execute()`**。
3. **`readUtf8Line` 是阻塞的**，必须放在 IO 线程。
4. **空行是事件分隔符**，别漏。

> 对应 RN 版本：`docs/references/chat/streaming-and-rendering.md` 提到 Expo 的 fetch 支持流式，
> 且"neither transport is a global replacement for the other"——两套传输并存，按场景选。

---

## 13.5 状态机：一个 sealed class 管住 UI

```kotlin
sealed interface TurnState {
    data object Idle : TurnState
    data class Preparing(val stage: Stage) : TurnState        // 读附件/发现工具/preflight
    data class Streaming(val messageId: String) : TurnState
    data class AwaitingApproval(val approvalId: String) : TurnState
    data class AwaitingUser(val questionId: String) : TurnState
    data class Done(val messageId: String) : TurnState
    data class Failed(val error: AgentError) : TurnState
    data object Cancelled : TurnState
    data object Interrupted : TurnState
}
```

硬约束（写成 `require` 或测试）：

```kotlin
// 1. 一个 session 最多一个非终态 turn
// 2. 终态之后不再接受内容事件
fun reduce(state: TurnState, event: RuntimeEvent): TurnState {
    if (state.isTerminal && event is RuntimeEvent.TextDelta) return state   // 丢弃
    ...
}
```

**丢弃而不是抛错**：网络乱序/重放时，抛错会让客户端崩溃，而丢弃是安全的。

---

## 13.6 Room：树形消息表

```kotlin
@Entity(tableName = "message")
data class MessageEntity(
    @PrimaryKey val id: String,
    val sessionId: String,
    val parentId: String?,              // null = 会话第一条
    val siblingsGroupId: Int = 0,       // >0 = 同一问题的并答组
    val turnId: String?,
    val role: String,
    val status: String,
    val partsJson: String,              // 有序 part 列表
    val inferenceSnapshotJson: String?, // ★ 历史自解释
    val contextCheckpointJson: String?, // ★ 可回退
    val errorJson: String?,
    val createdAt: Long,
)

@Entity(tableName = "session")
data class SessionEntity(
    @PrimaryKey val id: String,
    val agentId: String,
    val activeNodeId: String?,          // ★ 当前选中的叶子
    val runtimeRevision: Int = 0,       // ★ 历史被编辑时 +1，作废旧执行副本
    val lastActivityAt: Long,
)
```

查询"当前可见历史"（Room 里没有递归 CTE 的直接 API，但可以用 `@Query` 写原生 SQL）：

```sql
WITH RECURSIVE chain(id, parentId, depth) AS (
  SELECT id, parentId, 0 FROM message WHERE id = :leafId
  UNION ALL
  SELECT m.id, m.parentId, c.depth + 1
  FROM message m JOIN chain c ON m.id = c.parentId
)
SELECT m.* FROM message m JOIN chain c ON m.id = c.id ORDER BY c.depth DESC;
```

> 注意：**不要用 `ORDER BY createdAt` 排序历史**。分支场景下时间戳会交错，
> 必须沿 `parentId` 链走。

---

## 13.7 审批闸门

```kotlin
fun resolveApproval(tool: ToolSpec, mode: ApprovalMode): Approval {
    val clamped = if (tool.isThirdParty) clampMcp(tool.approval) else tool.approval
    return applyMode(clamped, mode, tool.autoApprovalEligible)
}

fun clampMcp(a: Approval) = if (a == DENY) DENY else ASK
fun applyMode(a: Approval, mode: ApprovalMode, eligible: Boolean) =
    if (mode == AUTO && a == ASK && eligible) AUTO else a
```

配合一张描述符表：

```kotlin
object ToolCatalog {
    val all = listOf(
        spec("read_file",  approval = AUTO, effect = READ),
        spec("write_file", approval = ASK),
        spec("delete_note", approval = ASK, eligible = false),
        spec("create_image", approval = ASK, eligible = false),
    )
}
```

然后写 12 组合的穷举测试（第 12 章）。

---

## 13.8 执行容器：前台服务

```kotlin
class AgentTurnService : Service() {
    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        startForeground(NOTIF_ID, buildNotification("正在生成…"),
            ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC)
        scope.launch {
            try {
                host.runPendingTurns()
            } finally {
                stopForeground(STOP_FOREGROUND_REMOVE)
                stopSelf()
            }
        }
        return START_NOT_STICKY     // ★ 不要 STICKY
    }
}
```

Manifest：

```xml
<service android:name=".AgentTurnService"
    android:foregroundServiceType="dataSync"
    android:exported="false" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

四个要点：

1. **`START_NOT_STICKY`**：系统重启服务时你不一定还想继续，别让它自动复活。
2. **通知 id 固定**：同一个任务更新同一条通知，不要刷屏。
3. **自己管时限**：Android 15+ `dataSync` 有 6 小时上限，提前中断并标记 `interrupted`。
4. **启动对账**：应用下次启动时，把所有非终态 turn 标为 `interrupted`，并终结未完成的工具。

---

## 13.9 五个里程碑

按这个顺序做，每步都能独立验收。

### M1：能流式显示（1-2 天）

- OkHttp SSE + `Flow<RuntimeEvent>`
- Compose 列表 + 文本节流（33ms）
- 只支持纯文本，不存库

**验收**：发一句话，文字逐字出现，停止按钮能断开连接。

### M2：能存能恢复（2-3 天）

- Room 三张表（session / message / part）
- 先落库再发事件
- 启动时对账未完成 turn

**验收**：发到一半杀进程，重启后看到"已中断"，且没有永远转圈的工具卡片。

### M3：能调工具（3-5 天）

- `ToolSpec` + 执行器 + 8 态状态机
- 一个只读工具（如 `get_time`）+ 一个写工具（如 `write_file`）
- 工具结果统一信封

**验收**：模型能连续调 3 次工具；工具抛异常时 UI 显示错误而不是崩溃。

### M4：能审批（2 天）

- 三道闸门 + 12 组合测试
- 审批弹窗 + `approvalInput`
- turn 终态清空审批

**验收**：拒绝一个写操作后，模型不会立刻重试同一个调用。

### M5：能长会话（3-5 天）

- token 预算 + 压缩（可以先做"超出就提示新建会话"的降级版）
- 历史按 turn 分组、工具配对
- 系统提示分层

**验收**：聊 30 轮不崩；压缩后仍能正确继续工具调用。

---

## 13.10 RN 与 Kotlin 对照速查

| 能力 | RN 版本 | Kotlin 版本 |
| --- | --- | --- |
| 事件流 | `AsyncIterable<RuntimeEvent>` | `Flow<RuntimeEvent>` |
| 取消 | `AbortSignal` | 协程取消 + `call.cancel()` |
| 存储 | Drizzle + expo-sqlite | Room + 原生 SQL |
| 状态订阅 | `useSyncExternalStore` | `StateFlow` + `collectAsStateWithLifecycle` |
| 节流 | `getStreamingTextIntervalMs` | `sample(33)` 或自定义 |
| 沙箱 | QuickJS via JNI | 同一套 C++ core，JNI 复用 |
| 后台 | `dataSync` 前台服务 | `dataSync` 前台服务 |

好消息：**最后两行几乎不用改**——JS 沙箱的 C++ core 是跨平台的，Android 侧就是 JNI 适配。

---

## 练习

1. 把 13.5 的 `reduce` 函数补全，处理 `approval.requested` 和 `completed`。
2. 用 Room 的 `@Transaction` 实现"预留消息"：插入 user message + assistant 占位符 + snapshot。
3. 设计一个测试，验证"终态之后 `TextDelta` 被丢弃"。

---

## 小结

- 先定契约（`:core:contract`），再写运行时，最后接 UI。
- 流式用 `callbackFlow`，取消必须断开 socket。
- 树表 + `activeNodeId`；历史沿 parent 走，不按时间排。
- 审批策略是两行纯函数 + 一组穷举测试。
- 前台服务 `START_NOT_STICKY`，自己管时限，启动对账兜底。
- 五个里程碑，每步都能独立验收。

下一章：[14 踩坑清单与上线自检](./14-pitfalls-checklist.md)
