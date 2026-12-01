# OutlineSave 历史性能回归专项：首轮只读审计

2026-12-01｜范围：Chrome 上的 ChatGPT 普通长会话。首轮不改生产代码、不覆盖候选包、不切换原分支、不提交、不合并、不发布。**线上 3.13.5 的已核对样本仍走 Message ID 快跳；目前没有证据把普遍变慢归为快路径失效。已有实页冷跳首先受宿主正文取得与呈现约束，正文热后，远跳的交接确认和反复对齐更值得查。没有同条件五组各五次的数据，不报告整体根因占比。** 安装与卸载变化是选题信号，不是事故归因。

## 一、冻结基线与历史演进

- 原开发目录在 `codex/preserve-main-20261128@d537be38`，含大量未提交改动。实际 GitHub `main` 通过 `git ls-remote` 核对为 `4d2aa0a9`（3.13.5）。本地 `main=f363a9e3`（3.13.51），与远端从 `73949dad` 分叉，本地独有是 PDF/export/i18n 相关改动；以下导航/补全/书签/标注审计的核心文件在两端逐字相同。不要在原开发目录或本地 `main` 上直接做此次修复。本文 `R` 指 Git `4d2aa0a9` 的 `apps/chatgpt-outline/`，不是工作树。
- 下表相邻指定提交逐一通过 `git merge-base --is-ancestor`；它们是沿历史的祖先节点，不是彼此的直接父提交。`70af3d10` 是保全 stash 本体，两端 `main` 均不包含；其基点 `a0fa3652` 已是祖先，不能因此推断实验入线。完整树优先、早启动双路竞速、分段并行、批量完整源和磁盘索引不纳入；`8bcbb5dd` 的已校验分页快照复用独立保留。不从 stash 整体合并、拆拣或恢复实验。

| 提交 / Git manifest | 实际演进；可核实的包或浏览器证据 |
|---|---|
| `4843af23` / 3.10 | 普通目录新增受保护的 Message ID 离散定位，在已挂载/壳层/原生探测之后、逐批恢复之前。3.10 ZIP 与 `cc119f7a` 270/270 逐字一致；与 `4843af23` 仅侧栏 CSS 不同。最后全冷样本 12.228 秒，后来复测时不能把 10 秒当历史保证（11-06 handoff :46–76）。 |
| `fab6304c` / 3.10.1.2 | 用当前 history entry 保存准确归属回执；导航脚本字节与 `4843af23` 相同，MAIN bridge 变更。501 条实页 5.454 / 6.854 秒属于 11-09 早期重载实测，两次目标不同；运行 bridge SHA 前缀 `677219974447ed76` 与提交匹配。11-09 干净候选另验过后退/前进。现存 `3.10.1` ZIP 的 manifest、bridge 属 `a0fa3652`，不能当成已验过的 `fab6304c` 安装包。B 组应以隔离路径从干净 `fab6304c` 复建并回读，不冒称重取同一历史包。 |
| `1e3e1396` / 3.11.0 | 长跳且仍获原任务归属确认时，将正文等待从 12 秒有条件延至最多 20 秒；不是全任务上限。留存 3.11.0 ZIP 的导航和 bridge 对上，manifest/其它运行文件不是该提交的整树。 |
| `e6a71396` → `157c9efd` / 3.12.0 | 彩色书签后，独立调整目标重新获取和导航恢复。留存 3.12.0 ZIP 的 manifest、导航、bridge、content、目录引擎五项对上后续 `7ecf07e4`；目录引擎与 `157c9efd` 不同。 |
| `8bcbb5dd` / 3.13.1 | 主页保护、主观察器减负、滚动容器复用、已校验分页快照复用等，配套性能脚本。Nov 24 现场开发安装显示 3.13.3，不能只按版本号映射；3.13.1 留存 ZIP 的导航/content/引擎对上后续 `d6363c87`，不对上该性能提交。 |
| 3.13.3 原送审 `43c5a7ef` / `8712e075` | 保全件 ZIP SHA-256 `df153ef53da410cb3146a79af196d6bea37c88f89b8fbec9ebb46a34612b7453`，271/271 同字节。输出根目录同名旧 ZIP `b284f77a…` 有 22 个文件不同，含导航。C 组只用原送审保全件。 |
| `9a60dd47` → `7cd35659` → `7cad34df` / 3.13.3 | 留存行的书签状态局部呈现、保存后接入同一路径、合并同快照恢复。之前 `c0125c5f` 跳过确认空状态；之后 `8c16dca6` 复用解析、`512d9c2a` 补正末条原生标题；汇入 3.13.4。3.13.4 ZIP SHA-256 `488ecb865d75e81a04d65a87338c4d2491bcff4d3a0f22131cc065e4c9fade2c`，271/271 对上 `ed95404b`，不等于后续补做激活提示的 `2cbc11aa` 分支头，D 组按封存件。 |
| `f15873ba` / 3.13.4 | 增加停止、有限恢复、429 反馈及续读，已有目录保留；初始 3.13.5 runtime `e00e480e` 继承它，`b6c43fc2` 是交接节点，不是最终包。留存 `first-candidate-build` 的 ZIP 哈希 `89b5235c…` 与交接表列初始哈希 `837efec4…` 不同，核心运行时对上但 9 个 locale 字节不同；不互换。 |
| `f0b21316` → `313081d3` → `d8a41e08` / 3.13.5 | `f0` 增加远跳 3200 ms 宿主交接确认；`c46275c0` 维持对齐修正期间观察；`95d893fe` 给扩展历史请求加跨标签 429 冷却；`313` 让 claim 回执与定位确认并行；`d8` 保留侧栏当前位置。最终包构建记录指向 `542b273e`，运行文件同 `d8a41e08` 和远端 `4d2aa0a9`。 |

