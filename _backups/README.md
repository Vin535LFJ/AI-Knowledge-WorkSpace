# _backups · 备份与归档指针

> 实体全部在工作区之外的 `C:\Users\Giant\Desktop\GITCODE\AI-Knowledge-backups\`。本目录只是指针。

## 2026-11-26-consolidation\（D22 收敛）

- 五仓 bundle + 工作副本 + `backup-report.json`。
- `retired\`：**退役三仓实体**（Program ba35e4a / Governance 7d9a187 / Radar e2815d9，各含完整 .git）。内容已并入 Engine 的 program/ / legacy/ / integrations/github-radar/。

## 2026-11-30-local-consolidation\（本地收敛与远端退役）

- `repository-manifest\`：逐仓 HEAD/分支/标签/refs/stash + diff + untracked 清单。
- `git-bundles\`：engine / skills / snapshot 三个 bundle（--all，含 stash 与特殊 refs）+ verify + list-heads。
- `complete-working-copies\`：三仓完整工作副本（含 .git 与 ignored）。
- `ignored-data\`：.agent/runs、.workbuddy-ai/memory、两个 Radar 真实 .db。
- `remote-metadata\`：三仓原 remote URL + ls-remote refs（无凭证）。
- `restore-verification\`：从 bundle 实际恢复 + fsck + 对照，全 PASS。
- `workspace-cleanup\`：**工作区终态清理移入项**（2026-11-30 晚）：
  - `_archive\ai-knowledge-workspace\`：旧扁平快照仓（git main 59313ba，完整历史；两仓的冗余镜像，退出工作区）。
  - `_archive\retired-projects\README.md`：退役三仓指针。
  - `.zcode\`：另一工具旧会话状态。
  - `_deletion-review\`：本地删除候选清单 + 远端删除步骤（远端已删除，使命完成）。
  - `CONSOLIDATION-REPORT-2026-11-30.md`：**收敛交付报告 A–G（含经验总结）**。

## 规则

- 任何删除之前必须先有备份并通过恢复验证。
- 备份与归档实体不删除、不"整理"；历史备份是恢复能力的保证。
- 恢复方法：`git clone <bundle路径> <目标目录>`。
- 远端重建：新建空仓 → `git remote add origin <url>` → push。