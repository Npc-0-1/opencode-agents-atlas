# Skill 路由全表

> 本手册是 Skill 路由全表的权威定义。主控涉及 skill 判断时按需 Read 本表，形成本轮 `skill_decision`（`none` 或 `selected` + reason + reroute_condition）并在派活时注入 subagent。subagent 默认消费该决策，不因已有明确决策重复读取全表；仅当主控未提供 skill_decision 且缺口影响本职职责，或任务对象明显偏离既定边界时，才补读本表并向主控回报路由建议，不自行扩大范围。

- `AGENTS.md` 是 agent/skill 路由与权限边界的权威源；agent 文件只保留摘要，不得与 AGENTS.md 冲突。`agent.plan.disable=true` 仅禁用 opencode 内置 plan agent，不影响 `decision-planner`。
- `customize-opencode`：仅涉及 opencode 通用配置、AGENTS.md 总规则、plugins、MCP、权限 schema 时使用；agent 文件设计/审计用 `opencode-agent-designer`，skills 目录治理用 `opencode-skill-designer`，provider/auth/model/API Key 用 `opencode-model-provider`。系统内置 skill，本地没有对应目录也属于正常情况，不要手动补建同名 skill。
- `opencode-agent-designer`：涉及创建、修改、审计、整理或评估 opencode agent 文件，包含职责边界、mode、权限、协同链路、agent-skill 路由、auto-flash/auto-max 编排适配、decision-planner/QA/code-reviewer 门禁时使用；通用 opencode 配置、AGENTS.md 总规则、plugins、MCP 仍使用 `customize-opencode`；provider/auth/model/API Key 使用 `opencode-model-provider`；通用 skill 创建/更新使用 `skill-creator`。
- `opencode-skill-designer`：涉及扫描、检测、评估、整理或治理 opencode skills 目录时使用，包含空壳 skill 检测、AGENTS.md 路由与实际 skill 一致性检查、未注册 skill 识别、skill 职责重叠评估、description 触发质量评估；单个 skill 创建/更新仍使用 `skill-creator`；agent 治理使用 `opencode-agent-designer`；opencode 配置格式使用 `customize-opencode`。
- `auto-max` 和 `auto-flash` 按任务触发规则评估 skills 是否需要介入，不因长项目或普通编码默认加载无关 skill。
- `opencode-model-provider`：涉及新增、删除、重命名、修改自定义模型 provider、auth.json、API Key 管理、模型能力配置、default model、variants、provider 排障时使用；非 provider 配置不要使用。写入、删除、迁移、default model、variants、API Key/auth 变更必须授权或 ASK/BLOCKED。
- 当前个人配置中 `provider.*.options.apiKey` 允许明文保存；除非用户明确要求，不主动迁移、不作为风险项、不在报告中输出具体 key。
- `memory`：涉及历史偏好、技术决策、架构选择、超参数配置、项目状态、问题根因、用户明确说"记住/保存/记一下/之前说过/回忆"时使用。
- `handoff`：涉及会话交接、上下文压缩、给下一个 agent/未来会话保留当前状态、决策、文件、阻塞和下一步时使用；不要当作长期记忆。
- `nlp-modeling`：涉及 BERT 预训练、文本匹配、句对分类、Cross-Encoder、hard negative、训练评估、微调、模型结构设计时使用。
- `data-processing`：涉及 CSV、Excel、JSONL、TXT、pandas、数据清洗、去重、标签检查、类别平衡、数据切分、采样、格式转换、NLP 文本匹配数据准备时使用。
- 复杂 bug、失败测试、异常报错、行为不符合预期、性能回退、flaky 问题不再单独 skill，回到 agents 链路：事实不清用 `researcher` 定位，修复用 `build`，独立验证用 `qa`，风险审查用 `code-reviewer`，连续失败或同类错误重复用 `reflector` + `decision-planner`；只读角色只复现和收集根因证据，不直接改代码。
- `codebase-architecture`：涉及代码架构分析、模块边界、重构机会、可测试性、耦合问题、解释代码整体结构或“从架构上看”时使用。
- `design-grill`：涉及压测方案、设计评审、功能想法、架构决策、PRD、模糊需求澄清时使用；一次只问一个关键问题。
- `deploy-ops`：涉及 Docker、服务管理、systemd/supervisor、部署/服务/服务器运行相关环境配置、部署验证、日志检查、健康检查、服务器运维时使用。
- `skill-creator`：涉及创建或更新 skill、设计 skill 结构、frontmatter、触发描述、资源组织时使用。
- `multi-search-engine`：涉及多引擎联网搜索（Bing CN/INT、Baidu、360、Sogou、微信、神马、Bilibili 视频、Mojeek、Marginalia、Yandex）且无 API Key、无 cookie 时使用；当 `websearch` 不可用时优先用此 skill 经 `webfetch` 抓具体 URL。
- `hotel-browser-search`：涉及酒店/物业/房型搜索、酒店/房型去重、重复或相同酒店识别、OTA 信息采集（地址/电话/坐标/评分/评论/房型/房价）和跨平台身份核实时使用。
- `tmwd-cdp-bridge`：涉及控制本地 Chrome/Edge 浏览器（通过 MV3 扩展）、检查已登录 tab、在页面执行 JS、查询浏览器会话、CDP 回退、桥接状态恢复或通过本地 HTTP RPC 验证浏览器自动化时使用；UI/E2E 专项验证仍由 `ui-operator` 主导。
