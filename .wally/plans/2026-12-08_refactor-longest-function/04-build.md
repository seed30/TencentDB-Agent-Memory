# 04. Build

## Execution status

- Status: **[SKIPPED: user authorized; not verified]**（已配置 `command`，曾因仓库既有配置缺陷失败并标 BLOCKED；用户明确授权跳过，跳过不等于通过）
- Reason: `npm pack --dry-run` 触发 `prepack` → `npm run build` → `build:scripts` → `build:seed-v2`，后者引用不存在的 `scripts/seed-v2/tsconfig.json`（`git ls-files MemoryCore/scripts/seed-v2` 为空，HEAD 中即不存在）。该失败与本次改动无关，属仓库基线配置缺陷。
- Configuration snapshot: `./execution.json` → `build`；`guide` 为空、`.wally/stages/04-build/standard.md` 的 Requirements 段为空，故无测试环境部署/热更的互补要求。**不是"未配置"的自动 SKIPPED**，而是配置存在、执行受阻后的用户授权跳过。
- 用户授权：对话卡片第 1 题选择"明确跳过并如实披露"（2026-12-08 14:39:57 收到回复，实际对话轮次 2）；授权范围限于跳过受阻的 04 Build，不含修复仓库既有构建配置，也不含 Commit/Push。
- 未验证范围（须在 Review 披露）：完整 `npm pack --dry-run` 未通过、`verify`（`curl http://localhost:8420/health`）exit 7 无部署服务、增量覆盖率不可测、真实 E2E 未执行。已通过的部分：tsdown 插件构建与 3 个 tsc 子项目（见 Execution and effectiveness），但**不得作为本阶段通过的证据**。

## Environment and deployment scope

- 组件：`MemoryCore`（`@tencentdb-agent-memory/memory-tencentdb-v2` 1.0.2-beta.1），Node v20.18.0 / npm 10.8.2（package.json `engines.node >=22.16.0`，本机版本偏低但不影响本次 tsdown/tsc 结果）。
- 代码版本：分支 `ai-infra/wally-init-20261208-c60887`，任务 `2026-12-08_refactor-longest-function` 的未提交改动（`MemoryCore/src/services/pipeline-worker.ts`）。
- 依赖准备：`npm install --ignore-scripts`（exit 0，基线阶段完成）；为使 tsdown 可用，另以 `npm install --no-save --ignore-scripts @rolldown/binding-linux-x64-gnu` 补齐原生 binding（exit 0；未修改 `package.json`，未提交 `node_modules`）。
- 部署/资源：`guide` 为空，无目标环境、实例、部署或热更操作；`verify` 字段为 `curl http://localhost:8420/health`。

## Defect baseline (when applicable)

不适用（非缺陷修复 / 热更）。基线证据：`03-implement.md` 记录的改动前 `npm run build:plugin` exit 0、`npm test` exit 1（环境失败）、`tsc` exit 2（2 个既有错误）。

## Execution and effectiveness

命令（按 `execution.json`）：`cd MemoryCore && npm install --ignore-scripts && npm pack --dry-run`（实际分步执行 `npm --prefix MemoryCore install --ignore-scripts` 与 `cd MemoryCore && npm pack --dry-run`）。

- `npm install --ignore-scripts`：exit 0（基线阶段：added 609 packages）。
- `npm pack --dry-run`：exit **1**，`prepack` 各子命令结果：
  - `npm run build:plugin`（tsdown）→ 成功：`dist/index.mjs 1.32 MB` 等 8 files，total 1.34 MB，`✔ Build complete in 90ms`；与改动前基线一致。
  - `npm run build:migrate-sqlite-to-vdb`（tsc -p scripts/migrate-sqlite-to-tcvdb/tsconfig.json --noEmitOnError false）→ 成功。
  - `npm run build:export-tencent-vdb`（tsc --project scripts/export-tencent-vdb/tsconfig.json）→ 成功。
  - `npm run build:read-local-memory`（tsc --project scripts/read-local-memory/tsconfig.json）→ 成功。
  - `npm run build:seed-v2`（tsc --project scripts/seed-v2/tsconfig.json）→ 失败：`error TS5058: The specified path does not exist: 'scripts/seed-v2/tsconfig.json'.`
- `verify` 生效检查：`curl -sS -m 3 http://localhost:8420/health` → exit 7，`Failed to connect to localhost port 8420`。因 `guide` 为空、无部署步骤且本机未启动服务，健康检查无目标可达；如实记录为未验证，不视为通过。
- 有效性结论：本次改动相关的插件构建（`tsdown`，覆盖 `src/services/pipeline-worker.ts`）已通过且与基线产物一致；完整 `npm pack --dry-run` 因仓库既有缺失配置未通过，因此 Build 阶段不能标 DONE。

## Rollback and resource handling

- `execution.json` 未配置 `rollback`（`gaps` 记录 "No rollback command is documented in the reviewed candidate files."）。
- 实际回滚手段：改动集中在单个未提交文件，可用 `git diff` 逐段还原或还原该文件到 HEAD；`dist/` 为构建产物且未被 git 跟踪（`git status --short` 仅显示 2 个修改文件与 `.wally/plans/`），无需清理。
- 环境保留：本机 `node_modules` 与 `dist/` 保留，供后续复跑；未创建或释放任何共享资源。

## Completion conclusion

**[SKIPPED: user authorized; not verified]** — 用户明确授权跳过受阻的 04 Build，未修复仓库既有配置、未提供替代命令，故不标 DONE、不标自动 SKIPPED。已执行部分（tsdown 及 3 个 tsc 项目）通过仅作为 Implement 阶段的构建证据；本阶段的完整 `npm pack --dry-run` 与 `verify` 健康检查均未通过/未验证，已在 `00-overview.md` 与 `06-review-commit.md` 的 Review 中披露。

## Knowledge evidence

- 已读：`execution.json`、`MemoryCore/package.json`（scripts / engines）、`MemoryCore/tsdown.config.ts`（构建输出，经命令输出核实）、`.wally/stages/04-build/README.md`、`.wally/stages/04-build/standard.md`、`.wally/config.json`、`.wally/docs/devops/` 索引（经 `.wally/docs/INDEX.md`）。
- 源码核实：`git ls-files MemoryCore/scripts/seed-v2` 为空、`ls MemoryCore/scripts/seed-v2` 不存在，确认失败为基线缺陷而非本次 diff 引入。
- Gaps：无 rollback 命令；`verify` 指向的 8420 服务未部署（guide 为空）；Node 版本低于 engines 要求但本次命令未因此失败。
- 知识页影响：构建配置缺陷属既有事实，不在 `.wally/docs/` 记录范围；本次不更新知识页。
