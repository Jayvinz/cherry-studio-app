# 07 设计一个工具：从"能用"到"可靠"

> 目标：拿到一个需求，能独立设计出模型不会用错、出事兜得住、结果不撑爆上下文的工具。

---

## 7.1 工具是一条"人机接口"

先接受一个视角转换：

> **工具描述是给模型看的 UI 文案；参数 schema 是给模型的输入框；返回结果是一屏信息。**

写得好不好，直接决定模型会不会用、用错多少次。项目里 `ask_user_question` 的描述
就是一份产品需求文档：

```text
Ask 1–8 concise, related questions in the user’s language for consequential missing decisions.
Use unique stable ids and at most 4 short options per question.
Use single for one choice, multiple for several. …
Never combine controls with textChanges. …
Batch related questions in one call, never parallel calls, and wait before dependent work.
Do not ask for known information, routine choices or tool approval.
Skipping is not consent: continue only without that decision or explain the block.
```

注意最后一句：**"跳过不等于同意"**。这是在用文字堵住一个逻辑漏洞——否则模型会把"用户跳过了
确认"当成"用户默许了"。

这类"用描述约束模型行为"的技巧，是 Agent 工程里非常实用的一环。

---

## 7.2 设计清单

一个生产级工具要回答下面 12 个问题。建议直接做成模板。

### 命名

- 动词开头、语义单一：`read_file` / `write_file` / `edit_file`，不要 `file_ops`。
- 名字里带对象：`calendar_create_event` 比 `create_event` 好（避免和别的域撞）。
- 稳定：名字是模型侧函数名的一部分，改名会让历史失效。

### 描述

写清四件事：

1. **什么时候用**（触发条件）；
2. **什么时候不要用**（排除条件，最重要）；
3. **参数的含义与限制**（数量、格式、上限）；
4. **失败后怎么办**（重试？换工具？问用户？）。

反例："读取文件。" —— 模型不知道读哪个、能不能读目录、读不到怎么办。
正例：见 `writeFileTool` 的字段级 `.describe()`：

```ts
filename: z.string().trim().min(1).max(4096).describe(
  'Filename, or relative path within the selected workspace, including its extension, e.g. Reports/report.md.',
),
```

### Schema

- **严格模式**：项目用 `z.strictObject`，多一个字段就报错。宽松 schema 会让模型塞无意义字段，
  也会让你的执行逻辑充满 `if (input.foo)`。
- **有界**：字符串给 `max`，数组给 `maxItems`，数字给范围。模型会真的生成 10 万字的参数。
- **必填 vs 可选**：能推断的给默认值，不能推断的必须必填。别让"缺省"承担业务语义。
- **不要用自由文本表达枚举**：`mode: z.enum(['create','overwrite','append'])`。

### 幂等与并发

这是最容易出事的一块。`write_file` 的解法是**乐观锁**：

```ts
base_file_entry_id: z.string().optional().describe(
  'For an existing workspace path, the version id returned by the last read. Omit only when creating a new path.',
),
base_revision: z.int().nonnegative().optional().describe(
  'For an existing path, the revision returned by read_file. This also detects changes to a draft within a turn.',
),
```

模型必须带上"我基于哪个版本改的"。如果文件在这期间被别人改了，写入失败，而不是静默覆盖。

> 这是把"并发控制"从"应用内部的锁"变成"契约里的字段"。
> 你的工具如果会改用户数据，几乎一定要有这种版本参数。

### 副作用分级

- `effect: 'read'` —— 不改外部世界。用于并答、批量、自动批准。
- 无标注 —— 视为 write。
- 危险操作（删除、支付、发送）—— `approval: 'ask'` + `autoApprovalEligible: false`。

### 输出大小

模型上下文很贵，而且有上限。两条硬约束：

1. **结果有上限**。项目里 MCP 单次调用结果上限是 `256 * 1024` 字节（`MCP_TOOL_RESULT_MAX_BYTES`）；
2. **超限要"落盘 + 摘要"**，不能简单截断丢数据。

