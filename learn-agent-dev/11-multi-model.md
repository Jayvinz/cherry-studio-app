# 11 多模型与 Provider 抽象

> 目标：让"换模型"变成一个配置动作，而不是一次重构；同时接受"不同模型能力不同"这个现实。

---

## 11.1 一个 ID 解决身份问题

```ts
UniqueModelId = `${providerId}::${modelId}`
```

为什么不用裸 `modelId`？因为同一个模型名可能出现在多个 provider 下（官方、OpenRouter、公司网关、
自建代理），它们的**行为、价格、限额、甚至参数支持**都不同。

项目里 `UniqueModelId` 是运行时的模型标识，被 Agent、画图、设置共用：

> `UniqueModelId` combines provider id and model id and is the runtime model identifier used by Agents,
> paintings, and settings.

数据库层面是两张表：

| 表 | 存什么 |
| --- | --- |
| `user_provider` | 显示名、API key、认证配置、endpoint 配置、feature flags、排序、启用状态 |
| `user_model` | 模型元数据（添加或同步时解析一次，之后读本地投影） |

模型元数据"解析一次存本地"是个务实选择：**请求路径不查远程注册表**，首字延迟可控。
少数必须实时的字段（比如 reasoning 的 wire dialect）在请求时由 `ProviderRegistryService` 补。

---

## 11.2 连接解析：一个函数，四件事

```ts
resolveProviderConnection()
```

它负责（文档原文）：

> resolves the effective endpoint, endpoint-scoped adapter family, normalized wire model id, and
> mobile/Provider request headers. It does not select API keys or IAM/OAuth credentials.

四件事拆开看：

| 产出 | 例子 | 为什么要单独解析 |
| --- | --- | --- |
| effective endpoint | `https://api.openai.com/v1` | 用户可能配了自定义 baseUrl |
| adapter family | `openai` / `openai-compatible` / `azure-responses` / `gemini` | 决定用哪个适配器 |
| wire model id | 去掉供应商前缀后的真名 | UI 名和 API 名经常不同 |
| request headers | 版本头、客户端标识 | 有些服务需要特殊头 |

**关键：它不选凭证。** 凭证在更后面、更窄的地方选。这是刻意的分层——connection 结果可能带有敏感
header，所以：

> Because configured extra headers may contain sensitive values, the result remains in memory and must
> not be persisted or logged.

> Android 视角：把"连接信息"和"凭证"分开，等价于不要把 Authorization 塞进一个到处传的
> `ApiConfig` data class 里。凭证应该单独走一个 `CredentialProvider`。

---

## 11.3 端点选择：四级回退

```
1. model.endpointTypes[0]          // 模型自己声明的首选端点
2. 该模型注册的 gateway 路由        // 例如走公司网关
3. provider.defaultChatEndpoint    // provider 级默认
4. 无 → baseUrl 查找 + 兼容回退
```

然后按 endpoint + adapter family 选具体变体：

> The endpoint and adapter-family logic chooses variants such as OpenAI, OpenAI-Compatible, Azure,
> Azure Responses, Azure Anthropic, Gemini, CherryIN, NewAPI, AiHubMix, or Gateway.

注意最后几个：CherryIN / NewAPI / AiHubMix 都是"兼容 OpenAI 但有私有签名/头"的服务。
这类"兼容但不完全兼容"的情况，是多模型支持里最耗人力的部分。

项目里的例子（CherryAI）：

> resolves to `openai-compatible`; signs `/chat/completions` requests through the shared
> `ProviderLanguageTransportPolicy` consumed by Pi and AI SDK bindings; adds `X-Client-ID`,
> `X-Timestamp`, and `X-Signature`.

也就是说：**协议兼容 ≠ 行为兼容**。签名、重试语义、错误体格式都可能不同。

---

## 11.4 Preflight：发之前先问模型能不能干

这是整个多模型设计里最值得抄的一环。

