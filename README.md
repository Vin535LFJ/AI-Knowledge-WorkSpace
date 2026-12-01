# AI-Knowledge

**一个以知识为核心、由 AI 辅助生产和维护、以课程和学习网站为主要消费方式的知识生产系统。**

本地优先：以本地文件系统为研发与管理中心，GitHub 是可选协作设施（各项目原远端已于 2026-11-30 退役，本地历史完整、随时可重建）。本工作区本身不是 Git 仓库；每个项目拥有自己独立的 `.git`。整个工作区的**文件镜像**（不含各项目 `.git` 历史）同步在 <https://github.com/Vin535LFJ/AI-Knowledge-WorkSpace>，仅供审阅与异地留存；研发仍以本地为准。

> **新起点导读：[NEW-START.md](NEW-START.md)** —— 承上启下：已建成什么、现在停在哪、接下来怎么开发、规矩与历史指针。第一次接手或换会话，先读它。

## 快速开始

```powershell
cd ai-knowledge-to-learning-engine
py -3 tools/build_site.py          # 构建学习站（输出 web/content.js）
py -3 tools/validate_site.py       # 结构门禁
py -3 -m http.server 8791 --directory web
# 浏览器打开 http://localhost:8791（也可直接双击 web/index.html，零依赖离线）
```

环境：Python 3（`py -3`），无第三方依赖。

## 项目

| 项目 | 角色 | 路径 | 入口 |
|---|---|---|---|
| AI Knowledge-to-Learning Engine | **唯一核心项目** | `ai-knowledge-to-learning-engine/` | [README](ai-knowledge-to-learning-engine/README.md) · [当前状态 NOW](ai-knowledge-to-learning-engine/program/NOW.md) · [使用指南](ai-knowledge-to-learning-engine/docs/USER-GUIDE.md) |
| Matt Pocock Skills 中文定制发行版 | 共享本地技能资源库（37 技能 / 31 发布） | `matt-pocock-skills-zh-cn/` | [README](matt-pocock-skills-zh-cn/README.md) · [使用指南](matt-pocock-skills-zh-cn/docs/USER-GUIDE.md) |

知识来源 Robot_Learn 在 `..\Robot_Learn\`（独立项目，只读参考）。OmniWorld / PAE / GPU_Native-Runtime 等为独立项目，不属于本工作区管理。

## 目录结构

```
AI-Knowledge/
├── README.md                          本文件
├── NEW-START.md                       承上启下导读（新起点）
├── ai-knowledge-to-learning-engine/   核心项目（独立 git，master）
│   ├── program/                       统筹层：NOW / ROADMAP / 待决 / 交接
│   ├── courses/ · evidence/ · knowledge-model/   课程 · 证据 · 知识模型
│   ├── web/                           离线学习站（双击即开）
│   ├── tools/                         构建 / 门禁 / 状态机 / KCR / 审批链
│   ├── integrations/github-radar/     外部研究入口（人工批准，不自动导入）
│   ├── reviews/                       审读与验收材料
│   └── legacy/                        Governance 归档（只读）
├── matt-pocock-skills-zh-cn/          共享技能库（独立 git，main + 双上游）
└── _backups/README.md                 备份与归档指针（实体在工作区外）
```

## 开发入口与规矩

- **当前做什么**：`ai-knowledge-to-learning-engine/program/NOW.md` → `ROADMAP.md`。
- **怎么做**：`docs/USER-GUIDE.md`（工作流/命令/排障）；新内容生产用 `tools/run_state.py` 十阶段状态机，人工门 G1/G2/G3/KCR 由用户裁决。
- **规矩**：commit/push 需用户批准；人工门不代批；删除先备份验证；历史事实不改写；在线发布未授权（D02）。详见 [NEW-START.md](NEW-START.md) §五。
- **新建项目**：直接在工作区建独立文件夹 + 自己的 git；不嵌套、不建超级平台。

## 历史与备份

收敛备份（bundle + 恢复验证 PASS）、旧快照仓、退役三仓、收敛报告与经验总结：见 [_backups/README.md](_backups/README.md)。