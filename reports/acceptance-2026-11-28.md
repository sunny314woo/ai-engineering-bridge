# AI 工程基础设施｜交付验收（2026-11-28）

**P0：已安装，静态验收通过；实际推理与调度待验。P1：固定源码审查已完成，未安装或联网运行桥接。** 无产品仓库写入、合并、推送或发布；四个重点仓库的 HEAD 和 Git status 指纹一致。

## 现状与权威原文

- **E01–E07：** `/Users/wufengyu/Projects/wisteria-suite/apps/chatgpt-outline/docs/engineering-principles.md`，v1.0 §1。项目 `/Users/wufengyu/Projects/wisteria-suite/apps/chatgpt-outline/AGENTS.md` 明确指定该文档；Git 历史有 `57df8519` 创立记录。其正式适用范围是 `apps/chatgpt-outline/`，不能扩张到其他产品。E01 必要性、E02 执行范围、E03 执行时机、E04 执行频率、E05 数据一致性、E06 宿主影响、E07 投入产出是审查维度。
- **正式独立七步工程法：未定位。** 同一文档 §3 是 A–F 六阶段闭环；标注性能设计 `docs/ai-handoff/annotation-runtime-optimization-design.md` 的 S0–S7 仅是专项。按照用户这次明确给出的最低流程做本次配置，不写成已找到正式旧规范。
- 搜索范围：`~/.codex`、`~/.agents`、`~/.claude` 的命名规则/配置/技能入口，`~/Projects` 两层命名规则和工具目录；Wisteria Suite 活跃应用、Wisteria Tech Docs、官网及 Inbox Local 的 Git 跟踪文档；Wisteria Suite 和 Wisteria Tech Docs 的 Git 文档历史。检索了中文七步/七维、英文 `seven-step`、编号、文档引用及已知相关规范文件。未扫全盘、密钥、个人目录或完整会话，不把限定范围未发现写成文件不存在。
- **既有基础设施：** `~/.codex/config.toml`、`AGENTS.md`（VPN、浏览器、测试隔离偏好）、`rules/default.rules`、`browser-testing/browserctl`、项目级 `AGENTS.md` / `CLAUDE.md` 及 OutlineSave 项目 Skills 均保留。原先无 `~/.codex/agents`、`~/.codex/guides`、全局 `AGENTS.override.md`、`~/.agents` 或 `~/.claude/skills`。`~/Projects/tools` 有产品/许可证工具，不是通用 AI 目录，未读取其私有目录。按约定创建 `~/Projects/ai-engineering-tools`，没有在产品仓库放基础设施。
- **既有 Codex Skill 目录（顶层可见条目）**：anthropic-docx、anthropic-pdf、anthropic-pptx、anthropic-skills、anthropic-xlsx、chrome-store-copy、cloudflare-deploy、codex-ppt-skill、follow-builders、guizang-social-card-skill、imagegen、office-docx、office-pdf、office-pptx、office-skills、office-xlsx、pde-research-paper、pdf、pptx-from-layouts、read-math-paper、release-inbox-local、remotion-best-practices、wechat-sticker-submit、xhs-visual-director-skill、xiaohongshu-lane-research；另有 `.system` 原生技能。本轮没有找到职责相当的全局工程编排 Skill，未迁移原有 Skills。

## P0 安装与决策

| 生效位置 | 最小变更 |
| --- | --- |
| `~/.codex/config.toml` | 基线实际为 `gpt-6-luna` / `xhigh`；将默认模型改为 `gpt-6.2-sol`，保留 `xhigh`。新增 `agents.max_concurrent_threads_per_session = 2` 与 `agents.max_depth = 1`。其他解析值完全一致，包含 `service_tier = "default"`、配置中的原 provider、沙箱、审批、项目配置和 MCP。 |
| `~/.codex/agents/*.toml` | 新增八个原生 TOML；不增加服务、不改速度、不改供应商。 |
| `~/.codex/AGENTS.md`、`~/.claude/CLAUDE.md` | 原字节逐项保留，只追加规则入口。 |
| `~/.agents/skills/engineering-orchestrator`、`~/.claude/skills/engineering-orchestrator` | 两条目录链接指向同一份 `~/Projects/ai-engineering-tools/skills/engineering-orchestrator/SKILL.md`，并共用 `engineering-standards.md` 索引。 |

| 角色 | 模型与推理 |
| --- | --- |
| `explorer`、`test_runner` | `gpt-6-luna` · `medium` |
| `routine_worker` | `gpt-6.1-terra` · `medium` |
| `implementation_worker` | `gpt-6.1-terra` · `high` |
| `engineering_worker`、`independent_reviewer` | `gpt-6.2-sol` · `high` |
| `advanced_engineer`、`high_risk_reviewer` | `gpt-6.2-sol` · `xhigh` |

