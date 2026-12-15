# 06 审批与权限：让副作用可控

> 目标：分清"可用""可批准""已批准"三件事，并能设计一套不会漏的授权链。
> 这一章决定你的产品会不会出安全事故。

---

## 6.1 三道闸门

模型要调一个工具，必须连续通过三道独立的门：

```
闸门 1：可用性     这个能力此刻存在吗？
        ├─ 平台支持（Android / iOS）
        ├─ 模型能力（支持 tool calling？支持图片输入？）
        ├─ OS 权限（可用或可申请）
        └─ 应用配置（配了画图模型？配了搜索服务？）
              │
闸门 2：策略       要不要问用户？
        ├─ 工具默认 approval（auto / ask / deny）
        └─ Agent 的审批偏好（default / auto）
              │
闸门 3：执行前复核  现在还能跑吗？
        ├─ 资源还在？权限没被撤？server 没换？
        └─ 参数是否触发临时升级（requiresApproval）
              │
            ┌─┴─┐
          执行  拒绝
```

三者的关键区别：

| 问题 | 答错的后果 | 谁能改 |
| --- | --- | --- |
| 能不能用 | 模型看到一个永远失败的工具，疯狂重试 | 系统状态（权限/配置） |
| 要不要问 | 静默执行了危险操作 | 用户（审批偏好） |
| 现在能不能跑 | 用户批准的是 A，实际执行了 B | 运行时状态（文件/连接） |

项目在文档里有一句总结，值得抄进你的设计文档：

> Tool configuration, OS permission, and execution approval are separate gates.
> A configured tool is not automatically approved.

---

## 6.2 闸门一：可用性来自一张表

所有内置工具的能力声明集中在 `src/shared/data/types/builtInTool.ts`，一条描述符长这样：

```ts
export type BuiltInToolDescriptor = {
  capabilityId: BuiltInToolCapabilityId;
  defaultApproval: AgentToolApproval;       // 'auto' | 'ask' | 'deny'
  autoApprovalEligible: boolean;            // 全局 auto 模式能不能提权
  permissionScopes: readonly DevicePermissionScope[];
  permissionMatch?: 'any';                  // 多权限时"任一即可"
  platforms: readonly ('android' | 'ios')[] | null;
  requiresPaintingModel: boolean;
  requiresWebSearchCapability?: WebSearchCapability;
  effect?: 'read';
};
```

实际条目（节选）：

```ts
describe('calendar_list_events', 'auto', { permissionScopes: ['calendar.read'], effect: 'read' }),
describe('calendar_create_event', 'ask', { permissionScopes: ['calendar.write'] }),
describe('reminder_list_items', 'auto', { permissionScopes: ['reminders.read'], platforms: ['ios'], effect: 'read' }),
describe('location_get_current', 'auto', { permissionScopes: ['location.read'], effect: 'read' }),
describe('http_request', 'ask'),
describe(GENERATE_IMAGE_TOOL_NAME, 'ask', { autoApprovalEligible: false, requiresPaintingModel: true }),
describe('health_get_summary', 'ask', {
  autoApprovalEligible: false,
  permissionScopes: HEALTH_SUMMARY_METRICS.map(healthPermissionScope),
  permissionMatch: 'any',
  platforms: ['ios'],
}),
```

从中能读出三条规则，几乎是所有 Agent 产品的共识：

**规则一：读 `auto`，写 `ask`。**

文件头注释说得很直白：

> Reads default to `auto` and mutations to `ask`: a wrong list query wastes a turn, a wrong delete
> loses the user's data.

**规则二：花钱/敏感数据的操作，即使 `ask` 也不许被"全局自动"提权。**

`autoApprovalEligible: false` 的语义是：

> False keeps the Agent's global `auto` approval mode from promoting this tool's `ask`
> (cost-bearing or permission-gated calls).

`generate_image` 花的是用户的额度；健康数据是隐私。这两类操作，用户开"自动批准"并不代表
他同意"随便花"或"随便读病历"。

**规则三：OS 权限能申请 = 工具还在；不能申请 = 工具消失。**

> An OS permission scope that can still be requested keeps a device tool available as `ask`;
> … Permanently denied, unavailable, or unreadable permission states remove dependent tools for the turn.

