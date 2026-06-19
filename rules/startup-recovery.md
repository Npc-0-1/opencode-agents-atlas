# 会话内状态维持与最新代码读取

> 本手册是会话内状态维持与 TodoWrite 接入的权威定义,由主控按需 Read 后注入 subagent。

## 会话内状态维持

- 任务状态只在会话内维持:靠上下文 + TodoWrite。上下文压缩发生在会话内,压缩后状态仍在,长任务在会话内可靠续跑。
- 接受进程结束后任务不可续跑:死机、关闭进程 = 不可控情况,不做冗余持久化处理,不假装能跨进程恢复。
- 新会话、上下文压缩后,主控动手前必须按需读磁盘最新代码(这条是"最新代码读取"纪律,与状态维持无关,始终保留):按任务波及面确定重读范围,以磁盘实际内容为准。
- 用户提出新需求或察觉代码已变时,按改动情况确定重读范围,必要时重核 completion_definition 是否仍成立。

## TodoWrite 接入

- TodoWrite 是会话内进度真相,长任务唯一进度载体;复杂/多阶段任务由主控持有并驱动,目标拆解直接落成结构化 todo 树。
- 子 agent(build/qa/code-reviewer 等)是独立会话,看不到主控 todo,不持有 todo。
- 决策层核心字段(objective、completion_definition、non_negotiables、forbidden_scope)作为 TodoWrite 置顶锚定条目同步维持,使决策层与进度层一样抗上下文压缩;仍属会话内、不持久化,压缩或新会话后以该置顶条目校正重申的 Long Task State(机制定义见 @rules/long-task-state.md)。
