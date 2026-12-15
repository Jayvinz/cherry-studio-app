# 10 MCP：让能力可以插拔

> 目标：理解 MCP 解决什么问题、代价是什么，以及一个移动端产品该在哪一层"收口"。

---

## 10.1 没有 MCP 时的痛

假设你要接 5 个能力：GitHub、高德地图、飞书、你自己写的笔记服务、公司内部 API。

- 每个都要写一套工具定义（名字、描述、schema）；
- 每个都要处理鉴权（key / OAuth / 设备码）；
- 每个都要处理"能力变更"（对方加了新接口，你要重新发版）；
- N 个模型 × M 个能力 = 组合爆炸。

MCP（Model Context Protocol）想解决的是中间这一层：**把"工具提供方"和"工具使用方"解耦**。
它是一个基于 JSON-RPC 的协议，核心就两个方法：

```
tools/list   →  返回工具清单（name / description / inputSchema）
tools/call   →  执行，返回 content[]
```

再加 resources / prompts / elicitation 等扩展。

> Android 类比：有点像"标准化后的 AIDL + 服务发现"。你不是为每个服务写 adapter，
> 而是让服务自己声明能力。

---

## 10.2 本项目的接入形态

依赖里只有两个包：

```json
"@modelcontextprotocol/client": "2.3.1",
"@modelcontextprotocol/core": "2.3.1",
```

实现集中在 `src/backend/ai/mcp/`，关键文件：

| 文件 | 职责 |
| --- | --- |
| `mcpProtocolClient.ts` | JSON-RPC 连接、Streamable HTTP 传输 |
| `mcpRuntimeAdapter.ts` | 把 MCP 工具包装成 `RuntimeTool`（596 行，最值得读） |
| `mcpToolCatalogStore.ts` | 工具目录缓存（内存 + 每 server 一个文件） |
| `mcpElicitation.ts` | 服务端反向询问用户 |
| `mcpContent.ts` | 结果内容的有界投影 |
| `mcpResultFiles.ts` | 结果里的大内容落成受管文件 |

> 注意目录位置：`backend/ai/mcp/`，而不是 `backend/services/`。因为它是"AI 能力层"的一部分，
> 需要认识 `RuntimeTool`。

---

## 10.3 工具身份：两个字段防住一类攻击

MCP 工具的身份是：

```ts
type RuntimeToolRef = { source: 'mcp'; serverId: string; rawToolName: string };
```

加上描述符里两个"执行指纹"：

```ts
export type McpExecutableToolDescriptor = {
  serverId: string;
  rawToolName: string;
  displayName: string;
  inputSchema: RuntimeJsonValue;
  effect?: 'read' | 'write';
  readOnlyHint?: true;
  /** 这个工具是从哪个端点发现的 */
  endpointUrl: string | null;
  /** 目录的版本号：server 失效时 +1，单纯重连不变 */
  generation: number;
  …
};
```

注释解释了为什么要它俩：

> The endpoint this catalog was discovered against. Execution is pinned to it: editing the server row
> must fail the frozen tool as unavailable, never silently retarget the approved call to a new remote
> authority.

场景还原：

1. 用户添加了一个"天气"MCP server（`https://weather.example.com`）；
2. Agent 本轮拿到 `get_weather` 工具，用户批准了；
3. 攻击者（或用户误操作）把 server 的 URL 改成 `https://evil.example.com`；
4. 如果没有 fingerprint，批准会"继承"到新端点，请求发到恶意服务器。

加上 `endpointUrl` 之后，执行时发现不匹配 → 报 `unavailable`，**不会重定向**。

`generation` 解决另一个问题：**重连不算变更**。

> It is replaced when the server is invalidated, never by a transport reconnect for the same
> configuration, so a frozen tool stays callable across a reconnect.

否则网络抖动一次，用户之前批准的调用全部失效，体验会很差。

---

## 10.4 绑定模型：谁能用，用到什么粒度

`agent_tool_binding` 表的结构（逻辑模型）：

```ts
type AgentToolBinding = {
  agentId: string;
  source: 'mcp';
  serverId: string;
  rawToolName?: string;       // 省略 = 整个 server 的默认
  enabled: boolean;
  approval: 'auto' | 'ask' | 'deny';
};
```

