---
doc_id: PROG-NOW
type: program-state
status: active
owner: qwenwork
created: 2026-11-19
updated: 2026-11-30
---

# NOW · 当前唯一主目标

> 本文件是带日期的项目级快照，**不是第二事实源**。只保留七项：主项目 / 阶段 / 任务 / 阻塞 / 下一步 / 更新时间 / 关键文件链接。历史明细以 Engine CHANGELOG / DECISIONS / reviews 与 `handoffs/` 为准。
> D22（2026-11-26）后本目录位于核心仓内 `ai-knowledge-to-learning-engine/program/`；Engine 文件链接以 `../` 为根。

## 1. 当前唯一主项目

**AI Knowledge-to-Learning Engine**（核心仓 `ai-knowledge-to-learning-engine/`）。**D22 统一收敛已执行**：五项目 → 两仓（核心仓 + 独立 Skills 来源库 `matt-pocock-skills-zh-cn`）。Program 并入 `program/`、Radar 并入 `integrations/github-radar/`、Governance 归档 `legacy/`；原三个本地仓移入备份区 retired/（bundle 恢复验证 PASS）。LXD 保持 Engine 内部 Skill。**2026-11-30 本地收敛**：GitHub 远端退役（用户删除，备份恢复验证 PASS，本地 origin 已清除），以本地文件系统为中心；工作区入口 `../../README.md`。

## 2. 当前阶段

**人工验收与稳定化阶段收尾。** embodied-loop-journey 首批 6 课的 run `RUN-2026-11-23-embodied-batch1` 已于 **2026-11-30 收尾 done**（用户批准）：四个人工门全部裁决登记（G1/G2 2026-11-27，G3/KCR 2026-11-30，均代理代录、未经身份认证），resume → PUBLISH（本地口径，D02 不做在线发布）→ FEEDBACK → done，write_paths 已释放，46 个产物全程哈希留痕。**P10.3 多领域复用首批闭环**。收尾留痕已提交 `efc286b`。上一主目标 P1 已于 2026-11-21 达成；D22 整合与 P0 质量收口已于 2026-11-26 完成。

## 3. 当前任务

1. **历史 17 篇 G2 诊断待用户确认**：`../reviews/G2-historical-17-diagnostic-2026-11-30.md`（L02–L18 建议分 86–92，全部 ≥85；L08 修订后通过；确认栏留空）。确认后按 L19 模式代录正式评分。
2. **PD-Q 待决清单逐项裁决**（`decisions/PENDING_DECISIONS.md`）：活跃待决项 PD-Q4/Q9/Q11/Q15；**PD-Q16 已关闭**（2026-11-27 决定维持 Public；2026-11-30 远端退役后该问题自然消解）；PD-Q3 已被 D22 取代；PD-Q12/Q14 非活跃。
3. **本地收敛收尾（2026-11-30 完成）**：备份与恢复验证 PASS；三个远端已由用户删除（实测核实）；工作区精简为两项目 + 入口，快照/旧工具状态/收敛报告移入备份区 workspace-cleanup；工作区 README 重写。

> 已收口（不再是当前任务）：D22 整合产物与 post-D22 定点修复均已分组提交并推送（Engine / Skills 远端经 ls-remote 核实与本地一致，具体提交见 `../CHANGELOG.md`）；Skills 过时文档修复已完成；**视频 pilot 课程上下文缺陷已修复**（路由/下一课/返回链贯穿 `?c=`，4 个浏览器回归场景通过，含 L13 末课页面真实点击链路，证据 `../reviews/consolidation-qa-pilot-context-20261126.json`）。

## 4. 阻塞问题（需人工，AI 不自批）

- **无未裁决的人工门，embodied run 已 done**。历史 17 篇 G2 建议分待用户确认。
- **待裁决清单**：PD-Q4 / Q9 / Q11 / Q15（`decisions/PENDING_DECISIONS.md`）。
- **远端已删除（用户 2026-11-30 执行，代理 ls-remote 实测三仓均 Repository not found，对照仓 robot-learn 正常）**。本地 origin 已清除，备份恢复验证 PASS。依赖警告：OmniWorld-Engine 的 skills-lock 引用已删除的 Skills 远端（不在本次范围，未动；其在线重装会失败，技能本地完整）。
- **Skills 全新会话验证未做**（会话重建后发现/加载/执行均成功，全新会话未测）。

## 5. 下一步

1. （已完成 2026-11-27）G1 / G2 裁决执行并以 checkpoint `67abc1d` 提交推送。
2. （已完成 2026-11-30）G3/KCR 裁决代录（`359992b`）；run 收尾 done；收尾留痕提交 `efc286b`；快照同步 `59313ba`。
3. （已完成 2026-11-30）本地收敛：备份恢复验证 PASS、快照移入 _archive、工作区 README、文档远端口径更新、origin 清除。
4. 待用户：历史 17 篇 G2 确认；三个远端 Settings 删除；PD-Q4/Q9/Q11/Q15；Skills 全新会话确认；下一批课程选题。