```ts
export type RuntimeModelPreflight = {
  contextWindow: number;
  configuredContextWindow?: number;
  inputModalities: RuntimeInputModality[];   // ['text'] 或 ['text','image']
  maxInputTokens: number;
  maxOutputTokens: number;
  configuredMaxOutputTokens?: number;
  supportsInlinePdf?: boolean;
  supportsTools: boolean;
};
```

它是一份**JSON-safe 的能力摘要**，Host 在预留消息之前就能读到。于是：

```ts
const canUseTools =
  agent.mode === 'standard' &&
  runtime.descriptor.capabilities.tools &&
  modelPreflight.supportsTools;
```

三个条件缺一不可。这样"给不支持工具的模型发一堆工具"这种事在类型/流程上就不可能发生。

图片同理：

```ts
acceptsImages: modelPreflight.inputModalities.includes('image'),
```

不支持图片的模型，Host 在准备阶段就会拒绝（`CAPABILITY_UNSUPPORTED`），而不是发出去等 provider 报错。

> **核心思想：能力差异要在"准入"阶段暴露，不要留到"执行"阶段。**
> 前者能给出清晰的产品提示，后者只能给出一个 400。

---

## 11.5 reasoning effort：一个被低估的归一化问题

不同 provider 对"思考强度"的叫法完全不同：

| 厂商 | 表达方式 |
| --- | --- |
| OpenAI | `reasoning_effort: low/medium/high` |
| Anthropic | `thinking.budget_tokens: <数字>` |
| Google | `thinkingConfig.thinkingBudget` |
| 各家 | `off` / `none` / `auto` / `max` … |

项目定义了一个规范化词表：

```ts
reasoningEffort?: 'default' | 'none' | 'auto' | 'off' | 'minimal' | 'low'
               | 'medium' | 'high' | 'xhigh' | 'max' | 'ultra';
```

然后：

> Pi rehydrates the selected endpoint's registry reasoning profile and translates its emissions at the
> final request-payload boundary, so model defaults, automatic thinking, supported effort tiers, and
> token budgets retain their distinct meanings.

要点是**在最后一刻才翻译**。如果过早翻译成某个厂商的字段，你就把"用户意图"和"厂商实现"绑死了。

> 设计原则：**内部用规范化词汇，外部用适配器翻译。** 所有"多厂商"系统都该这么做
> （想想 Android 里 `MediaFormat` 是怎么屏蔽 codec 差异的）。

---

## 11.6 多模型并答：一个高风险高价值的特性

同一问题问 3 个模型，让用户对比。听起来简单，做起来处处是坑。

### 数据结构

```ts
additionalReplies?: { modelId: UniqueModelId; assistantMessageId: string }[]
```

每个回答：
- 有独立的 assistant message id；
- 共享同一个 `turnId`；
- 在同一个 `siblingsGroupId` 分组里；
- 各自有自己的 `inferenceSnapshot`。

### 硬限制：只能用只读工具

```ts
export const MAX_PARALLEL_ANSWERS = 8;
```

> Each runs separately, can be stopped alone with `cancelTurn({ messageId })`, and may use only tools
> declared read-only.

为什么？因为三个模型同时调 `delete_note` 会出人命。所以并答场景下：

- 只允许 `effect: 'read'` 的内置工具；
- MCP 工具必须是 server 声明 `readOnlyHint` 的（且这是"声明"，不是"沙箱"）；
- `ask_user_question` / `run_js` / Code Mode 一律排除；
- Skills 和画图也排除。

> Read-only means a declared `effect: 'read'` … a third-party MCP tool its server annotates with
> `readOnlyHint`. Remote annotations are server claims, not an enforced sandbox.

注意最后一句的诚实：**服务端说自己只读，不代表它真的只读**。这是一个已知的信任边界，
不是 bug。产品上要接受这个风险，或者干脆不允许并答时用 MCP。

### 队列的微妙限制

> Only a follow-up to the newest answer of a running single-answer copy can queue … Pi queues input,
> not configuration: a follow-up to a parallel answer needs a different model and tool set, and changing
> a copy's configuration applies from its next request, which would reach the answer still running.