注意"unreadable"（读不出来）也算删除。因为**不确定就关闭**。

> Android 对照：这就是 `ContextCompat.checkSelfPermission` + `shouldShowRequestPermissionRationale`
> 的组合判断。很多人只判前者，结果在"拒绝且不再询问"时反复弹窗无响应。

---

## 6.3 闸门二：策略组合只有两行代码

策略逻辑被刻意收拢到 `src/shared/utils/agentToolApproval.ts` 的两个纯函数里：

```ts
export function clampMcpToolApproval(approval: AgentToolApproval): McpInteractiveApproval {
  return approval === 'deny' ? 'deny' : 'ask';
}

export function applyToolApprovalMode(
  approval: AgentToolApproval,
  mode: AgentToolApprovalMode,
  autoApprovalEligible = true,
): AgentToolApproval {
  return mode === 'auto' && approval === 'ask' && autoApprovalEligible ? 'auto' : approval;
}
```

组合顺序写死在注释里：

```
persisted row → clampMcpToolApproval → applyToolApprovalMode → snapshot
```

翻译成规则：

1. **第三方 MCP 工具永远不是 `auto`**。哪怕数据库里存着历史遗留的 `auto`，读出来也被夹成 `ask`。
   这是"外部代码不可信任"的硬底线。
2. **`deny` 永远不会被提权**。用户/策略说不行，就是不行。
3. **只有 `ask` 且 `autoApprovalEligible` 才可能变 `auto`**。
4. 两个函数都是幂等的——重复应用不会改变结果。

为什么强调幂等？因为这些函数会在多个层被调用（读表时、构建快照时、执行前）。如果第二次调用
结果不同，就会出现"UI 显示要审批，实际静默执行"的错位。

---

## 6.4 用不变量测试锁住策略

项目为审批策略写了**穷举状态空间**的测试（`agentToolApproval.invariants.test.ts`），
并在 `docs/references/agent/statecharts.md` 里列出了四条：

| ID | 不变量 | 被禁止的状态 |
| --- | --- | --- |
| `A1` | 显式 `deny` 在任何模式下都不会被提升 | 自动模式覆盖显式拒绝 |
| `A2` | 第三方 MCP 永不为 `auto` | 未授权的 MCP 绕过审批 |
| `A3` | `autoApprovalEligible: false` 时 `ask` 不被提升 | 静默批准花钱/敏感操作 |
| `A4` | 重复应用结果不变 | 多次投影改变结果 |

这个测试的写法很值得学：不去枚举"输入组合"，而是枚举**所有可能的 (approval, mode, eligible)
三元组**，断言不变式。成本很低（3×2×2 = 12 种），收益极高。

> 你自己的项目里至少该有一条：**"任何涉及删除/支付/上传的工具，其最终 approval 不为 auto"**。

---

## 6.5 闸门三：执行前复核

即使前两道门都过了，执行前还要再查一次。原因写在文档里：

> Permission and resource checks that can change outside Cherry are repeated inside `execute()`
> immediately before the side effect. A missing tool, revoked permission, deleted file, or
> disconnected server fails closed.

真实场景：

- 用户批准了"读取这个文件"，但审批弹窗期间文件被别的页面删了；
- 用户批准了"调用这个 MCP 工具"，但审批期间 server 的 endpoint 被改了；
- 用户批准了"发短信"，但系统权限在这期间被撤销了。

项目的处理是**把批准和执行绑定在一个指纹上**。MCP 的描述符里有两个字段专门干这个：

```ts
endpointUrl: string | null;   // 这个工具是从哪个端点发现的
generation: number;           // 目录的版本号
```

注释说得很清楚：

> Execution is pinned to it: editing the server row must fail the frozen tool as unavailable, never
> silently retarget the approved call to a new remote authority.

**用户批准的是"发到 A 服务器的请求"，不是"发到某个叫这个名字的服务器"。** 端点变了，批准就失效。

> 这是一个非常容易被忽略的攻击面：如果你的 MCP 配置允许在审批后修改 baseUrl，攻击者可以让你
> 批准一个无害工具，然后把它指向恶意服务器。

---

## 6.6 UI 状态机

审批在 UI 上的生命周期是四态：

