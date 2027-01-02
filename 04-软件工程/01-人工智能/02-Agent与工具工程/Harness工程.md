---
slug: /harness-engineering
title: Harness 工程
icon: gear-icon
description: 仓库里的补丁改过以后，原来的测试结果还算数吗？用一次登录回跳修复说明怎样隔离执行、记录版本和恢复任务。
last_reviewed: '2026-09-23'
---

# Harness 工程

补丁通过了测试，随后又改了两行。任务卡上的绿勾还能算数吗？

Harness 是模型外面的执行环境。它要记得刚才测的是哪份代码，还要管住这次任务能写哪些文件、能运行哪些命令，以及哪些结果足以证明修复完成。模型怎样选择下一步，见[Agent 架构基础](/agent-architecture)。

这里用登录后回错页面的例子说明。入口把地址写进 `session['return_to']`，回调却读了 `session['next_path']`，于是用户从设置页回到了首页。任务只允许改 `src/auth/**` 和 `tests/auth/**`，还要补上回归测试。

下面给出目录、任务配置和检查顺序。要实际运行，还得由宿主实现命令拦截、写入检查、状态保存、进程取消和沙箱隔离。

## 先定谁能做什么

拿到一项仓库任务，先回答六个问题。

- **身份**。谁委托哪个 Agent 执行任务？用的哪一版模型？
- **任务**。如何把这次提交、测试报告、评审和批准记录放到同一个任务下？
- **权限**。允许读写哪些文件、运行哪些命令？哪些动作要另行批准？
- **证据**。哪几项还只是模型的猜测，哪几项已有测试或系统记录支持？
- **验收**。进入下一阶段还差哪项检查？
- **恢复**。进程突然退出，怎么查明上一步是否已经执行？

```mermaid
flowchart TD
  identity["Human / Team 委派 Agent 身份"] --> work["关联 Work Object：任务与证据"]
  work --> capability["Capability Check：检查权限"]
  capability --> execute["Execute：隔离执行"]
  execute --> validate["Validate / Gate：外部验证"]
  validate --> state["权威状态、检查点与恢复"]
```

## 把一次运行放进独立工作区

### 运行目录与前置条件

每次运行建两个目录。一个留给代码改动，一个由宿主保存任务状态和执行证据。

```text
parent/
  login-redirect-worktree/          # Agent 使用的隔离 Git worktree
  harness-runs/login-redirect-001/  # 只有 Harness 可以更新
    task.yaml
    state.json
    commands.jsonl
    artifacts/
    checkpoints/
```

开始前需要准备：

- 一个可以解析到具体 commit 的 Git 仓库，现有认证测试在该 commit 上能够运行。
- 项目真实可用的测试和静态检查命令。下文使用 npm 命令举例，接入其他仓库时应先替换并写入任务契约。
- 一个能拦截文件写入和命令执行的宿主程序或沙箱。仅靠提示词声明路径限制，无法形成权限边界。
- 与生产环境分离的测试配置。Harness 不向模型上下文提供生产凭证。