依据：[官方原生代理](https://learn.chatgpt.com/docs/agent-configuration/subagents)、[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)、[CLI 0.160.1 schema](https://github.com/openai/codex/blob/rust-v0.160.1/codex-rs/core/config.schema.json)、[Skill 官方说明](https://learn.chatgpt.com/docs/build-skills)、[Claude Code Skills](https://code.claude.com/docs/en/skills)。桌面内置 `0.171.0-alpha.13.2` 的 bundled catalog 包含三个 ID 与所需档位；终端 `0.160.1` 的 bundled 子集只包含目标 Luna，不含目标 Sol 和 Terra，但三者都在较新的本机 `models_cache.json`。另一份较早的 desktop 专用缓存不含 Sol，不能用它证明账号可用。两套 CLI 的本地 `login status` 均报 ChatGPT 登录；现有 provider 名为 `custom`，实际声明 `requires_openai_auth = true`、`wire_api = "responses"`，没有自定义 `base_url`，未改认证方式或支付来源。静态目录与本地登录状态不能证明账号当下能实际运行每个模型。

路由通过主代理遵循全局指令、Skill 和原生角色描述实现。简单任务不委派；并发最多两个，读写白名单明确，重叠工作串行。低档位遇到证据冲突、失败或越界就停止并回报，主代理重新归因、升级或亲自处理；高风险直接高能力，最终验收核对 diff 和测试。V1 以 `max_depth = 1` 限至直接子代理；版本化 schema 明示 V2 忽略 `max_depth`，V2 不递归依靠指令，不声称硬隔离。角色只读和不重叠是任务指令，不能替代父级沙箱或操作系统隔离。安装针对新会话，没有停止已有 Codex 桌面进程或改写其会话记录。桌面会话仍可能有模型选择覆盖。

## 测试证据及剩余边界

| 用例 | 实际状态 |
| --- | --- |
| T01 语法 | 通过：真实配置及八个角色经 TOML 解析；两套 Codex 在隔离 HOME 对最小 P0 配置执行 `app-server --strict-config` 和 `config/read`。未用真实含其他 MCP 配置的 HOME 启动测试。 |
| T02 保留原状 | 通过：解析后配置只差模型及代理表，原指令前缀与 `default.rules` 保持；四个重点产品仓库 HEAD/status 指纹一致。回滚预检通过，未在真实 HOME 应用回滚。 |
| T03 模型和档位 | 静态通过：三个模型与对应档位在本机缓存，桌面内置目录交叉验证；实际选型、额度、回退未测。 |
| T04 职责/权限 | 静态通过：八份配置包含角色说明、指令、不递归与各自职责，无角色权限放宽字段；原生运行态无写入/无递归未实测。 |
| T05 两类规范 | 七维原文解析与引用通过；独立七步原文缺失，不能记为通过。 |
| T06 需求转换 | 两客户端 `skills/list` 发现目录链接；Claude 侧链接解析和内容共同来源核对。实际模型转写、自动触发与 Claude 新会话发现尚未实测。 |
| T07/T08/T09 | 有测试设计；选角、并发、失败升级、主代理独立验收都没有用本地脚本冒充模型结果。 |
| T10 项目隔离 | 两客户端在两个独立合成 Git 仓库的 `debug prompt-input` 验证只加载当前目录的项目指令，保留全局并排除兄弟模块/相邻项目；运行时代理上下文及沙箱边界待验。 |

证据：[静态验证日志](p0-static.log)、[可复跑夹具与真实试题](../tests/runtime-checks.md)。安装前私有备份目录 `/Users/wufengyu/Projects/ai-engineering-tools/backups/20261128-135644/`；权限 0700，配置备份 0600。恢复步骤详见[使用说明](../README.md)。

## 远程工具与 Claude API

- 本机 Agent Browser `0.43.0`、agent-desktop `1.3.1` 在 PATH；Codex 注册 `node_repl`、`chrome-test`、`chrome-devtools`（禁用项）、`openscreen`；观察到 devtools MCP 进程及 Chrome 测试 `9330/9331/9332` 都监听 `127.0.0.1`，不据此认定正在运行的是某个未检查的实例。Puppeteer 有项目文档引用；在检查的 PATH/全局 npm 清单未见 CLI 安装，未运行项目浏览器测试或检查所有依赖缓存。
- Desktop Commander：PATH、两个 Applications 范围、常见本机安装位置、有限包目录、launchctl 与进程名均未定位已有远程启动项或运行进程；本机当前有空闲防睡眠断言，不能据此外推离线时的睡眠状态。未自动安装，也未运行来源不明的旧命令。按[官方离线诊断](https://desktopcommander.app/help/troubleshooting/remote-cant-find-computer)，下一次只用已知原启动入口并在同一账号核对终端 `Device ready` 与网页设备；关闭终端、重启或休眠可能中断。未核对实际远程账号，不宣称已恢复。现有本地工具和 Codex 不需要 SSH。
- 当前 Claude 会话自报 `claude-fable-5[1m]`，CC Switch 在运行，`ANTHROPIC_BASE_URL` 是回环，应用报告自有 provider 路由、不适用订阅用量面板。当前会话推理与工具调用正常；不能从这些证据确定网关背后的上游模型或精确计费。不切换 API、不改 CC Switch、不复制认证文件。
- **用量：** 本轮 0 次 Codex 模型调用、0 次网页 ChatGPT 实测、0 个额外 Claude 子代理。Claude 主会话实际消耗由当前 API/网关计费，本机应用只提供上下文状态而非精确的本轮输入、输出、缓存与费用总数，无法准确核算。

## P1 状态

仅下载固定 MIT 源码并只读审查了首选的 `codex-with-chatgpt`。未安装其 Skill、依赖、MCP 进程、隧道、OAuth 或持久服务。其他候选未下载。真实 Plus/Business 资格、浏览器协作和双向闭环都未验收；[P1 审查](bridge-review-2026-11-28.md)说明了默认更新、权限与隧道风险，以及只用专用合成仓库试验的前置条件。
