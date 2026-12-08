# 03. Implement

## Project rules

- 已读：`.wally/stages/03-implement/README.md`、`.wally/stages/03-implement/standard.md`（Requirements 段为空模板）、`.wally/stages/03-implement/skills/incremental-review/SKILL.md`；`.wally/stages/03-implement/` 下无自定义 `*.md` 规则（记录为"无额外项目规则"）。
- 约束应用：Red → Green → Refactor（见下）、增量覆盖率（见下）、Docs 回写（见下）、增量 CR（见下）、真实命令与退出码证据（本文全部命令均记录）。
- `AGENTS.md` / `.wally/project.md` 约束：不新增运行依赖、不硬编码内部域名、密钥不明文/不回显/不写日志、SQL 参数化、改后运行相关测试。本次仅私有方法重构，无新增依赖、无 SQL、无密钥、无域名，满足。
- 与 Core 冲突：无。

## Actual changes and Plan deviations

- 改动文件：`MemoryCore/src/services/pipeline-worker.ts`（唯一业务文件），`git diff --stat` = 222 insertions / 169 deletions（含 `.wally/config.json` 的初始化修复共 4 行）。
- `processTask` 从 `HEAD :414-724`（311 行）→ 当前 `:417-483`（67 行，含签名与原有注释；有效编排语句约 40 行），保留全部编排顺序：`permit acquire` → shutdown 早退 → PEL owner 校验 → lock-free / locked 分支 → 抢锁 → 续约定时器 → 执行 → finally 清理。
- 新增类型别名 `ProcessTaskResume`（`:136`），替代 3 处重复的内联 `resumed` 形状。
- 新增 9 个同类私有方法：`createPermitReleaser`、 `releaseOnShutdown`、`ensureClaimBeforeExecution`、`enqueueDeferredTasks`、`handleRetryOrDeadLetter`、`processLockFreeTask`、`startLockRenewal`、`executeLockedTask`、`cleanupLockedTask`（`:485`–`:775`）。
- 等价合并点（与 `02-plan.md` 一致，共 4 处）：
  1. 两处延迟入队循环（原 `:549-560`、`:710-722`）→ `enqueueDeferredTasks`；
  2. `releasePermitOnce` 幂等闭包 → `createPermitReleaser` 工厂，每次 `processTask` 调用仍持有独立 `permitReleased`；
  3. lock-free / locked 的重试与死信 → `handleRetryOrDeadLetter(task, claimedTask, retryCount, errMsg, path)`，用 `path` 保留原有日志文案（`lock-free, retry` / `retry`）、`noteOwnershipLost` 文案（`lock-free retry replace` / `retry replace`）以及 lock-free 独有的 `sleep` 后 `if (this.destroyed) return;`；
  4. finally 收尾拆为 `cleanupLockedTask` 与 lock-free 内联 finally，仅共享 `enqueueDeferredTasks`，避免改变 `activeLocks.delete` / `runningTasks.delete` / `releaseLock` 的相对顺序。
- 状态传递：`lockLost` → `lockState: { lost: boolean }` 共享对象；`renewTimer`、`abortController`、`heartbeatTimer` 显式传参，不改变创建/清理时机。

### Plan 偏差（如实披露）

- **排行复核结论与 Clarify 阶段初步判断不一致**：实现前用 AST/括号匹配脚本复核全仓函数行数，实际最长函数为 `MemoryPanel/src/panel/http/routes/chat-memory.ts:122-1809` 的 `registerChatMemoryRoutes`（1688 行，已读首尾确认真实存在），其后为 `MemoryCore/src/metadata/store/metadata-store.contract.ts` 的 `runMetadataStoreContract`（1640 行）、`MemoryProxy/src/session/codebuddy/init.ts` 的 `handleSessionInitInner`（1441 行）、`runOpenaiChatPipeline`（1334 行）等；`processTask`（311 行）不在 Top 25。原因是 Clarify 阶段的 Grep 行数统计输出被截断（50000 字符），遗漏了大量大文件。
- 仍按用户明确选择"精简 processTask"与已确认方案执行，未擅自改变目标；该偏差已在 `00-overview.md` 与最终报告披露。
- 计划目标"主函数 ≤ 60 行"实际为 67 行（含原注释与签名），未进一步压缩注释以保留原设计意图说明；降幅 78%。
- 计划中的 `startClaimHeartbeat` 未单独提取（留在 `processLockFreeTask` 内），因为 `claimLost` / `heartbeatPromise` 与 `stopHeartbeat` 闭包强耦合，强行拆分会增大时序风险；`processLockFreeTask` 为 73 行，符合可读目标。

