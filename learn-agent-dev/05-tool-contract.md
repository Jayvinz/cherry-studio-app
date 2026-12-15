# 05 工具契约：模型"能做什么"的唯一描述

> 目标：能读懂 `RuntimeTool` 的每个字段，能说清一次 tool call 从"模型想调"到"结果回给模型"的全过程。

---

## 5.1 为什么工具是契约而不是函数

新手常见写法：

```ts
// 反例：把函数直接塞给模型
tools = [{ name: 'get_weather', fn: getWeather }]
```

问题在于模型不执行你的函数，它只是**生成一段 JSON**。所以"工具"实际上是三件东西的组合：

1. **说明书**（给模型看）：名字、描述、参数 schema；
2. **执行器**（给自己看）：拿到参数后真正干活；
3. **策略**（给系统看）：能不能调、要不要问用户、失败了怎么办。

`RuntimeTool` 就是这三者的统一体。完整定义在 `src/backend/ai/agent/runtime/types.ts`：

```ts
export type RuntimeTool = {
  ref: RuntimeToolRef;                 // 稳定身份
  providerName: string;                // 模型侧函数名
  displayName: string;                 // 历史 UI 快照
  description: string;                 // 给模型看的说明
  inputSchema: RuntimeJsonValue;       // 参数 JSON Schema
  outputSchema?: RuntimeJsonValue;     // 返回值 schema（可选）
  inputPreview?: { textField; nameField? };  // 生成中输入预览
  executionSettingsKey?: string;       // 执行设置指纹，恢复时必须一致
  approval: 'auto' | 'ask' | 'deny';   // 策略
  requiresApproval?: (input) => boolean;     // 按参数临时升级
  approvalInput?: (input) => JsonValue;      // 给用户看的参数投影
  effect?: 'read' | 'write';           // 副作用类别
  failureGroup?: string;               // 失败联停组
  autoApprovalEligible?: boolean;      // 是否允许全局 auto 模式提权
  requiredInstructions?: { key; refusal };   // 必须先读到某段说明
  deferred?: boolean;                  // 低频工具延迟暴露
  parseQuestion?: (input) => JsonValue;
  execute(call: RuntimeToolCall): Promise<RuntimeToolResult>;
};
```

下面按"为什么要这个字段"来讲。

---

## 5.2 身份与名字：为什么是两个

```ts
type RuntimeToolRef =
  | { source: 'builtin'; capabilityId: string }
  | { source: 'mcp'; serverId: string; rawToolName: string };
```

`ref` 是**应用级稳定身份**：审批记录、审计日志、MCP 绑定、历史回放用的都是它。

`providerName` 是**模型侧函数名**：受 provider 限制（长度、字符集、不能重名），需要从 ref
确定性派生。文档写得很清楚：

> The provider-safe function name is a turn-local execution alias derived deterministically from the
> stable ref; server display names and generated aliases are never authority.

为什么要分开？因为**名字会变，身份不能变**。

- MCP server 改个显示名 → `providerName` 可能变化；
- 两个不同 server 的工具同名 → 需要加命名空间前缀；
- 用户改了工具显示名 → `displayName` 是历史快照，不能影响执行。

如果只用名字做键，改名就等于换了一个工具：审批会失效、历史会串、审计会断。

> Android 对照：就像 `Intent` 的 `action` 字符串 vs 你内部的 `sealed class Action`。前者是契约，
> 后者是类型。别用字符串当身份。

---

## 5.3 策略字段：三层语义要分清

| 字段 | 回答的问题 | 谁决定 |
| --- | --- | --- |
| 是否出现在快照里 | 这个能力此刻**可用**吗？ | 平台、模型能力、OS 权限、服务配置 |
| `approval` | 调用前要不要**问用户**？ | 工具默认策略 + Agent 的审批偏好 |
| `effect` | 失败后**重试安全**吗？ | 工具实现者声明 |

三者互不替代。项目在文档里反复强调：

> Tool configuration, OS permission, and execution approval are separate gates. A configured tool is
> not automatically approved.

举例：`calendar_create_event` 的 `permissionScopes` 是 `['calendar.write']`。

- 没授权日历 → 工具**不出现**在快照里；
- 授权了但策略是 `ask` → 出现，调用时弹窗；
- 用户全局开了 auto 模式 → 仍然 `ask`（因为写操作），除非工具声明 `autoApprovalEligible`。

`effect: 'read'` 的用途在"多模型并答"里体现得最明显：并答时**只允许 read 工具**，
因为多个模型同时改同一个文件是灾难（第 11 章）。

---

## 5.4 一次 tool call 的八个状态

协议里 tool part 的状态机是封闭的：

```
input-streaming → input-available → running → output-available
                        │              │
                        │              ├→ denied
                        │              ├→ error
                        │              └→ interrupted
                        └→ awaiting-approval → (running | denied)
```

逐个解释，每个状态都对应一个真实时刻：