**线上 E 组指纹。** Chrome 官方更新端点返回 CRX3，manifest `3.13.5 / 3.13.5`。CRX SHA-256 `85b609dbe05b434c0d9445e5a8668ac60ac26f2f29a57ffa4a1c48ecd5029228`；最终本地 ZIP SHA-256 `1a7f3593a351bccf2afc943e093235fa6c87d28e8d908704a9ac286d852d60b7`。ZIP 272/272 对上 Git，展开目录 272/272 对上 ZIP；CRX 有 271 个同名文件逐字相同，manifest 语义差异只加 `update_url`，另增 `_metadata/verified_contents.json`。3.13.4 → 3.13.5 的常规/可选/主机权限和 `content_scripts.matches` 匹配范围未扩大；ChatGPT MAIN bridge 在 `document_start`，隔离入口在 `document_idle`。11-28 提交记录当时仍待审，不用旧状态否认本次公包回读。

| 最终 CRX 关键文件 | SHA-256（前 16 位） |
|---|---|
| `manifest.json` | `c3e03767dcae1de5` |
| `navigation.js` | `ae02330ee572b885` |
| `content.js` | `4029b0b79883226a` |
| `directory-engine.js` | `d47cacf032a4f2bbf` |
| `shared/chatgpt-message-locator.js` | `0ce2725434d1fea7` |
| `sidebar/directory-events.js` / `sidebar/directory-renderer.js` | `7a92b816527c22a1` / `36e2b43fb64602fd` |
| `text-highlight/service.js` | `0fd0cb903fc9da7cf` |

## 二、已经证实的耗时，以及不能下的结论

本轮重新从本机私有 `Release Evidence` 的已存真实 Chrome JSON 计算；不是把隔离夹具当实页，也不是本轮新跑。总耗时按生产 **任务创建 → 终态**，首次可见按测试 **点击 → 首次轮询看到目标**，存档未独立记录所有样本的点击至任务创建。两个分段各除以任务总时长；网络阶段与 Message ID 分段重叠，不再相加。

| 真实场景与运行指纹 | 首次可见 | 终态 | Message ID 阶段 | 恢复目标稳定阶段 |
|---|---:|---:|---:|---:|
| 先前 `313081d3`，Sunny 502 条，首次反向 #118 | 9.724 s | 16.906 s | 11.373 s（67.3%） | 5.496 s（32.5%） |
| 先前 `313081d3`，Jerry 443 条，首次反向 #118 | 15.352 s | 21.666 s | 18.356 s（84.7%） | 3.262 s（15.1%） |
| 最终 `d8a41e08`（与公开包运行字节一致），Sunny #118 远跳 | 未在该报告单独记录 | 18.163 s | 13.123 s（72.3%） | 4.988 s（27.5%） |
| `313081d3`，回到已访问但卸载的 #118（Sunny / Jerry） | 0.667 / 0.500 s | 8.258 / 4.521 s | 2.734 / 1.248 s | 5.490（66.5%）/ 3.230 s（71.4%） |

