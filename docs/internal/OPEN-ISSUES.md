# OPEN-ISSUES — 未解决 / 未核实 / 范围外（2026-12-07 刷新）

> 本文件随维护节奏刷新；历史版本见 git 历史（本文件原位于仓库根目录，v0.4.1 时代的
> 原表保存在历史提交中）。O9 披露条目为永久留痕，不随状态变化删除。

| # | 项 | 状态（刷新后） | 说明 |
|---|---|---|---|
| O1 | GitHub 默认分支切换 | **FIXED** | default = main，已核实 |
| O2 | 远程 master 分支处置 | **RESOLVED（MOOT）** | 远端从未长期存在 master；当前远端仅 main。本地 master 保留为发布前旧谱系（被 v0.3.x tag 锚定），不删 |
| O3 | v0.4.1 tag 内 pyproject 版本为 0.4.0 | **DOCUMENTED RESIDUAL** | 历史 tag 不可移动，微差已记录于 CHANGELOG；后续版本线已对齐（v0.5.0/v0.5.1/v0.5.2 均一致） |
| O4 | GitHub Topics / License 自动识别 | **FIXED** | topics×5 + Apache-2.0 识别均已生效 |
| O5 | 分支保护 / Rulesets | **FIXED** | protect-main（PR+必需检查）与 protect-release-tags 生效中 |
| O6 | Linux 实机验证 | **COVERED（CI）** | ubuntu-latest 每次推送验证；支持范围声明以 CI 环境为准 |
| O7 | Node20 弃用警告 / actions pin 演进 | **TRACKED** | dependabot（github-actions ecosystem）在位，被动跟进 |
| O8 | PyPI 发布 / 仓库公开 | **DONE** | 0.5.2 已上线（Trusted Publishing），仓库公开，README PyPI 主入口 + 徽章 |
| O9 | **披露：v0.4.0 远程 tag 删除事件** | **DISCLOSED-DEVIATION（永久留痕）** | 详情见历史版本（v0.4.1 时代表）；此后所有远程引用变更均先取明示授权，该纪律持续有效 |
| O10 | 研究证据链归档（原为单副本、无远程） | **FIXED（2026-12-07，所有者授权）** | 研究仓推送至私有 `Rethymus/agent-comparability-research`（master + 14 tags，HEAD `d527b82`）；推送前全历史凭据扫描 0 命中；登记于 `PROVENANCE.json.research_archive`、说明见 `RESEARCH-ARCHIVE.md` |
| O11 | `compat-py310` 连续失败（11-23/11-30/12-07） | **OPEN — 待所有者选处置方向** | 非本仓缺陷：py3.10 可装的最后一个 `inspect-ai 0.3.280` 依赖 `agent-client-protocol>=0.12.0`，而该包 1.1.0 已移除 `acp.helpers` 子模块 → `ModuleNotFoundError`；必需作业 `conformance` 不受影响（3.12 解析到新版本）。选项：① extras 加环境标记、3.10 不装 inspect 相关测试改跳过；② 收窄 `requires-python>=3.11`（README 双语 + CI job 一并改）；③ 保留红并记录预期（不得 `continue-on-error` 冒充通过） |


## 当前真实待决项（2026-10-27）

| 项 | 状态 | 门控 |
|---|---|---|
| 0.5.3 版本化 | **DONE（2026-10-27）** | 已发行（CLI/manifest/converter/experiment/urls/多日志/歧义报告/定位文档全部随行） |
| 0.5.4 版本化（cmp/0.4.0 随行） | **DONE（2026-10-27）** | 已发行（PyPI + GitHub Release） |
| 0.5.5 版本化（多日志诊断/CI 周调度/3.10 实证） | **DONE（2026-10-29）** | 已发行（PyPI + GitHub Release） |
| 0.5.6 版本化（validate 消费闭环/四裁决示例） | **DONE（2026-10-29）** | 已发行（PyPI + GitHub Release） |
| 规范歧义 #27（§3.3-2 vs §4 行 2） | **CLOSED（2026-12-07 所有者裁决 = 方向 B）**：单变量对称——仅模型不同（同任务同 harness）在 `score_comparison` 下 ADMISSIBLE；实现随 PR #33 / cmp/0.4.0 / v0.5.4 已发行，D1/D2 冻结对覆盖该语义（D1=ADMISSIBLE，D2=模型差异叠加尺度违规仍 INADMISSIBLE）。Issue 已按裁决关闭 | 可回滚（git revert PR #33）；不再保留"待确认"状态 |
| 第二真实来源（pydantic-evals 真实报告转换） | 暂停 | 触发条件：真实数据或用户需求 |
| 真实第三方 harness 数据试点 | 暂停 | 触发条件：合法许可数据 |
| 外部展示（HN/Reddit/X 等） | 未启动 | **属所有者动作**（草稿可代拟） |

**结论分级**：无 BLOCKED 项；一项待所有者裁决（O11 py3.10 处置）；其余暂停项均有明确触发条件。2026-12-07 起 #27 已裁决关闭，不再挂"待确认"。
