# 02. Plan · `processTask` 提取与等价合并

## Design and change scope

### 目标与范围

- 需求来源：`01-clarify.md`（用户决定：精简 `processTask`；允许合并重复逻辑；现有单测与类型检查）。
- 唯一改动文件：`MemoryCore/src/services/pipeline-worker.ts`（`PipelineWorker` 类内部）。
- 目标函数：`private async processTask(task: TaskPayload, resumed?: { lockKey: string; lockAcquired: true; permitAcquired: true }): Promise<void>`，`:414`–`:724`，共 311 行。
- 风险等级：Medium（核心流水线状态逻辑，跨方法闭包状态；但无公开 API / 数据 / 协议变更）。
- 不改：导出符号、类构造与公开方法、`TaskPayload` / `IStateBackend` / 类型定义、配置项、指标键与计数、日志文案、生成代码、其它组件、依赖、测试用例。

### 现状分段（源码核实）

| 行区间 | 职责 |
|---|---|
| 414–420 | 签名、`claimedTask`、`lockKey`（`resumed?.lockKey ?? getLockKey`）、`retryCount` |
| 422–438 | `permitPool.acquire()` 与幂等 `releasePermitOnce` 闭包 |
| 440–450 | shutdown 竞态早退：释放已获锁、`refreshTaskClaim(..., pendingStaleMs)`、归还 permit |
| 452–465 | 非 resumed 路径的 PEL owner 校验（`refreshTaskClaim`），失主时 `noteOwnershipLost` |
| 467–563 | `lockKey === null` 的 lock-free 完整分支：心跳定时器、执行、ACK、重试/死信、finally 清理与延迟入队 |
| 565–575 | 抢分布式锁，失败则 `lockConflicts++` + `parkTask` + 归还 permit |
| 576–584 | `activeLocks` / `runningTasks` 登记、`lockLost` 状态、`AbortController` |
| 586–630 | `renewTimer` 续约定时器（续约失败 / claim 刷新失败 / 异常 → `lockLost` + abort） |
| 632–673 | try 主体：`executeTask` → `lockLost` 复检 → `refreshTaskClaim` → `cascadeSchedule` → `ackTaskIfOwned` → `tasksCompleted++` |
| 673–701 | catch：锁丢失不重试；否则 `tasksFailed++`，指数退避 retry 或 `moveToDeadLetter` |
| 702–723 | finally：停续约、清 `activeLocks` / `runningTasks`、释放锁、归还 permit、延迟入队 |

### 提取设计

主函数只保留编排（目标 ≤ 60 行），新增同类私有方法：

1. `private createPermitReleaser(permitPool): () => void` — 替换 `releasePermitOnce` 闭包，保持幂等与 `logger.warn` 文案/捕获行为。
2. `private async exitOnDestroyed(...)` — 封装 440–450 的 shutdown 早退（含 `resumed?.lockAcquired` 分支与 `pendingStaleMs` 刷新）。
3. `private async ensureClaimBeforeExecution(...): Promise<boolean>` — 封装 452–465 的 owner 校验与 `noteOwnershipLost`。
4. `private async processLockFreeTask(...)` — 整体承接 469–563 的 lock-free 分支；内部再拆：
   - `private startClaimHeartbeat(...)`: 返回 `{ timer, stop, isClaimLost }`（含 `AbortController`、`heartbeatPromise`、`claimLost`、metrics 与 abort 逻辑）；
   - `private async handleFailure(...)`: 合并 lock-free 与 locked 两条路径的重试/死信逻辑（见"等价合并"）。
5. `private startLockRenewal(...)` — 返回 `{ renewTimer, isLockLost }`，把 586–630 的定时器逻辑隔离，`lockLost` 通过共享状态对象暴露；`AbortController` 由调用方传入。
6. `private async executeLockedTask(...)` — 承接 632–701 的 try/catch 主体（含 `cascadeSchedule` / `ackTaskIfOwned` / `lockLost` 复检 / 重试 / 死信）。
7. `private async cleanupAfterTask(...)` — 合并 finally 收尾：停 timer、清 `activeLocks` / `runningTasks`、释放锁、`releasePermitOnce()`、`enqueueDeferredTasks(task)`。
8. `private async enqueueDeferredTasks(task): Promise<void>` — 提取 `_deferredEnqueue` 循环（549–560 与 710–722 两处完全重复）。