- 两个 `313` 首次样本的宿主主要历史请求：响应头约 4.765 / 5.575 s，`Network.loadingFinished` 约 9.576 / 15.411 s；已观察到的长正文包传输和首次挂载相近。`loadingFinished` 是传输结束，不是 `response.text/json` 或流读体消费完成。Sunny 另有一次更短的宿主请求，不能叠加两个并行请求。`message-id-navigation` 除网络外还涵盖桥接/等待/宿主呈现，**不是 67–85% 都是网络**。
- 上表成功跳均 `message-id`、0 次粗滚动（已挂载热跳则 `dynamic-exact`）。`native-navigation-probe: unavailable` 在 Sunny/Jerry 首跳分别 15 / 6 ms，仅表示前置原生 Prompt 探测不可用。最终包同指纹样本另有已挂载 160 ms、远距回到 #467 4.799 s，侧栏直接点击三次位移均为 0 px；不是同条件速度对照。
- **历史已修复的慢退化：** 11-09 自然现场一次 31 ms 快路径拒绝、38.015 s/54 次粗滚动；单回执导致后退后准入失败另有可重复的直接证据，不能断定那次自然样本一定是同一诱因。11-12 真实页面注入延迟读体，`release` 后约 66 ms 收到宿主 AbortSignal，随后 `text()` 抛 `AbortError`；证明可能机制，不是当前自然复现。相反，`c46275c0` 的 Sunny 实页正文传输约 18.4 s，任务约 26.5 s 以超时结束，27.9 s 左右已观察到宿主回摆，早于扩展清理，claim 回复约 169 ms；不能把这次错误归给过早 release 或串行 claim。
- **宿主流畅度须独立归因。** 11-25 真机旧版本记录目录观察器一次约 385 ms、实时二级标题回调一次约 246 ms；这是两项独立样本归因，不能相加为每次阻塞。`313081d3` ~15 s 流式样本，10 个 Long Tasks，最长 1.378 s、其中最大 JS 调用约 866 ms 来自宿主；归因的叶样本约宿主 2.163 s / 扩展 52.4 ms，另有未归因，目录观察器 20 次合计 5.7 ms，两次滚轮延迟约 33/50 ms。这一份样本不能解释早期的 55 个 Long Tasks，也不能证明线上最终版或原生对照无退化。11-24 真实单样本 A/收起/展开有扩展开销差异，原生也有 855 ms 长任务；11-28 流式 A 仍有扩展、D 的有效流式窗口不足，旧四组不能升格为正式对照。
- **历史书签全量重建确实拖慢 UI，修复已进入线上。** 11-26 同一 110 条 Free 实页，各操作各 5 次，新增/改色/删除视觉中位数 554/568/562 → 107/92/142 ms（降约 81%/84%/75%），每次重建 110 → 0 行。435 条旧版本样本无有效同口径修后样本。不可把此提速归到日常冷跳，或推断所有书签恢复已去重。

## 三、12 项挑战式审计

以下代码引用均为 `R:文件:行号`，除非注明历史提交；每项的证据和反证分开。未复现的建议不授权代码修改。

