# 承上启下 · AI-Knowledge 新起点（2026-11-30）

> 本文件是工作区从"收敛整理"转入"日常开发"的交接文档。读完它，你知道：已经建成了什么、现在停在哪里、接下来怎么开发、哪些规矩不能破、历史在哪里找。
> 权威当前状态以 Engine `ai-knowledge-to-learning-engine/program/NOW.md` 为准；本文件是工作区级导读，不复制其内容。

## 一、承上：已经建成并验证了什么

### 1. 核心生产链真实跑通过两次（不是设计稿）

| 批次 | run | 结果 |
|---|---|---|
| HDR 视频渲染（L19） | RUN-2026-11-20-p10-hdr | INTAKE→FEEDBACK 全链 done，四件人工门全过 |
| 具身智能首批 6 课（E01–E06） | RUN-2026-11-23-embodied-batch1 | 同上，2026-11-30 收尾 done |

生产链：原始资料 → 研究 → 证据核验 → 结构化知识 → 课程教材 → 实验/练习 → 交互式学习站 → 反馈 → KCR 知识更新。**可重复，已验证。**

### 2. 资产盘点（2026-11-30 实测）

- 课程：3 条路径 / 26 份唯一课时教材（主课程 L00–L19 共 20 + 具身 E01–E06 共 6；视频 pilot 精选 5 入口复用主课程内容）。
- 交互实验 7 个；检查点练习 11 份 / 38 题（嵌入站点，教材页内可作答）。
- 证据：105 条断言 / 54 个来源 / 150 条术语 / 33 个概念。
- 离线学习站：零外部依赖，双击 `web/index.html` 即开；搜索、多课程切换、KaTeX、明暗主题、进度本地保存。

### 3. 机制（都在 Engine `tools/`，stdlib-only）

- `run_state.py`：十阶段状态机（pause/resume/retry/skip/gate/依赖检查），运行态在 `.agent/runs/`。
- `kcr_impact.py` + `kcr/`：知识变更影响分析（Source→Claim→Concept→Lesson→Quiz→Course→Website）+ 契约校验。
- `approval_chain.py`：审批绑定提交号与产物哈希，发布前复核。
- `build_site.py` / `validate_site.py` / `test_publish_boundary.py` / `review_gate.py`：构建 + 20 项结构门禁 + 发布边界 v2（未登记资产默认拒绝）+ 断言误标检查。

### 4. 关键决策（详见 Engine `DECISIONS.md`）

- **D22（2026-11-26）**：五项目收敛为两仓（Engine 核心 + Skills 共享库）；Program 并入 `program/`、Radar 并入 `integrations/github-radar/`、Governance 归档 `legacy/`。
- **本地优先（2026-11-30）**：三个 GitHub 远端已由用户删除，本地完整保留；GitHub 是可选协作设施，不是运行前提。
- **工作区镜像（2026-12-01）**：整个工作区的文件镜像同步到 <https://github.com/Vin535LFJ/AI-Knowledge-WorkSpace>（扁平快照，不含各项目 `.git` 历史，含未提交成果）；仅供审阅与留存，研发以本地为准。
- **D02**：在线发布未授权，站点仅本地。

### 5. 历史在哪里

