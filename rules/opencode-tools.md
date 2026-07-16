# opencode 内置工具规则

本文件经 opencode.jsonc 的 instructions 全局注入所有 agent，明确 opencode 内置工具清单与调用方式，杜绝"该用结构化工具却在正文手写"的断链。

## 内置工具表

| 工具 | 作用 | 触发场景 | 可用条件 |
|------|------|----------|----------|
| bash | 执行 shell 命令 | 运行命令、脚本、构建、git 查询 | 默认可用，权限归 bash |
| read | 读取文件内容 | 读代码、配置、日志 | 默认可用，权限 read |
| write | 新建或覆盖文件 | 创建新文件、整文件改写 | 默认可用，权限 edit |
| edit | 精确字符串替换改文件 | 改现有文件片段 | 默认可用，权限 edit |
| glob | 文件名模式匹配 | 按名字找文件 | 默认可用，权限 glob |
| grep | 正则搜文件内容 | 按内容找代码 | 默认可用，权限 grep |
| apply_patch | 应用补丁，可增/删/改/移动文件 | 整文件级增删改、重命名 | 默认可用，权限 edit |
| skill | 加载 SKILL.md 指令 | 触发专项技能工作流 | 默认可用，权限 skill |
| todowrite | 写任务清单 | 多步任务进度跟踪 | 默认可用，权限 todowrite；subagent 默认关闭 |
| webfetch | 抓取指定 URL 内容 | 读网页、文档、接口 | 默认可用，权限 webfetch |
| question | 向用户提结构化选择题 | 提问、给选项、ASK 确认、方向选择 | 默认可用，权限 question |
| lsp | LSP 代码智能（定义跳转、引用、诊断） | 精确代码符号查询 | 需环境变量 OPENCODE_EXPERIMENTAL_LSP_TOOL=true |
| websearch | Exa AI 联网搜索 | 全网搜索 | 需 OpenCode 官方 provider 或 OPENCODE_ENABLE_EXA=1；当前第三方中转环境默认不可用 |
| task | 派遣 subagent | 委托子 agent 执行 | 默认可用 |

另有 MCP 工具按用户配置挂载（当前已配 playwright_* 一组）。

## 强绑定规则（硬性要求）

凡是需要"向用户提问、给出选项、做 ASK 确认、让用户在多个方向间选择"的场景，**必须调用 `question` 工具**发起结构化提问，而不是在回复正文里手写问题列表让用户回答。这是硬性要求，不得用手写文本替代工具调用。

## question 调用 schema

顶层参数 `questions` 是**数组**（不是 JSON 字符串）。每个元素字段：

- `question`：string，完整问题
- `header`：string，≤30 字符短标题
- `options`：数组，每项是 `{ label, description }`
- `multiple`：可选 bool，true 允许多选
- `custom`：可选 bool，默认启用；启用时系统自动追加"输入自己的答案"选项，故不要在 options 里自行加"其他/Other"兜底项

最小正确调用范例：

```json
{
  "questions": [
    {
      "question": "选择哪种实现方案？",
      "header": "实现方案",
      "options": [
        { "label": "方案A", "description": "直接微调开源模型" },
        { "label": "方案B", "description": "自研模型从头训练" }
      ],
      "multiple": false
    }
  ]
}
```

`questions` 必须是真正的数组结构，不是字符串。传成字符串会导致工具调用失败，常被误判为"工具不存在"。

## 条件工具警示

- `websearch`：当前第三方中转 provider 环境默认不可用，不要尝试调用。需要联网搜索时用 `webfetch` 抓取具体 URL 替代，或告知用户。
- `lsp`：需环境变量 `OPENCODE_EXPERIMENTAL_LSP_TOOL=true`，默认不可用。调用不可用工具会失败。

## 补充提示

- `apply_patch` 可做整文件级增/删/改/重命名，是 edit/write 之外的选项。
- `todowrite` 在 subagent 默认关闭，子 agent 不持有任务清单。
