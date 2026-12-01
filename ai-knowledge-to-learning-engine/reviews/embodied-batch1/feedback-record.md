---
doc_id: EMB-FEEDBACK-RECORD
type: review-material
status: active
owner: qwenwork
created: 2026-11-30
updated: 2026-11-30
related_adr: []
generated: false
---

# FEEDBACK 记录 · embodied-loop-journey 首批 6 课

> run `RUN-2026-11-23-embodied-batch1` · FEEDBACK 阶段产物 · 2026-11-30
> 如实说明：站点为本地离线口径（D02），**尚无真实学习者使用反馈**。本记录汇总生产与验收过程中已收集到的反馈及其处置；学习者反馈渠道待实际使用后开启。

## 1. 已收集的反馈与处置

| 来源 | 反馈要点 | 处置 |
|---|---|---|
| 独立审读（首轮，3 审读员） | E02 blocker（建立时间与位置落后混淆）+ 各课 major/minor | 全部修复，复审确认（independent-review.md） |
| 独立复审（修复后） | E03 三维框设定改坏、E06 GPU 表述只修一半等 | 二次修复 + 复评（recheck-after-fix / targeted-recheck） |
| 方案甲专项复核 | 11 项最小修复 9 项修对 + 6 处收尾问题 | 全部处置（recheck-planA-fixes.md） |
| 外部审核（GPT，多轮） | 验收包过时表述、KCR 材料缺失、命令顺序口径、课时页正文入口缺口 | G3-readiness-addendum 逐条对照；入口已修复（16864f8）并浏览器回归 |
| 用户裁决 | G1 整类采纳 / G2 建议分确认 / G3 两项批准 / KCR 19 项批准（保留条件） | 已代录并登记（G1-01/G2-01/G3-01 + review-decision） |
| 浏览器验收（29 场景） | 零报错、零溢出；课时页入口真实点击落点正确 | browser-qa-g3-20261127.json |

## 2. 遗留反馈项（不阻塞本 run 闭环，已登记去向）

- 15 项源勘误（Robot_Learn）：是否反馈源库所有者待用户裁决（PD-Q 清单）。
- L02–L18 历史 17 篇 G2 评分未做：历史教材线，另行安排。
- 课时页入口视觉、其他浏览器/真机体验：待实际使用反馈。
- PD-Q4/Q9/Q11/Q15：活跃待决项，见 program/decisions/PENDING_DECISIONS.md。

## 3. 学习者反馈渠道（待开启）

站点目前仅本地使用。后续如开放给真实学习者，反馈入口与收集方式另行设计（不在本 run 范围）；本 run 的 FEEDBACK 阶段以"生产/验收反馈已闭环、学习者反馈渠道如实标注未开启"为完成口径。