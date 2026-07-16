# 目标驱动与偏离自愈

> 本手册是目标驱动机制(开工契约、目标锚定、偏离自愈)的权威定义,由主控按需 Read 后注入 subagent。

## A. 开工五步契约(开工前,主控执行)

长任务开工前主控必须走完五步,澄清门通过后才动手。原则:宁可开工前多问一轮,绝不中途或收尾才发现偏离。

1. 目标解析:把用户目标拆成可验证的 completion_definition 子项,尽量表达为可跑命令、可检验 artifact 或可观察断言;无法机械验证的子项显式标注验证方式与验收人(qa/code-reviewer/ui-operator)。同步把用户给出的细节要求(命名、字段名、口径、词表、风格、边界条件、暂缓项、不要做什么、必须保留的写法等)逐条落入 detail_requirements(字段定义见 @rules/long-task-state.md),与 completion_definition 一起作为 TodoWrite 置顶锚定内容流转;开工后追加的新细节也同步更新,不漏不并入 completion_definition。
2. 需求探查:用 design-grill 把隐含假设、边界、非目标(明确不做什么)一次问全,不挤牙膏;探查得到的细节同步更新 detail_requirements。
3. 任务拆解:拆成里程碑,每个里程碑有交付物和验收标准;拆解结果直接落成结构化 TodoWrite 树。单 todo 粒度契约(下界,作为拆解参考非僵化卡尺):① 单次 subagent 调度可完成,不需中途交还;② 映射单一 completion_definition 子项,不跨子项;③ 可独立验证,有明确 L0-L3 验证落点;④ 失败可收敛到自身边界,不污染其它 todo。切片方向默认倾向垂直切片(端到端可独立验证的薄片)而非水平切片(按文件/按层),便于尽早验证和定位失败;数据清洗→训练等天然分层场景可用水平切片,说明理由即可,不强制。
4. 偏离预判:提前列出可能的决策分叉和偏航点,前置确认。
5. 落成决策层 Long Task State(objective/completion_definition/detail_requirements/non_negotiables)+ 初始 TodoWrite 树;澄清门通过后才开工。

## B. 执行中目标锚定注入(每次派 subagent)

主控派活的 Task prompt 除常规字段外,必须显式带:

- 本节如何服务总目标(为什么做这一节)。
- 本节绝不能碰什么(边界)。
- 本节涉及的 detail_requirements 子项(命名/字段/口径/边界/暂缓项等具体值),与 LTS 决策摘要并列下发;子 agent 的 received_boundary 必须回显这些细节口径,主控收证时核对是否失真。

目的:让 subagent 不只盯局部任务,理解自己在大目标中的位置,并把用户细节要求带到执行末端。

## C. 偏离自愈(收证后/阶段切换,主控常驻自检)

- 主控每次收回 subagent 结果做轻量自检:这步结果还朝向 completion_definition 吗?有没有范围悄悄扩大、有没有某个目标子项被默默放弃?
- 处置原则:发现偏离时默认自动重排并继续执行,只要还能把任务慢慢扭转回目标,即使花更多时间也由模型自行处理,不打断用户。只有彻底无法扭转的局面才立刻提醒用户——completion_definition 某子项被证明根本不可达、需求实质冲突且无默认解、命中高风险硬边界。
- 意图歧义升格:执行中遇开工没预见的意图歧义,默认按最合理理解继续推进并记入 pending_clarifications(定义见 @rules/evidence-pack.md);仅当「按默认继续将偏离正轨且难以扭转」才升格为风险问题,按里程碑边界或影响下一步决策(先到)批量补问,与 @rules/failure-loop.md 升格触发口径第④类对齐。这是无法扭转正轨时的无奈之举,非常规通道,可自愈的歧义仍自愈不问。
- 这是"进度不问、风险才问"二分原则的延伸:目标小偏离 = 进度问题 = 自愈;目标不可达 = 风险问题 = 提醒。
- 目标退化检测(目标漂移/完成定义缺失/范围扩大/门禁弱化/not_covered 被忽略/未完成却 ACCEPT)是主控常驻习惯,每次收证和阶段切换都查,不再只等 reflector 失败时或 code-reviewer 里程碑时才查。

## D. Goal Anchor 与 Goal Satisfaction Gate

> 把"Long Task + Goal"升级为强自治闭环：用户表达目标后默认进入 Goal Mode，主控自行发现问题、自行寻找方法、自行调度子 agent、自行重排、自行验证、自行追加优化 todo，直到 GOAL_ACCEPTED/GOAL_SATURATED/GOAL_BLOCKED 才停机回报。

### D.1 触发条件

- 长任务建立 Long Task State 时同步建立 Goal Anchor，作为本任务"方向与停止条件"的单一锚点。
- 用户强目标语义按 strong 处理：「目标是」「直到」「必须达到」「不要停直到」「持续优化」「做到最好」「极致」「打满」等表达。
- 不触发：纯只读分析、L0 例外、用户明确临时 demo/样例、单轮纯回答。

### D.2 Goal Anchor 字段(会话内、不持久化)

Goal Anchor 与 Long Task State 一同作为 TodoWrite 置顶锚定条目维持,获得抗压缩能力;字段仅在当前上下文流转,不写 memory/handoff、不持久化。与 LTS 核心字段共享同一事实、不双份维护。

- status: active | paused | cleared
- strength: inferred | explicit | strong
- objective: 用户目标的最简表达,与 LTS.objective 单一来源
- expected_outcome: 用户期望看到的最终态(可观察/可验证表达)
- completion_definition: 与 LTS.completion_definition 同源,不双份维护
- non_negotiables: 与 LTS.non_negotiables 同源
- forbidden_scope: 与 LTS.forbidden_scope 同源
- optimization_policy:
  - auto_continue: true | false (strong 默认 true)
  - stop_when: 显式停机条件清单(到达即落 SATURATED/ACCEPTED)