| 内容 | 位置 |
|---|---|
| 逐批执行记录 / 决策索引 | Engine `CHANGELOG.md` / `DECISIONS.md` |
| 收敛备份（bundle + 工作副本 + ignored 数据，恢复验证 PASS） | `..\AI-Knowledge-backups\2026-11-30-local-consolidation\` |
| 旧快照仓 / 退役三仓 / 收敛报告（含经验总结） | 同上 `workspace-cleanup\` 与 `..\2026-11-26-consolidation\retired\` |
| 工作区备份指针 | `_backups/README.md` |

## 二、现在停在哪里（事实）

- Engine HEAD `efc286b`（master），Skills HEAD `d6fa00f`（main，双上游保留）；两仓本地 git 完整，无 origin（Skills 有 upstream-en/upstream-zh）。
- 门禁全绿：validate OK / publish 35 / 105 claims 误标 0 / 自测 16+28+15 / radar 58。
- **有一批未提交改动**（已备份，未擅自提交）：Engine 的 17 篇 G2 诊断材料 + 本轮文档更新；Skills 3 个文档。新起点基线提交待用户一句话批准。

## 三、待用户裁决（开发前清掉最顺）

| 项 | 材料 | 说明 |
|---|---|---|
| 历史 17 篇 G2 评分确认 | Engine `reviews/G2-historical-17-diagnostic-2026-11-30.md` | 建议分 86–92 全 ≥85；L08 修订后通过；确认栏留空，确认或改分后按 L19 模式代录 |
| PD-Q4 | `program/decisions/PENDING_DECISIONS.md` | Radar GitHub PAT（无 token 则 60 req/h） |
| PD-Q9 | 同上 | LXD 实验页试点是否推广到其余 6 个实验 |
| PD-Q11 | 同上 | 15 项源勘误是否反馈 Robot_Learn 所有者 |
| PD-Q15 | 同上 | Radar 真实库 init-db 升级（副本验证已通过） |
| 新起点基线提交 | 本文件 §二 | 批准后按仓各一笔提交（远端已删，只提交不推送） |
| 自有技能库整合路线 | `SKILL-LIBRARY-PLAN.md` | 四条路线对比（§3A）+ 6 个决策点（§8）；裁决前不创建任何技能 |

## 四、启下：接下来怎么开发

### 日常入口

1. `ai-knowledge-to-learning-engine/program/NOW.md` —— 当前主项目/阶段/任务/阻塞/下一步（七字段）。
2. `program/ROADMAP.md` —— NOW/NEXT/LATER。NEXT：embodied 扩到 12–19 课，或转其他领域（gpu/procedural/ai-engineering journey），由用户定。
3. `docs/USER-GUIDE.md` —— 完整工作流、命令、排障、审批方式。

### 新一批内容生产的标准循环

```powershell
cd ai-knowledge-to-learning-engine
py -3 tools/run_state.py new --run-id RUN-<日期>-<主题> --owner <agent> --title "..." --gate G3 --kcr --write-path <路径...>
py -3 tools/run_state.py start --run-id <RUN>
# INTAKE→RESEARCH→EVIDENCE→ARCHITECT→WRITE→DESIGN→PRACTICE→REVIEW：每阶段登记 artifact 再 advance
py -3 tools/run_state.py artifact --run-id <RUN> --path <产物> --note "..."
py -3 tools/run_state.py advance --run-id <RUN> --reason "..."
# REVIEW 停下等人工门：G1（断言）/G2（评分）/G3（发布就绪）/KCR（变更追认）
# 人工裁决后：approval_chain record → gate --pass → kcr APPROVED → resume → PUBLISH（本地）→ FEEDBACK → done
```

**人工门不可代批**：AI 只出带证据的诊断建议分，用户确认才算裁决；代录必须标注"代理代录、未经身份认证"。顺序：先裁决 → 提交 checkpoint → 再登记审批（绑定提交号与哈希）。

### 每次收工的门禁

```powershell
py -3 tools/build_site.py
py -3 tools/validate_site.py
py -3 tools/test_publish_boundary.py
py -3 tools/review_gate.py
py -3 tools/kcr/selftest_impact.py      # 16
py -3 tools/kcr/selftest_runstate.py    # 28
py -3 tools/kcr/selftest_approval.py    # 15
```

### 新建项目

直接在工作区创建独立文件夹，自己的 `.git`、README、按需 AGENTS.md/docs/tests。不嵌套 git、不建外层超级仓、不建中央管理平台（PROGRAM.md §7 明确不做）。

## 五、规矩（跨会话有效）

1. commit/push 需用户逐次明确批准；禁 force push/改写历史（需单独批准）。
2. 人工门（G1/G2/G3/KCR）不代批、不自评。
3. 删除先备份并恢复验证；项目内删除走回收站接口；远端操作由用户执行。
4. 历史事实（旧 URL/SHA/审计）不改写；只更新当前有效文档。
5. 提交身份用 GitHub noreply（各仓 local config，不改全局）。
6. 数字/哈希必须实测回查；不声称未验证的完成。
7. 在线发布受 D02 约束，未授权不做。

## 六、已知遗留（不阻塞开发）

- OmniWorld-Engine 的 skills-lock 引用已删除的 Skills 远端：其在线重装会失败，技能本地完整；OmniWorld 不在本工作区范围，由用户决定何时处理。
- Skills 全新会话验证未做（会话重建后验证过发现/加载/执行）。
- Engine `site-vitepress/node_modules`（89MB）可再生，只影响 VitePress 镜像构建，离线站不依赖。