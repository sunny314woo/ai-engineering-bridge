# AI Engineering Tools｜使用说明

本机工程目录：`~/Projects/ai-engineering-tools/`。最新状态见[第二阶段简短说明](reports/stage2-quickstart.md)与[详细验收报告](reports/stage2-technical.md)。[上一阶段验收](reports/acceptance-2026-11-28.md)和[固定桥接源码审查](reports/bridge-review-2026-11-28.md)保留为历史证据。

## 现在怎么用

- **Codex**：全局默认仍是 GPT‑6.2 Sol / Extra High。八个原生角色仍在 `~/.codex/agents/`；恢复额度后直接在新会话描述任务，或用 `$engineering-orchestrator`。桌面会话选择器可能覆盖默认模型。没有修改速度、供应商或登录。真实调度并未验收。
- **Claude Code**：你可以直接用普通话、粤语或语音转写描述任务，也可在本地新会话用 `/engineering-orchestrator`。八个 `eng-*` 角色在 `~/.claude/agents/`，与 Codex 同职责、不同原生配置；主会话不更换模型。终端版确认识别八个角色，当前桌面会话的注册表未识别新角色；不要把任一角色的模型别名视为已跑通。若实际会话支持，可点名：「用 eng-explorer 只读检查 alpha/banner.txt」。
- **并发**：正常会话默认按共用 Skill 的软约束最多两个。Claude Code 2.1.327 支持原生硬上限；希望只对一个终端会话启用、不改 CC Switch 设置时，用：

```bash
CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS=2 ~/.npm-global/bin/claude
```

- **规范**：两条全局 Skill 安装链接指向同一份 `SKILL.md`，并共同引用[全局软件工程规范 v1.0](engineering-standards.md)。它是第二阶段新制定的通用规范，不取代 OutlineSave 的正式专项规则。按轻量、标准、高风险完整三档使用。
- **P1**：Plus 的自定义 MCP 已标记受限。固定首选桥接没有启用。已找到 Desktop Commander 缓存与已有配对；直接上线终端权限过宽，当前未启动。安全恢复条件和双向测试见[验收手册](tests/desktop-commander-runbook.md)。

## 离线检查与运行用例

```bash
python3 -I ~/Projects/ai-engineering-tools/tests/verify-p0.py
```

需要 Python 3.11+ 或带 `tomli` 的 Python 3.10；脚本用 macOS 禁网子进程和临时假 HOME，不用真实额度。它同时核对第一阶段产品工作树指纹；产品后来有改动会报告差异，不应据此盲目回滚。见[本轮日志](reports/stage2-static.log)及[真实验收用例](tests/runtime-checks.md)。

## 备份与回滚

先做第二阶段只读预检：

```bash
python3 -I ~/Projects/ai-engineering-tools/tests/restore-stage2.py
```

确需回滚才执行：

```bash
python3 -I ~/Projects/ai-engineering-tools/tests/restore-stage2.py --apply
```

第二阶段私有备份：`backups/stage2-20261128/`。应用时恢复阶段前的三个共用文档，移除本轮新增八个 Claude 角色；不会修改 Codex、API、速度设置、账号、产品仓库，报告及模板也保留。校验任何目标出现后续编辑即拒绝整体覆盖。第一阶段私有备份 `backups/20261128-135644/` 未改；其 `tests/restore-p0.py` 独立，不要把两轮一起回滚。不上传备份。
