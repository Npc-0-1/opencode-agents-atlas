# 统一证据包与失败回环字段

> 本手册是统一证据包与失败回环字段的权威定义,由主控按需 Read 后注入 subagent。

## 统一证据包

- 统一证据包：source_agent、objective、read_scope、changed_files、actions、commands、validation_level、result、not_covered、residual_risk、next_action、received_boundary、detail_requirements_coverage、pending_clarifications(可选)。
  - Goal Mode 启用时追加 4 个可选字段(未启用省略,不破坏旧字段;Goal Anchor 定义见 @rules/goal-tracking.md D 段):
    - `goal_alignment`: aligned / drift / unknown。本轮交付是否仍贴合 Goal Anchor。
    - `baseline_or_goal`: baseline / goal / partial。本轮覆盖的是基线达成、目标态达成,还是部分。
    - `optimization_gap`: none 或 { 明确 / 安全 / 可验证 / 服务原 goal 四要素证据 }。
    - `stop_state_recommendation`: GOAL_NOT_REACHED / GOAL_BASELINE_REACHED / GOAL_OPTIMIZING / GOAL_SATURATED / GOAL_BLOCKED / GOAL_ACCEPTED。仅建议,不替代主控 Goal Satisfaction Gate 判定。
  - `received_boundary`：echo-back 字段。交付链 subagent(build/qa/code-reviewer/ui-operator)回显本轮实际收到的边界——objective、allowed_scope、forbidden_scope、completion_definition 子项、本节涉及的 detail_requirements 子项与覆盖口径;不复述全文,只回显「我据以执行的边界」。
  - `detail_requirements_coverage`：本轮涉及的 detail_requirements 子项逐条状态(DONE / NOT_COVERED / BLOCKED / DEFERRED)+ 一句话证据指针(改动位置/命令/审查结论)。本节未触及该细节时标 NOT_APPLICABLE 并说明原因。无 detail_requirements 时本字段可省略。
  - `pending_clarifications`(可选)：执行中意图歧义记录。仅当意图歧义达到「按最合理默认继续将导致任务偏离正轨且后续难以扭转」时记录;普通拿不准、可自愈的小偏离不记录,仍按最合理默认继续推进。每条含:歧义点、已采用的默认、若默认错的影响面与可扭转性。subagent 不直接问用户,只回传给主控。
- 主控收证第一步核对 received_boundary 与本轮注入的边界是否一致;不一致即注入失真(漏注入/误提炼/被压缩),主控重注入边界并回派,不基于失真边界继续。received_boundary 包含的 detail_requirements 子项与覆盖口径同样核对;失真即回派。received_boundary 只在当前上下文流转,不写 memory/handoff,不持久化。Goal Mode 启用时同时核 `goal_alignment` 是否 drift,drift 即进入偏离自愈或重排,不基于 drift 推进交付。
- 主控收集各 subagent 回传的 pending_clarifications,不立即逐条问;攒到里程碑边界,或累积歧义已影响下一步决策时(两者先到),整理成一次批量补问。这是开工 design-grill 一次问全的执行期补充,是无法扭转任务正轨时的无奈之举,非常规通道——高门槛,不削弱「进度不问、过门禁自动推进」。pending_clarifications 只在当前上下文流转,不持久化。

## 失败闭环固定字段

- 失败闭环固定字段(去持久层与死计数后的唯一权威,qa/code-reviewer 对齐此集)：failure_type、evidence、progress_made、fix_scope、recheck、stop_condition、recommended_loop_target。
  - `failure_type`：处置分类(瞬态/逻辑/路线/事实缺口),决定回环对象,只在当前上下文用,不落盘。
  - `evidence`：本轮失败的客观证据(命令输出摘要、报错、断言失败)。
  - `progress_made`：本轮是否有实质进展——新事实 / 缩小范围 / 排除一条错误路径 / 产生新可检验假设;无任一项即视为原地打转。
  - `fix_scope`：本轮修复触及的范围。
  - `recheck`：本轮如何复验、复验结果。
  - `stop_condition`：到达何种条件即停止盲修(同类错误重复且 progress_made 持续为空)。
  - `recommended_loop_target`：建议下一步交给谁(build 继续 / reflector 换思路 / decision-planner 重排 / researcher 补事实 / ASK / BLOCKED)。

## 收证纪律

- 允许缩小验证范围、记录 NOT_COVERED/BLOCKED 或请求 handoff；禁止把慢命令、未运行验证、未审查路径写成 PASS。