翻译：**排队的是"输入"，不是"配置"**。并答的每个副本配置不同，往队列里塞一条"给副本 2 的追问"
会污染它正在跑的那一轮。所以干脆不允许。

---

## 11.7 用量记账：一次调用一条，不是一轮一条

这条很容易做错。项目的规定：

> Each `usage` event describes one successful provider invocation, including compaction calls.
> `requestId` is stable for redelivery and unique across distinct calls.

为什么必须"一次调用一条"？

1. 自动重试会产生多次真实计费，只记一条就少算钱；
2. 上下文压缩本身是一次模型调用，也要计费；
3. 缓存命中/未命中（`cacheReadTokens` / `cacheWriteTokens`）单价不同，必须分开记；
4. 图片生成等工具内部的 provider 调用也要归因。

一条记录长这样：

```ts
type RuntimeUsageReport = {
  requestId: string;
  usage: RuntimeUsage;              // input / output / reasoning / cache…
  context: RuntimeUsageContext;     // provider、model、定价快照、凭证凭据
  completedAt: number;
  metrics?: { timeFirstTokenMs?; timeCompletionMs?; timeThinkingMs? };
};
```

`context.pricingSnapshot` 是**执行前冻结的价格**。否则用户改了套餐，历史账单会跟着变——
这在财务上不可接受。

---

## 11.8 隔离探针：一个很小但很实用的能力

用户加了一个新 provider，想知道 key 对不对。这时不该创建会话、不该走工具循环。

项目的做法是一个受限执行接口：

> Isolated requests may set `limits` for provider requests and model-issued tool calls. The probe counts
> requests before dispatch and every tool call before argument validation, including unknown tools and
> invalid arguments. An over-budget response executes none of its tool calls and ends with
> `RUNTIME_EXECUTION_LIMIT`.

注意三个细节：

- **在 dispatch 之前计数**，不是执行后；
- **未知工具、非法参数也计数**（防止模型用"调错工具"刷请求）；
- **超预算一个都不执行**（不是执行到一半停）。

还有一个安全约束：

> `apiKeyOverride` … The override never enters transcript or inference snapshots, trace attributes, or
> output events.

即使用户手动指定了一把 key 去测试，这把 key 也不能落库、不能进日志、不能进事件。

---

## 11.9 Android 视角

| 这里 | 你会怎么写 | 提醒 |
| --- | --- | --- |
| `UniqueModelId` | `data class ModelId(val provider: String, val id: String)` | 别用裸字符串 |
| Provider 表 | Room `provider` 表 | key 用 EncryptedSharedPreferences / Keystore |
| `resolveProviderConnection` | 一个纯函数，返回 `Connection(endpoint, family, wireId, headers)` | 不要返回 key |
| Preflight | 一个 `ModelCapabilities` 数据类 | 在发送前校验，不要在 catch 里猜 |
| reasoning 归一化 | 内部枚举 + 每 provider 一个 mapper | 在构造请求体的最后一层做 |
| 用量记账 | 每次 HTTP 调用一条 record | 带上"当时的价格快照" |
| 并答 | 多个协程 + 共享 turnId | 限制只读工具 |

一个真实建议：**给你的 `ModelCapabilities` 写一张表格并让产品经理看**。
"这个模型不支持图片"这种事实，越早暴露越省事。

---

## 练习

1. 读 `packages/ai-runtime/README.md`，说明为什么这个包叫 `ai-runtime` 却不是 Agent Runtime。
2. 如果你的产品要支持"用户自带 Azure 部署"，端点选择逻辑要加哪一步？
3. 设计一个"模型能力矩阵"表格，列出 4 个你关心的模型 × 6 个能力。

---

## 小结

- `UniqueModelId` 把"哪个 provider 的哪个模型"变成唯一身份。
- 连接解析产出四件事，但**不产出凭证**。
- Preflight 把能力差异提前到准入阶段。
- 规范化词表 + 最后一层翻译，是多厂商适配的正确姿势。
- 并答只允许只读工具，队列只排队输入不排队配置。
- 用量一次调用一条，价格快照要冻结。

下一章：[12 高级主题](./12-advanced.md)
