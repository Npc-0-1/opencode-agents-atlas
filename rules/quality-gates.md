# 质量门禁与验证层级

> 本手册是质量门禁与验证层级的权威定义,由主控按需 Read 后注入 subagent。

## 验证层级定义

- L0：语法、导入、配置格式、静态可读性、Markdown/frontmatter 结构。
- L1：相关单测、lint、typecheck、最小脚本或最小样本验证。
- L2：功能路径、集成路径、关键调用链或数据流验证。
- L3：训练 dry-run、E2E、部署 dry-run、UI/E2E 等专项验证。

## 执行与质量门禁

- `build` 执行前读取最新目标文件，做最小正确修改，保持用户风格，自测闭环以"重复无实质突破即停"为度（见 @rules/failure-loop.md）；build 自测只作为执行侧证据，不能替代 QA/review。
- L0 例外仅限纯回答、只读分析、版本/路径查询、用户明确极小 demo/临时样例且不进入正式交付；除此之外，任何正式文件修改或新建必须 `build` → `qa` → `code-reviewer` → 主控交付。
- L1 使用轻量 QA/review，聚焦变更文件、静态结构、最小相关验证和明显回归风险；L2 使用标准 QA/review，覆盖关键调用链、配置/路由一致性和回归路径；L3 升级 `auto-max`，拆分专项 QA/UI/E2E/训练/部署验证任务。
- L1 默认最小闭环：主控读取必要上下文 → build 最小修改与自测 → QA 只覆盖变更点和最小相关验证 → code-reviewer 只审变更范围、需求匹配、明显回归、测试缺口和过度修改 → 主控简洁交付。没有事实缺口、路线分歧、跨模块/关键调用链影响、权限/配置路由风险、UI/E2E 风险或同类失败无实质进展时，不额外派 researcher/decision-planner/ui-operator；出现任一升级信号时回到现有 L2/L3/专项路径。agent/skill/权限/路由等配置修改仍按既有 L2 配置/路由口径判断，不一律归为 L1。
- `auto-max` 可把执行复杂度降给 `auto-flash` 或单阶段 `build`，但不得降级质量门禁；阶段交付、子项目合并、非平凡文件修改和 L3 任务必须通过 QA + code-reviewer。
- QA 和 code-reviewer 必须独立给出证据，不复用实现者结论替代判断。

## 验证规则

- 优先运行能覆盖本次改动的最小命令，不为好看堆命令。
- 临时执行/样例验证需报告命令、输出摘要、是否产生临时文件及清理建议。
- 命令不可用、环境缺失或权限受限时，如实报告 BLOCKED / NOT_COVERED。
- 验证失败按"同类错误重复无实质突破即停"判断（标准见 @rules/failure-loop.md），不做原地打转的盲修。
- build 自测只是执行侧证据；除 L0 例外外，任何正式文件修改或新建都不能用 build 自测替代 QA/review。
- 输出必须建议 QA 重点和 code-reviewer 重点，按 L1/L2/L3 标明建议验证/审查深度。
- 允许缩小验证范围、记录 NOT_COVERED/BLOCKED 或请求 handoff；禁止把慢命令、未运行验证、未审查路径写成 PASS。

## 细节覆盖门禁

- 正式交付除 completion_definition 外也要覆盖 detail_requirements(字段定义见 @rules/long-task-state.md);Delivery Coverage Gate 定义见 @rules/goal-tracking.md D.4。
- QA 验证本节涉及的 detail_requirements 子项必须有覆盖证据;缺覆盖证据不得 PASS,只能 NOT_COVERED 或 BLOCKED。
- code-reviewer 审查需求匹配时必须按 detail_requirements 逐条核对;缺细节覆盖证据不得 PASS,只能 LIMITED_PASS、NEEDS_FIX 或 BLOCKED。
- build 证据包须回传 detail_requirements_coverage(字段定义见 @rules/evidence-pack.md);本节未触及的细节标 NOT_APPLICABLE 并说明原因,不得隐式跳过。
