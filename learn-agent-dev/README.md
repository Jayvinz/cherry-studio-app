# 移动端 Agent 应用开发：以 Cherry Studio Mobile 为教材

这是一套给 **Android 开发者** 的渐进式学习资料。教材不是论文，也不是 API 文档，而是这个仓库里
**真实在跑的代码**。每一章都做到三件事：

1. 讲清一个 Agent 应用必须解决的问题；
2. 指出本项目用哪个文件、哪段代码解决它；
3. 换算成你熟悉的 Android 概念，并给出可以自己动手的练习。

---

## 为什么拿这个项目当教材

大多数"Agent 入门"教程停在 `chat.completions.create()`。真正做产品时会撞上另一堆问题：

- 输出是流式的，UI 怎么在 60fps 下不抖？
- 模型要调工具，工具失败了、被用户拒了、进程被杀了，状态怎么收场？
- 一次对话几百轮，上下文放不下怎么办？
- 用户点"停止"和系统杀进程，是两件完全不同的事，怎么区分？
- 工具是唯一能产生副作用的地方，权限该在几层拦截？

Cherry Studio Mobile 把这些问题都实现过一遍，而且留下了大量**设计文档 + 契约类型 + 不变量测试**。
它的 `docs/references/` 目录里有一手材料，本系列会大量引用。

它同时还是一个 **Expo / React Native** 项目，但里面有一批 `modules/` 原生模块（Kotlin / Swift / C++），
包括一个跑在 JNI 上的 QuickJS 沙箱。对 Android 开发者来说，这层并不陌生。

---

## 五个阶段

```
阶段一  建立心智模型        01  02
阶段二  跑通一条链路        03  04
阶段三  让模型能动手        05  06  07
阶段四  数据与上下文        08  09
阶段五  扩展与进阶          10  11  12
实战    自己写一个          13  14
```

| 章节 | 主题 | 你会得到什么 |
| --- | --- | --- |
| [01 心智模型](./01-mental-model.md) | Agent 应用和普通 App 的本质差别 | 五个新问题，以及它们为什么不能靠"加个接口"解决 |
| [02 项目地图](./02-project-map.md) | 分层、依赖方向、怎么跑起来 | 能在 10 分钟内定位任意一个功能 |
| [03 一次对话的生命周期](./03-turn-lifecycle.md) | 从点发送到文字出现 | 完整时序，以及"为什么这个顺序不能换" |
| [04 流式与前端状态](./04-streaming-state.md) | token 到达、UI 更新、前后台切换 | 一套不会掉帧也不会丢字的方案 |
| [05 工具契约](./05-tool-contract.md) | RuntimeTool 与 tool-call 状态机 | 看懂 8 个状态的来龙去脉 |
| [06 审批与权限](./06-approval-permissions.md) | 三道闸门、fail-closed | 一套可审计的副作用授权模型 |
| [07 设计一个工具](./07-design-a-tool.md) | schema、幂等、错误、返回大小 | 能独立设计生产级工具 |
| [08 持久化](./08-persistence-tree.md) | 消息树、分支、checkpoint、恢复 | 明白为什么不能只存一个数组 |
| [09 上下文工程](./09-context-engineering.md) | 提示词分层、历史投影、压缩 | 会算 token 预算，会写系统提示 |
| [10 MCP 与扩展](./10-mcp.md) | 标准工具协议、工具目录、代码模式 | 能接第三方能力而不失控 |
| [11 多模型](./11-multi-model.md) | Provider 抽象、能力矩阵、并答 | 一套换模型不改业务的结构 |
| [12 高级主题](./12-advanced.md) | 子代理、Skills、不变量、后台执行 | 产品级复杂度怎么拆 |
| [13 用 Kotlin 复刻](./13-kotlin-rebuild.md) | 从零到一的最小实现 | 一份可落地的 Android 路线图 |
| [14 踩坑清单](./14-pitfalls-checklist.md) | 20 个真实坑 + 自检表 | 上线前对照一遍 |

---

## 怎么读

**别按顺序死磕。** 建议：

- 只想快速理解架构：`01 → 03 → 05 → 08`，四章约 40 分钟。
- 准备自己开工：`01 → 02 → 03 → 05 → 06 → 13`，然后边写边回来查 `07 / 08 / 09`。
- 已经在写，卡住了：直接跳 [14 踩坑清单](./14-pitfalls-checklist.md)，按现象检索。

**每章的阅读顺序是固定的**：

```
问题 → 本项目的解法（带代码/文件路径） → 为什么这样做 → Android 视角对照 → 动手练习
```

标了 `练习` 的小节建议真的做一次，成本都很低（改一行、断一个点、跑一次测试）。

---

## 术语表

先统一说法，后面不再重复解释。

| 术语 | 含义 | 在本项目里的位置 |
| --- | --- | --- |
| **Agent** | 用户可编辑的配置：指令、模型、审批偏好、MCP 绑定 | 表 `agent`，`src/shared/data/types/agent.ts` |
| **Session** | 一段长期对话，消息构成一棵树 | 表 `agent_session` |
| **Turn** | 一次输入 + 它引发的所有回答；并发控制的最小单位 | `turnId` 列，无独立表 |
| **Message** | 消息树上的一个节点，有 `parentId` | 表 `agent_session_message` |
| **Part** | 消息内部的有序片段：text / reasoning / tool / file … | 表 `agent_session_message_part` |
| **Tool / ToolRef** | 可执行能力及其稳定身份 | `RuntimeTool`，`RuntimeToolRef` |
| **Approval** | 对某一次具体工具调用的用户决定 | `AgentApprovalView` |
| **Runtime** | 只负责"模型 → 工具 → 结果"循环的引擎 | Pi，`src/backend/ai/agent/runtime/pi/` |
| **Host** | 应用侧编排器：准入、工具快照、投影、持久化、恢复 | `MobileAgentHost` → `DurableAgentHost` |
| **Protocol** | Host 暴露给 UI 的 JSON-safe 契约 | `docs/references/agent/agent-protocol.md` |
| **Lane** | 一个 Session 的一份执行工作副本（分支/并答用） | `RuntimeLane { sessionId, slot }` |

一句话记住分工：

> **Runtime 只会推理和调工具；Host 决定"谁能做什么、做完怎么记账"；UI 只读快照和事件。**

---

## 前置知识

不需要读过 React Native，但需要能读 TypeScript。以下概念建议先有印象，第 02 章会逐一对照：

- 函数式组件的"状态即快照"思路（等同于 Compose 的 recomposition）
- `Promise` / `async iterable`（等同于 Kotlin 的 `Flow` / 协程）
- 关系型数据库与事务（等同于 Room）
- JSON Schema（等同于给接口写校验）

如果只想看结论，每章末尾都有 `小结`，可以直接读。

---

## 一个提醒

这个仓库的文档里有一个反复出现的词：**fail closed**（失败时关闭）。

工具不确定能不能跑，就不给模型；权限不确定，就不执行；审批状态不明，就当拒绝。
整套系统里几乎所有模糊地带都选择了"更保守"的那一侧。这不是洁癖，是因为 Agent 会**自主**
调用工具，一次错误授权的代价远大于一次功能缺失。

这个取向会贯穿全部章节，读到后面你会发现它既是安全策略，也是架构策略。