### D.3 Goal 状态词表

最终停机只能是 ACCEPTED / SATURATED / BLOCKED 三者之一,其它为过程态。

- GOAL_NOT_REACHED: 基线尚未达成,继续执行循环。
- GOAL_BASELINE_REACHED: completion_definition 子项全部达成,但仍存在 optimization_gap。
- GOAL_OPTIMIZING: 基线已达且主控自动追加优化 todo,执行循环中。
- GOAL_SATURATED: 已无明确、安全、可验证、服务原 goal 的优化空间;停机交付。
- GOAL_BLOCKED: 命中风险硬边界或目标证明不可达;ASK/BLOCKED 回报用户。
- GOAL_ACCEPTED: 用户表达目标已全部达成且无 optimization_gap;停机交付。

### D.4 Goal Satisfaction Gate 与 Delivery Coverage Gate(主控最终交付前必过)

最终交付前必须先过 Delivery Coverage Gate,再跑 Goal Satisfaction Gate;两道门并列存在,缺任一不可落 ACCEPTED/SATURATED。

#### Delivery Coverage Gate(细节覆盖门禁)

无论 Goal Mode 是否启用,只要 detail_requirements 非空,最终交付前主控必须对 detail_requirements 逐条核对,状态枚举至少覆盖:

- DONE: 已落地,有证据(改动位置/QA 命令/review 结论支撑)。
- NOT_COVERED: 本轮未实现,如实标注原因和影响。
- BLOCKED: 受高风险边界或外部条件阻塞,标注阻塞点。
- DEFERRED: 主控/用户明确暂缓,标注暂缓依据。

纪律:

- 未逐条核对、或存在未标注状态的条目,即视为隐式漏项,不得 ACCEPT,只能续跑、回环、ASK 或 BLOCKED。
- QA/code-reviewer 收证时必须能从证据包里看到本轮涉及的 detail_requirements 覆盖证据;缺细节覆盖证据时按各自结论纪律降级(QA→NOT_COVERED/BLOCKED;code-reviewer→LIMITED_PASS/NEEDS_FIX/BLOCKED),不得 PASS。
- 派活注入和 subagent 的 received_boundary 必须包含本节涉及的 detail_requirements 子项;不一致即注入失真,主控重注入并回派。

#### Goal Satisfaction Gate

6 项判定全部 AND,任一未过即不可落 ACCEPTED/SATURATED,只能续跑或 BLOCKED:

1. completion_definition 子项全覆盖,逐条有证据。
2. expected_outcome 有独立证据(QA/code-reviewer/ui-operator 或可观察 artifact)。
3. non_negotiables 无破坏。
4. forbidden_scope 无越界。
5. QA + code-reviewer 已独立覆盖(除 L0 例外)。
6. optimization_gap 四要素 AND 判定:明确(有具体目标项) + 安全(不破坏 non_negotiables/forbidden_scope/已通过验证) + 可验证(有明确验收方式) + 服务原 goal(不是另起新目标)。
   - 存在 optimization_gap 且 strength=strong: 必须续跑(GOAL_OPTIMIZING),自动追加优化 todo,不停机。
   - 不存在 optimization_gap: 落 GOAL_SATURATED 交付。

### D.5 与 A/B/C 段衔接

- A 段第 5 步落 Long Task State 时同步落 Goal Anchor,与 LTS 核心字段共享同一事实,不双份维护。
- B 段派活注入除常规字段外,加一行 Goal Anchor 摘要(objective / expected_outcome / non_negotiables / forbidden_scope / 当前 Goal 状态),与 LTS 决策摘要并列;同时把本节涉及的 detail_requirements 子项随注入下发,subagent 的 received_boundary 必须回显。
- C 段偏离自检扩一项:是否仍贴合 Goal Anchor、是否漏识别 optimization_gap(把基线达成当用户目标交付即为漏识别)、是否存在 detail_requirements 隐式漏项(本应落地的细节被默默跳过)。

### D.6 强自治(Goal Mode 用户不介入)

Goal Mode 下主控自行闭环,默认不在进度上问、不打断用户:

- 自行发现问题、自行寻找方法、自行调度子 agent、自行重排、自行验证、自行追加优化 todo。
- 进度上不问"要不要继续"、不问"是否满意"、不问"还要不要优化",由主控按 Goal Satisfaction Gate 自决。
- 仅在以下风险硬边界 ASK/BLOCKED,与 AGENTS.md §5 权限与确认边界、@rules/failure-loop.md 升格触发口径①-④ 对齐:
  - 恢复/撤销/回滚、敏感备份。
  - provider/auth/model/API Key、default model、variants。
  - 生产部署、持久后台服务、删除用户数据、GitHub mutating、MCP/plugin 高风险变更。
  - 需求实质冲突且无默认解。
  - 必须扩大 forbidden_scope 才能继续。
  - 成功标准不可判定。
  - 目标证明不可达。
  - @rules/failure-loop.md 升格触发口径①-④。

### D.7 parallel_lanes 兼容

Goal Anchor 是任务级单一锚点,parallel_lanes 不引入函数级/类级/片段级并行:

- 各 lane 仍各自 build → qa → code-reviewer,lane_boundary 与 actual_changed_files 不变。
- 所有 lane 的 integration QA/review 全部 PASS 后,再跑 Goal Satisfaction Gate。
- 无 parallel_lanes 时旧串行 build → qa → code-reviewer 直接接 Gate,不破坏旧门禁链。