| 项 | 调用链与证据 | 反证 / 判定 |
|---|---|---|
| 1. `unavailable` 是否误降级 | `sidebar/directory-events.js:491–524` → `content.js:1172–1177` → `navigation.js:4859–4896,4634–4744,3280–3343`。普通目录顺序是精确 DOM→壳→官方 Prompt rail→Message ID→有界恢复；无桥、无稳定 ID、拒绝/超时 ACK、已准入但 DOM 未到等都可能归为不可用。 | 已核对线上同指纹和 `313` 均快跳成功，前置探测不可用不等于 Message ID 失败。区分缺 ID / 准入拒绝 / 桥超时 / DOM 窗口耗尽，再定是否误降级。 |
| 2. history / claim 归属回归 | `manifest.json:113–116,246–257` → `shared/chatgpt-message-navigation.js:7–45` → `shared/chatgpt-message-locator.js:32–69,72–153`。`fab6304c` 修复每条历史回执；后退、前进、刷新和晚到 claim 与当前路由/消息/key/归属匹配。 | 当前无归属回归实证。pending status 检查 entry key，而无 locator 的 release 分支未做同样的 entry-key 核对（`:118–166`）；相同 URL/ID 的另一个 history entry 是**静态边界**，不是故障结论。普通目录不接官方搜索；搜索结果及显式继续仍两条路径。 |
| 3. 多个等待是否串联 | `1e3e1396`、`f0b21316`、`313081d3`；`navigation.js:44–71,1492–1601,3296–3337,3005–3131`。12 s 是初始窗口，合格且仍拥有原任务才延至最多 20 s；5 s 是硬时限前预留给稳定性的预算，不是固定等待。远距（≥80）已发起 Message ID 的恢复确认有 3.2 s 观察，另须满足几何安静及准确视口，观察可覆盖部分对齐。 | 不是 `12+20+5+3.2`；claim 已不阻塞确认。热正文、目标卸载的同批样本稳定阶段 66.5%–71.4% 是优先定位点。不能把整段当无效等待，更不能删 3.2 s。 |
| 4. release 是否过早 | `navigation.js:1931–1945,3283–3295,3331–3343` → `shared/chatgpt-message-locator.js:144–166`。失败/取消释放本任务定位，replaceState + popstate 可能触发宿主取消读体；扩展没有直接 abort 宿主请求。成功保留可用视图。 | 11-12 注入确证机制；后续回摆发生在清理前，不能通归 release。以自然 trace 配对 release、宿主 read-end/abort、重复请求和恢复起点；停止/换目标/接管仍须及时。 |
| 5. 一级是否等完整回答 | `navigation.js:3005–3131,4675–4737,4783–4788`。恢复分支在已知 assistant ID 时等精确容器有可用正文/媒体、可见和稳定；提问已可见时未必终态。 | 不是等待完整回答或生成结束；无已知 ID、已挂载精确定位不一律走这段。回摆已有实证，先查是否有已正确挂载却被 readiness 误判的真实 DOM 形态。 |
| 6. 已挂载二级重复一级导航 | `sidebar/directory-events.js:375–387,476–487` → `navigation.js:5115–5159` 先 `runJumpToItem`，再用 `:4970–5018` 的精确 answer root 查标题并确认几何。 | **静态确认冗余路径，成本未测。** 父项热路径有时很快；标题文本重复、序号与分支不明时不得直接定位。仅在唯一标题、同一精确回答、当前 scroller 已挂载时才考虑复用既有标题确认跳过父项移动。 |
| 7. 正文标注反复恢复 | `c0125c5f`；`text-highlight/adapters/chatgpt.js:51–108,143–190` 的 main observer → `text-highlight/service.js:134–235,779–811` → `text-highlight/renderer.js:195–212`。非空恢复可重复枚举可见消息、遍历未找到现有 mark 的锚点。标注 observer 未见主目录 observer 同等的 composer 过滤。 | 确认空不会计划恢复；只增删自有 mark 元素的批次有过滤、100 ms 合并 timer；编辑器、自写 DOM 触发的实页占比未知。385 ms 指的是主目录 observer，不是正文标注 observer。 |
| 8. 实时二级反复扫全量 | `8c16dca6`、`512d9c2a`；`content.js:1445–1517` → `sidebar/directory-renderer.js:243–335` → `directory-engine.js:39–56,275–285`。约 200 ms 合并后仍迭代目录；合格条目的精确 user 查找重复枚举已挂载候选，对应回答内才查标题。 | 不是每 token 全页扫 H2；已有 Markdown 缓存和快照门控。Nov 25 ~246 ms 是历史开销, Nov 26 真实短会话功能补正非长会话对照。优先验证单批 DOM 枚举复用，而不是做长生命周期节点缓存。 |
| 9. 书签/标注/补全竞争 | `7cad34df`；`sidebar/directory-events.js:32–82,104–150` 保存后请求局部呈现；`sidebar/directory-renderer.js:950–1112` 的 direct 刷新和 storage 回声仍可能重复 prepare/read/match。`directory-engine.js:1490–1562,1603–1641` 异步发布渐进快照，`content.js:952–979,1007–1088` 接收后渲染。标注恢复独立；`backup/worker.js:131–157,187–219` 串行的是本地写入，不是网页渲染线程。 | 共用页面主线程且有重复准备嫌疑，不是三者同步阻塞游标；空书签、同身份局部 patch / deferred 合并已生效。归因仍要用一次只隔离一个模块的真实对照；不改备份协议或保存顺序。 |
| 10. 宿主保护是否压低主动导航 | `8bcbb5dd`；`directory-engine.js:1843–1878` 给后台批次让步；`navigation.js:2064–2101,5022–5056` 检测可信用户接管，不是让用户点击去等后台批次；`content.js:1200–1235,1393–1416` 路由/编辑器 guard；`license-manager.js:930–1003` 的空闲 guard 主要保护订阅刷新。 | 未发现统一优先级反转或授权/标注锁住已准入导航；JS 同线程同步工作仍可能争用，不能以 `idle` / `await` 证明无阻塞。测点击到任务创建和被谁占用，不移除防输入/滚动/切页回归的保护。 |
| 11. 收起时仍有后台计算 | `sidebar/layout.js:594–614`、`sidebar/controller.js:98–123` 主要切可见性；`content.js:698–745,952–1057` 继续补全/渐进提交；`sidebar/directory-renderer.js:25–42,1148–1207,1320–1341` 仍有行/标题工作；`sidebar/directory-search-index.js:67–88` 仍可预建索引。 | 确认不是停机；基础快照、增量和快速打开都是必要功能。11-24 实页收起状态新提问约 495/559 ms 已唯一入目录（完整/补全中），不能牺牲它。仅在有当版 CPU 证据时延后可选呈现，展开/直接使用时补齐。 |
| 12. 权益、账户、试用和旧提示 | `sidebar/directory-events.js:809–837`/`navigation.js:4859–4896` 的 Free 100 条与已挂载例外会影响**准入**，不同权益不可混比。`content.js:196–240` → `sidebar/shell.js:35–53`、`sidebar/account-ui.js:961–988` 更新授权 UI；`review-prompt/controller.js:29–82,171–187,244–308` 忙/草稿/定位时门控，成功结果可排队提示。`trial-policy.js:3–9` 关闭新试用，保留历史有效权益；3.13.5 更新提示默认关闭。 | 没证据显示账户 IO、试用到期或旧提示在准入后成为导航等待链。可能重复同步需另测，不改付费额度、授权语义、评价或试用策略。 |

