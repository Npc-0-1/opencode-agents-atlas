# Long Task State 与状态字段规范

> 本手册是 Long Task State 与状态字段的权威定义,由主控按需 Read 后注入 subagent。

## 两层状态模型

- 两层状态模型,两层都围绕目标:
  - 决策层 = 上下文内 Long Task State(派子 agent 时注入的决策摘要,字段限于 objective、completion_definition、non_negotiables、allowed_scope、forbidden_scope、current_phase、quality_gates、done、not_covered、blocked、next_action)。
  - 进度层 = 会话内 TodoWrite(会话内可见进度真相,长任务唯一进度载体;目标拆解直接落成结构化 todo 树)。
- 两层关系:Long Task State 是注入子 agent 的决策摘要,TodoWrite 是会话内进度真相;字段按用途承接,非逐字一一对应。每条 todo 应能追溯到它服务哪个 completion_definition 子项;单 todo 粒度契约(单次可完成/映射单一子项/可独立验证/失败可收敛)与垂直切片默认倾向见 @rules/goal-tracking.md A 段第 3 步。
- 决策层抗压缩锚定:进度层 TodoWrite 受工具态保护、上下文压缩后仍在;决策层 Long Task State 纯靠上下文记忆,压缩时最先损坏。故将决策层核心字段(objective、completion_definition、non_negotiables、forbidden_scope)作为 TodoWrite 置顶锚定条目同步维持,使决策层获得与进度层一致的抗压缩能力。该锚定仍属会话内,不写 memory/handoff,不持久化;压缩或新会话后主控重申 Long Task State 时以该置顶锚定条目为准校正,避免基于损坏的记忆副本继续。
- Long Task State 决策摘要只在当前上下文流转,不做复杂账本。memory(长期技术记忆)和 handoff(会话交接)维持原规则,仅在各自触发条件下使用。
- 长任务开始、派发 build 前、QA 前、review 前、失败回环前、阶段切换前、最终交付前、上下文明显变长时,主控短重申 Long Task State;未满足 completion_definition 不得 ACCEPT,只能继续、拆阶段、回环、重排、ASK、BLOCKED 或 handoff。

## completion_definition 可验证化

- completion_definition 尽量表达为可跑命令、可检验 artifact 或可观察断言(如"X 命令退出码 0""Y 文件含 N 条记录""Z 测试全绿");无法机械验证的目标须显式标注验证方式与验收人(qa/code-reviewer/ui-operator)。