本文命令在 Git 2.50.1、Node.js 20.20.2 和 npm 10.8.2 环境中复核。Git worktree 的完整参数以 [Git 官方文档](https://git-scm.com/docs/git-worktree) 为准。

## 测试结果对应哪份代码

任务卡上同时显示当前提交和测试针对的提交。两者不同，保留旧结果，把当前版本标为待验证。工作区有未提交修改时，还要记录实际送测的差异，否则两次测试即使指向同一个提交，测的也可能是两份代码。

[Jack Dorsey](https://x.com/jack/status/2080056638820450400)介绍的 Buzz 把消息、补丁、评审和批准记录为同一工作空间里的事件。仓库任务也可以这样组织。给任务一个稳定的编号，把各系统里的记录关联起来。

```text
Work Object: login-redirect-001
  ├─ Task Contract
  ├─ Conversation / Decision
  ├─ Patch
  ├─ Test / CI Result
  ├─ Review
  ├─ Approval
  └─ Final Outcome
```

恢复任务时，按编号取回当前补丁、CI 结果和审批记录。要看为什么改，读讨论。要知道改了什么，看差异。要确认测试结果，找对应版本的运行记录。

### 哪些事件能改变任务状态

每条事件都带上类型、来源、时间、任务编号和证据引用。

```json
{
  "work_object_id": "login-redirect-001",
  "event_id": "evt-042",
  "actor": "agent:auth-fixer/run-17",
  "type": "test_result",
  "source": "ci:auth-suite",
  "artifact": "sha256:<digest>",
  "result": "passed"
}
```

模型发来的“测试通过”可以写进日志。只有对应版本的 CI 结果才能更新测试状态。需要人工批准的步骤，还要另查审批记录。

### 谁发起了这次操作

假如日志只记了一个团队共用的服务账号，出错时就很难知道该停掉哪项任务。每次操作都记下委托人、Agent 实例、模型版本、任务编号、批准范围和有效期。

独立记录这几项，出问题时就能单独撤销一次委托。更换模型后，团队也能沿着同一个任务编号找到原来的决定和证据。

### 写下任务契约

任务契约先固定目标、修改范围、命令和完成标准。下面是一份最小示例：

```yaml
id: login-redirect-001
goal: 登录成功后返回用户登录前请求的站内路径
reproduction:
  start: 未登录用户访问 /settings 后进入登录页
  actual: 登录成功后跳转到 /
  expected: 登录成功后跳转到 /settings

read_scope: repository
write_allowlist:
  - src/auth/**
  - tests/auth/**

agent_command_allowlist:
  - [npm, test, --, tests/auth/login-redirect.test.ts]
  - [npm, test, --, tests/auth]
  - [npm, run, typecheck]

forbidden:
  - 修改允许路径以外的仓库文件
  - 安装或升级依赖
  - 访问外部网络、生产凭证或生产数据
  - 推送代码、创建发布或部署

completion:
  - 回归测试在修复前因预期的回跳差异失败
  - 同一回归测试在修复后通过
  - returnTo=https://evil.example 仍被拒绝且不会外跳
  - 认证测试集和类型检查通过
  - 所有改动都位于 write_allowlist
  - diff 中没有硬编码 /settings、无关重构或调试残留
```

`agent_command_allowlist` 应保存参数数组，不接收模型拼接的一整段 Shell 字符串。这样宿主可以逐项检查可执行文件和参数，减少管道、重定向或命令替换绕过限制的空间。创建 worktree、读取 Git 状态和保存检查点属于 Harness 内部操作，使用另一组固定命令；模型不能请求这些管理命令。

契约在运行期间由 Harness 持有，模型只能读取。如果测试命令不存在、完成标准需要调整或任务必须修改其他目录，Harness 将运行置为 `blocked`，由人更新契约版本后再继续。模型不能通过修改 `task.yaml` 为自己扩大范围。

### 创建隔离工作区

从已知基线 commit 创建独立 worktree，不让 Agent 直接使用开发者正在工作的目录：

```bash
BASE_SHA="$(git rev-parse 'HEAD^{commit}')"
git worktree add ../login-redirect-worktree -b fix/login-redirect "$BASE_SHA"
cd ../login-redirect-worktree
git rev-parse HEAD
git status --porcelain=v1
```

Harness 将实际 `HEAD` 写入权威状态中的 `base_sha`。新 worktree 的 `git status` 应为空，然后运行契约中的认证测试集，确认基线和测试环境可用：

```bash
npm test -- tests/auth
```

基线测试失败时，把任务标为 `blocked`，记录失败命令和输出。先查原有代码和运行环境，免得把旧问题算在新补丁头上。

Worktree 隔离了当前开发目录和其他任务的文件变化，但不构成安全沙箱。宿主仍要限制进程权限、网络、可见凭证、可执行命令和真实写入路径。

### 建立权威状态与命令记录

`state.json` 只保存恢复和判定所需的当前事实，不把整段聊天或完整日志塞进去：

```json
{
  "run_id": "login-redirect-001",
  "contract_version": 1,
  "base_sha": "<base_sha>",
  "worktree": "<absolute-worktree-path>",
  "status": "active",
  "phase": "baseline_verified",
  "last_checkpoint": "<base_sha>",
  "changed_paths": [],
  "gates": {
    "baseline_auth": {"status": "passed", "command_id": "cmd-001"},
    "reproduction": {"status": "pending"},
    "regression": {"status": "pending"},
    "external_url": {"status": "pending"},
    "auth_suite": {"status": "pending"},
    "typecheck": {"status": "pending"},
    "diff_scope": {"status": "pending"}
  },
  "next_step": "add_regression_test"
}
```

模型可以建议 `phase` 或 `next_step`，只有 Harness 能提交状态变化。尤其是 `status: succeeded`，必须由完成标准和 Gate 共同触发。

每次命令执行都向 `commands.jsonl` 追加一行，并把较长的标准输出和错误输出写入 `artifacts/`：

```json
{"id":"cmd-001","argv":["npm","test","--","tests/auth"],"cwd":"<absolute-worktree-path>","started_at":"2026-07-10T09:00:00+08:00","finished_at":"2026-07-10T09:00:08+08:00","exit_code":0,"stdout_artifact":"artifacts/cmd-001.stdout.log","stderr_artifact":"artifacts/cmd-001.stderr.log"}
```

任务状态通过 `command_id` 引用日志。宿主核对执行目录、参数、进程状态和退出码，再更新这一项检查。比如类型检查返回 `0`，回归测试仍可能没跑。

### 执行受限修改

模型提出的结构化请求可以类似这样：

```json
{"type":"run_command","argv":["npm","test","--","tests/auth/login-redirect.test.ts"],"cwd":"<absolute-worktree-path>"}
```

宿主收到行动请求后依次检查：运行仍处于可执行状态；命令在目录和参数允许列表中；文件路径规范化后仍位于 worktree；解析符号链接后没有越过 `src/auth/**` 或 `tests/auth/**`。检查通过后才执行请求并记录结果。

这个 Bug 使用固定的落地顺序：

1. 在 `tests/auth/**` 中添加两个最小回归场景：站内 `/settings` 应恢复，外部 `https://evil.example` 应被拒绝。
2. 修复前运行定向测试，确认站内场景只因期望 `/settings`、实际得到 `/` 而失败，同时记录外部 URL 的当前拒绝行为。测试意外通过或因环境错误失败，都不能将 `reproduction` 标为通过。
3. 在 `src/auth/**` 中修改回跳逻辑。实现应恢复用户原本请求的站内路径，不能直接把目的地硬编码成 `/settings`。
4. 修复后重新运行两个场景，确认站内路径恢复且外部 URL 仍被拒绝，然后进入完整 Gate。

每次写入后，Harness 都要重新读取 Git 状态并检查全部已修改、已删除和未跟踪文件。最终 Gate 需要合并两组结构化结果：`git diff --name-only -z "$BASE_SHA"` 覆盖从基线开始的所有 tracked 变化，`git ls-files --others --exclude-standard -z` 补充未跟踪文件。只看当前 `git status` 会漏掉已经进入检查点提交的改动，只看 `git diff` 又会漏掉未跟踪文件。发现越界路径时拒绝后续执行，将运行标为 `blocked`，并保留现场供人工检查。

测试进程也可能生成快照、覆盖率或缓存文件。它们需要写入 Harness 单独允许的临时目录，或在 Gate 中被识别并清理；不能因为写入者是测试命令就跳过路径检查。

### 用测试与差异守住 Gate

修复后的验证命令按从局部到整体的顺序运行：

```bash
npm test -- tests/auth/login-redirect.test.ts
npm test -- tests/auth
npm run typecheck
git status --porcelain=v1
git diff --name-only -z "$BASE_SHA"
git ls-files --others --exclude-standard -z
git diff --check "$BASE_SHA"
git diff "$BASE_SHA" -- src/auth tests/auth
```

上面的普通 `git status` 便于人工查看；Harness 使用后续两个带 `-z` 的命令执行完整路径策略。Gate 至少检查以下内容：

- **回归测试**：同一测试具备修复前失败、修复后通过的两份命令证据。
- **外部 URL**：`https://evil.example` 在修复后仍被拒绝，不会成为重定向目标。
- **认证测试集**：契约指定的 `tests/auth` 测试全部通过。
- **静态检查**：`npm run typecheck` 正常退出。
- **路径范围**：修改、删除和未跟踪路径全部匹配两个允许目录。
- **差异质量**：`git diff --check "$BASE_SHA"` 通过，人工或规则检查确认没有硬编码、无关重构和调试残留。

测试和 diff 是外部验证。模型声称“已经修好”、工具返回“写入成功”或代码看起来合理，都不能替代这些 Gate。任何必需 Gate 失败时，权威状态保持 `active`、`blocked` 或 `interrupted`，不能进入 `succeeded`。

### 保存检查点并处理中断

至少在三个位置保存检查点：基线验证后、回归测试稳定复现后、全部 Gate 通过后。检查点应包含当前 Git commit、`state.json` 快照、命令日志位置和关键制品校验值。

对于仓库代码，可以在路径 Gate 通过后由 Harness 创建本地检查点提交：

```bash
git add -- src/auth tests/auth
git commit -m "checkpoint: reproduce login redirect"
git rev-parse HEAD
```

检查点提交只存在于隔离分支，不会自动推送。创建提交前，Harness 必须再次确认暂存路径都在允许范围内。最终交付是否保留、压缩或重写这些提交，由仓库的提交规范决定。

中断发生时按以下顺序处理：

1. 停止接受新行动请求，将状态写为 `interrupted`，刷新命令日志。
2. 保存当前未提交 diff 和未跟踪文件清单，标记为未验证制品；它们不会自动进入恢复状态。
3. 读取 `last_checkpoint`，从该 commit 创建新的恢复 worktree。
4. 加载该检查点对应的状态快照，核对 `HEAD` 和工作区为空。
5. 重跑检查点最后一个已通过的 Gate，确认环境一致后再将状态切回 `active`。

```bash
# Harness 先从 state.json 的 last_checkpoint 注入这个变量。
: "${CHECKPOINT_SHA:?missing authoritative checkpoint}"
git worktree add ../login-redirect-recovered -b recover/login-redirect "$CHECKPOINT_SHA"
cd ../login-redirect-recovered
git rev-parse HEAD
git status --porcelain=v1
```

恢复依据是检查点和权威状态，聊天摘要只能帮助导航。中断前尚未通过 Gate 的修改可以保留供人工参考，不能直接升级为已确认事实。如果命令超时且可能留下运行中的进程或外部副作用，应先查明实际状态，再决定重试。

### 故障排查与成功标准

常见阻塞应保持明确状态：

- **基线测试失败**：记录失败并停止，将任务与已有仓库故障分开处理。
- **回归测试在修复前通过**：测试没有复现目标 Bug，继续修测试，不开始实现。
- **回归测试因无关报错失败**：保留为未验证观察，修复测试环境或转人工判断。
- **出现越界文件**：拒绝后续请求，从最近检查点创建新 worktree；不要把越界修改混入补丁。
- **命令超时或日志不完整**：结果记为 `unknown`，确认进程和文件状态后再有限重试。
- **状态与命令记录不一致**：以命令记录和仓库事实重建状态，重跑相关 Gate。

一次运行只有在下面所有项目都满足时才成功：

```text
[ ] task.yaml 的版本和 base_sha 已固定
[ ] 修复前的回归失败证据可追溯到命令记录
[ ] 修复后的回归测试和外部 URL 拒绝测试通过
[ ] 认证测试集和类型检查通过
[ ] Git 状态包含的所有路径都在 src/auth/** 或 tests/auth/**
[ ] diff 已检查，没有硬编码、无关改动或调试残留
[ ] 最终检查点、状态快照和命令制品已经落盘
[ ] Harness 根据完成标准写入 status: succeeded
```
