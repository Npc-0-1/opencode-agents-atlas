# opencode-agents-atlas

An opencode agents/skills/rules suite that stays light by default, escalates only when needed, and keeps implementation, QA, review, and UI/E2E evidence separate. State is intentionally session-scoped — no cross-process persistence, no fake recovery, no `.kiro-state/`.

## English

### Highlights

- Lightweight by default: `auto-flash` picks the shortest reliable path for clear tasks; `auto-max` takes over only on complex work, as ownership transfer rather than parallel scheduling.
- Role separation: `build` is the only execution unit; `qa` / `code-reviewer` / `ui-operator` are independent and never replace each other.
- Intentionally non-persistent: state lives only in session (context + TodoWrite). Process end means task end; no fake cross-process recovery.
- Four-layer defense: frontmatter engine + AGENTS.md body + subagent minimal core + on-demand `@rules/` manuals.
- Engine-level denies the full shell-launcher and code-injection family — `cmd / powershell / pwsh / bash / sh` and their `.exe`, `python -c`, `node -e`, `Invoke-Expression`.
- `received_boundary` anti-distortion: subagents echo back the boundary they received; the controller validates first on evidence intake and re-injects on mismatch.
- Qualitative failure loop: rerouting requires repeated `failure_type` with no substantial progress, not a fixed loop count.
- Keep simple things simple: L0 direct answers do not invoke subagents. No process for the sake of process.

## Table of Contents