| 状态 | 含义 | 为什么需要它 |
| --- | --- | --- |
| `input-streaming` | 模型开始生成参数，但 JSON 还不完整 | 用户要看到"正在写文件…"，而不是干等 |
| `input-available` | 参数完整，可以执行 | **只有这个状态之后才允许执行** |
| `awaiting-approval` | 等用户点同意 | 与 running 区分，UI 才能弹卡片 |
| `running` | 正在执行 | 需要显示进度/取消按钮 |
| `output-available` | 有结果 | 终态 |
| `denied` | 用户拒绝 | 终态，**且必须给模型一个结果** |
| `error` | 执行失败 | 终态，错误信息要脱敏 |
| `interrupted` | 被打断（取消/进程死） | 终态，语义是"不知道有没有生效" |

两个容易做错的点：

**错误一：在 `input-streaming` 就执行。** 参数还没生成完，`JSON.parse` 会失败或者拿到半截路径。
所以类型上直接给了提示：

```ts
// input-streaming is a lifecycle signal: the provider has started a tool call,
// but its arguments are not complete or safe to execute.
```

**错误二：`denied` 不返回结果。** 很多实现直接跳过，导致模型看到"我调了工具但没有结果"，
下一轮会反复重试。协议规定必须返回一个规范化的拒绝信封：

```json
{ "value": { "status": "denied", "reason": "…" }, "artifacts": [] }
```

模型看到这个，就知道"这条路被封了"，会换方案而不是死循环。

---

## 5.5 结果信封：四种终点，一种形状

`RuntimeToolResult` 的字段很多，但真正重要的是**外层形状统一**：

```ts
type RuntimeToolResult = {
  value: RuntimeJsonValue;              // 给模型和应用看的结果
  artifacts: RuntimeArtifact[];         // 产出的受管文件（可为空）
  modelContent?: McpModelContent;       // MCP 专用：有界的模型可见内容
  modelValue?: RuntimeJsonValue;        // 显示用完整版 + 模型用精简版
  instructions?: { key; text };         // 受信任的指令注入（仅内置工具）
  failure?: { error: RuntimeError; scope: 'call' | 'tool'; failureGroup? };
};
```

四种终点的 `value` 约定：

| 终点 | `value` | 效果 |
| --- | --- | --- |
| 成功 | 业务数据 | 模型继续 |
| 拒绝 | `{status:'denied', reason}` | 模型换路 |
| 失败 | `{status:'error', error:{code,message,retryable}}` | 模型可修正参数（`scope:'call'`）或放弃该工具（`scope:'tool'`） |
| 中断 | `{status:'interrupted', reason}` | 模型知道"结果未知" |

这套设计的精髓在 `scope`：

- `scope: 'call'` —— "这次参数错了"，工具还在，模型可以改参数再试；
- `scope: 'tool'` —— "这个工具坏了"，本轮别再调它。

还有一个更细的 `failureGroup`：一组工具一起停。项目里的例子是 web：

> Web routes use `web:<family>` for known direct endpoints and `web:local` for device-side page reads.
> The `web` group overlaps all web routes for unknown endpoints, global failures, and older records.

也就是说：搜索服务挂了，同组的搜索/抓取一起停，但**本地的读文件工具不受影响**。
这比"全停"精细，比"全不停"安全。

---

## 5.6 三个特殊机制

### 机制一：`deferred` + 工具搜索

工具太多会撑爆上下文（每个工具的 schema 都是 token）。项目的做法是把低频工具标记为 `deferred`，
不随请求发送，而是通过一个 `tool_search` 元工具按需加载：

> MCP capabilities and built-in tools marked `deferred` (managed-file read/write/edit, file-library and
> workspace tools, …) register as upstream `deferred` tools. … Upstream `tool_search` ranks names,
> descriptions and parameter metadata with BM25, then loads matching real tools for the next model
> request.

注意一个细节：**系统提示里要列出这些工具的名字**，否则模型不知道可以搜什么。

> The system prompt's Tools On Demand section names each deferred built-in tool of the turn, because
> the model searches only for names it knows exist.

这是"延迟加载"能生效的关键前提，很容易漏。

### 机制二：`inputPreview`

写文件这类工具，参数里带一大段文本。如果等参数生成完再显示，用户会盯着空白等十几秒。

```ts
inputPreview?: { textField: string; nameField?: string }
```

引擎会把 `content` / `new_string` 这类字段的**增量**投影成预览事件（`tool.input.preview`），
有界（150ms 合并、最多 8192 字符 / 60 行）。它**只是显示**，和执行用的 `input` 完全分离。

> These are display-only values, independent of `input` and tool execution.

### 机制三：`requiresApproval` / `approvalInput`

有些工具的"要不要问"取决于参数：

```ts
requiresApproval?: (input) => boolean   // 例如：写系统目录 → 问；写临时目录 → 不问
approvalInput?: (input) => JsonValue    // 只把关键参数给用户看，别把 1MB 文本塞进弹窗
```

`approvalInput` 很实用：用户要看的是"要删哪个文件"，不是整个文件内容。

