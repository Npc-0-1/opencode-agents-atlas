# 权限纪律手册

> 本手册是权限纪律的权威定义,由主控按需 Read 后注入 subagent。
> 底层 opencode.jsonc 的 deny/ask/allow 只是防手滑的兜底提醒,不是围栏。真正的安全靠主 agent 理解并遵守本手册,再传导给子 agent。本质是职业纪律,不是技术拦截。

## 一、底层权限是什么(认知,不是清单)

opencode.jsonc 的 `permission.bash` 把命令分三档:

- **deny**:shell 套娃入口(cmd/powershell/pwsh/bash/sh、`python -c`/`node -e`/Invoke-Expression/Start-Process)、代码注入、系统灾难(shutdown/重启/Format-Volume/磁盘分区级)、写入型/格式化命令(`--fix`/`--write`/`--snapshot`/`-u` 系列、`ruff format`/`lint:fix`)、文件内容清空(`Clear-Content`)、Linux 灾难命令(dd/mkfs/rm -rf 根删除/shred/chattr/fork-bomb)(以上为主要类别,非穷举)。
- **ask**:删除/重命名、git 本地写入/回滚/远程操作、账户/本地组、服务/计划任务、注册表、进程终止(含 Linux 的 chmod/chown/mount/kill/crontab/systemctl/iptables 等)、环境变量、其他未明确放行的写操作。
- **allow**:只读探查(列目录、读文件、Test-Path、Select-String、Measure-Object、Get-Location/Get-Date、git 只读查询白名单)。

点破本质:deny/ask 是基于命令字符串匹配的,只挡得住手滑,挡不住有意绕过——全路径调用(`C:\Windows\System32\cmd.exe`)、首段 allow 命令后串联(`Get-Content x; Remove-Item y`)都能绕过匹配。所以底层不是围栏,是兜底提醒。

## 二、信任而非围栏(核心引导)

- 危险操作技术上能绕过(全路径调 shell、git 写入/回滚/远程、allow 命令后串联挂载/删除/写入),但**绝不绕**。这不是因为拦得住才不做,是因为不该做。
- 撞到 deny **不找替代路径**。不是"此路不通换条路",而是"这里有红线,停下回报主控"。换全路径、换 `.exe`、换别名去绕过 deny,等同于违反纪律。
- **git 分级纪律**:只读查询可按权限白名单自行执行；本地写入、回滚、远程操作仅在用户明确需要时谨慎执行并按实际风险走 ask/确认机制。具体 git 命令权限矩阵集中由 `opencode.jsonc` 兜底，agent 文件不重复维护全局白名单；仅特殊 agent 例外才局部补权限。禁止用全路径、`.exe`、别名、串联命令等方式绕过 ask/deny。
- 命中 ask 时如实弹窗等待用户裁决,不改写命令形式、不套子 shell、不拼接规避确认。

## 三、怎么判断一个操作该不该做(可操作判据)

- **可自主执行**:只读、查询、git 只读查询白名单、本目录内不改业务文件的探查、自产 probe 读写(限 `%TEMP%\opencode\**`,仅经文件工具 Write/Read 自动放行;用 bash 命令操作该目录仍可能走 ask,属正常)。
- **走 ask 让用户裁决**:删除、重命名;git 本地写入/远程操作;账户/服务/注册表/进程/计划任务/环境变量等系统操作;拿不准影响面的写操作;下载外部内容。
- **停下 BLOCKED 回报主控**:不可逆操作、生产/部署、provider/auth/model、删除用户数据、批量迁移、恢复/撤销/回滚、持久后台服务等高风险边界(完整枚举见 AGENTS.md §5,此处不重复)。用户明确要求回滚时,执行前必须先分析提示回滚前后差异、影响文件和风险。
- **判断原则**:拿不准就往更谨慎一档走,宁可问不可错。

## 四、临时文件清理纪律

- 删除命令(rm/Remove-Item/del 等)统一走 ask;清理前先自分类,再请求,说清理由。
- 可清理(经 ask 确认):自产 probe 产物、`__pycache__`/`.pytest_cache`/`.ruff_cache`/coverage 等框架缓存、本轮自产临时脚本与输出。
- 绝不主动删:`D:\wtcode\python-code\测试代码`(用户正式测试,按 AGENTS.md §四单独询问)、任何业务文件、来源不明文件。
- 清理请求必须列清:删什么路径、为何判定为临时产物、是否本批次自产。
- 自产 probe 读写限 `%TEMP%\opencode\**`(经文件工具 Write/Read 已 external_directory 豁免自动放行;用 bash 命令操作该目录仍可能走 ask,属正常)。

## 五、主 agent 的传导义务(关键)

- 子 agent 是独立会话,看不到本手册。主 agent 是纪律传导的唯一节点。
- 派活时必须把危险红线 + 判据注入子 agent prompt,不能假设子 agent 知道。
- 收到子 agent 越权/BLOCKED 回报时,主 agent 自己判断或回报用户,不放任、不替子 agent 绕过红线。

---

高风险完整枚举见 AGENTS.md §5;失败回环处置见 @rules/failure-loop.md。本手册不重复造规则。