预览还要更小：`MCP_RESULT_PREVIEW_MAX_BYTES = 8 * 1024`，深度 5、条目 12、单字符串 512 字节。
这些数字不是随便定的，是为了防止"一个返回 5MB JSON 的工具把整轮上下文吃掉"。

### 返回形态

- **返回值**：结构化、可解析、给模型看；
- **产物**：`artifacts`，指向受管文件（`fileEntryId`），给应用用；
- **绝不放绝对路径**。协议里写死了：

> Absolute paths and inline image bytes never enter canonical tool results.

原因：路径一旦进入历史，就变成了"可被后续工具使用的授权"。而授权应该来自账本，不是来自文本。

---

## 7.3 三个正例拆解

### 正例一：`write_file` —— 有界、版本化、无路径

```ts
export const WRITE_FILE_MAX_CONTENT_BYTES = 1_048_576;
```

注释解释了为什么是 1MiB：

> Far above any model's output budget: a larger body is a malfunction.

也就是说，这个上限不是"业务限制"，而是**异常检测**。超过 1MiB 的写入基本可以判定为模型抽风，
直接拒绝比默默写进磁盘安全。

另一个细节是媒体类型映射表，只列"有意义的扩展名"：

```ts
/**
 * Only extensions whose media type earns something (preview, library filter).
 * Anything absent falls back to `text/plain`, which is also why source-code
 * extensions are left out: `ts` maps to `video/mp2t` in the IANA registry.
 */
```

连 `ts` → `video/mp2t` 这种坑都处理了。这就是"生产级"和"demo 级"的差距。

### 正例二：`run_js` —— 沙箱 + 预算

模型能写代码是强大能力，也是最大风险。项目的做法是**自建沙箱**，而不是 `eval`：

- Android 侧通过 JNI 跑 QuickJS（`modules/js-sandbox/`）；
- 每次调用创建全新 runtime，跑完销毁；
- 三重预算：时间（中断器，不可捕获）、内存（自定义分配器）、栈深（7 MiB 处抛 `RangeError`）；
- 不给 `std` / `os` 模块，全局只有 ECMAScript 内建 + `atob/btoa/queueMicrotask/performance/console`。

一个很聪明的细节：

> `timeoutMs` 0 means no deadline, so a cancel that arrives before its run registers is held for it
> rather than lost.

即"取消早于启动"这种竞态也被处理了：取消信号会被暂存，等 run 注册后立刻触发。

> Android 视角：这就是为什么不能直接用 `WebView.evaluateJavascript` 或 Rhino 当沙箱——
> 你没法可靠地中断一个死循环。QuickJS 的中断器是**执行字节码时轮询**的，能真正停下来。

### 正例三：`ask_user_question` —— 停车与恢复

它的 `execute` 有两分支：

```ts
if (call.answer !== undefined) {
  answer = AgentUserAnswersSchema.parse(call.answer);   // 恢复路径
  validateUserAnswers(question, answer);
} else {
  answer = await ask(question, call);                    // 正常路径：挂起等用户
}
```

"挂起等用户"在移动端是个危险操作：用户可能切走、可能杀进程。所以这个等待必须是**可持久化的**：

> `ask_user_question` parks durably on Pi's native task signal (`ToolPark` / `UserQuestionAnswerSignal`)
> across process restarts until answered or cancelled.

对比一下：如果你的实现是 `await someCompletableDeferred()` 放在内存里，进程一死，这个工具就永远
悬着，会话再也继续不了。

---

## 7.4 反例：五个常见错误

| 错误 | 现象 | 修法 |
| --- | --- | --- |
| 描述太泛（"处理文件"） | 模型乱调，参数瞎编 | 写"何时用/何时不用/限制" |
| schema 宽松（`z.object` 无 strict） | 模型塞 `comment`、`note` 等字段 | `strictObject` + 明确描述 |
| 返回整个文件内容 | 一轮就爆上下文 | 返回摘要 + `fileEntryId`，让模型按需 `read_file` |
| 失败抛异常 | 整轮崩，模型看不到原因 | 返回 `{status:'error', error:{code,message,retryable}}` |
| 删除类操作 `auto` | 用户数据没了 | `ask` + `autoApprovalEligible:false` |

