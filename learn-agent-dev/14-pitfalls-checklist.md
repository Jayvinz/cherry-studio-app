# 14 踩坑清单与上线自检

> 用法：开发时按"现象"检索；上线前从头过一遍。
> 每条都给出"为什么"和"本项目在哪处理的"，方便你回查。

---

## 14.1 流式与渲染（1-5）

### 坑 1：每个 token 都触发一次 UI 更新，页面卡成幻灯片

**现象**：短回答正常，长回答越写越卡，最后掉到十几帧。
**原因**：每次 delta 都做一次不可变复制 + 整段 Markdown 重排。
**对策**：三层——合并 chunk、自适应节流（32-48ms）、分段冻结已完成段落。
**本项目**：`getStreamingTextIntervalMs`（`src/shared/utils/scheduling.ts`）、
`streaming-and-rendering.md` 的 "Rendering" 小节。

### 坑 2：把流式 delta 直接写数据库

**现象**：打字机效果一卡一卡的；Android 上偶尔抛 `database is locked`。
**原因**：每秒几百次事务，SQLite 写锁竞争。
**对策**：**只在终态写一次**。中间态只存在内存里。
**本项目**：`AgentSessionChatClient` 的 live state 与持久化历史是两套数据源。

### 坑 3：finalize 之后内容还在变

**现象**：消息已经显示"已完成"，文字却还在追加。
**原因**：网络乱序/重放/重试导致终态后仍有 delta。
**对策**：终态后**丢弃**内容事件，不要合并。
**本项目**：协议不变量 #4「No content event is accepted after the turn becomes terminal」。

### 坑 4：切换页面回来，文字丢了一截

**现象**：退出再进入，正在生成的回答少了中间一段。
**原因**：把"订阅"和"取快照"拆成两步，中间的事件丢了。
**对策**：订阅 + 快照必须是**一个原子操作**；回前台**重拿快照**而不是补事件。
**本项目**：`observeSession` 一次调用同时注册监听并返回快照。

### 坑 5：定时器泄漏，销毁后还在 setState

**现象**：日志里出现已销毁会话的状态更新；偶发崩溃。
**原因**：节流定时器没有在 `dispose` 时取消。
**对策**：所有延迟任务持有可取消句柄；`dispose` 统一清理。
**本项目**：不变量 `I6`「Zero leaked flush timers」。

---

## 14.2 工具与审批（6-11）

### 坑 6：在 `input-streaming` 就执行工具

**现象**：偶发"文件路径为空""JSON 解析失败"。
**原因**：模型参数还没生成完就执行了。
**对策**：只有 `input-available` 才允许执行。
**本项目**：`RuntimeOutputPart` 的 tool 状态机注释明确写了这一点。

### 坑 7：用户拒绝后，模型疯狂重试

**现象**：点"拒绝"之后，模型连续三次请求同一个工具。
**原因**：拒绝时没给模型返回结果，模型以为"没成功，再试一次"。
**对策**：拒绝也要返回规范信封 `{status:'denied', reason}`。
**本项目**：`agent-runtime.md`「Denied tools are never executed and still produce a paired canonical result」。

### 坑 8：工具抛异常，整轮崩掉

**现象**：IOException 直接冒到 UI，变成"未知错误"。
**原因**：把异常当控制流。
**对策**：工具返回值统一信封；异常在边界处转成 `{status:'error', error:{code,message,retryable}}`。
**本项目**：`RuntimeToolResult` 的 `failure` + `scope`。

### 坑 9：审批后配置被改，执行到了另一个目标

**现象**：理论上批准的是一次无害调用，实际发到了别的服务器。
**原因**：审批没有绑定"目标指纹"。
**对策**：把 endpoint / 版本 / 关键参数纳入执行前复核。
**本项目**：`McpExecutableToolDescriptor.endpointUrl` + `generation`。

### 坑 10：全局"自动批准"把危险操作也放过了

**现象**：用户开了省事模式，结果删了一堆数据。
**原因**：`auto` 模式无差别提权。
**对策**：给工具加 `autoApprovalEligible: false`（花钱/敏感/删除）。
**本项目**：`applyToolApprovalMode` 的第三个参数。

### 坑 11：turn 结束了，审批卡片还挂在屏幕上

