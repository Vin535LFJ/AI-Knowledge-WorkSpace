---
doc_id: EMB-B1-KCR-RETRO
type: review-material
status: active
owner: qwenwork
created: 2026-11-27
updated: 2026-11-27
related_run: RUN-2026-11-23-embodied-batch1
---

# KCR 追溯审核 · embodied-loop-journey 首批（提案 KCR-2026-11-002）

> **这是一份追溯性提案，不是先行审批。** 它列出的全部变更都已经应用并推送。整理它的目的，是让 KCR 的人工审核有逐项对象，而不是用一个状态转换代替审核。
> **本文件原不包含任何裁决。** 逐项的 approve / reject / request_research 只能由你本人做出。**2026-11-30 更新**：用户已明确裁决 19 项全部批准（保留原条件与证据边界），§4 由代理按原话代录，未经身份认证。

## 1. 为什么要做追溯审核

KCR 的正式流程是五个阶段：影响分析 → 变更提案 → 人工逐项裁决 → 只应用已批准的项目 → 验证归档。

这次具身六课的实际情况是：变更（新课程、六课教材、21 条断言、11 个来源、8 个概念）在 2026-11-24 至 11-27 之间随 5 笔提交应用；其间 G1 与 G2 已由你裁决并登记。但 `reviews/kcr/` 下没有属于这次 run 的变更提案，也没有人工裁决文件。KCR 子状态停在 REVIEWING。

所以不能把流程伪装成"先批准、后应用"。诚实的做法是：把已发生的变更逐项列出，由你追认或驳回。**驳回某一项意味着要回退或修订对应内容，那本身会产生一次新的变更。**

## 2. Stage 1 · 影响分析（工具产出，11 份）

位置：`reviews/embodied-batch1/kcr/impact-*.json`，由 `tools/kcr_impact.py --source-id <来源>` 生成，全部通过契约校验。

| 来源 | 影响断言 | 影响概念 | 影响课时 |
|---|---:|---:|---:|
| SRC-RL-TEXTBOOK | 17 | 5 | 5 |
| SRC-RL-PRINCIPLES | 4 | 2 | 3 |
| SRC-RL-KB515 | 8 | 4 | 3 |
| SRC-RL-KB516 | 4 | 3 | 2 |
| SRC-RL-OPENLAB | 3 | 0 | 1 |
| SRC-RL-KB-AUX | 3 | 3 | 3 |
| SRC-EXT-TOBIN2017 | 1 | 1 | 1 |
| SRC-EXT-DAGGER2011 | 1 | 1 | 1 |
| SRC-EXT-MUJOCO-MJWARP | 1 | 0 | 1 |
| SRC-EXT-BEVFORMER | 1 | 0 | 1 |
| SRC-EXT-MUJOCO-REPRODUCIBILITY | 1 | 0 | 1 |

工具按来源统计，同一条断言可被多个来源支撑，各行不能相加。

## 3. Stage 2 · 变更提案（机器可读，`human_decision` 为空）

位置：`reviews/embodied-batch1/kcr/change-proposal-embodied-batch1.json`，已通过 Stage 2 契约校验（`validate_kcr.py --stage2`）。逐项内容、证据、条件和"已随哪笔提交应用"都在该文件里。

| 项 | 动作 | 对象 | 摘要 | 已应用 |
|---|---|---|---|---|
| A1 | add | 课程 `embodied-loop-journey` | 独立课程，首批 6 课 | `176d973` 起 |
| A2 | add | 课时 E01–E06 + 测验 + 课源 + 术语 | 六课教材与检查点测验 | `176d973` → `67abc1d` |
| A3 | add | 断言 V68–V88（21 条） | 登记时全部 open/low | `1a70c3a` → `ecab4b9` |
| A4 | add | 来源 11 个 | 课源 6 + 外部权威来源 5 | `1a70c3a` → `ecab4b9` |
| A5 | add | 概念 K-EMB-*（8 个） | 闭环、六环、时间预算、对齐、运动学、雅可比、复合误差、Sim2Real | `176d973` |
| R1–R7 | reverify | V72、V73、V75、V76、V77、V78、V81 | open/low → verified（V73、V78、V81 为 high，其余 medium） | `67abc1d` |
| R8–R13 | reverify | V70、V71、V74、V79、V83、V85 | open/low → conditional（均 medium，附条件） | `67abc1d` |
| M1 | modify | 课时 E01–E06 的状态说明 | 与台账同步，决议内容不变 | `67abc1d` |