## Red → Green → Refactor

本次为**等价重构**（无新功能、无缺陷），用户明确选择"现有单测与类型检查"，不新增测试用例；按 `03-implement/README.md` "Do not fabricate Red/Green for docs-only changes" 的精神，不伪造 Red 阶段。

- 基线（改动前）：`npm test` → exit 1，唯一测试文件 `src/metadata/router/agent-task-visibility.test.ts` 因环境缺 `libcrypto.so.10` 导致 MongoMemoryServer 启动失败，6 tests 全 skipped；`npm run build:plugin` → exit 0（tsdown 8 files, 1.34 MB）；`npx tsc --noEmit --skipLibCheck --target ES2022 --module ESNext --moduleResolution bundler src/services/pipeline-worker.ts` → exit 2，2 个既有错误（`src/core/report/factory.ts(33,25)` 缺 `../../integrations/observability/index.js`、`src/core/report/otlp-backend.ts(125,13)` 的 `Resource` 属性），与本次改动无关。
- Green（改动后）：`npm run build:plugin` → exit 0，产物与基线一致（8 files, 1.34 MB）；`npm test` → exit 1，失败原因与基线完全相同（同一文件、同一 `libcrypto.so.10` 错误、6 skipped）；`tsc` → exit 2，2 个既有错误完全相同，**无新增类型错误**。
- Refactor 后保持通过：上述命令均在最终代码上执行，未再改动代码后重跑（无二次改动）。
- 等价性补充证据：用脚本对比 `HEAD` 与当前文件的关键副作用语句计数与代码行多重集合。计数差异（`metrics.` -1、`noteOwnershipLost` -1、`moveToDeadLetter` -1、`replacePendingTaskIfOwned` -1、`backend.enqueueTask` -1、`_deferredEnqueue = undefined` -1、`this.sleep(delay)` -1）全部对应上述 4 处合并；`refreshTaskClaim`、`ackTaskIfOwned`、`cascadeSchedule`、`abortController.abort`、`clearInterval`、`runningTasks.delete`、`activeLocks`、`releasePermitOnce()`、`this.destroyed`、`parkTask`、`acquireLock`、`renewLock`、`executeTask` 计数完全不变。逐行差异清单中无任何副作用语句丢失，仅有结构行（方法签名、闭合括号、`return true/false`）与 `lockLost`→`lockState.lost`、日志标签参数化的改写。

## UT and incremental coverage

- 代码分类：核心流水线状态逻辑（`.wally/project.md` 默认 core logic 阈值 90%/80%）。
- 用户选择"现有单测与类型检查"，**未新增测试用例**；仓库 `MemoryCore` 下 `vitest.config.ts` include `src/**/*.test.ts` 与 `__tests__/**/*.test.ts`，实际仅存在 1 个 `*.test.ts`（`src/metadata/router/agent-task-visibility.test.ts`），且因 `libcrypto.so.10` 缺失在本机无法启动，6 个用例全部 skipped。
- 增量覆盖率：**无法测量（N/A with blocker）**，未运行 `npm run test:coverage`，不臆造增量行/分支覆盖率数值，不以全仓覆盖率替代。该缺口与 05 IT 受阻一并披露。
- 回归结果：`npm test` 改前/改后同为环境失败且错误一致；`npm run build:plugin` 改前/改后同为通过；`tsc` 改前/改后同为 2 个既有错误。

## Defect regression (when applicable)