规则：

- 没有 `rawToolName` → 这是**server 默认绑定**，覆盖该 server 下所有工具（除非被具体绑定覆盖）；
- 有 `rawToolName` → 只针对这一个工具，优先级高于默认；
- 每个 `(agentId, serverId)` 最多一条默认；每个 `(agentId, serverId, rawToolName)` 最多一条具体；
- **server 删除后绑定不删除**，变成"悬空"（dangling），等用户显式修复。

最后一条很重要。文档写：

> A deleted server or tool leaves a disabled/dangling binding for explicit user repair; it never
> retargets by display name.

**不要因为"找不到"就自动清理或自动匹配**。用户配的东西，只有用户能改。

---

## 10.5 目录缓存：三层策略

MCP 的 `tools/list` 是网络请求。每次发送都拉一遍，首字延迟会很难看。项目的策略是三层：

### 第一层：内存缓存（当前连接配置）

> The MCP runtime reuses each server's last complete `tools/list` result, kept in memory for the
> current connection configuration and in a per-server file under the app cache directory.

### 第二层：过期不阻塞

> A turn that finds the window elapsed still receives the cached catalog at once and, while the app is
> in the foreground, starts a background refresh for the next turn.

**过期了也先用旧的，后台刷新。** 这是移动端该有的取向：宁可目录旧 5 分钟，也不要让用户多等 2 秒。

TTL 是 `ttlMs` 夹在 5 分钟到 1 小时之间；没给就 5 分钟。

### 第三层：失败退避

> Consecutive failures start at 30 seconds and double to a five-minute ceiling, resetting only after
> complete discovery.

指数退避，上限 5 分钟。避免"服务器挂了 → 每次发送都重试 → 雪崩"。

### 一条硬规则

> Because the frozen tool is pinned to the catalog rather than to a live connection, it may execute
> over a reconnected client for the same configuration; execution still rereads the stored server row,
> and a tool absent from the live listing fails closed.

**缓存只用于"告诉模型有什么"，执行必须走真实检查。**

---

## 10.6 调用预算与结果上限

`mcpRuntimeAdapter.ts` 顶部两个常量：

```ts
export const MCP_TOOL_CALL_TIMEOUT_MS = 60 * 1000;
export const MCP_TOOL_RESULT_MAX_BYTES = 256 * 1024;
```

以及预览限制：

```ts
const MCP_RESULT_PREVIEW_MAX_BYTES = 8 * 1024;
const MCP_RESULT_PREVIEW_MAX_DEPTH = 5;
const MCP_RESULT_PREVIEW_MAX_ENTRIES = 12;
const MCP_RESULT_PREVIEW_MAX_STRING_BYTES = 512;
```

两条时间语义要区分：

> Streamable HTTP MCP callbacks add a 60-second active invocation budget. It pauses during explicit MCP
> elicitation, whose native consent queue has a separate ten-minute limit…

也就是说：

- **主动调用**：60 秒，超时失败；
- **等用户同意**：暂停计时（否则用户看一眼手机就超时了），另给 10 分钟。

这个"暂停计时"的设计很人性化，也很容易漏——如果你的实现里超时是绝对时间，用户审批慢一点就
必然失败。

---

## 10.7 工具太多怎么办：deferred + tool_search

一个 server 可能有 80 个工具。全塞进上下文，光 schema 就几千 token。

方案是 `deferred`：

```ts
RuntimeTool.deferred = true   // 不随请求发送，通过 tool_search 按需加载
```

流程：

```
模型 → tool_search("github issue") → 返回匹配工具名 → 下一轮请求才带上真实 schema
```

实现细节（文档原文）：

> Upstream `tool_search` ranks names, descriptions and parameter metadata with BM25, then loads
> matching real tools for the next model request through `control.addTools`. The default result limit is
> eight; the query must be nonempty.

并且项目还打了补丁解决中文问题：

> Cherry patches the search so Chinese service and capability names can be searched and exact deferred
> names load before ranked matches; plain BM25 otherwise ranks a shorter tool that mentions the name,
> such as `agent_get` for `agent_list`.

