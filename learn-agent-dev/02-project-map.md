# 02 项目地图：先能跑，再能找

> 目标：10 分钟内能定位任意一个和 Agent 相关的文件；知道哪些目录可以信、哪些只是壳。

---

## 2.1 技术栈速览

| 层 | 选型 | 版本 | Android 世界里的等价物 |
| --- | --- | --- | --- |
| 运行时 | React Native + Hermes | RN 0.88.1 | 相当于你的 Dalvik/ART + 一套跨平台 UI |
| 应用框架 | Expo SDK 58 + Expo Router | expo 58 | 相当于 AndroidX + Navigation |
| 语言 | TypeScript 7 | — | Kotlin 的对手 |
| 数据库 | SQLite（expo-sqlite）+ Drizzle ORM | drizzle 0.45 | Room + 手写 DAO |
| 模型接入 | Vercel AI SDK 6（图片/模型列表）+ Pi（对话） | ai 6 | 两个不同的 SDK，别混 |
| 工具协议 | `@modelcontextprotocol/client` | 2.3.1 | 类似一个标准化的 AIDL + 发现机制 |
| 状态 | React Query + 自研 store + `useSyncExternalStore` | — | StateFlow / Compose 快照 |
| 原生 | Expo Modules（Kotlin / Swift / C++） | — | 你自己的 `:feature` 模块 |

两个容易踩的点：

1. **AI SDK 不负责对话**。项目里 `ai` 包只用于**非对话**场景（图片生成、模型发现），
   真正的对话循环由 Pi（`@earendil-works/pi-*`）完成。文件里写得很清楚：
   `packages/ai-runtime/README.md` 第一行就说"Despite the package name, this is not Cherry Mobile's Agent Runtime"。
2. **不是 Electron，也不是多进程**。`docs/references/architecture-overview.md` 开头就声明：
   前后端是**同一个 JS 运行时内的接口隔离**，不是进程隔离，也不提供故障隔离。

---

## 2.2 目录地图

```
src/
├── app/           Expo Router 路由文件（很薄，只做组装）
├── bootstrap/     preboot 补丁 / composition 依赖图 / runtime 启动
├── frontend/      UI、hooks、React Query、i18n
│   ├── appShell/  App 外壳：会话源、导航
│   └── features/  按功能切：chat / agents / settings / skill …
├── backend/       领域与数据
│   ├── ai/        ★ Agent Host、Runtime 适配、provider、MCP
│   ├── data/      SQLite、schema、services、Data API handlers
│   └── services/  设备能力、web 搜索、文件、后台任务…
├── shared/        跨层契约（JSON-safe）
│   ├── contracts/ ★ Agent Protocol、MCP、文件、权限
│   ├── data/      实体类型、ApiClient、preference
│   └── utils/     纯函数（含审批策略）
└── types/         全局声明

packages/
├── ai-runtime/        provider 厂商适配层（图片/模型列表/连接事实）
├── ui/                设计系统组件
└── universal/         被 ai-runtime 复用的契约

modules/               Expo 原生模块（Kotlin/Swift/C++）
docs/references/       ★ 一手设计文档，本系列的主要引用源
```

`docs/references/` 值得单独说一句：它不是给人看的营销文档，而是**实现契约**。里面有
`agent/agent-protocol.md`、`agent/agent-runtime.md`、`chat/streaming-and-rendering.md`
这类"写代码前先写规则"的产物，长的有一千多行（`agent-protocol.md` 1043 行、
`agent-tools-and-resources.md` 1114 行），短的也有几百行。

---

## 2.3 依赖方向：这套代码最重要的规矩

`docs/references/architecture-overview.md` 定义得很硬：

```
app  →  bootstrap  →  frontend / backend
                          ↓
                      shared（谁都不能反向依赖它之上的层）
```

细化到 Agent 部分：

```
frontend  ──只用──►  shared/contracts（AgentProtocol、AgentEvent）
                          ▲
                          │ 实现
backend/ai/agent/host  ──►  backend/ai/agent/runtime（Runtime 契约）
                                ▲
                                │ 实现
                          runtime/pi（Pi 适配）
                                ▲
                                │ 回调
                      backend/services（设备、MCP、文件…）
```

三条可以在 Oxlint 里被强制的规则：

1. **frontend 不许 import SQLite / Drizzle / AI SDK / 具体的 backend 实现类。**
2. **backend 不许 import React、Expo Router、TanStack Query、i18n、toast。**
3. **只有 bootstrap 可以同时 import frontend 和 backend。**

这条规矩的价值不在于"整洁"，而在于：**它让 Runtime 可以被替换、被测试、被隔离**。
第 03 章你会看到，Host 是唯一同时认识 Protocol 和 Runtime 的适配器。

### Android 视角

| 这里 | 相当于 |
| --- | --- |
| `src/app/` | `:app` 模块里的 Navigation graph，只做装配 |
| `src/frontend/features/*` | `:feature:chat` 模块（UI + ViewModel） |
| `src/backend/*` | `:domain` + `:data` |
| `src/shared/contracts` | 一个 `:core:contract` 纯 Kotlin 模块（无 Android 依赖） |
| `packages/*` | 独立 library module，发布到 mavenLocal 的那种 |
| `modules/*` | 需要 JNI / 平台 API 的 `:native` 模块 |