不适用（非缺陷修复），无 before/after 缺陷断言与最低层回归。

## Docs

- 权威文档：`.wally/docs/INDEX.md` 及其下各页（架构、API、SQL、单测、集成测试、DevOps）。
- 本次为类内私有方法重构，不改变模块边界、接口契约、配置项、数据/协议，故 `.wally/docs/` 无需更新；已核对 `.wally/docs/overview/system-architecture.md` 仍为 `wally-init` 占位骨架（禁止手写覆盖），`.wally/docs/integration_test/integration_test.md` 无新增 runner 约定。
- 代码内注释：保留原有 H-11 / Step 1-7 说明并按新方法归位，未删除设计意图注释。

## Incremental CR

按 `.wally/stages/03-implement/skills/incremental-review/SKILL.md` 对当前 diff 逐项检查：

- **P0/P1 安全**：无 SQL、无密钥/token、无硬编码内部域名、无输入校验或转义变更。无发现。
- **P0/P1 正确性与边界**：逐分支核对（正常完成、锁冲突 parked、`destroyed` 早退、claim 前置失主、lock-free 心跳失主、续约失败/claim 刷新失败、执行中锁丢失、cascade 前失主、ACK 失主、重试成功、retry replace 失主、超过 `maxRetries` 进死信、延迟入队成功/失败、`_deferredEnqueue` 清空）；`catch`/`finally` 顺序、`abort` 时机、`_deferredEnqueue = undefined` 时机、metrics 累加、日志文案均保持。副作用语句计数与逐行差异比对已完成（见 Red → Green → Refactor）。无发现。
- **P2/P3 可测性/可维护性**：重复逻辑由 4 处降到 0；无 3x 重复；无无关改动（仅 1 个业务文件 + `.wally/config.json` 初始化修复）。增量覆盖率无法测量已如实标注，非代码缺陷。
- **P1/P2 兼容性与文档**：无协议/配置/migration 变更；受影响 `.wally/docs/` 无需更新，理由已记录。
- 结论：无 P0/P1 发现，无需修复与二次复测；P2 级"无专项测试/覆盖率不可测"为既有环境缺口，非本次 diff 引入。

## Completion conclusion

- TDD：**N/A**（等价重构，用户选择不新增测试，未伪造 Red/Green）；基线/改后同命令对比完成。
- 覆盖率：**未验证**（唯一测试文件因 `libcrypto.so.10` 缺失 skipped，增量覆盖率无法测量）。
- Docs：**通过**（无需更新的结论有证据）。
- CR：**通过**（无 P0/P1）。
- 适用门禁中 `npm run build:plugin` 通过、`tsc` 无新增错误；`npm test` 前后一致地受环境阻塞。按 `03-implement/README.md` "Failing applicable gates block Build"，此处失败为**环境/既有基线失败且前后一致**，非代码回归，已在 04/05 阶段如实披露而非宣称通过。

## Knowledge evidence

- 已读：`.wally/stages/03-implement/` 全部规则与 skill、`02-plan.md`、`01-clarify.md`、`MemoryCore/src/services/pipeline-worker.ts`（全文）、`MemoryCore/src/core/state/types.js` 相关类型引用（通过构建校验）、`.wally/docs/INDEX.md`、`.wally/docs/overview/system-architecture.md`、`.wally/docs/integration_test/integration_test.md`、`.wally/config.json`、`execution.json`。
- 源码核实：`git show HEAD:MemoryCore/src/services/pipeline-worker.ts` 与当前文件的逐行/计数比对、构建产物对比。
- Gaps：全仓 AST 复核显示 `processTask` 非最长函数（见 Plan 偏差）；无 `pipeline-worker` 专项测试；本机缺 `libcrypto.so.10` 导致 MongoMemoryServer 不可用；仓库根 `tsconfig.json` 缺失导致 2 个既有 tsc 错误；`scripts/seed-v2/tsconfig.json` 缺失（04 Build 受阻原因）。
- 知识页影响：无更新需求，理由见 Docs。