还有第六个，比较隐蔽：**把"用户拒绝"实现成"不返回结果"**。
前面说过，这会让模型反复重试同一个被拒的操作，浪费额度还惹人烦。

---

## 7.5 实战：设计 `delete_note`

假设你有一个笔记 App，要让 Agent 能删笔记。按清单走一遍。

**1. 命名**：`delete_note`（不是 `remove`、不是 `notes_delete`）。

**2. 描述**（给模型看）：

```text
Delete one note permanently. Requires the note id from list_notes or search_notes.
Do not guess ids. If the user refers to a note by title and multiple notes match,
ask which one before deleting. Deletion cannot be undone; there is no trash.
```

**3. Schema**：

```ts
z.strictObject({
  note_id: z.string().uuid().describe('Exact note id returned by list_notes.'),
  expected_title: z.string().max(200).describe(
    'The title the user saw. The call fails if it no longer matches, so a stale id cannot delete a renamed note.',
  ),
})
```

`expected_title` 就是乐观锁的"人类可读版本"：它既防止误删，又让审批弹窗有内容可显示。

**4. 策略**：

```ts
approval: 'ask',
autoApprovalEligible: false,   // 删除不可被全局自动覆盖
effect: undefined,             // 明确是 write
failureGroup: 'notes:write',   // 写失败时同组工具一起停
```

**5. 结果**：

```json
{ "value": { "status": "deleted", "note_id": "…", "title": "…" }, "artifacts": [] }
```

失败：

```json
{ "value": { "status": "error", "error": { "code": "note_not_found", "message": "…", "retryable": false } }, "artifacts": [] }
```

注意 `retryable: false`：笔记不存在，重试没有意义，模型应该改用 `list_notes`。

**6. 审批展示**：用 `approvalInput` 只暴露关键信息。

```ts
approvalInput: (input) => ({ title: input.expected_title, id: input.note_id })
```

**7. 幂等**：重复删除同一条 → 第二次返回 `note_not_found`（非 retryable），而不是报"系统错误"。
因为对模型来说，"已经没了"和"从来没有"是同一个事实。

---

## 7.6 工具的可测试性

工具的测试应该是**纯函数级**的，不需要真模型：

| 测什么 | 怎么测 |
| --- | --- |
| schema 拒绝非法输入 | 直接喂坏 JSON，断言抛错 |
| 审批策略 | 枚举 (approval, mode, eligible) 三元组（第 06 章） |
| 错误映射 | mock 底层抛 `SecurityException` → 断言 `scope: 'tool'` |
| 输出大小 | 喂 10MB 数据 → 断言返回摘要 + 文件 id |
| 幂等 | 同参数调用两次，断言第二次是"已存在"而非"冲突" |

项目里每个工具旁边几乎都有 `__tests__`，这不是巧合——工具是**副作用入口**，
它的行为必须能被穷举验证。

---

## 练习

1. 读 `src/backend/ai/agent/tools/writeFileTool.ts` 的完整 `execute`，找出它在哪一步做"执行前复核"。
2. 给 `write_file` 加一个 `max_bytes` 参数让用户自己限制大小，这合理吗？说明理由。
   （提示：约束应该由谁承担？）
3. 设计 `send_message_to_contact`（发消息给联系人）。写出 schema、策略、审批展示、
   三种失败场景的返回。
4. 找一个你 App 里现有的"写操作"接口，按 7.2 的 12 个问题过一遍，列出缺哪几项。

---

## 小结

- 工具描述 = 给模型的产品文案，必须写"何时不用"。
- schema 要严格、有界；写操作要带版本参数做乐观锁。
- 返回值给模型，产物给应用，路径绝不外泄。
- 沙箱、超时、结果上限是"必须"，不是"优化"。
- 删除/支付/发送：`ask` 且不可自动提权。

下一章：[08 持久化：消息树与会话恢复](./08-persistence-tree.md)
