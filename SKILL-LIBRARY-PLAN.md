# 自有技能库评估与规划（提案）

> 日期：2026-12-01 · 状态：**评估完成，含四条整合路线的横向对比（§3A），待用户裁决后才进入建设**
> 范围：评估 superpowers、matt-pocock-skills-zh-cn、Recursive Self-Improvement（Skill∞）三个来源，
> 规划一个自有的「通用代码开发 + 项目管理」技能库。本文档只是提案，未创建任何技能或项目。

---

## 1. 结论先行

**可以综合，但建议"提炼重组"，不是"三库合并"。**

- 三个来源恰好覆盖三个互补层次：superpowers = **执行纪律**，matt-pocock = **项目/规格管理**，Skill∞ = **技能自我改进的元方法**。
- 直接合并 51+ 个技能会制造发现噪声（本宿主技能检索按描述排序、会话内目录固定，已实测过装多了搜不到的问题），也违反本项目群"不建中央管理平台"的既定原则。
- 推荐形态：**一个 6–8 个新技能 + 复用 3 个已装技能的小型精选库**，其中 1 个元技能负责库自身的演进。
- 你已有的工程纪律（人工门不代批、证据先于断言、审批链、备份先行）**恰好是 Skill∞ 要求的"评分不可被自我改进触碰"的落地形式**——这是自有库相对三个来源的独特价值，不是从零发明。

## 2. 三个来源的实测评估

### 2.1 superpowers（已安装于宿主技能目录）

实测 14 个核心流程技能：using-superpowers（路由）、brainstorming、writing-plans、executing-plans、
subagent-driven-development、test-driven-development、systematic-debugging、verification-before-completion、
requesting/receiving-code-review、finishing-a-development-branch、using-git-worktrees、
dispatching-parallel-agents、writing-skills。

| 维度 | 评估 |
|---|---|
| 强项 | 流程纪律最硬：先头脑风暴再动手、先计划再写码、完成前必须跑验证命令并出示输出（"evidence before assertions"）、审读反馈要技术核实而非表演性同意。与你的工程纪律同源 |
| 弱项 | 无项目管理层（无范围控制/路线图/准入规则）；部分技能假设 Claude Code hooks 与 git worktree 环境；无 issue tracker 集成 |
| 许可 | 安装目录未附 LICENSE；上游 obra/superpowers 许可证**需核实后再引用原文**（规划按"需署名、待核实"处理） |
| 可用性 | 已在本宿主运行，格式兼容已验证 |

### 2.2 matt-pocock-skills-zh-cn（本地仓，AI-Knowledge 内）

实测 37 份 SKILL.md（31 份列入发布清单）：engineering 20 / productivity 7 / misc 4 / in-progress 6。

| 维度 | 评估 |
|---|---|
| 强项 | 项目管理原语最全：to-spec（对话→规格）、to-tickets（规格→带阻塞边的 ticket）、triage（状态机分诊）、wayfinder（超大工作规划成决策地图）、retro（会话复盘）、grilling（追问式压测计划）、domain-modeling、codebase-design（深模块词汇） |
| 弱项 | 以 TypeScript/issue tracker 为前提（setup-matt-pocock-skills 先配置 tracker）；in-progress 6 个不稳定；部分技能仅限用户点名调用；与 superpowers 大量重叠（tdd/code-review/diagnosing-bugs/handoff/writing-for-agents 两边都有） |
| 许可 | **MIT（实测 LICENSE 文件）**，可提炼改编，需保留署名 |
| 定位 | 保持为**上游来源仓**不动（既定决策），自有库从中提炼，不 fork 不并入 |

### 2.3 Recursive Self-Improvement = Skill∞（arXiv 2610.35434）

实测确认：对应论文 Skill∞: Recursive Self-Improvement for Agent Skill Optimization（NUS/CityU，2026-10），
官方仓库 taowangcheng/Skill-Infinity **代码尚未发布**（"The code will be released soon"）。
本地与 GITCODE 全盘搜索无此技能文件。**可采纳的是方法论，不是代码。**

核心方法（论文 §3，可手工落地为元技能）：

1. **双环**：元技能指导优化任务技能；同一程序也优化元技能自身。
2. **单轮迭代**：查档案（历史）→ 从执行轨迹诊断父技能 → 提 1–2 个候选（附提案理由）→ 评估 → **独立评审**（隔离上下文，只看父/候选包+提案+证据）→ 选下一父本或停止。
3. **自适应预算**：每技能候选数上限（论文默认 4），由元代理按剩余失败面决定花多少、何时停。
4. **原生发现**：不注入不提示，靠 name+description 被自主加载——**description 本身也是优化对象**。
5. **评分不可自改**：reward/验证器在自我改进范围之外，防止"改评分刷分"。
6. 独立评审拒绝三类候选：无实质变化、从未被激活、照写不可用。