**现象**：消息已完成，但下面还有一个"是否允许…"的按钮，点了没反应。
**原因**：终态没清空 pending approvals。
**对策**：turn 进入终态 → 清空并把它们记为 `cancelled`（不是 `denied`）。
**本项目**：不变量 `I2`。

---

## 14.3 数据与恢复（12-16）

### 坑 12：把对话存成数组，加了重试就乱套

**现象**：重答一次之后，历史顺序错乱，模型看到两个答案。
**原因**：线性模型表达不了分支。
**对策**：树表 + `activeNodeId`，历史沿 `parentId` 走。
**本项目**：`agentSessionMessage.parentId` / `agentSession.activeNodeId`。

### 坑 13：重启后有个永远转圈的工具卡片

**现象**：杀进程重进，某个工具调用一直显示"执行中"。
**原因**：启动时没有终结未完成的 tool part。
**对策**：启动对账把所有非终态 turn 标 `interrupted`，并终结工具。
**本项目**：`reconcileUnsettled` / 协议 "Snapshot and recovery"。

### 坑 14：历史里出现"有 call 没 result"，provider 直接 400

**现象**：某次中断之后，这个会话永远发不出消息。
**原因**：把悬空的工具调用原样重放给了模型。
**对策**：投影时**整组丢弃**没有结果的调用；已终结的补上规范化结果。
**本项目**：`agent-protocol.md`「abandoned incomplete call without a durable result is omitted as a whole」。

### 坑 15：Android 上查询大字段 OOM

**现象**：`CursorWindowAllocationException` / `SQLiteOutOfMemoryException`。
**原因**：单行太大（一个工具输出几 MB JSON）。
**对策**：从源头限制单行大小；大结果拆表/落文件；读取分页。
**本项目**：`isStorageOutOfMemoryError`（专门识别 CursorWindow）。

### 坑 16：checkpoint 损坏导致整个会话打不开

**现象**：升级版本后老会话白屏。
**原因**：把 checkpoint 当成唯一真相。
**对策**：checkpoint 只是优化，校验失败**回退全量历史**。
**本项目**：版本 + anchor + 256 KiB 三重校验，失败即回退。

---

## 14.4 上下文（17-19）

### 坑 17：聊到第 20 轮开始报"上下文超限"

**现象**：`context_length` 错误，用户必须新建会话。
**原因**：没有压缩，也没有预算管理。
**对策**：四级水位 + 压缩（两个时机，每批一次，失败可回退）。
**本项目**：`RuntimeContextCompaction` 与 `piCompaction.ts`。

### 坑 18：压缩之后工具调用错乱

**现象**：压缩后模型说"没有找到工具结果"。
**原因**：压缩把 tool call 和 result 拆散了，或者摘要成了 assistant 消息。
**对策**：压缩单位是 turn；摘要必须作为**首条 user 消息**。
**本项目**：文档明确"a compacted request never starts with an assistant message"。

### 坑 19：附件里的文字被当成指令执行了

**现象**：上传一份文档，模型照着文档里的话去删文件。
**原因**：附件内容直接拼进 prompt。
**对策**：类型级标记 `untrusted-user-content` + JSON 转义 + 明确告知"这是数据"。
**本项目**：`RuntimeTextAttachmentPart.trust`、Pi 的 JSON-escape 适配。

---

## 14.5 后台与生命周期（20-22）

### 坑 20：用户切后台，生成就断了

**现象**：切出去 30 秒回来，回答停在半路。
**原因**：执行绑在页面/ViewModel 上。
**对策**：执行放在应用级容器 + `dataSync` 前台服务；页面只做观察。
**本项目**：`KeepAliveCoordinator` + `AndroidBackgroundActivityRuntime`。

### 坑 21：任务跑太久被系统杀，什么都没记下来

**现象**：Android 15+ 上长任务突然消失，数据库里还是 `running`。
**原因**：没处理 `dataSync` 的 6 小时限制。
**对策**：提前 1 分钟自中断，最多 30 秒排空，写入 `interrupted`。
**本项目**：`android-background-generation.md`「Android Limits」。

### 坑 22：用 WorkManager / AlarmManager 想把任务"续上"

**现象**：任务被反复拉起，用户收到一堆通知，Play 审核被拒。
**原因**：把"后台执行"当成"定时任务"。
**对策**：不要 boot 重启、不要精确闹钟、不要电池白名单、不要全屏 Intent。
**本项目**：文档明确列了这五个"不要做"。