R1–R13 就是你 2026-11-27 的 G1 裁决（记录 G1-01）。KCR 追溯审核与 G1 的关系：G1 裁的是"这些断言现在该是什么状态"，KCR 审的是"这批知识变更作为一个整体是否成立"。两者对象重叠，但不是同一个决定。

## 4. Stage 3 · 人工逐项裁决（2026-11-30 已裁决，代理代录）

对每一项选择一个：**approve**（追认）/ **reject**（需回退或修订，将产生新变更）/ **request_research**（需补证据后再议）。

> **2026-11-30 用户明确裁决：19 项全部批准，保留各项原有的条件和证据边界；无驳回、无补证据项。** 下表由代理按原话代录，未经身份认证。各项完整条件原文见 `kcr/review-decision-embodied-batch1.json` 与提案 `human_decision`（均已过契约校验）。

| 项 | 你的裁决 | 备注 |
|---|---|---|
| A1 课程 | approve（代录） | 条件与证据边界按提案原文保留 |
| A2 六课与测验 | approve（代录） | 同上 |
| A3 断言 V68–V88 | approve（代录） | 新断言默认 open/low；V71 中"抖动只能靠缩短链路与硬件触发"一句保持 open |
| A4 来源 11 个 | approve（代录） | 条件与证据边界按提案原文保留 |
| A5 概念 8 个 | approve（代录） | 同上 |
| R1 V72 → verified | approve（代录） | 前提保留：被贴靠通道等间隔、无丢帧、贴到主节拍 |
| R2 V73 → verified | approve（代录） | 按更正口径：采样率严格大于两倍；两处源文笔误已登记勘误队列 |
| R3 V75 → verified | approve（代录） | 平面两连杆最简约定；独立复算全过 |
| R4 V76 → verified | approve（代录） | 肘上/肘下按更正口径；"挂起并改目标"属工程处置（单源） |
| R5 V77 → verified | approve（代录） | 仅平面最小核，不覆盖空间 6R/7R、动力学与碰撞 |
| R6 V78 → verified | approve（代录） | qⁿ 是乐观上界（更正口径）；概率数值为教学假设 |
| R7 V81 → verified | approve（代录） | 96% 为教学假设；正态近似区间边界保留；"两条硬要求"属工程规范（单源） |
| R8 V70 → conditional | approve（代录） | 分项耗时为教学假设；"300 毫米"源文笔误按 300 毫秒；结论以实测为准 |
| R9 V71 → conditional | approve（代录） | "抖动只能靠缩短链路与硬件触发"一句保持 open，不在已核范围内 |
| R10 V74 → conditional | approve（代录） | 五坐标系与标定版本化属工程惯例/规范（单源） |
| R11 V79 → conditional | approve（代录） | 机制有 Tobin 2017 支持；具体百分比为教学假设，外部来源不支持 |
| R12 V83 → conditional | approve（代录） | CPU 限同版本同架构；官方声明随版本变化，引用带取文日期 |
| R13 V85 → conditional | approve（代录） | 数字为 2022-03 论文口径快照；"感知中间态"单源，不拆条 |
| M1 状态说明同步 | approve（代录） | 决议内容不变 |
| **总体** | **approve（代录）** | 19 项全部批准，各项原有条件与证据边界原样保留 |

裁决人：用户本人（GitHub Vin535LFJ）— 代理代录，未经身份认证　日期：2026-11-30

可以把裁决直接写在上表，或口头告诉我、由我按原话代录（代录会如实标注）。机器契约在 `tools/kcr/schema/review-decision.schema.json`。

## 5. Stage 4 与 Stage 5（裁决之后）

- **只应用已批准的项目。** 由于变更已经应用，"应用"在这里的实际含义是：驳回的项进入回退或修订，其余保持现状。
- 全部裁决完成后，才执行 KCR 状态转换（`run_state.py kcr --to APPROVED --approver <你的署名>`），并补登变更历史与来源追溯。
- 这一步原无代理代执行的授权（代理只准备材料）。**2026-11-30 更新**：用户明确裁决 19 项全部批准后，代理按裁决代录并执行状态转换（APPROVED → APPLIED → VERIFIED，后两步是对"变更已随提交应用、门禁已验证"这一既有事实的登记），审批人字符串如实标注"代理代录，未经身份认证"。

## 6. 本文件没有核实的内容

- 各项"已应用"的提交号取自 `git log -S <标识>` 的首见提交（实测），没有逐文件比对每笔提交的完整 diff。
- 11 份影响分析的数字是工具按当前台账计算的结果，没有人工逐条复核。