## 四、下一次归因的前提与验收口径

- 本次检查了专用 Chrome for Testing `155.0.8059.79` 的启用配置：Jerry 是原开发安装 3.13.51，Sunny 是与公包核心字节一致的本地展开 3.13.5。两个配置均有既有标签。在不切换安装的前提下尝试调用上次真实 Chrome 的归档脚本，执行被当前会话权限拦截；因此**本轮没有新增真机计时，没有 A–E 五组各五次**，不将现存标签、归档脚本可用性或样本合计当通过。不要为对照停用其他正在使用的标签、动个人 Chrome、覆盖封存 ZIP 或重置账号/存储。
- 复用现有 `browserctl` 锁、私有夹具（推荐同一 Sunny `SY-L502` / 固定稳定消息 ID 对应 #118，复测时重新核号）、`scripts/chatgpt-performance-live.mjs`、历史全安装真机驱动及 `scripts/chatgpt-performance-trace.mjs`。先确认测试专用时段能轮换现有测试安装，A 需核查没有扩展内容脚本、控件或 worker 参与，B 用 `fab6304c` 干净重建的候选，C/D/E 如上；用同一账号、当前分支、权益适用目标、Chrome、视口和网络条件，平衡各组执行顺序。每轮记录文件 SHA 和 Chrome CDP 实际脚本读回；不能用加载目录、版本号或 A 只有隐藏 UI 代替。历史脚本 A/B/C 的收起/展开口径与本专项的版本 A–E 不同；收起/展开作为组内因素另分层。
- 每组核心场景至少 5 个有效样本，分别测冷正文（新文档、目标未挂载、未取到旧正文/定位状态）、正文热但目标已卸载、目标已挂载；覆盖正反远跳和已挂载/未挂载二级、切会话、替换/接管、输入/生成/滚动与侧栏收起状态。原生 A 没有目录点击，比较宿主原生等价入口与 HOST 指标；可单列宿主已知消息链接的取数/呈现，不把它当无扩展侧栏跳转成绩。真实发送使用稳定的相同测试提示和输出长度窗口，记下对话增长，保持目标 ID 不变。有效样本每组列原始值、中位数和范围；n=5 不把 P95 当稳定结论。403、429、AbortError、超时、成功晚到与无有效窗口分别留记，不以只选成功样本洗掉失败。遇 429 守 Retry-After，停止密集采样；采样不能为凑数绕过护栏。
- 沿用测试事件/Trace 分别记录：点击→任务创建；路径、失败原因和 `locate/status/claim/release`；响应头、传输结束和可验证的消费结束（采不到写未知）；提问/回答/H2 首挂、首次精确视口、终态；导航及模块 DOM 查询/布局读取/滚动写入、重复请求或慢恢复、CPU/Long Tasks、真实输入和滚轮；终态 +3s/+10s 核对同 ID 和位置。原生手势/系统 IME 与 CDP 事件分开。扩展 CPU、宿主 CPU、未归因与等待不混用。缺事件才加最小测试侧观测；不在生产加遥测。模块消融仅测试临时副本，一次只隔离一项：后台补全、正文标注、书签恢复。对照跳转从相同已确认的目标/初始目录状态开始，切掉补全而无法知道目标不算提速；隔离只用于归因，不充当修复后的功能通过。
- **预期门槛（待固定同条件基线后确认，不是本轮已达标）：** 稳定 ID、对应 H2 和终态 +3/+10s 全正确；可用 Message ID 的正常网样本无误降级且 0 次粗滚动，停止/接管后旧任务不滚动不提交；弱网/断网/429 有有界失败及原游标恢复，宿主可继续生成。恢复历史体验的目标是正常网、正文可及时取得的同目标冷跳中位数 ≤10 s，正文热远跳争取 ≤3 s；已挂载一级不退化，符合条件的二级不做父级滚动/定位。若宿主正文传输或确认前发生真实回摆，按分段报告，不压缩稳定性换达标。选定模块的重复扫描/重建次数应可验证下降，输入到下一帧、滚轮到位移、生成期扩展 Long Tasks 不比 E 恶化；长任务以 >50 ms 和可归因调用栈统计，不以总生成时长判责。目录完整性用独立身份/顺序核对，已有行、彩色书签、标注/备注、恢复数据、授权结果不退化。