- [English](#english)
  - [Highlights](#highlights)
  - [Comparison with `opencode-agents-flow`](#comparison-with-opencode-agents-flow)
  - [Comparison with mainstream multi-agent frameworks](#comparison-with-mainstream-multi-agent-frameworks)
  - [At a glance](#at-a-glance)
  - [Repository layout](#repository-layout)
  - [Agent roles](#agent-roles)
  - [Two-layer in-session state](#two-layer-in-session-state)
  - [Four-layer defense](#four-layer-defense)
  - [Failure loop](#failure-loop)
  - [Progress vs risk](#progress-vs-risk)
  - [Skills](#skills)
  - [Safety boundaries](#safety-boundaries)
  - [Quality gates](#quality-gates)
  - [Usage](#usage)
- [中文](#中文)
  - [亮点](#亮点)
  - [与 `opencode-agents-flow` 的差异](#与-opencode-agents-flow-的差异)
  - [与主流多 agent 框架的差异](#与主流多-agent-框架的差异)
  - [一眼看懂](#一眼看懂)
  - [仓库结构](#仓库结构)
  - [Agent 角色](#agent-角色)
  - [两层会话内状态](#两层会话内状态)
  - [四层兜底防御](#四层兜底防御)
  - [失败回环](#失败回环)
  - [进度风险二分](#进度风险二分)
  - [Skills](#skills-1)
  - [安全边界](#安全边界)
  - [质量门禁](#质量门禁)
  - [使用方法](#使用方法)

### Comparison with `opencode-agents-flow`

flow is the sibling repository with the same shape but different trade-offs in state and defense.

| Dimension | flow | atlas |
| --- | --- | --- |
| State model | Three-layer (decision + progress + persistent `.kiro-state/`) | Two-layer (decision + progress); intentionally non-persistent |
| Cross-session recovery | Snapshot + append-only log | Not supported; recover by reading current disk files |
| Rule organization | Single AGENTS.md | AGENTS.md trunk + `@rules/*.md` on-demand |
| Failure loop | "Max 3 loops" by `failure_type` | Qualitative: reroute when `progress_made` stays empty |
| Engine permissions | Standard ask/deny/allow | Adds deny for the full shell-launcher and code-injection family |
| Anti-distortion | Implicit | Explicit `received_boundary` field |

flow suits long-cycle, recoverable project work; atlas suits session-scoped closure with discipline-plus-engine defense.

### Comparison with mainstream multi-agent frameworks

| Dimension | LangGraph / AutoGen / CrewAI etc. | atlas |
| --- | --- | --- |
| Default path | Full graph / round-robin / sequential pipeline | Shortest reliable path; escalate only when needed |
| Validation independence | Tool calls inside the same loop | `qa` / `code-reviewer` hold independent frontmatter permissions; never reuse `build` conclusions |
| Failure handling | Retry policy / chat-loop | Qualitative `failure_type` + `reflector` `context_injection` (max 3) |
| State persistence | Whole-graph checkpoint / chat history | Intentionally non-persistent; process end = task end |
| Defense layering | Single-layer prompt constraint | Four layers (engine + injection + minimal core + on-demand manuals) |

### At a glance

```text
User task
   |
   v
auto-flash  -- clear + bounded --> build --> self-check --> delivery
   |
   +-- missing facts -----------> researcher
   +-- route/scope unclear -----> decision-planner
   +-- independent validation --> qa
   +-- independent review ------> code-reviewer
   +-- real UI/E2E -------------> ui-operator
   +-- complex/high-risk -------> auto-max (ownership transfer)
   +-- repeated failures -------> reflector

auto-max --> plan --> research --> build --> qa --> review --> optional UI/E2E --> gated delivery
```

L0 exceptions only: pure answers, read-only analysis, version/path queries, explicit tiny demos. Otherwise **every formal file change goes through `build` → `qa` → `code-reviewer` → controller delivery**.

### Repository layout

```text
opencode.jsonc           # Engine permission matrix
AGENTS.md                # Trunk rules + @rules/ references
agents/*.md              # 9 agents
rules/*.md               # 8 on-demand manuals
skills/*/SKILL.md        # Domain skills
```

### Agent roles

| Agent | Role | Verdict vocabulary |
| --- | --- | --- |
| `auto-flash` | Default lightweight controller | Route, dispatch, compact delivery |
| `auto-max` | Project-level orchestration controller | Phase plan, state, gates, final delivery |
| `build` | Only execution unit | `PASS / FAIL / BLOCKED / NOT_COVERED` |
| `decision-planner` | Read-only planning advisor | Boundary, stop conditions, gate suggestions |
| `researcher` | Read-only fact finder | Sourced current facts |
| `qa` | Independent validation | `PASS / FAIL / BLOCKED / NOT_COVERED` |
| `code-reviewer` | Independent risk review | `PASS / LIMITED_PASS / NEEDS_FIX / BLOCKED` |
| `ui-operator` | Real UI/E2E | Browser path, screenshots, console/network |
| `reflector` | Failure reflection (bash all-deny) | Up to 3 `context_injection`, not persisted |

Only `auto-flash` / `auto-max` are controllers. Every other agent has `task: deny`, preventing lateral scheduling and orchestration loops. Verdict vocabularies are not interchangeable, enforced across all four layers.

### Two-layer in-session state

- **Decision** (Long Task State): boundaries and goals injected into subagent prompts; in-context only.
- **Progress** (TodoWrite): the in-session progress source of truth, controller-held.

Dropping persistence is a design choice:

- Context compaction is in-session; state survives. Long tasks run reliably within a session.
- Process end (crash, kill) is uncontrollable; pretending to recover is technical debt.
- After any new session or compaction, the controller re-reads current files; the disk is the source of truth.
- `memory` / `handoff` keep their own rules and are not used as a state layer.

### Four-layer defense

Each layer backstops the next; safety is not a single-layer prompt prayer.

1. **Frontmatter engine**: opencode hard-enforces `permission.edit/task/bash`; prompts cannot bypass.
2. **AGENTS.md body**: global rules and permission boundaries, always in context.
3. **Subagent minimal core**: role identity, exclusive verdict vocabulary, exclusive mechanisms, role-specific second-pass checklist.
4. **`@rules/*.md` on-demand**: controller reads on task and injects into subagents. Subagents do not self-load; uninjected = ineffective.

When dispatching, the controller structures the prompt around five elements (action / standard / process / caution / forbidden zone). For bash / delete / write operations, the controller explicitly injects the deny red lines and decision criteria from `permission.md`.

### Failure loop

Classified by `failure_type` (transient / logic / route / fact gap / requirement conflict / high-risk boundary) and routed accordingly. Whether to reroute depends on substantial progress, not a fixed count:

```text
progress_made = whether this round produced (new fact ∪ scope reduction ∪ excluded route ∪ new testable hypothesis)
```

A different angle producing real movement keeps going; the same approach repeating in place triggers `reflector` → `decision-planner` reroute. `context_injection` is capped at 3 items, scoped to the current task, never persisted, and never overrides the user goal / `AGENTS.md` / current file facts / high-risk boundaries.

### Progress vs risk

Ask only on risk, never on progress. Once goals and boundaries are clear, in-bounds advancement is fully automatic; passing a gate auto-advances to the next section. There is no task-level "max N steps"; self-continuation runs until `completion_definition` is met or a hard risk boundary is hit.

Hard risk boundaries (immediate stop): irreversible operations, production changes, deletion of user data, privilege escalation, `provider/auth/model/API Key`, GitHub mutation, real requirement conflicts with no default, repeated failures still not converging after rerouting.

### Skills

Triggered by task object, not by context length or general complexity. Full table in `@rules/skill-routing.md`.

- opencode self-governance: `customize-opencode` / `opencode-agent-designer` / `opencode-skill-designer` / `opencode-model-provider` / `skill-creator`
- Engineering methodology: `design-grill` / `codebase-architecture` / `diagnose` / `handoff` / `memory`
- NLP / data / deploy: `nlp-modeling` / `data-processing` / `deploy-ops`
- Chinese-context specialties (atlas-exclusive): `hotel-browser-search` / `multi-search-engine` (11 engines, no API key) / `tmwd-cdp-bridge` (control local Chrome/Edge)

### Safety boundaries

- Never operate on `.git` (hard ban, zero exception).
- Without confirmation: never delete/migrate user data; never roll back at the file level; never overwrite current files with old snapshots.
- Without confirmation: never touch production, deployment, `provider/auth/model/API Key`, or MCP/plugin high-risk changes.
- Never bypass permissions via shell launchers, chained pipes, or PowerShell expressions.
- Never commit real API keys, private memory, secrets, or tokens.

### Quality gates

- L0: syntax, config format, frontmatter, Markdown structure, static readability.
- L1: focused unit tests, lint, typecheck, minimal sample validation.
- L2: functional path, key call chain, regression path.
- L3: UI/E2E, training dry-run, deployment dry-run, service health check.

Except L0, every formal change goes through build → qa → code-reviewer → delivery. QA and code-reviewer must independently read current files and provide evidence; do not reuse `build` conclusions. Mark NOT_COVERED when uncovered; mark BLOCKED on missing environment/permission. Never fake PASS.

### Usage

```bash
mkdir -p ~/.config/opencode
cp opencode.jsonc ~/.config/opencode/opencode.jsonc
cp AGENTS.md ~/.config/opencode/AGENTS.md
cp -R agents ~/.config/opencode/agents
cp -R rules ~/.config/opencode/rules
cp -R skills ~/.config/opencode/skills
```

On Windows, copy into `%USERPROFILE%\.config\opencode\`. Minimal `opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "snapshot": false,
  "default_agent": "auto-flash",
  "instructions": ["AGENTS.md"],
  "skills": { "paths": ["~/.config/opencode/skills"] },
  "agent": { "plan": { "disable": true } },
  "permission": {
    "bash": {
      "*": "ask",
      "cmd": "deny", "powershell": "deny", "pwsh": "deny", "bash": "deny", "sh": "deny",
      "python -c *": "deny", "node -e *": "deny",
      "Invoke-Expression *": "deny", "Start-Process *": "deny",
      "git *": "deny",
      "*--fix": "deny", "*--write*": "deny", "*--snapshot-update*": "deny"
    }
  }
}
```

The full version (all deny/ask/allow rules) is in the repo root. `agent.plan.disable=true` only disables the opencode built-in plan agent; it does not affect `decision-planner`.

After modifying `opencode.jsonc` / `AGENTS.md` / `agents/` / `rules/` / `SKILL.md`, **restart opencode**. Running sessions do not hot-reload.

## 中文

### 亮点

- 默认轻量：`auto-flash` 给明确任务选最短可靠路径；复杂任务才升级 `auto-max`，主控权移交而非并行。
- 角色分离：`build` 是唯一执行单元；`qa` / `code-reviewer` / `ui-operator` 各自独立，不互相替代。
- 故意去持久化：状态只在会话内（上下文 + TodoWrite）。进程结束 = 任务结束，不假装跨进程恢复。
- 四层兜底防御：frontmatter 引擎强制 + AGENTS.md 正文注入 + subagent 最小硬核 + `@rules/` 按需手册。
- 引擎层把 `cmd / powershell / pwsh / bash / sh` 及其 `.exe`、`python -c` / `node -e` / `Invoke-Expression` 全部 deny，从底层堵住 shell 套娃和代码注入。
- `received_boundary` 反注入失真：subagent 必须回显本轮收到的边界，主控收证第一步核对，不一致就重注入。
- 失败回环按质性判断：同类错误重复且无实质突破才换路，不靠固定轮数。
- 简单事简单做：能用 L0 直答的不调子 agent，不为流程而流程。

### 与 `opencode-agents-flow` 的差异

flow 是同源姐妹仓库，整体形状一致，但 atlas 在状态模型和防御层级上做了不同取舍。

| 维度 | flow | atlas |
| --- | --- | --- |
| 状态模型 | 三层（决策 + 进度 + 持久 `.kiro-state/`） | 两层（决策 + 进度），故意去持久化 |
| 跨会话恢复 | 快照 + 处理日志 | 不支持，新会话靠按需读磁盘恢复 |
| 规则组织 | AGENTS.md 单文件 | AGENTS.md 主干 + `@rules/*.md` 按需加载 |
| 失败回环 | "最多 3 轮"按 `failure_type` 计数 | 质性判断：`progress_made` 持续为空才换路 |
| 引擎权限 | 标准 ask/deny/allow | 额外 deny 全套 shell launcher 和代码注入入口 |
| 反注入失真 | 不显式 | `received_boundary` 字段校验 |

差异是取舍：flow 适合长周期、可恢复的项目；atlas 适合"会话内闭环、不假装持久化、防御以纪律 + 引擎兜底为主"的工作风格。

### 与主流多 agent 框架的差异

| 维度 | LangGraph / AutoGen / CrewAI 等 | atlas |
| --- | --- | --- |
| 默认路径 | 全图 / 轮询 / 顺序流水线 | 最短可靠路径，复杂度升高才升级 |
| 验证独立性 | 同一循环内的工具调用 | `qa` / `code-reviewer` 独立 frontmatter 权限，不复用 build 结论 |
| 失败处理 | 重试策略 / chat-loop | 质性 `failure_type` + `reflector` 临时 `context_injection`（≤3 条） |
| 状态持久化 | 整图 checkpoint / 聊天历史 | 故意去持久化，承认进程结束 = 任务结束 |
| 防御层级 | 单层 prompt 约束 | 四层兜底（引擎 + 注入 + 最小硬核 + 按需手册） |

### 一眼看懂

```text
用户任务
   |
   v
auto-flash  -- 明确 + 有边界 --> build --> 自检 --> 交付
   |
   +-- 事实不足 -------------> researcher
   +-- 路线/范围不清 --------> decision-planner
   +-- 独立验证 -------------> qa
   +-- 独立审查 -------------> code-reviewer
   +-- 真实 UI/E2E ---------> ui-operator
   +-- 复杂/高风险 ----------> auto-max（主控权移交）
   +-- 反复失败 -------------> reflector

auto-max --> 规划 --> 调研 --> 实现 --> QA --> 审查 --> 可选 UI/E2E --> 门禁交付
```

L0 例外仅限：纯回答、只读分析、版本/路径查询、用户明确极小 demo。除此之外，**任何正式文件修改必须 `build` → `qa` → `code-reviewer` → 主控交付**。

### 仓库结构

```text
opencode.jsonc           # 引擎层权限矩阵
AGENTS.md                # 主干规则 + @rules/ 引用
agents/*.md              # 9 个 agent：auto-flash / auto-max / build / decision-planner /
                         #              researcher / qa / code-reviewer / ui-operator / reflector
rules/*.md               # 8 个按需手册：permission / quality-gates / failure-loop /
                         #               long-task-state / goal-tracking / evidence-pack /
                         #               skill-routing / startup-recovery
skills/*/SKILL.md        # 领域 skills
```

### Agent 角色

| Agent | 角色 | 输出枚举 |
| --- | --- | --- |
| `auto-flash` | 默认轻量主控 | 路由、分派、简洁交付 |
| `auto-max` | 项目级深度编排主控 | 阶段计划、状态、门禁、最终交付 |
| `build` | 唯一执行单元 | `PASS / FAIL / BLOCKED / NOT_COVERED` |
| `decision-planner` | 只读规划参谋 | 边界、停止条件、门禁建议 |
| `researcher` | 只读事实定位 | 带来源的当前事实 |
| `qa` | 独立验证 | `PASS / FAIL / BLOCKED / NOT_COVERED` |
| `code-reviewer` | 独立风险审查 | `PASS / LIMITED_PASS / NEEDS_FIX / BLOCKED` |
| `ui-operator` | 真实 UI/E2E | 浏览器路径、截图、console/network 证据 |
| `reflector` | 失败反思（bash 全 deny） | ≤3 条临时 `context_injection`，不持久化 |

主控只有 `auto-flash` / `auto-max`；其他 agent `task: deny` 锁死，不能横向调度，避免调度环。结论词表互不通用，由 frontmatter + AGENTS.md + 最小硬核三层确保。

### 两层会话内状态

- **决策层**（Long Task State）：主控注入 subagent prompt 的边界与目标，仅在上下文。
- **进度层**（TodoWrite）：主控持有的会话内进度真相，长任务唯一进度载体。

不做持久层是设计选择，不是缺陷：

- 上下文压缩在会话内，压缩后状态仍在；长任务在会话内可靠续跑。
- 进程结束（死机、关闭进程）是不可控情况，不假装能跨进程恢复。
- 任何新会话或上下文压缩后，主控按需读磁盘最新代码，以磁盘实际内容为准。
- `memory` / `handoff` 维持各自原规则，不作为状态层。

### 四层兜底防御

任一层失效仍有兜底，不靠单层 prompt 祈祷。

1. **frontmatter 引擎**：opencode 引擎硬强制 `permission.edit/task/bash`，prompt 无法绕过。
2. **AGENTS.md 正文**：全局规则与权限边界，主控/subagent 上下文常驻。
3. **subagent 最小硬核**：角色身份、专属结论词表、专属机制、角色化二次确认清单。
4. **`@rules/*.md` 按需手册**：主控按任务 Read 后注入 subagent。子会话不自读手册，不注入即失效。

派活时主控按"动作 / 标准 / 流程 / 注意 / 禁区"五要素组织 prompt；涉及 bash / 删除 / 写操作时显式注入 `permission.md` 的 deny 红线和操作判据。

### 失败回环

按 `failure_type` 分类（瞬态 / 逻辑 / 路线 / 事实缺口 / 需求冲突 / 高风险边界）路由到对应角色。是否换路看"有无实质进展"，不靠固定轮数：

```text
progress_made = 本轮是否带来 (新事实 ∪ 缩小范围 ∪ 排除错误路径 ∪ 新可检验假设)
```

只要不同思路真在推进就继续；只有重复同一套路且原地打转才触发 `reflector` → `decision-planner` 换路。`context_injection` ≤ 3 条，仅当前任务有效，不持久化，不能覆盖用户目标 / `AGENTS.md` / 当前文件事实 / 高风险边界。

### 进度风险二分

只在风险上问，不在进度上问。任务边界确定后，安全范围内推进动作全自动，过门禁即自动进下一节，禁止在进度上问"要不要继续"。任务级别无"最多 N 步"上限，自我续跑直到 `completion_definition` 满足或命中风险硬边界。

风险硬边界（即时停问）：不可逆操作、生产变更、删除用户数据、权限越界、`provider/auth/model/API Key`、GitHub mutating、需求实质冲突且无默认方案、同类错误换路后仍不收敛。

### Skills

按任务对象触发，不按上下文长度或笼统复杂度触发。完整路由表见 `@rules/skill-routing.md`。

- opencode 自治：`customize-opencode` / `opencode-agent-designer` / `opencode-skill-designer` / `opencode-model-provider` / `skill-creator`
- 工程方法：`design-grill` / `codebase-architecture` / `diagnose` / `handoff` / `memory`
- NLP / 数据 / 部署：`nlp-modeling` / `data-processing` / `deploy-ops`
- 中文场景专项（atlas 独有）：`hotel-browser-search` / `multi-search-engine`（11 引擎，无 API key）/ `tmwd-cdp-bridge`（本机 Chrome/Edge 控制）

### 安全边界

- 不操作 `.git`（硬性禁令，零例外）。
- 未确认不删除/迁移用户数据，不文件层回滚，不用旧 snapshot 覆盖当前文件。
- 未确认不动生产服务、部署、provider/auth/model/API Key、MCP/plugin 高风险变更。
- 不通过 shell launcher、串联管道、PowerShell 表达式绕过权限。
- 不提交真实 API key、私有 memory、secrets、tokens。

### 质量门禁

- L0：语法、配置格式、frontmatter、Markdown 结构、静态可读性。
- L1：相关单测、lint、typecheck、最小样本验证。
- L2：功能路径、关键调用链、回归路径。
- L3：UI/E2E、训练 dry-run、部署 dry-run、服务健康检查。

除 L0 例外，正式文件修改必须 build → qa → code-reviewer → 交付。QA 和 code-reviewer 必须独立读最新文件并给证据，不复用 build 结论。未覆盖写 NOT_COVERED；环境/权限不足写 BLOCKED；不得伪造 PASS。

### 使用方法

```bash
mkdir -p ~/.config/opencode
cp opencode.jsonc ~/.config/opencode/opencode.jsonc
cp AGENTS.md ~/.config/opencode/AGENTS.md
cp -R agents ~/.config/opencode/agents
cp -R rules ~/.config/opencode/rules
cp -R skills ~/.config/opencode/skills
```

Windows 复制到 `%USERPROFILE%\.config\opencode\` 即可。最小可用 `opencode.jsonc` 骨架：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "snapshot": false,
  "default_agent": "auto-flash",
  "instructions": ["AGENTS.md"],
  "skills": { "paths": ["~/.config/opencode/skills"] },
  "agent": { "plan": { "disable": true } },
  "permission": {
    "bash": {
      "*": "ask",
      "cmd": "deny", "powershell": "deny", "pwsh": "deny", "bash": "deny", "sh": "deny",
      "python -c *": "deny", "node -e *": "deny",
      "Invoke-Expression *": "deny", "Start-Process *": "deny",
      "git *": "deny",
      "*--fix": "deny", "*--write*": "deny", "*--snapshot-update*": "deny"
    }
  }
}
```

完整版（含全部 deny/ask/allow 矩阵）见仓库根目录 `opencode.jsonc`。`agent.plan.disable=true` 仅禁用 opencode 内置 plan agent，不影响 `decision-planner`。

修改 `opencode.jsonc` / `AGENTS.md` / `agents/` / `rules/` / `SKILL.md` 后**必须重启 opencode**，运行中的会话不会热加载。
