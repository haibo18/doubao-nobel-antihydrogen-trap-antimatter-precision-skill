# Changelog / 变更记录

All notable changes to this repository are documented here.
本仓库的所有重要变更均记录于此。

## [0.1.0] - 2026-12-07 12:10 (Asia/Shanghai)

### Added / 新增

- Initial candidate topic repository: antihydrogen trapping and precision antimatter comparison (ATHENA/ALPHA, CERN AD–ELENA), testing CPT symmetry and the weak equivalence principle.
- 初始候选课题仓库：反氢囚禁与反物质精密比较（ATHENA/ALPHA，CERN AD–ELENA），检验 CPT 对称性与弱等效原理。
- Bilingual README: README.md (Chinese) and README.en.md (English), aligned section by section.
- 中英双语 README：README.md（中文）与 README.en.md（英文），章节逐条对齐。
- Lean 4 open-proposition stub (Topic.lean, namespace NobelDaily) with an open sorry goal.
- Lean 4 开放命题占位（Topic.lean，namespace NobelDaily），证明目标以 sorry 标记。
- Lean 4 project skeleton: lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.
- Lean 4 工程骨架：lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。

### Notes / 说明

- Open — formal statement, NOT proved; sorry does not mean a completed proof.
- Open — 形式化表述，未证明；sorry 不代表证明已完成。
- No guarantee that lake build passes in the cloud runtime, which has no Lean toolchain or Mathlib cache.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过。
- “Likely to win” is a topic choice based on public heat and influence; it is not a prize prediction and does not represent original research.
- “有望获奖”是基于公开热度与影响力的选题判断，不构成获奖预测，也不代表原创科研成果。
