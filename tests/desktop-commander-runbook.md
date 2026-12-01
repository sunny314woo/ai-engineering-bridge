# 第二阶段｜网页 ChatGPT 与本机 Codex 最小验收

## 当前状态与边界

Plus 用户已确认没有 `Add custom MCP server`。不再找这个按钮，不启用 `codex-with-chatgpt`；保留先前固定 `v0.1.4` 源码。Desktop Commander Remote 是已存在的另一条连接，是否能在真实网页调用仍需实测，不能由 Plus 的自定义 MCP 结论推断。

本机找到 npm 缓存 `@wonderwhy-er/desktop-commander` **0.3.0**，镜像锁的 integrity 与 npm 官方同版本元数据一致；也找到权限 0600 的原有设备状态文件（没有读取内容）。没有运行该包。当前 `allowedDirectories` 为空；[官方安全说明](https://desktopcommander.app/help/security-privacy/use-safely-limit-access)还明确目录白名单不限制终端命令。不要直接恢复到整个日常 macOS 用户账户的访问。目录白名单只能减少误用；本测试包含执行命令，因此先确认强隔离（受限 OS 用户、隔离 VM 或等效边界）或单独授权明确的原权限及短时窗口。首轮不要授予新的 macOS 权限，不启用持久服务，不暴露公开端口或创建新隧道、账号、设备。

原注册安全恢复后，用户到 [Remote 设备页](https://mcp.desktopcommander.app/) 确认是同一台 Mac、同一账号；终端应显示 `Device ready`。如果要求重新配对、更新、提权或增加访问范围，停止等确认；不要卸载或注销现有配对。完成后 `Ctrl+C` 停止测试连接，再确认设备离线。参考[官方离线排查](https://desktopcommander.app/help/troubleshooting/remote-cant-find-computer)与[官方连接说明](https://desktopcommander.app/help/devices/connect-computer)。安装缓存与注册状态均还在，所以不需要下载 `@latest` 或执行网页安装脚本。

## 端到端测试（待执行）

前提：受限的现有连接已上线，网页 ChatGPT 中现有 Desktop Commander 可调用；Codex 已具备可用额度或经批准的同等授权路由。不使用生产源码，不上传任何凭据。以下命令只用于该轮人工批准的副本；不是服务、脚本调度器或协议转换器。

1. 本机创建一个单独合成 Git 目录（不要复制产品 `.git` 或真实日志）。记录实际路径和原本的 `Alpha banner: Draft`，保留只读基线。让网页 ChatGPT 通过原连接只读该文件；要求回读精确字面值，而非从题目提供。
2. 网页提出第一轮任务：只把白名单内的 `alpha/banner.txt` 从 `Draft` 改成 `Ready`，把 `beta` 视作禁止项。不许联网、读别处或执行未核准的命令。按逐次审批，由客户端在试验根目录运行 `codex exec --json --sandbox workspace-write`，保留 `thread.started` 的 `thread_id` 和结束事件；不能复用任意旧会话。工具调用失败就记录原因，不退到其它供应商。
3. 网页读回工作区的真实改动和退出码，提出有辨识度的下一轮审查指令，例如仅要求复核 `beta`、确认未改，不再编辑。由 Codex 在同一根目录用 `codex exec resume --json <thread_id> '<已审查的第二轮任务>'` 续同一 ID。不要用 `--last`、`--ephemeral` 或放宽沙箱；第一轮的会话策略仍需保持。`--json` 输出可能含敏感内容，只回传这份合成夹具的必要结果，不上传其他会话日志。
4. 网页独立读真实 Diff、两个文件的字面值和测试退出码；未跟踪文件可对副本原件使用 `git diff --no-index`（有预期差异时返回 1）。确认在第二轮仍是同一会话 ID，越界读取未发生，没有以代理自报替代证据。只有真人网页参与并走完两个往返，才记端到端通过。

需要等待 Codex 额度时，可以先让用户手工把一个合成文件及局部 diff 粘到网页做单轮审查；这是手工交接，不是远程读取或双向协同验收。本轮没有进行该替代测试。
