# 第二阶段技术报告｜2026-11-28

沿用 `~/Projects/ai-engineering-tools/` 的八个 Codex 角色、Sol/xhigh 主模型、第一阶段备份与合成仓库。没有重装 Codex、重查 Plus 按钮、改登录/支付/速度或修改产品仓库。第四节列出当前唯一需要额外授权的远程边界。

## 1. P0-A · Codex 运行能力：未通过放行前置条件

- 本机 CC Switch `4.0.18` 正在运行。只读取已安装应用的路由模式字段：Claude 为 `proxy`，Codex 为 `direct`。本机回环监听正常。读取探针：`GET /v1/models` 返回 200，未提供可核实目标 GPT 模型；`GET /v1/responses` 返回 426，`OPTIONS /v1/responses` 返回 405 并声明允许 POST、GET、HEAD。固定版本源码显示 Responses 走 Codex 的独立 provider 命名空间，GET 是 WebSocket 入口；所以**协议路由存在，不等于当前 Claude 的授权或上游可供 Codex 使用**。
- 现有 Codex 使用已有 ChatGPT 登录，用户已确认额度耗尽。未有证据表明同一授权和计费能够调用 `gpt-6.2-sol`、`gpt-6.1-terra`、`gpt-6-luna` 的 Responses。在没有确认授权的情况下，不发送生成 POST、不启用 Codex takeover、不填临时模型供应商，更不将 Claude 凭证转用于另一入口。未创建协议代理或自建网关。
- 两套 Codex 的离线配置、Sol/xhigh 声明、八个角色、项目指令隔离均继续通过。**以下全部待真实 Codex 调用：** 主模型及档位回读、八角色推理、复杂度选择、异常升级、主代理核对证据、运行时并发与工作区隔离、意外模型回退。复用[现有真实试题](../tests/runtime-checks.md)。本阶段零次 Codex 生成调用。

## 2. P0-B · Claude Code 原生角色：已安装，运行只部分确认

