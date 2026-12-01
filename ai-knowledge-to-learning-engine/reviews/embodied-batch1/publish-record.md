---
doc_id: EMB-PUBLISH-RECORD
type: review-material
status: active
owner: qwenwork
created: 2026-11-30
updated: 2026-11-30
related_adr: []
generated: false
---

# PUBLISH 记录 · embodied-loop-journey 首批 6 课（本地口径）

> run `RUN-2026-11-23-embodied-batch1` · PUBLISH 阶段产物 · 2026-11-30 16:17
> **本地发布口径（D02）**：本记录证明学习站 bundle 已按发布边界构建并通过全部门禁；**不做在线发布**，不部署到任何公网服务。G3 通过不含在线发布授权。

## 1. 发布对象

- 课程：embodied-loop-journey《具身智能：一条指令如何变成物理动作》，首批 6 课 E01–E06（independent 课程）。
- 站点：离线学习站 `web/`（零依赖，双击 `web/index.html` 或本地 http.server 即可使用）。
- 源版本：Engine `359992b`（G3/KCR 裁决代录提交，已推送远端并 ls-remote 核实）。

## 2. 构建与门禁证据（2026-11-30 16:16 本机实跑）

| 项 | 结果 |
|---|---|
| build_site | OK，91 docs，3157 KB（3,232,506 字节），673 chapter term cards |
| validate_site | OK（含 registry 一致性、发布边界、公式保护等全部检查） |
| test_publish_boundary | Ran 35 tests，OK（skipped=1，符号链接用例受本机权限限制） |
| review_gate | 105 claims = 31 verified / 61 open / 13 conditional，误标 0 |
| check_chapter_arc（主课程 19 篇） | 0 FAIL / 0 ERROR |
| check_chapter_arc（具身 6 篇） | 0 FAIL / 0 ERROR |
| check_visual_floor（具身 6 篇） | 6/6 通过 |

bundle 内容与 `16864f8` 时构建逐键一致（仅 generatedAt 时间戳不同，已按既定做法还原时间戳噪音）；本批裁决代录未改任何站点内容。

## 3. 验收链（全部已闭合）

- G1（21 条断言）/ G2（六课评分 88/91/91/92/90/88）：2026-11-27 用户裁决，checkpoint `67abc1d`，记录 G1-01 / G2-01。
- G3（发布就绪 + 课时页正文入口修复认可）：2026-11-30 用户裁决，记录 G3-01（绑定 `16864f8`，25 产物哈希），gate passed，verify ok。
- KCR-2026-11-002：19 项全部 approve（原条件与证据边界保留），子状态 VERIFIED。
- 审批记录均为代理代录、未经身份认证（审批人仅为字符串）。

## 4. 随同发布保留的已知限制

- 无交互实验（具身 6 课为概念/计算课，检查点测验已上线）。
- Tobin 2017 / DAgger 2011 两篇论文只核了摘要与官方出处，未逐字核全文。
- 浏览器验收仅 Edge 无头（29 场景），无其他浏览器、真机、人眼视觉验收。
- 无独立 CI；门禁为本机实跑留存证据。
- 15 项源勘误已登记队列，未反馈 Robot_Learn 所有者（待决）。
- 课时页"课文正文"入口的视觉效果未人眼验收（存在、可点击、落点正确已验证）。

## 5. 使用方式

```powershell
cd ai-knowledge-to-learning-engine
py -3 tools/build_site.py
py -3 -m http.server 8791 --directory web   # 或双击 web/index.html
```

教材模式顶部切换"具身智能"课程；课时页含学习目标、前置检查、课文正文入口、课源阅读清单与检查点测验。