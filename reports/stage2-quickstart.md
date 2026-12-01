# 第二阶段｜你现在可以做什么

1. **已经完成：** 制定了 Codex 和 Claude Code 共用的七步工程规范，保留项目自己的规则；更新了原有 Skill，装好了八个 Claude 工程角色。原来的 Codex 模型、登录、速度和八个角色都没动。
2. **现在可以用：** 在 Claude Code 输入 `/engineering-orchestrator`，用普通话、粤语或语音转写直接说需求；也可以直接说「这个分支好像没测，只核对，先不要合」。AI 按实际 Git 证据区分候选与排除项。终端能发现 `eng-*` 角色，但还不能把它们各自的模型与推理当作已经实测成功。
3. **确实测过：** 两套 Codex 的离线配置与合成项目隔离通过；一个 Claude 内建子代理真正返回了测试结果；共用规范、Skill 链接和回滚都复核了。终端的自定义角色调用没有拿到模型回复；当前桌面会话没识别新角色。
4. **仍受限制：** Codex 额度耗尽，现有 Claude 网关没有确认具备同一授权的 Codex 模型访问。Plus 的自定义 MCP 不再检查。Desktop Commander 的旧程序及设备记录找到了，但原来没有目录白名单，且终端权限更宽，因此没上线。没有进行真网页双向验收。
5. **需要你亲自授权：** 仅在要实测远程协同时，确认隔离方式及测试访问范围；如果原设备要求新配对或新增授权，停下来由你确认。在需要换计费来源、购买额度或新增付费调用之前也会先征求同意。日常用共用 Skill 不需要这些授权。
6. **下一步点哪里、输入什么：** 现在在 Claude Code 的消息框输入 `/engineering-orchestrator 先确认本次范围、只做方案，不要改文件`。要试自定义角色，选新的本地 Claude Code 会话，使用 `~/Projects/ai-engineering-tools/tests/fixture-repo`，输入「用 eng-explorer 只读查看 alpha/banner.txt，不要改文件」；若提示角色不可用，不要切 API。远程试验的下一步是批准只用于合成目录的隔离方式，不是去找 Plus 插件按钮。批准后才看 [Desktop Commander 设备页](https://mcp.desktopcommander.app/) 中同一台 Mac 的状态。

[详细技术报告](stage2-technical.md) · [使用与回滚](../README.md) · [双向验收手册](../tests/desktop-commander-runbook.md)