---

## 2.4 四个必读入口

按顺序读这四个文件，能建立 60% 的地图。

### 入口一：`MobileAgentHost`（121 行，很好读）

`src/backend/ai/agent/host/MobileAgentHost.ts` 是一个**门面**：它把 `AgentProtocol` 的 28 个方法全部转给
`DurableAgentHost`，自己只负责生命周期。

```ts
constructor(
  store: AgentSessionStore,
  ports: MobileAgentHostPorts,
  background: BackgroundReplyLifecycle,
  runtime: AgentRuntime,
) {
  super();
  if (!runtime.conversations) throw new Error('The local Agent requires a persistent runtime.');
  this.host = new DurableAgentHost(store, ports, background, runtime.conversations);
}
```

注意那句 `throw`：没有持久化能力的 Runtime 直接被拒绝。这是 fail closed 的第一个例子。

### 入口二：`AgentProtocol`（契约）

在 `docs/references/agent/agent-protocol.md` 里，28 个方法被分成几组：

- 读：`getSessionStatus` / `subscribeSessionStatus` / `observeSession`
- 写：`startSession` / `submitMessage` / `retryMessage` / `editUserMessage` / `deleteTurn`
- 控制：`cancelTurn` / `cancelSubmission` / `respondApproval` / `respondQuestion`
- 分支：`forkSession` / `selectMessage`

记住一个划分：**`observeSession` 负责"活的状态"，分页历史走普通 Data API 读库**。
两者不重复（第 04 章详述）。

### 入口三：`RuntimeTool`（能力契约）

`src/backend/ai/agent/runtime/types.ts` 里的 `RuntimeTool` 是"模型能做的事"的唯一描述。
第 05 章会逐字段拆。

### 入口四：`buildAgentSystemPrompt`（人格与规则）

`src/backend/ai/agent/host/agentSystemPrompt.ts`。系统提示不是一段常量字符串，
而是按"本轮实际有哪些能力"拼出来的。第 09 章拆。

---

## 2.5 跑起来

```bash
# 依赖：Node 24、pnpm 12.2.1、Android Studio + SDK
pnpm install

# 开发客户端（不是 Expo Go，因为有一堆原生模块）
pnpm android          # = PROFILE=development expo run:android
```

注意几点（来自 `docs/guides/development.md`）：

- 同一个 checkout **同时只能跑一个 `pnpm install`**，并发安装会把 patch 打两次；
- 不要跑 `pnpm rebuild`；
- 有一堆 `patches/`（含 `react-native-background-actions`、`react-native-enriched-markdown`），
  首次编译会比较久；
- 项目有 `EXPO_PUBLIC_DEV_MOCK_PROVIDER=1` 的离线 provider，可以不花钱看完整流式效果
  （`src/backend/ai/provider/devMockProviderFetch.ts`，支持 `[mock:tool]`、`[mock:error]` 等指令）。

校验命令（改代码后常用）：

```bash
pnpm typecheck                 # 全仓类型检查
pnpm check:changed             # 按改动范围跑检查（lint / format / typecheck 等，不含测试）
pnpm test:app -- <某个测试文件>
```

---

## 2.6 十秒定位法

| 我想找… | 去这里 |
| --- | --- |
| 一次发送怎么被处理 | `host/DurableAgentHost.ts` 的 `submitTargets` |
| 发送前的准备（附件/工具/提示词） | `host/turnPreparation.ts` 的 `prepareResolvedTurn` |
| 系统提示怎么写 | `host/agentSystemPrompt.ts` |
| 有哪些内置工具 | `src/shared/data/types/builtInTool.ts` |
| 工具怎么实现的 | `agent/tools/*.ts`，一能力一文件 |
| 审批策略 | `src/shared/utils/agentToolApproval.ts` |
| MCP 怎么变成本地工具 | `src/backend/ai/mcp/mcpRuntimeAdapter.ts` |
| 消息表长什么样 | `src/backend/data/db/schemas/agentSessionMessage.ts` |
| 前端怎么合并流 | `src/frontend/features/chat/runtime/AgentSessionChatClient.ts` |
| 为什么这么设计 | `docs/references/agent/*.md` |

---

## 练习

1. 用上表定位法，找到 `ask_user_question` 这个工具的定义、描述符、审批策略三处代码。
   （提示：`tools/askUserQuestionTool.ts`、`builtInTool.ts`、`utils/agentToolApproval.ts`）
2. 打开 `src/backend/ai/agent/index.ts`，看看它对外暴露了哪些符号——那就是"Agent 模块的公开 API"。
3. 跑一次 `pnpm install`，观察 `patches/` 里哪些包被打了补丁，猜猜为什么（提示：Metro 不支持
   动态 import、RN 的 Android 构建限制）。

---

## 小结

- 分层不是审美，是为了让 Runtime 可替换、Protocol 可测试、UI 不碰数据库。
- 只有 bootstrap 认识所有层；其余模块只能向下看。
- `docs/references/` 是这个项目最被低估的部分，遇到"为什么"就去那里找。

下一章：[03 一次对话的生命周期](./03-turn-lifecycle.md)