## 五、最小实施、风险与回滚

| 阶段（批准后） | 允许的最小范围 | 退出 / 回滚条件 |
|---|---|---|
| S0 同条件归因 | 不动生产，仅用既有真机工具；先固定样本和判据，再按单变量消融。若没有可避免的稳定性/性能损失，保留线上行为。 | 暂存证据与测试设置，恢复专用安装的原始版本/启用状态，关闭仅本轮标签。任何 403/限流/配置污染标为阻塞；不准用模拟或不匹配指纹补数。 |
| S1 导航，默认只选一个已复现缺陷 | 白名单 `navigation.js`；仅证实是 bridge entry/receipt 缺陷才允许改 `shared/chatgpt-message-locator.js` 或 `shared/chatgpt-message-navigation.js` 的对应最小判断。准入误拒则修该理由；若主要是交接窗口，先区分可见、宿主消费、实时重排与真实稳定，再设计只去除重复判断/只针对有证据分支，保留 3.2 s 现有安全兜底。独立验收、独立提交。 | 最大风险假成功、宿主回摆、过早 abort、旧任务接管/重复请求。旧/新目标、历史、原生搜索、换会话、有草稿/流式、停止、弱网与 429 任一退化，回退这一提交；不禁用旧恢复。 |
| S2 已挂载二级（仅有真实收益时） | `navigation.js` 复用现有标题确认；入口确需要传递来源时仅动 `sidebar/directory-events.js`。以相同 answer 和唯一标题身份为前提，有限时间、同 token/generation/当前 scroller 复核；未挂载/歧义/变化时走原父级路径。 | 重复/同名标题、编辑/重生成、虚拟卸载、权限、连续点击错误即独立回退。Worker、查询和 sidebar 持位不改。 |
| S3 邻近运行时解耦（逐项而非一包） | 导航只消费已确认目录身份；后台补全只生产代次化快照；书签保存后只提交受影响视图，能证明同版本才合并本地保存和 storage 回声；正文标注如果确实反复恢复，只处理 dirty message root。缓存按会话/活动分支、稳定消息 ID、DOM 代次、数据版本失效，路由/取消后不提交旧结果。H2 优先复用单批 mounted ID 查询；收起仅推迟证明确无必要的呈现。对应文件限 `sidebar/directory-renderer.js`、`text-highlight/adapters/chatgpt.js`/`service.js`，证据落到调用点才考虑 `content.js` 极窄筛选，不改补全契约。 | 切换/恢复、空 vs 失败、跨标签、丢标注/旧颜色、实时标题缺失、收起不更新、展开明显更慢，回退本子项。保留有效快照、可靠持久化和完整目录；无中央调度器、新依赖或生产开关。 |
| S4 验收及交付 | 独立复核；导航/locator/heading-readiness、目录/分页 scheduler、标注路由、书签和受影响的真实权益边界等，复用 `release-gate.mjs --static --performance --performance-baseline tests/performance/baselines/chatgpt-3.13.3-stage2-2026-11-24.json`，与独立完成的真实 HOST/DIR/NAV 结果分开交付。按项目门禁保留 HTML/Markdown 完整性检查，不做 PDF、Claude 或分支标注继承的专项修改。 | 只在批准后从核实的远端基线另建隔离分支。每阶段通过后单独提交；按依赖逆序 revert，保留已封存候选与发布物。未达标不合并、不覆盖、不发布。不得改变授权策略、额度、备份格式、标注存储协议和导出契约。 |