### 允许合并的重复逻辑（等价依据）

| 合并点 | 原重复位置 | 等价依据 |
|---|---|---|
| 延迟入队循环 | 549–560（lock-free finally）、710–722（locked finally） | 逐行相同：读 `_deferredEnqueue`、逐个 `enqueueTask`、debug/warn 日志；均在 permit 释放之后执行，且 `_deferredEnqueue` 在失主分支被置 `undefined` 的时机不变 |
| permit 幂等释放 | 429–438 闭包 | 改为工厂方法返回闭包，调用点不变，`permitReleased` 状态仍为每次 `processTask` 调用独立 |
| 失败后处理 | 520–543（lock-free catch）、673–701（locked catch） | 结构相同但守卫不同（前者 `claimLost`、后者 `lockLost`），合并为带 `lostGuard` 参数的方法，保留各自守卫、`sleep(delay)`、`replacePendingTaskIfOwned`、`moveToDeadLetter` 与 metrics/日志差异 |
| 收尾清理 | 544–561、702–723 | 差异仅在 timer 变量与是否释放锁，通过可选参数区分，顺序与异常吞掉策略（`catch { /* best effort */ }`、`try/catch` 包 `enqueueTask`）不变 |

所有合并仅限上述四处；分支条件、计数、日志、abort 时机、`_deferredEnqueue = undefined` 时机、finally 顺序逐条对照源码保持不变。合并后逐条在 `03-implement.md` 记录对照结论。

## Call chains and compatibility

- 调用链：`consumeLoop()` → `processTask(task)`；`retryParkedScope()` → `processTask(task, resumed)`；`processTask` → `executeTask` → `cascadeSchedule` → `ackTaskIfOwned` / `replacePendingTaskIfOwned` / `moveToDeadLetter` → backend（Redis Stream PEL / 锁 / permitPool）。
- 状态机：`pending/PEL` → acquire lock（失败 → parked，原消息不 ACK、不重 XADD）→ 执行 → 级联 → ACK → completed；异常 → retry（原子 replace）或 dead-letter；锁丢失 / claim 丢失 → 不 ACK、不计 completed、清 `_deferredEnqueue`，交由其它 worker 接管。
- fallback / retry：`resumed` 路径跳过 `refreshTaskClaim` 前置校验与 `acquireLock`（已获锁与 permit）；指数退避 `retryBaseDelayMs * 3^retryCount`，上限 `maxRetries`；`destroyed` 时多处早退并归还 permit。
- 多终端退出与副作用时机：`ackTaskIfOwned` 必须在所有副作用（`cascadeSchedule`）成功后；失主时 `_deferredEnqueue` 置空以避免重复入队；`abortController.abort()` 仅在续约失败 / claim 丢失时触发；`lockLost` 复检在 `executeTask` 成功返回后执行；这些时序是等价性核查重点。
- 兼容性：无数据库 schema、无 HTTP/协议、无 SDK 接口、无配置字段、无持久化格式变化；`private` 方法增减不影响外部消费者。
- 回滚：改动集中单文件且未提交前可 `git diff` 逐段还原；实现后若任一验证失败，回退该文件到 HEAD 版本并重新进入 Plan。

## UT design

用户选择"现有单测与类型检查"，不新增测试用例；以现有套件为回归基线并做逐分支人工对照。

- 命令 1：`cd MemoryCore && npm test`（`vitest run`，`vitest.config.ts` include `src/**/*.test.ts` 与 `__tests__/**/*.test.ts`，exclude `**/*.e2e.test.ts`，`testTimeout 120_000`）。
- 命令 2：`cd MemoryCore && npm run build:plugin`（`tsdown`，作为类型与打包校验；仓库无根 `tsconfig.json`，不臆造 `tsc --noEmit -p` 命令）。
- 基线要求：实现前先跑一次上述命令记录基线结果，实现后复跑对比；命令、退出码与关键输出写入 `03-implement.md`。
- 分支对照清单（无新增测试，靠源码逐条核对）：正常完成、锁冲突 parked、`destroyed` 早退、claim 前置失主、lock-free 心跳失主、锁续约失败 / claim 刷新失败、执行中锁丢失、`cascadeSchedule` 前失主、ACK 失主、重试成功、重试 replace 失主、超过 `maxRetries` 进死信、延迟入队成功/失败、`_deferredEnqueue` 清空。
- 覆盖缺口（如实披露）：无 `pipeline-worker` 专项测试文件（Grep 与 Glob 均未发现），并发锁竞争与真实 Redis 行为由 05 IT 阶段配置的 E2E 命令覆盖，不在 Implement 阶段臆造结果。

