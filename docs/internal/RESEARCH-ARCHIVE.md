# RESEARCH-ARCHIVE — 研究证据链归档与溯源（2026-12-07）

本仓是**发行面**：只装规范、冻结语料、参考实现与门禁。产出这些结论的研究证据链
（文献核查表、阻断项、能力模型、ADR、契约草案、JSON Schema、各轮实验记录）**不在
本仓**，且按 `conformance/terminal_scan.py` 的自包含门禁不得被本仓任何 `.py` 引用。

## 归档位置

| 项 | 值 |
|---|---|
| 仓库 | `Rethymus/agent-comparability-research`（**私有**，所有者控制访问） |
| 内容 | Rounds 1–20 全量历史（25 commits，14 个 tag） |
| 归档时点 HEAD | `d527b82`（Round 20: release finalization） |
| 归档动作 | 2026-12-07，`main` + 全 tag 推送（当日 `master` 更名为 `main`，仅分支名变更、无重写）；推送前全历史凭据扫描 0 命中 |

私有是刻意的：证据链含未发表文献核对状态、被推翻的工作假设、以及带第三方许可限制的
数据索引（如 CC BY-NC 任务的派生索引）。公开可见性与"可被引用的结论"分开管理。

## 归档内容清单及其与本仓的对应

| 研究仓路径 | 内容 | 与本仓的关系 |
|---|---|---|
| `docs/RESEARCH.md` | 24 条一手核查文献 + 待核清单 + 引用使用规则 | 规范条款的理论依据（如 Verifier 过严倾向、Lucky Pass） |
| `docs/BLOCKERS.md` | B1–B23 阻断项与处置史 | 解释为何某些能力**故意不实现** |
| `docs/CAPABILITY-MODEL.md` | 四维分离（execution/observation/control/trust） | `evidence.py` 的 trust_level 语义来源 |
| `docs/ADR/` | 架构决策记录（执行层选型、不复刻 Harness 等） | 说明依赖面为何保持 `dependencies = []` |
| `docs/REUSE_MATRIX.md`、`docs/STANDARDS-BOUNDARY.md` | 复用与规范边界 | README §13 Limitations 的来源 |
| `schemas/`（6 个 v0.1 JSON Schema） | contract/decision/evidence/trial/aep/sentinel-pack | 本仓只保留 CDR 一个；其余为未产品化的研究工件 |
| `scenarios/`（6 份契约草案） | 文件生成/数据库/代码修改/meta 等场景契约 | 未产品化；契约审查遗留问题见研究仓 BLOCKERS B7/B17 |
| `release/`（v0.3.1 发行树） | 首个自包含发行树 | 本仓 `PROVENANCE.json` 的 `source_repo_commit` 指向其父提交 `c7520bf` |

## 溯源映射

- 本仓 `docs/internal/PROVENANCE.json` 的 `source_repo_commit` = `c7520bf`（Round 19
  发行候选，v0.3.1）。归档仓 `main` 顶端为 `d527b82`（Round 20 定稿），二者之间仅
  差"发行定稿"提交，发行面文件内容一致。
- 本仓的 git 历史是**全新谱系**（自 v0.3.1 发行树起算），与研究仓无共同祖先；
  跨仓追溯只能靠 `PROVENANCE.json` + 本文件，不能靠 `git log`。

## 引用纪律

对外文本引用研究证据时（README、docs/report、Release notes）：

1. 引用结论必须带**可核验定位**（研究仓 `path:line` + commit SHA，或抓取命令与输出）；
2. 未在 `RESEARCH.md` 第一节（一手核实）或第二节（DOI 有效 + 人工核对）的条目，
   **不得**写入正式结论——这是研究仓 `RESEARCH.md` §4 使用规则的延续；
3. 归档仓为**私有**时，公开文本不得给出无法被读者验证的"私有链接作为依据"；
   应改写为可独立验证的一手来源，或标注"结论依据未公开、可向维护者索取"。

## 维护

- 归档仓只增不改：新研究轮次以新 commit/tag 追加，不 force push、不改写历史。
- 本文件随归档状态变化更新；归档仓地址或可见性变更必须在此登记。