### 可复查证据入口

- 远端源码固定链接：[11-06 纯目录导航](https://github.com/sunny314woo/wisteria-suite/blob/4d2aa0a9/apps/chatgpt-outline/docs/ai-handoff/pure-directory-navigation-2026-11-06.md#L46)、[11-09 历史归属](https://github.com/sunny314woo/wisteria-suite/blob/4d2aa0a9/apps/chatgpt-outline/docs/ai-handoff/message-navigation-history-ownership-2026-11-09.md#L13)、[11-12 正文/AbortError](https://github.com/sunny314woo/wisteria-suite/blob/4d2aa0a9/apps/chatgpt-outline/docs/ai-handoff/navigation-slow-jump-2026-11-12.md#L57)、[11-24 宿主性能](https://github.com/sunny314woo/wisteria-suite/blob/4d2aa0a9/apps/chatgpt-outline/docs/ai-handoff/chatgpt-performance-2026-11-24.md#L35)、[11-26 标注隔离/实页证据](https://github.com/sunny314woo/wisteria-suite/blob/4d2aa0a9/apps/chatgpt-outline/docs/ai-handoff/annotation-runtime-optimization-execution-2026-11-26.md#L20)、[3.13.5 收尾](https://github.com/sunny314woo/wisteria-suite/blob/4d2aa0a9/apps/chatgpt-outline/docs/ai-handoff/release-handoff-3.13.5.md#L12)。
- 本机私有归档以 `Release Evidence` 为根：`3135-final-gate-20261128/{sunny-D-nav-normal,pro-D-nav-normal}.json` 是 `313081d3`；`3135-final-gate-20261128/ui/sunny-D-ux-after.json` 是最终 `d8a41e08` 指纹；`3135-closeout-20261128/sunny-D-nav-mix.json` 是 `c46275c0` 超时样本，`pro-D-stream-open.json` 是 `313081d3` 流式样本。原历史驱动中的 D 不等于本专项的 3.13.4 D 组。未复制私人对话、原始消息 ID、认证信息或原始 trace 到本报告。
- 分工：主代理 Fable 5 核对引用/远端、ZIP/CRX、CDP 版本与归档数字；两名 `eng-advanced-engineer` 并行只读复核导航和后台，主代理核对关键锚点。实际子代理模型/推理档位未核实，无模型回退证据；用量/节省无可比基线，未量化。已交付审计；本轮生产实现 0，新增运行性能样本 0，未发布验收、合并或发布。