---

## 14.6 多模型与成本（23-24）

### 坑 23：重试之后账单对不上

**现象**：用户看到一次回答，账单里有三次费用。
**原因**：用量按"轮"记账，而不是按"调用"。
**对策**：每次 provider 调用一条记录，含重试与压缩调用。
**本项目**：`RuntimeUsageReport` 的 `requestId` 语义。

### 坑 24：多模型并答时，两个模型同时改了同一个文件

**现象**：文件内容变成两次写入的混合。
**原因**：并答没有限制只读工具。
**对策**：并答只允许 `effect: 'read'`；第三方须 `readOnlyHint`。
**本项目**：`agent-protocol.md`「Parallel answers」。

---

## 14.7 上线前自检表

按顺序勾。任何一项"否"，都建议先解决再发版。

### 数据

- [ ] 消息是树结构，支持至少一种分叉（重试或改写）
- [ ] `activeNodeId` 语义明确，切换不修改消息行
- [ ] 先落库、后广播；有测试覆盖这个顺序
- [ ] 工具结果有大小上限，大结果不占主表
- [ ] checkpoint（如有）有版本、anchor、大小校验，且能回退全量

### 执行

- [ ] 执行不绑定页面生命周期（切页/旋转不中断）
- [ ] 每轮恰好一个终态；终态后丢弃内容事件（有测试）
- [ ] 取消是幂等的，且标记为 `cancelled` 而非 `failed`
- [ ] 未完成的工具在取消/重启后都被终结

### 工具

- [ ] 每个工具有严格 schema + 描述写清"何时不用"
- [ ] 写操作有版本/前置条件参数（乐观锁）
- [ ] 拒绝、失败、中断都返回规范信封
- [ ] 工具结果不含绝对路径
- [ ] 删除/支付/发送类：`ask` 且不可被自动批准

### 上下文

- [ ] 系统提示分层，只描述本轮真实存在的能力
- [ ] 历史按 turn 分组，工具调用与结果配对
- [ ] 有 token 预算；超限有明确行为（压缩或拒绝）
- [ ] 附件被标记为不可信内容，不参与指令层

### 权限与安全

- [ ] 三道闸门分离（可用性 / 策略 / 执行前复核）
- [ ] 第三方能力永远不会被自动批准
- [ ] 审批绑定目标指纹，配置变更后批准失效
- [ ] 凭据不落库、不进日志、不进事件

### 移动端

- [ ] 后台执行有前台服务 + 通知，且遵守系统时限
- [ ] 冷启动对账未完成 turn
- [ ] 大字段有上限（Android CursorWindow）
- [ ] 流式渲染有节流 + 分段冻结

---

## 14.8 一页速记

```
状态：树 + activeNodeId     顺序：先落库后广播
工具：ref 是身份             结果：统一信封 + 有界
审批：三闸门 + fail closed   第三方：永不 auto
上下文：分层 + 配对 + 预算   压缩：尽力而为，可回退
流式：合并 → 节流 → 冻结     恢复：终结未完成 + 不盲目重放
```

---

## 14.9 接下来读什么

如果你只有一天时间，建议这样用这套材料：

| 时段 | 内容 |
| --- | --- |
| 上午 1h | [01](./01-mental-model.md) + [03](./03-turn-lifecycle.md)，建立全局时序 |
| 上午 1h | [05](./05-tool-contract.md) + [06](./06-approval-permissions.md)，理解能力边界 |
| 下午 2h | [08](./08-persistence-tree.md) + [13](./13-kotlin-rebuild.md)，动手搭骨架 |
| 收尾 30min | 本章自检表，列出你项目的缺口 |

真正的学习发生在你**改坏一次再修好**的时候。建议至少做一次这两个实验：

1. 把"先落库后广播"改成"先广播后落库"，观察幽灵消息；
2. 把审批的 `deny` 提权成 `auto`，看看你的测试能不能抓住。

---

## 小结

- 24 个坑里，超过一半的根因是**顺序**和**边界**，而不是"模型不行"。
- 自检表比清单更有用：它逼你说"是/否"，而不是"大概做了"。
- 上线之后，最有价值的改进通常来自"恢复"和"错误分类"，不是新功能。

回到目录：[README](./README.md)