## 6. 最近状态更新时间

**2026-11-30 18:30**（本地收敛与远端退役准备：三仓 bundle 备份 + 恢复验证全 PASS；快照从临时目录移入 `_archive/`；工作区 README 重写为本地索引；Engine/Skills 当前文档远端口径更新；三仓 origin 清除（Skills 双上游保留）；远端删除步骤交用户执行。历史 17 篇 G2 诊断建议分已出待确认。Engine 有未提交改动：G2 诊断材料 + 本轮文档更新，按纪律不擅自提交）。前次 2026-11-30 16:20（用户批准推送 `359992b` + run 收尾：resume→PUBLISH（本地口径，build 91 docs/3157KB 全门禁绿）→FEEDBACK→**done**，write_paths 释放，46 产物；发布记录/反馈记录已落盘未提交；快照同步到 `359992b`）。前次 2026-11-30 16:05（用户裁决 G3 两项批准 + KCR 19 项全部 approve（保留原条件与证据边界）；代理代录：G3-01 登记绑定 `16864f8`、gate passed、KCR APPROVED→APPLIED→VERIFIED；审批链复核 ok、24 冻结产物有效；run 仍 REVIEW/paused，收尾与提交推送待批准）。前次 2026-11-27 13:50（G1/G2 checkpoint `67abc1d` 已提交并推送；审批记录 G1-01 / G2-01 已登记——用户授权代理代录，身份认证未进行；G3 与 KCR 仍待用户本人，run 仍 REVIEW/paused）。前次 2026-11-27 12:30（具身六课 G1/G2 用户裁决已执行：7 verified / 6 conditional / 8 保持 open；六课评分全部通过；run 仍 REVIEW/paused 等 G3 与 KCR；本轮改动未提交）。前次 2026-11-27 11:10（用户最终处置 PD-Q16：可见性暂不调整、两仓维持 Public，本项关闭；关闭前不带登录探测两仓均 HTTP 200。活跃待决收为 Q4/Q9/Q11/Q15）。前次 2026-11-27 10:20（用户裁决 PD-Q16：两仓先设 Private、再整理公开边界，待其在 GitHub Settings 执行；批准推送 Engine 与同步快照；具身六课验收保持暂停）。前次 2026-11-27 09:55（二次外部审核收尾：Pilot L13 末课页面真实点击补测通过；PD-Q3 标记被 D22 取代，活跃待决统一为 Q4/Q9/Q11/Q15/Q16；PD-Q16 范围扩展到快照仓；易过时的 HEAD 表述清理）。前次 2026-11-26 19:30（外部审核定点修复批次：视频 pilot 课程上下文缺陷修复 + 3 浏览器回归通过；文档治理收口——NOW/PENDING 关闭 Q10/Q13/Q17、Q12/Q14 转非活跃，REQUIREMENT-COVERAGE/FINAL-ACCEPTANCE/README 数字与课时口径更正，Radar README/AGENTS 改为内部模块口径，验收包版本说明更正为 ecab4b9）。D22 统一收敛已于本日 earlier 完成（备份 6/6 PASS、三仓并入、多课程切换 + quiz 上线）。逐日明细以 Engine `../CHANGELOG.md` / `../WORKFLOW_STATE.md` 为准。

## 7. 关键状态文件链接

- 整合决策与证据：[../docs/consolidation/TARGET-ARCHITECTURE.md](../docs/consolidation/TARGET-ARCHITECTURE.md) · [../docs/consolidation/ASSET-INVENTORY.md](../docs/consolidation/ASSET-INVENTORY.md) · [../docs/consolidation/MIGRATION-MAP.md](../docs/consolidation/MIGRATION-MAP.md)
- 稳定化验证报告：[plans/2026-11-25-stabilization-verification.md](plans/2026-11-25-stabilization-verification.md)
- 章程与边界：[PROGRAM.md](PROGRAM.md) · 阶段规划：[ROADMAP.md](ROADMAP.md) · 暂缓登记：[PARKING-LOT.md](PARKING-LOT.md) · PM 规则：[PROGRAM-MANAGER.md](PROGRAM-MANAGER.md)
- 待决：[decisions/PENDING_DECISIONS.md](decisions/PENDING_DECISIONS.md) · 文档导航：[PROJECT-DOCUMENTATION-INDEX.md](PROJECT-DOCUMENTATION-INDEX.md)
- 审计：[AUDIT-REPORT.md](AUDIT-REPORT.md) · [final-acceptance-2026-11-21.md](final-acceptance-2026-11-21.md) · [audits/](audits/)
- Engine 权威状态：`../WORKFLOW_STATE.md` / `../DECISIONS.md`（D22）/ `../reviews/embodied-batch1/USER-ACCEPTANCE-PACKAGE.md` / `../reviews/approvals/README.md`
- 交接索引：[handoffs/README.md](handoffs/README.md)