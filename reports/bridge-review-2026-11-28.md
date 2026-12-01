# P1｜Codex with ChatGPT 源码审查与放行条件

**结论：暂不安装。** 首选方案功能方向合适，但默认 Skill 会提示后直接更新，并自动尝试改 Codex 写入白名单；默认 `setup` 会尝试打开外部通道。以上超出本轮权限。未使用本机模拟代替真实 ChatGPT；无证据支持当前 Plus/Business 账号已连接。

## 版本、依赖与安装路径

- 仓库：[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)，[固定审查 commit](https://github.com/XiaoDuoYa/codex-with-chatgpt/tree/535a07dbb7aee887924c53767d985c09d405319d) 同时对应 `main` 快照和 `v0.1.4` 标签。不过 `package.json` 与 `src/version.ts` 都自报 `0.1.3`，以后只能按完整 commit 和锁文件认定所测版本，不按运行时版本号推断。
- 源码归档：`~/Projects/ai-engineering-tools/third-party/codex-with-chatgpt-535a07dbb7aee887924c53767d985c09d405319d/source.zip`；SHA-256 `7c042671a2565fbb15877bdaf849bb2a008d0981fababc0ac0168653a032e196`。仅解包读源码；未运行下载的代码。
- MIT；要求 Node ≥20，本机 `v25.9.0`；声明 `pnpm@11.24.0`，当前 PATH 未发现 `pnpm`。锁文件直依赖：MCP SDK `1.30.0`、Commander `14.0.3`、Express `5.2.1`、ignore `7.0.6`、Zod `3.25.76`。SDK 在 manifest 用 `latest`，解锁安装不可复用审查证据。构建为 `tsc`，CLI 入口 `bin/c2c.js`，开发回退 `tsx/esm`；根 manifest 无 install/postinstall，但 `pnpm-workspace.yaml` 允许 esbuild 构建，传递依赖安装行为仍未实测。将来安装应固定工具链和冻结锁文件，先做依赖及构建检查，不执行上游无锁安装或自动更新。
- `skill/SKILL.md` 的 **Daily update check** 会运行 `c2c update-check`，发现更新后提示一句就按 `git pull --ff-only` 加安装/构建执行；这不是后台自动更新器，但会被 Skill 自动触发。同一入口还运行 `c2c sandbox-allow`。不启用原样 Skill；任何后续适配需冻结版本、保留协议并明确剔除自动更新和自动提权/扩写权限，不能将现有安装指引直接交给代理运行。

## 能力与数据边界

| 需求 | 源码能证明什么 | 还没验证的内容 |
| --- | --- | --- |
| 源码、分支、未提交改动 | `src/mcp/server.ts` 注册 `workspace_info`、`list_directory`、`read_file`、`search_workspace`、`git_status`、`git_diff`。Git 可区分 staged / unstaged / HEAD，未跟踪文件可列出并通过文件接口读取，不等于 diff 含其内容。 | 多 worktree 要逐一绑定正确路径；没找到原生 worktree 列举工具。当前账户未调用。 |
| 测试、日志与截图 | `test_status` 读已记录结果，不运行测试；`execution_summary` / `execution_output` 读本地执行记录；`read_image` 可读工作区图像。 | 不等于自动采集所有终端日志或屏幕。执行记录、路径、截图和日志均需先人审；不能依赖正则过滤所有敏感内容。 |
| 需求、进度、审查与下一轮指令 | `docs/protocol.md` 定义规划/执行/审查循环，`src/session/state.ts` 有本地任务状态；上游 Skill 通过 Codex 内置浏览器发送/读取 ChatGPT 回合。 | 不是 MCP 的远程写入或全历史同步；必须由网页 ChatGPT 生成审查、再由 Codex 确实读取并执行下一轮。 |

工作区通过明确的 `--workspace` 或当前目录绑定；`src/workspace/manager.ts` 用真实路径限制根目录和外指符号链接，`ignore.ts` 的敏感规则与 `.c2cignore` 叠加，`git.ts` 对 Git 名单和差异做按路径筛选，`src/execution/sanitize.ts` 对部分私钥/令牌模式拒绝或掩码并限制长度。**这些措施不等于内容级防泄漏**：普通源码内嵌凭据、测试输出、工具摘要和截图仍有风险。不得指向主目录、整个 `~/Projects` 或任何真实产品路径做首轮试验。

`src/bridge/server.ts` 默认绑定回环地址，MCP 端点做 Bearer 验证；OAuth 路由支持 PKCE S256、一次性配对、作用域、撤销及刷新轮换。Token 和状态可本地落盘。`src/cli/index.ts` 中 `setup` 默认带隧道并调用 `trySandboxAllow()`，即使用 `--no-tunnel` 也不会跳过这次沙箱白名单修改尝试。不能将它当作安全的只读探针。默认允许的 Quick Tunnel 是外部公开可达的 HTTPS 入口，OAuth 鉴权不等于无外部暴露；还会产生 OAuth 状态和连接器权限。未安装 `c2c`、Cloudflare 工具或守护服务，也未修改 VPN、SSH、现有防护或工作区授权。

## 真网页、账号与浏览器

[OpenAI 帮助中心](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) 当前列出 Business/Enterprise/Edu 网页完整自定义 MCP，Business 创建需要管理员或所有者；Pro 是只读/抓取，Plus 未被列为任意自定义 MCP 连接的支持计划。仅登录 Codex 不能确定当前网页计划、工作区角色或管理员设置。网页 ChatGPT 不能直连本机回环；官方另外提供 Secure MCP Tunnel，但仍需要事先确认授权及该桥接的实际兼容性，不能擅自建立。上游 Skill 依赖 Codex `control-in-app-browser` 并要求前台常驻，和本机默认不抢焦点的规则冲突。已确认本机有 Agent Browser 及专用回环浏览器，但不能由此推断它能直接替代该内置接口或已有 ChatGPT 专用账号。没有打开任何已登录标签、开启开发者设置、重新连接或授权。

**实测放行顺序：** 用户先在实际网页工作区确认可创建自定义 MCP；再明确授权连接方式、OAuth 和一个专用无敏感夹具根目录；才在固定 commit 上做本地过滤检查和授权网页试验。网页必须能看到合成未提交 diff、已收录测试结果/图片和同一任务状态；网页产生有辨识度的审查建议，Codex 收到后在夹具完成第二轮，再回传可核验的结果。同场检查越界不可读、敏感文件不进入结果、权限可撤销、进程及隧道可停。未通过之前不接产品，未测试项不记通过。

其他候选（Local-Codex-Bridge、codex-from-chatgpt、codex-chatgpt-bridge、vibe-codex）均未下载或安装。