## IT design (six-step workflow)

- `execution.json` 中 `it.command` = `hermes-agent/.venv/bin/python MemoryCore/__tests__/e2e/test_hermes_standalone_e2e.py`，`it.guide` 为空，`success_criteria` 为 16/16 standalone + 23/23 service E2E 检查通过；`.wally/stages/05-it/standard.md` 的 Requirements 段为空，未约定 `.feature` / `browser_it.json` / `regression.json` 等声明式用例格式，故无需把文字场景转成用例文件。
- `build.command` = `cd MemoryCore && npm install --ignore-scripts && npm pack --dry-run`，`build.guide` 为空；`04-build/standard.md` Requirements 段为空，无测试环境部署/热更的互补要求。
- 用例 IDs：沿用现有 E2E 脚本内用例（不在 Plan 阶段虚构编号）；执行时逐个记录结果与聚合判据，区分断言错误 / 环境错误 / 执行错误，空跑或全跳过不算通过。
- 环境与数据：由现有 E2E 脚本自行准备；本重构不改环境、账号、Mock 与清理约定。
- A/B：重构为等价性变更，不要求性能 A/B；等价性由实现前后同一套命令结果对比承担。
- 若 05 IT 命令因缺少 `hermes-agent/.venv` 或目标环境受阻，按门禁标 `BLOCKED` 并向用户确认，不静默跳过。

## Risks and completion conclusion

- 主要风险：闭包状态（`permitReleased`、`claimLost`、`lockLost`、`heartbeatPromise`、`renewTimer`、`abortController`）跨方法传递时容易改变生命周期与时序；缓解：以显式参数或共享状态对象传入，逐条对照等价性清单。
- 次要风险：`clearInterval` / `unref?.()` / `stopHeartbeat` 的调用次数与顺序、`finally` 中异常吞掉策略、日志字符串细微差异；缓解：提取时保持原语句原顺序，不重写表达式。
- 未验证边界：真实 Redis/Mongo 并发锁竞争、长时间续约行为、E2E 环境可用性；由 05 IT 阶段按配置执行或如实标 BLOCKED。
- 授权边界：仅编辑 `MemoryCore/src/services/pipeline-worker.ts`；不提交、不推送、不改配置或知识页；进入 Implement 前须由用户在对话中确认阶段。
- 完成结论：改动范围、调用链、状态机、兼容性与回滚已基于源码界定；UT/IT 用例与命令已设计（不新增测试）；等价合并点已列出并给出依据，可进入 Implement。

## Knowledge evidence

- 已读：`01-clarify.md`（需求与用户决定）、`MemoryCore/src/services/pipeline-worker.ts`（`:211`-`:1313` 的方法定义与 `:380`-`:724` 完整实现）、`MemoryCore/package.json`（scripts / engines / 依赖）、`MemoryCore/vitest.config.ts`（测试 include/exclude、coverage）、`.wally/config.json`、`execution.json`（build/it 快照）、`.wally/docs/integration_test/integration_test.md`、`.wally/stages/04-build/standard.md`、`.wally/stages/05-it/standard.md`、`.wally/docs/INDEX.md`。
- 源码核实：`consumeLoop` 与 `retryParkedScope` 调用点、`resumed` 参数形状、`_deferredEnqueue` 使用点、metrics 字段、backend 接口调用顺序。
- 知识页影响：私有方法重构不改变架构边界与接口契约，`.wally/docs/INDEX.md` 下各页无需更新；`.wally/docs/overview/system-architecture.md` 仍为占位骨架（需 codewiki 生成），本次不手写覆盖，gap 已在 Clarify 登记。