| 维度 | 评估 |
|---|---|
| 强项 | 给"技能库如何越用越好"提供了可执行闭环；独立评审+固定评分与你的"人工门不代批、审读换人"纪律完全同构 |
| 弱项/限制 | 论文依赖自动验证器（SkillsBench 式 reward）；你的场景多数任务没有自动评分——**用门禁脚本+人工裁决充当固定评分**是必要适配；代码未发布，无法直接装 |
| 许可 | 论文方法可自由实现；若日后引用其代码需再看仓库许可 |
| 生态参照 | 已有轻量实践版（self-improving-agent 系列：错误/教训落盘→重复出现→晋升为规则），可作元技能的简化起点 |

### 2.4 你已有的第四来源（不要忽略）

- **Engine 房规技能**：research-to-learning、learning-experience-design（SKILL.md + references/ + assets/ + scripts/ + USAGE.md + preview/ 试点记录 + Floor 门禁脚本）——**自有库的结构模板直接沿用这套**。
- **已装宿主技能**：ai-coding-doc-governance（文档治理全流程）、handoff、writing-for-agents、create-skill/writing-skills——**复用，不重造**。
- **Program 实践**：NOW/ROADMAP/PARKING-LOT 四文件、四问准入、单主线规则、审批链（approval_chain）、run_state 状态机——项目管理技能的素材来自这里，比两个外部库更贴合你的实际。

## 3. 重叠矩阵与缺口

| 能力 | superpowers | matt-pocock | 自有现状 | 结论 |
|---|---|---|---|---|
| 头脑风暴/需求澄清 | brainstorming | grilling/grill-me | — | 重叠，提炼合一 |
| 计划编写 | writing-plans | to-spec/to-tickets/wayfinder | — | 互补：前者管"怎么写计划"，后者管"规格/ticket/大地图" |
| TDD | test-driven-development | tdd | — | 重叠，取 superpowers 版纪律 |
| 调试 | systematic-debugging | diagnosing-bugs | — | 重叠，提炼合一 |
| 完成前验证 | verification-before-completion | — | 门禁脚本实践 | superpowers 独有，必收 |
| 代码审读 | requesting/receiving-code-review | code-review | 独立审读代理实践 | 三方合一 |
| 分支收尾/并行 | finishing-branch/worktrees/parallel-agents | — | — | superpowers 独有，按需收 |
| 项目范围/路线图/准入 | — | — | **Program 四文件+四问** | 两库都没有，自有素材 |
| 复盘 | — | retro | CHANGELOG/审读记录 | 提炼 |
| 交接 | — | handoff | 已装 handoff | 复用 |
| 文档治理 | — | — | 已装 ai-coding-doc-governance | 复用 |
| 技能编写/演进 | writing-skills | writing-for-agents | create-skill + LXD 试点模式 | 元技能素材 |
| **技能库自我改进闭环** | — | — | — | **Skill∞ 独有，最大缺口** |

## 3A. 整合路线横向对比（供复核）

"怎么整合"有四条路，差别不在能不能做，而在**发现成本、许可风险、沉淀归属**三项。

| | 路线 A：全量合并 | 路线 B：分层并存 | 路线 C：精选提炼（推荐主体） | 路线 D：薄路由 + 安装清单 |
|---|---|---|---|---|
| 做法 | 14 + 31 + 自有技能放进一个库，人工去重 | 三源各自独立不动，只在 README 写"什么任务查哪个库" | 自建 6–8 个，每个从三源**取方法重写**；复用 3 个已装；来源仓不动 | 不新建技能，只写 1 个 router + 按项目类型的安装子集清单 |
| 发现成本 | 最差：45+ 技能，实测本宿主按描述排序、会话内目录固定，装多了搜不到 | 差：三处查找，路由靠人记 | 最好：总量 ≤10，触发词可控 | 中：清单本身仍要装 20–30 个 |
| 许可 | 混合（superpowers 待核实）风险最高 | 清晰（各守各的） | 可控：方法重写不受版权约束，MIT 部分署名 | 清晰 |
| 沉淀归属 | 杂糅，看不出哪些是你的 | 无自有沉淀 | **你的 Program 实践、人工门纪律、LXD 房规成为主干** | 无 |
| 上游同步 | 断（fork 后难回流） | 保持 | 来源仓保持可同步 | 保持 |
| 前期投入 | 大（去重 10+ 组） | 零 | 中（逐个试点验证） | 小 |
| 元技能附着点 | 有但对象太杂 | 无 | **有，对象就是自建技能** | 无 |

**推荐组合：C 为主体，吸收 B 和 D 各一点。**

