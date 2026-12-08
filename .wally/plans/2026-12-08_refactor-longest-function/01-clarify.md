# 01. Clarify · 精简全仓最长函数 `processTask`

## 需求卡

- **一句话目标**：把 `MemoryCore/src/services/pipeline-worker.ts` 中 311 行的 `private async processTask()` 按职责提取为小方法，并在等价前提下合并重复逻辑，保持行为完全不变。
- **目标用户/场景**：MemoryCore 流水线维护者；该函数同时承载 permit 限流、锁抢占/续约、PEL claim 校验、重试/死信、级联调度与延迟入队，阅读和修改成本过高。
- **范围内**：仅 `MemoryCore/src/services/pipeline-worker.ts` 内 `PipelineWorker` 私有方法重构；现有单测与类型/构建检查作为回归基线。
- **范围外**：公开 API、导出符号、`TaskPayload` / `IStateBackend` 接口、配置字段、指标与日志文案、生成代码 `src/gateway/generated/`、其它组件（MemoryKnowledge / MemoryProxy / MemoryPanel / sdk / agents）、新增测试用例、依赖变更、提交与推送。

## Goals and success criteria

- 可验证标准 1：`processTask` 主体从 311 行降至约 60 行以内，仅保留编排；职责段落在同类私有方法中。
- 可验证标准 2：`cd MemoryCore && npm test`（vitest run）与 `npm run build:plugin`（tsdown 类型/构建校验）通过，记录真实命令与退出码。
- 可验证标准 3：无行为变化——分支条件、重试计数、`metrics` 累加、`AbortController` abort 时机、`_deferredEnqueue` 清空时机、`catch` / `finally` 顺序、锁/permit 释放顺序全部保持。
- 可验证标准 4：进入实现前用 AST 脚本复核全仓函数行数排行，确认 `processTask` 仍为最长函数；复核结果写入 `03-implement.md`。

## Scope, constraints, and dependencies

- 唯一业务文件：`MemoryCore/src/services/pipeline-worker.ts`；函数区间 `:414`–`:724`（`private async processTask(task, resumed?)`）。
- 上游调用：`consumeLoop()`（`:384`→`:398`）与 `retryParkedScope()`（`:823`→`processTask(entry.task, resumed)`）两条路径，后者传入 `resumed = { lockKey, lockAcquired: true, permitAcquired: true }`，是分支条件的关键输入，不得改变。
- 类内依赖：`getLockKey`、`refreshTaskClaim`、`noteOwnershipLost`、`executeTask`、`ackTaskIfOwned`、`buildRetryTask`、`replacePendingTaskIfOwned`、`moveToDeadLetter`、`cascadeSchedule`、`parkTask`、`backend.acquireLock/renewLock/releaseLock`、`config.permitPool`。
- 约束（AGENTS.md / `.wally/project.md`）：不新增运行依赖；不硬编码内部域名；密钥不明文落库、不回显、不写日志；SQL 参数化；改动后运行相关测试。
- 环境约束：本阶段禁止改动业务源码；写操作在用户通过阶段确认进入 Implement 后进行。

## Questions and decisions

| # | 待决事项 | 用户决定 | 影响 |
|---|---|---|---|
| 1 | 精简目标 | 精简 `processTask`（`pipeline-worker.ts:414-724`，311 行），进入实现前用 AST 复核排行 | 只改这一个函数所在的类，不扩散到其它文件 |
| 2 | 精简力度 | 允许合并重复逻辑（等价前提下合并重复分支与临时状态） | 允许合并两处完全相同的延迟入队循环、permit 幂等释放与清理收尾；每处须给出等价依据 |
| 3 | 验证范围 | 现有单测与类型检查 | 不新增测试用例、不单独执行配置的构建/IT 命令作为本次实现阶段的验收（Build/IT 阶段按配置执行） |

补充假设与解析：
- 用户要求"进行架构梳理，找到行数最多的代码函数"：已完成只读扫描，架构结论与候选排行见本文件 Knowledge evidence；精确排行在实现前复核。
- "精简"按 Extract Method + 局部合并理解，不改变运行时行为；这是本次需求的硬约束而非可选项。
- 生成代码（`MemoryCore/src/gateway/generated/types.ts` 2657 行、`schemas.ts` 1504 行）与 SOP 工具脚本（`.wally/scripts/token_report.py` 1563 行）不作为精简对象。

## Defect / performance inputs (when applicable)

不适用：本次为可读性重构，非缺陷修复或性能优化。因此无失败判据、初始输入、观测/期望行为差异与基线性能证据；等价性由现有单测与构建校验承担，性能不做 A/B 度量。

## Completion conclusion

目标与验收标准已可验证，三项关键取舍已由用户明确决定，范围内的业务输入（调用路径、状态机、依赖）已从源码核实。未决风险已显式记录：`.wally/docs/overview/system-architecture.md` 为 `wally-init` 生成的占位骨架，不含真实架构内容；仓库无 `pipeline-worker` 专项测试文件，等价性依赖现有套件与人工逐分支比对。

## Knowledge evidence

- 已读：`AGENTS.md`、`.wally/core/entry.md`、`.wally/core/workflow.md`、`.wally/project.md`、`.wally/docs/INDEX.md`、`.wally/docs/overview/system-architecture.md`、`.wally/docs/integration_test/integration_test.md`、`.wally/config.json`、`MemoryCore/package.json`、`MemoryCore/vitest.config.ts`、`MemoryCore/src/services/pipeline-worker.ts`（`:380`-`:724`、`:729`-`:734` 及方法定义清单）、`.wally/stages/01-clarify/{README.md,standard.md,skills/clarify/SKILL.md}`、`.wally/stages/02-plan/{README.md,standard.md}`、`.wally/stages/04-build/standard.md`、`.wally/stages/05-it/standard.md`。
- 源码核实：函数签名/区间、两条调用路径、7 段职责、lock-free 与 locked 双分支、重试与死信、finally 清理顺序。
- 全仓只读扫描（Grep `^` 行数统计 + 函数定义扫描）：最大源码文件 `agents/asset-import.ts` 2716 行；业务类最大文件 `MemoryKnowledge/src/store/wiki-service.ts` 1536 行、`MemoryCore/src/services/pipeline-worker.ts` 1313 行；最长函数候选 `processTask` 311 行（`agents/asset-import.ts` 的 `main()` 约 159 行，其余多在 150 行以下）。
- Gaps：架构知识页为 skeleton placeholder，需 `wally-codewiki` Mode B 填充，本次不手写覆盖；`MemoryCore` 无根 `tsconfig.json`，类型校验以 `npm run build:plugin` 为准；无 `pipeline-worker` 专项测试。
- 知识页影响：本次为内部私有方法重构，不改变模块边界与接口契约，`.wally/docs/INDEX.md` 下各页无需更新；若后续生成架构页，需在此登记。