```
pending ──approved──► (gone)
   │
   ├──denied──► (gone)
   └──cancelled──► (gone)   ← turn 结束/被中断时自动收回
```

三条必须遵守的规则（对应协议不变量）：

1. **同一个 approval id 重复到达要 upsert**，不能出现两张卡片；
2. **`approval.resolved` 只移除它自己的 id**，不能顺手清掉兄弟审批；
3. **turn 进入终态时，清空所有 pending**，并把它们记为 `cancelled`（不是 `denied`）。

第 3 条的区别很重要：

- `denied` = 用户说"不"；
- `cancelled` = 这个请求作废了（用户点了停止、或进程被杀）。

如果混用，统计会失真，而且用户会疑惑"我没拒绝啊"。

---

## 6.7 fail closed 的四种具体表现

把"不确定就关闭"落到代码里，是这样四件事：

| 场景 | 错误做法 | 本项目做法 |
| --- | --- | --- |
| 模型不支持工具 | 给了工具，让模型自己试 | `canUseTools = false`，整轮不给工具 |
| 工具不在快照里 | 按名字动态查找执行 | 直接返回 unavailable，绝不动态查找 |
| MCP server 断开 | 缓存里还有定义，照发 | 执行时找不到连接 → 失败 |
| 审批状态读不出来 | 默认放行 | 当作拒绝 |

第三条特别有意思。项目里 MCP 工具定义是**缓存**的（为了首字延迟），但**执行**必须走真实连接：

> Because the frozen tool is pinned to the catalog rather than to a live connection, it may execute
> over a reconnected client for the same configuration; execution still rereads the stored server row,
> and a tool absent from the live listing fails closed.

**缓存用于"告诉模型有什么"，不用于"决定能不能跑"。** 这条分离很值得记住。

---

## 6.8 Android 视角

| 这里 | Android 对应 | 建议 |
| --- | --- | --- |
| `permissionScopes` | `AndroidManifest` 声明的权限 | 别用"声明了就可用"当判断 |
| 可申请 / 不可申请 | `shouldShowRequestPermissionRationale` | 区分"能问"和"问了也白问" |
| `approval: 'ask'` | 每次使用前的确认弹窗 | 不要用"记住选择"代替 |
| `autoApprovalEligible: false` | 支付/健康类需要二次确认 | 别被"全局自动"覆盖 |
| 执行前复核 | 用 `ContentResolver` 前再查一次 | URI 可能已失效 |
| `effect: 'read'` | 只读标注 | 并答/批量场景用来限流 |

一个 Android 特有的坑：**权限可能在后台被撤销**（用户去设置里改了）。如果你的 Agent 有一个
长时间运行的 turn，中途权限被撤，工具执行会抛 `SecurityException`。这时应该映射成
`scope: 'tool'`（本轮停用该工具），而不是 `scope: 'call'`（否则模型会反复重试）。

---

## 6.9 设计你自己的审批策略：一个清单

1. 列出所有工具，标注 `read` / `write` / `cost` / `sensitive`。
2. 给每一类定默认策略：
   - read → `auto`
   - write → `ask`
   - cost（花额度）→ `ask` + 不可自动提权
   - sensitive（健康、位置、通讯录）→ `ask` + 不可自动提权
3. 明确"全局自动"能覆盖什么、不能覆盖什么，写成测试。
4. 给每个外部依赖（MCP、HTTP、文件）设计一个"执行前复核"检查点。
5. 想清楚"用户批准后配置变了"怎么处理——答案是：**让批准失效**。

---

## 练习

1. 打开 `src/shared/utils/agentToolApproval.ts`，把三个函数用 Kotlin 重写一遍（各三行）。
2. 在 `BUILT_IN_TOOL_DESCRIPTORS` 里找出所有 `autoApprovalEligible: false` 的条目，
   归纳它们的共同点。
3. 假设你要加一个 `send_email` 工具，写出它的描述符（approval / eligible / effect / 权限），
   并说明理由。

---

## 小结

- 三道闸门互不替代：可用性、策略、执行前复核。
- 策略只有两行代码，但配了四条不变量测试。
- 第三方能力永远不许 `auto`；`deny` 永不被提权。
- 批准要绑定"指纹"（端点、版本、参数），变了就失效。

下一章：[07 设计一个工具](./07-design-a-tool.md)