- 对 matt-pocock 来源仓保持 **B 的关系**：不并入、可继续同步上游，自有库只从中提炼。
- 吸收 **D 的薄路由**：`dev-router` 就是路由，但路由指向的是自建技能而非 30 个来源技能。
- 不走 A：去重成本高且违反"不建中央管理平台"的既定原则。

### 来源技能去向（按组）

| 来源技能组 | 去向 |
|---|---|
| superpowers：brainstorming / writing-plans / tdd / debugging / verification / 双向 code-review | **提炼进** plan-and-scope、implement-verify、code-review-loop |
| superpowers：finishing-branch / worktrees / parallel-agents | 暂不收（本机单分支为主，并行子代理已是宿主能力）；出现真实需求再收 |
| superpowers：using-superpowers / writing-skills | 方法进 dev-router 与 skill-evolve，原文不复制 |
| matt-pocock：to-spec / to-tickets / triage / wayfinder / grilling / retro | **提炼进** plan-and-scope、project-manager |
| matt-pocock：tdd / code-review / diagnosing-bugs / handoff / writing-for-agents | 不收（与 superpowers 重叠或已装同名技能） |
| matt-pocock：其余 productivity / misc / in-progress 22 个 | 不收，来源仓按需点名 |
| 已装：handoff / writing-for-agents / ai-coding-doc-governance | **原样复用** |
| 自有：Program 四文件 + 四问、审批链、门禁脚本、LXD 房规 | **主干素材**，进 project-manager 与 skill-evolve |

## 4. 目标形态（建议）

**一个文件夹 = 一个技能库**，不是平台、不是注册表、不是管理系统。每个技能是自包含目录
（SKILL.md + references/ + 可选 scripts/），装进宿主技能目录即生效。

### 4.1 新建技能清单（草案，6–8 个）

| # | 技能名（暂定） | 职责 | 主要来源 |
|---|---|---|---|
| 1 | `dev-router` | 薄路由：按任务类型指到下面的技能；含"先查已有技能再动手"纪律 | using-superpowers + ask-matt 模式 |
| 2 | `plan-and-scope` | 澄清→规格→计划→准入四问；新想法默认进 Parking Lot | brainstorming + grilling + writing-plans + to-spec + **Program 四问** |
| 3 | `implement-verify` | TDD 循环 + 完成前验证（证据先于断言）+ 调试根因纪律 | superpowers tdd/debugging/verification 三合一（也可拆 3 个，见 §8 决策点） |
| 4 | `code-review-loop` | 请求审读（换人/子代理）+ 接收反馈（技术核实不盲从）+ 修复复核 | superpowers 双向审读 + matt code-review + 你的独立审读实践 |
| 5 | `project-manager` | NOW/ROADMAP/PARKING-LOT 维护、单主线、状态实测不转述、交接与留痕 | **你的 Program 实践为主**，retro/wayfinder 为辅 |
| 6 | `skill-evolve`（元技能） | Skill∞ 式闭环：档案→诊断→候选→独立评审→人工批准→晋升/回退；description 也是优化对象；预算上限；评分=门禁脚本+人工裁决，不可自改 | Skill∞ 方法论 + writing-skills + LXD 试点记录模式 |
| 7 | `finish-and-handoff`（可选） | 分支收尾决策 + 提交分组纪律 + 交接文档 | finishing-a-development-branch + 已装 handoff 的补充（若与 handoff 重叠则并入 5） |

### 4.2 复用不重造（3 个）

`handoff`、`writing-for-agents`、`ai-coding-doc-governance`（均已安装且实测可用）。

### 4.3 明确不做

- 不合并 51 个技能、不建技能注册表/管理 Dashboard（防膨胀六问）。
- 不动 matt-pocock 来源仓、不动 FROZEN 的 pae-project-development。
- 不引入 Claude Code hooks 依赖；脚本一律 stdlib Python/PowerShell 兼容本机。
- 元技能**不自动改任何技能**：候选必须过独立评审 + 你本人批准才落盘（与 G1/G2/G3 同构）。

## 5. 关键设计决策