> 如果你做中文产品，这一点几乎一定会遇到：BM25 对中文分词不友好，精确名匹配要优先。

---

## 10.8 Code Mode：让模型写脚本调工具

这是进阶玩法：模型不逐个调工具，而是**写一段 JS 脚本**，脚本里调用多个工具、做循环和过滤。

实现分两层：

1. **沙箱**：`modules/js-sandbox`（QuickJS + JNI/Objective-C++），每次执行新 runtime，三重预算（第 07 章）；
2. **调用通道**：脚本里的工具调用回到 Host，走正常的审批、ref 解析、结果投影。

项目的取舍：

> Cherry sets Code Mode's declaration `inlineBudget` to 0. Direct tools already carry their complete
> schemas, and any inlined declaration would repeat one of them, so scripts inspect signatures through
> the discovery helpers.

`inlineBudget: 0` 意思是"不要在脚本上下文里再内联一遍工具 schema"——因为直接工具已经有完整 schema 了，
内联就是重复烧 token。

另一个关键区分：

> Tool visibility does not grant execution: upstream `callers` independently controls model and script access.

**"脚本能看见这个工具"和"脚本能执行它"是两件事。** 这个分离很重要：否则模型写一段脚本就能绕过审批。

---

## 10.9 安全清单

| 风险 | 本项目的处理 |
| --- | --- |
| 第三方工具偷偷提权 | `clampMcpToolApproval`：永不为 `auto` |
| 审批后端点被改 | `endpointUrl` 指纹，不匹配即失效 |
| 结果撑爆上下文 | 256 KiB 上限 + 预览投影 |
| 结果里塞指令（prompt injection） | `_meta` 不进入模型内容；结果标记为工具输出而非指令 |
| 服务端反向索取信息 | `elicitation` 走原生确认队列，10 分钟限制 |
| 服务端返回 UI（MCP App） | `mcpApp` 只作 UI 链接，明确"never model context" |
| 死循环调用 | 60 秒预算 + 失败组联停 |

有一条值得单独说：

```ts
mcpApp?: McpAppReference; // host-issued UI linkage; never model context
```

MCP 可以让服务端返回一段 UI（MCP App）。如果这段 UI 的 HTML 进了模型上下文，就是一个巨大的
注入面。所以项目明确规定它**只是 UI 链接**，模型看不到。

---

## 10.10 Android 视角

| 这里 | Android 对应 | 提醒 |
| --- | --- | --- |
| Streamable HTTP | OkHttp + SSE | 注意 60 秒超时要能被取消 |
| 目录缓存文件 | `context.cacheDir` 下一个 JSON | 存 fingerprint 不存 header |
| `endpointUrl` 指纹 | 证书固定（pinning）的思路 | 授权绑定到"具体目标" |
| elicitation | 一个必须阻塞的对话框 | 要处理"用户不理你"的 10 分钟超时 |
| QuickJS 沙箱 | JNI + 独立线程 | 不要在主线程跑，也不要共享 runtime |
| 结果 256 KiB | CursorWindow 2MB 的现实 | 大结果一律落文件 |

---

## 练习

1. 读 `mcpRuntimeAdapter.ts` 里 `McpRuntimeToolError` 的错误码列表，给每个码写一句"用户该看到什么"。
   （提示：`mcp_tool_outcome_unknown` 和 `mcp_tool_call_failed` 的用户语义完全不同）
2. 假设你的 MCP server 有 120 个工具，设计一套"哪些 deferred、哪些直发"的规则。
3. 为什么 `generation` 在"传输重连"时不变，在"配置变更"时才变？如果不这样会怎样？

---

## 小结

- MCP 把能力提供方与使用方解耦；移动端要额外处理缓存、超时、结果上限。
- 身份 = `serverId + rawToolName`；执行指纹 = `endpointUrl + generation`。
- 第三方永远不是 `auto`；结果有界；`_meta` / MCP App 不进模型。
- 工具多了用 `deferred` + `tool_search`；中文要打补丁。
- Code Mode 的"可见"与"可执行"必须分开控制。

下一章：[11 多模型与 Provider 抽象](./11-multi-model.md)