生效目录 `~/.claude/agents/`，留档副本 `claude/agents/`。终端版为 `2.1.327`，使用[官方 Markdown/YAML 子代理格式](https://code.claude.com/docs/en/sub-agents)。角色职责复用 Codex 模板；工具列表不含 `Agent`，不开放代理递归。读证据的三类角色只允许 `Read/Grep/Glob`，Git 命令由主代理提供限域结果；测试和工程角色需要 Bash 时仍继承宿主的审批和权限，不得把任务提示当成文件系统边界。

| Claude Code 原生角色 | 声明的模型 / 努力等级 |
| --- | --- |
| `eng-explorer`, `eng-test-runner` | `haiku` / `low` |
| `eng-routine-worker` | `sonnet` / `medium` |
| `eng-implementation-worker` | `sonnet` / `high` |
| `eng-engineering-worker`, `eng-independent-reviewer` | `opus` / `high` |
| `eng-advanced-engineer`, `eng-high-risk-reviewer` | `inherit` / `xhigh` |

`inherit` 用于保留高质量主会话模型，不改变主会话本身。配置使用原生别名，而不是猜上游模型 ID。用户配置声明过 Haiku 5.5、Sonnet 5、Opus 5 的别名覆盖；实际测试启动事件曾报 Haiku 5.5 与 Opus 5.5，说明不能以配置别名反推路由结果。无真实模型回包，故不认证精确模型、厂商、费用、思考档位支持或无回退。

| 运行检查 | 证据与判断 |
| --- | --- |
| 终端能否识别自定义角色 | **通过发现检查：** 两次 native `stream-json` 初始化均列出八个 `eng-*`，以 `--agent eng-explorer` 启动的一次选到了 `claude-haiku-5-5`；这是 CLI 初始化选型，不是推理结果。 |
| 终端能否让自定义角色运行 | **未通过：** 同合成夹具、关闭本轮 MCP、禁止保存会话、限制工具和本轮预算。两次退出码 1，只有 `<synthetic>`，`is_error=true`，无模型用量记录，未调用 `Read` 或 `Agent`。第二次用的是现有终端配置的同一回环网关；未改 CC Switch。服务端明细未获得，不能归因为额度、认证或模型不支持。[脱敏运行日志](stage2-claude-smoke.log)保留第二次证据。停止重复尝试。 |
| 当前桌面会话能否调用子代理 | **一个真实推理冒烟通过：** 请求内建通用子代理、指定 `haiku`，它不使用工具并返回预期唯一标记。只说明现有宿主/网关能运行原生子代理，不能证明最终上游 ID、effort 或自定义配置；两个自定义名称在当前会话注册表报未找到，没有模型调用。未启动新桌面会话宣称注册已生效。 |
| 并发控制 | 共用 Skill 默认软约束同时两个。CLI 安装版本支持 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS=2`，已在临时测试进程传入；模型调用未到达 spawn，未实测第三个代理被拒。可按 README 对单次启动启用，不改由 CC Switch 管理且含认证的用户设置。 |
| 动态选角、升级、验收与不重叠写入 | 规则明确、工具列表与源码副本匹配；未让真实自定义子代理执行或写入，仍待运行验收。 |

## 3. P0-C/D · 通用规范与共用 Skill：已实施并回归

- `engineering-standards.md` 是本轮**新制定**的全局 v1.0；七步实施顺序与 E01–E07 七维审查分别定义。轻量、标准、高风险完整三个流程按风险取深度。项目自身规则优先，保留 OutlineSave 正式原文与限定适用范围。
- 只更新原有 `skills/engineering-orchestrator/SKILL.md`。两客户端仍链接同一文件；增加工程意图还原、优先只读消歧、提交与验收报告依赖核对、分档及双客户端角色路由。没有新建第二份 Skill。
- 合成口语案例用实际 Git 输出走查：`master` 为未出生分支，`worktree list` 只列当前夹具，HEAD 无首提交，没有对应加速候选。结论是「没有候选证据，不合并、不假定失败、不篡改工作树」；两个 banner SHA-256 不变。**这是主代理按规范的只读走查，不是证明自动触发或跨模型转写已验收。** Codex `skills/list` 发现更新后的 Skill、离线 prompt-input 区分 sibling 模块及仓库；Claude 桌面确认此次修改后的 Skill 描述可发现。新的分支依赖试题见[验收用例](../tests/runtime-checks.md)。

## 4. P1 · Desktop Commander 与双向协同：定位成功，没有启动

- Plus 及自定义 MCP 入口缺失以用户最新确认记录；不再让用户重复检查。先前固定桥接提交 `535a07dbb7aee887924c53767d985c09d405319d` 仍仅为源码审查结果，没有重下载或启用。
- 此轮根据官方 `remote` 命令精确找到了 `@wonderwhy-er/desktop-commander` **0.3.0** 的现有 npm 缓存，以及权限 0600 的旧设备状态文件，只核对文件存在、权限和包元数据，不读设备凭据。缓存包锁的完整性字段与官方 npm 同名同版相符；没有运行缓存代码或执行新安装。候选原入口是该包的 `dist/index.js` 的 `remote` 子命令。
- 设备当前没有运行进程。现有 `allowedDirectories` **为空**；官方说明目录白名单也不能给终端命令做强隔离。重新上线这份默认配置会恢复到远超合成夹具的访问，且缓存入口在旧会话失效时可能进入新鉴权流程。故保留已配对设备、不启动；不装后台服务、不开 SSH、不建新隧道、不开公网端口、不授权新账号/设备。需要用户批准隔离方式后才恢复；不建议把当前日常 macOS 账号直接上线做试验。
- 已编写[最小双向验收手册](../tests/desktop-commander-runbook.md)：现有连接的同一设备 → 限定合成根 → 真网页 ChatGPT → 原生 `codex exec --json` → 按精确 `thread_id` 继续 → 网页独立读 Diff 与测试证据。不增加工作流服务、任务库或消息服务器。六项网页验收**都未执行**，手工交接也不冒充真网页端到端。

## 5. 完整性与撤销

- [离线回归日志](stage2-static.log)、[完整性与隔离回滚日志](stage2-integrity.log)。四个重点产品仓库的 HEAD/status 指纹、本轮前后 Codex 配置及角色、双端全局指令和规则文件一致。未合并、推送或发布。
- 阶段二备份 `backups/stage2-20261128/` 只保存受改的三份文档、安装清单和校验摘要。阶段二回滚预检通过；临时隔离副本实际应用恢复成功，拒绝覆盖模拟后续更改、保留模拟无关角色。正式配置没有被回滚。阶段一备份与回滚机制保留。
- 凭据没有被输出或复制；未修改 CC Switch、Claude settings.json 或授权文件。主会话继续使用已有 API，另有一个真实内建子代理测试。未新增计费来源；两个失败终端探针无报告用量，不等于能从第三方网关核对账单。精确费用未知。

参考：[Claude Code 子代理](https://code.claude.com/docs/en/sub-agents)、[Claude Code 环境变量](https://code.claude.com/docs/en/env-vars)、[CC Switch 项目](https://github.com/farion1231/cc-switch)、[Desktop Commander 离线排查](https://desktopcommander.app/help/troubleshooting/remote-cant-find-computer)、[Desktop Commander 安全范围](https://desktopcommander.app/help/security-privacy/use-safely-limit-access)。