1. **固定评分适配**：Skill∞ 靠自动 reward，你的场景用「可复跑门禁脚本（客观）+ 用户裁决（主观）」双层充当验证器，且验证器本身不在 skill-evolve 的可改范围内。
2. **独立评审落地**：用只读子代理（未参与写作者）评审候选技能包，输出 blocker/major/minor——沿用 Engine 审读纪律。
3. **发现性设计**：description 用「触发词 + 场景」写法（本宿主检索按描述匹配，已实测长描述钉钉技能会挤掉短描述技能）；中英双语 frontmatter 参照 ai-coding-doc-governance。
4. **演进留痕**：每次技能修改带 Evolution/Correction 标记（日期+来源事件+理由），档案落 `evolution/` 目录；试点记录模式照 LXD 的 preview/PILOT-*.md。
5. **安装与验证**：装进 `C:\Users\Giant\.qwenworkcn\skills\`；已知约束——**当前会话技能目录固定，新装技能需新会话才可发现**（2026-11-25 实测），每批安装后开新会话验证发现+调用。
6. **许可合规**：matt-pocock MIT 需署名；superpowers 上游许可核实前不逐字复制原文，只提炼方法重写。

## 6. 分阶段计划（每阶段有验收，批准后才进下一阶段）

| 阶段 | 内容 | 验收标准 |
|---|---|---|
| **P0 评估**（本文档） | 三源实测 + 重叠分析 + 形态建议 | 你裁决 §8 决策点 |
| **P1 骨架 + 2 个试点** | 建库目录 + dev-router + project-manager（素材最足、风险最低）；装宿主 | 新会话能发现并真实调用；project-manager 在一个真实项目上跑通一次状态盘点 |
| **P2 核心开发环** | plan-and-scope / implement-verify / code-review-loop，每个技能用一个真实小任务试点 + 独立审读 | 每技能有试点记录 + 审读通过；与已装技能无触发冲突 |
| **P3 元技能** | skill-evolve：先对 P1/P2 某个技能跑一轮完整演进（诊断→候选→独立评审→你批准→落盘→新会话复测） | 一轮闭环留痕完整；未批准候选零落盘；评分脚本未被改动 |
| **P4 收敛与维护** | 修剪重叠、写库 README/USAGE、定维护规则（每月修剪、重复教训晋升） | 库 ≤10 个自建技能；发现性复测通过；维护规则成文 |

每阶段独立提交（库若建 git 仓），不跨阶段混性质改动。

## 7. 风险与边界

| 风险 | 对策 |
|---|---|
| 技能名/触发词与已装 51 个技能冲突（handoff、writing-for-agents、tdd 类） | 自建技能用统一前缀或独特触发词；P1 先做冲突扫描 |
| 发现噪声：装多了搜不到 | 总量控制 ≤10 自建；description 精写；每批新会话实测 |
| Skill∞ 无自动评分导致"自我改进刷分" | 评分=门禁+人工裁决，元技能不可改评分；独立评审拒绝无实质变化候选 |
| 与"单主动开发项目"规则冲突 | 技能库定位为**工具建设**，穿插进行不占主线；或经你批准列为独立小项目（§8 决策点 1） |
| superpowers 许可未核实 | 核实前只提炼方法重写，不复制原文 |
| 元技能演进失控 | 预算上限（每轮 ≤2 候选、每技能 ≤4）；所有落盘需你批准；evolution/ 档案可回退 |

## 8. 待你裁决的决策点

0. **整合路线**：A 全量合并 / B 分层并存 / **C 精选提炼（推荐，吸收 B 的上游关系与 D 的薄路由）** / D 薄路由 + 清单。详见 §3A。
1. **库的位置与形态**：
   - A（推荐）：独立文件夹 `C:\Users\Giant\Desktop\GITCODE\agent-skills`（跨项目工具，独立 git 仓，本地优先不建远端）——属新建项目，需你批准；
   - B：放 AI-Knowledge 内作第三个目录（与"两项目"收敛口径冲突，需改 README）；
   - C：不建库，只把 2–3 个技能直接装宿主技能目录（最轻，但无版本管理）。
2. **粒度**：implement-verify 三合一（省发现面）vs TDD/调试/验证拆三个（触发更精准）？推荐先三合一，试点后按发现性数据决定拆不拆。
3. **元技能时机**：P3 再做（推荐，先有被优化对象）vs 现在就做。
4. **命名语言**：技能名英文 + 描述中英双语（推荐，参照 ai-coding-doc-governance）vs 全中文。
5. **superpowers 许可核实**：是否授权联网核实上游 LICENSE（一次只读查询）。

裁决后从 P1 开工；在此之前不创建任何技能文件。

---

## 附：证据索引

- superpowers 14 技能 frontmatter：宿主技能目录实测（2026-12-01）
- matt-pocock 37 技能清单 + MIT LICENSE：本地仓实测
- Skill∞：arXiv 2610.35434 全文（方法 §3、限制节）；taowangcheng/Skill-Infinity 仓库状态"代码将发布"
- 本宿主技能发现约束：2026-11-25 HOST-VERIFICATION 记录（会话内目录固定、新会话/重建后刷新）
- 房规模板：Engine `.agent/skills/research-to-learning`（SKILL.md+references+assets）与 learning-experience-design（+scripts/USAGE/preview）
- 工程纪律与审批链：MEMORY.md 工程纪律条目、Engine approval_chain/run_state 实测