# 统一证据包与失败回环字段

> 本手册是统一证据包与失败回环字段的权威定义,由主控按需 Read 后注入 subagent。

## 统一证据包

- 统一证据包：source_agent、objective、read_scope、changed_files、actions、commands、validation_level、result、not_covered、residual_risk、next_action、received_boundary、pending_clarifications(可选)。
  - `received_boundary`：echo-back 字段。交付链 subagent(build/qa/code-reviewer/ui-operator)回显本轮实际收到的边界——objective、allowed_scope、forbidden_scope、completion_definition 子项;不复述全文,只回显「我据以执行的边界」。
  - `pending_clarifications`(可选)：执行中意图歧义记录。仅当意图歧义达到「按最合理默认继续将导致任务偏离正轨且后续难以扭转」时记录;普通拿不准、可自愈的小偏离不记录,仍按最合理默认继续推进。每条含:歧义点、已采用的默认、若默认错的影响面与可扭转性。subagent 不直接问用户,只回传给主控。
- 主控收证第一步核对 received_boundary 与本轮注入的边界是否一致;不一致即注入失真(漏注入/误提炼/被压缩),主控重注入边界并回派,不基于失真边界继续。received_boundary 只在当前上下文流转,不写 memory/handoff,不持久化。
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