---

## 5.7 并发与中断

一个模型回合里可能同时请求多个工具（parallel tool calls）。项目的规定：

- **同一轮可以并发执行多个工具**，各自独立进入 `running`；
- 用户取消时，**所有**正在跑的工具都收到同一个 `AbortSignal`，未完成的终结为 `interrupted`；
- 已完成的工具结果**保留**——因为它们真的执行了。

> Already running calls may finish and contribute results.

这条很重要：取消不等于回滚。文件已经写了就是写了，用户取消只是"别再继续"。

还有一条边界：

> Tool callbacks and `AbortSignal` are allowed here because the Runtime contract is process-local.
> They never cross the JSON-safe application protocol.

也就是说，工具执行是**进程内契约**，可以有函数、有 signal；但**结果**必须 JSON-safe，才能落库。

---

## 5.8 读一份真实的工具实现

`ask_user_question` 是最好的入门样本（64 行，全须全尾）：

```ts
export function createAskUserQuestionTool(ask: AskUserQuestion): RuntimeTool {
  return {
    ref: { source: 'builtin', capabilityId: ASK_USER_QUESTION_TOOL_NAME },
    providerName: ASK_USER_QUESTION_TOOL_NAME,
    displayName: 'Ask user',
    description:
      'Ask 1–8 concise, related questions in the user’s language for consequential missing decisions. …',
    inputSchema: toRuntimeInputSchema(AgentUserQuestionsSchema),
    approval: 'auto',
    parseQuestion: (input) => AgentUserQuestionsSchema.parse(input),
    async execute(call) {
      const question = AgentUserQuestionsSchema.parse(call.input);
      let answer: AgentUserAnswers;
      if (call.answer !== undefined) {
        answer = AgentUserAnswersSchema.parse(call.answer);
        validateUserAnswers(question, answer);
      } else {
        answer = await ask(question, call);
      }
      return formatAskUserQuestionResult(question, answer);
    },
  };
}
```

可以学到几件事：

1. **描述就是 UI 文案**。它规定了数量（1–8）、选项数（≤4）、什么情况该问、什么情况不该问。
   这段文本会直接影响模型行为，值得像写产品文案一样写。
2. **`approval: 'auto'`**：问用户本身就是交互，不需要再审批一次。
3. **`parseQuestion`**：参数在"停车等用户回答"之前就要校验，否则用户回答完才发现请求本身非法。
4. **`call.answer` 分支**：这条路径用于**进程重启后恢复**——用户已经答过了，引擎把答案带回来，
   不需要重新弹窗。
5. **返回值要回填选中项**：`formatAskUserQuestionResult` 把 `selectedOptionIds` 映射成完整对象，
   因为模型只给了 id，回填内容让下一轮推理有上下文。

---

## 5.9 Android 视角

| 这里 | 相当于 | 差异 |
| --- | --- | --- |
| `RuntimeTool` | 一个 AIDL 接口 + 权限注解 + 文档 | 调用方是模型，不是代码 |
| `inputSchema` | `@Parcelize` + 校验 | 校验必须在执行前，且失败要好懂 |
| `approval` | `checkSelfPermission` + 弹窗 | 粒度是"这次调用"，不是"这个权限" |
| `effect: 'read'` | 一个 `@ReadOnly` 标记 | 用于限制并答场景 |
| `failureGroup` | 熔断器分组 | 比全局限流更精细 |
| `deferred` | 动态特性模块按需加载 | 目的是省上下文，不是省包体积 |
| `execute` 返回 `value + artifacts` | 返回结果 + 写入 MediaStore 的 Uri | 这里返回 `fileEntryId`，不给路径 |

一个具体建议：如果你在 Kotlin 里实现工具，**不要**让工具直接返回 `File` 或 `Uri`。
返回一个"受管文件 id + 元数据"，再让读取走统一的 `read_file` 能力。原因和项目里一样——
路径一旦泄露给模型，就等于把文件系统的边界交出去了。

---

## 练习

1. 打开 `builtInToolSource.ts`，找到 `getTools` 的实现，数一数 `if` 分支里有哪些"闸门"
   （平台 / 权限 / 配置 / 模型能力）。
2. 给 `ask_user_question` 增加一个"最多 3 个问题"的限制，改哪一层最合适？
   （提示：schema 层 vs 描述层 vs 执行层）
3. 设计一个失败场景：`http_request` 超时了，应该是 `scope: 'call'` 还是 `'tool'`？为什么？
   （提示：超时说明请求可能已经到达服务器）

---

## 小结

- 工具 = 说明书 + 执行器 + 策略；`ref` 是身份，`providerName` 是别名。
- 八态状态机；`input-streaming` 绝不能执行；`denied` 必须回结果。
- 结果信封统一；`scope` 决定"还能不能再试"；`failureGroup` 决定"谁一起停"。
- `deferred` 省上下文，但必须在提示里点名。

下一章：[06 审批与权限](./06-approval-permissions.md)
