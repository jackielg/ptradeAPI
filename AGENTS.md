# AGENTS.md — ptradeAPI

> 核验: 2026-12-11 | 权威范围: API 参考文档仓库级唯一权威 | 保鲜规则: SimTradeLab/docs/Orca_五角色协作手册.md §13.11

> 批量删除 `log/png/csv/md` 前，必须按根目录 `PtradeProjects/AGENTS.md`「批量清理白名单与引用扫描」执行运行期引用扫描、非 git 运行/治理入口清点与引用完整性核对；本仓是文档仓，`docs/` 全部内容与 `AGENTS.md`、`CLAUDE.md`、`README*.md` 永不按扩展名批量删除（反例：2026-12-25 清理误删本仓 79 件、`docs/` 几乎清空，12-26 补恢复 69 件）。

## 定位
PTrade 平台 API 参考文档（手动维护），是 SimTradeLab 沙箱实现和策略开发的"金标准"。
包含中英文版本、券商版本差异、行业概念数据说明。

## 项目类型
**参考文档项目** — 本目录以 Markdown 文档为主，附少量确定性工具脚本（无业务逻辑、无运行时服务）。
除文档外含四个 Python 组件：`check_links.py`（链接/锚点检查）、`scripts/build_api_index.py`（从四份原文生成 API 索引）、`skills/ptrade-strategy/scripts/check_strategy.py`（策略静态校验）、`example.py`（最小示例）；`tests/` 为对应单测。

## 关键命令
- 检查链接与锚点: `python3 check_links.py`（0 broken 为过）
- 校验 API 索引是否陈旧: `python3 scripts/build_api_index.py --check`（与原文一致为过；重写用无 `--check`）
- 跑全部单测: `python3 -m unittest discover -s tests`
- 校验券商策略: `python3 skills/ptrade-strategy/scripts/check_strategy.py <策略.py> --broker <community|guosheng|dongguan|shanxi> --python-version 3.5 --mode backtest`

## 内容结构
- `docs/README.md` — 文档入口
- `docs/api-index.md` — 按 API 名称检索的四版本索引（生成物，由 `scripts/build_api_index.py` 从原文生成）
- `docs/getting-started/` — 新手入门
- `docs/api-reference/` — API 参考（中文）
- `docs/api-reference-en/` — API 参考（英文）
- `docs/api-classification.md` — API 分类
- `docs/industry-concept-data.md` — 行业/概念数据
- `docs/version-differences.md` — 券商版本差异
- `docs/advanced/` — 高级主题
- `docs/original/` — 原始抓取的官方文档（四版本主文档 + 财务文档，生成物的唯一事实源）
- `docs/versions/` — 历次抓取版本快照（含生成物 `api-inventory.json`）
- `docs/examples.md` — 使用示例
- `scripts/build_api_index.py` — 从 `docs/original/` 生成 API 索引与版本清单
- `tests/` — 文档与技能的单元测试
- `skills/ptrade-strategy/` — Ptrade 策略编写/审查技能（含 `scripts/check_strategy.py` 静态校验器）
- `.github/workflows/docs.yml` — 文档 CI（索引陈旧检测 + 链接检查 + 单测）
- `check_links.py` — 链接/锚点检查
- `example.py` — 最小 Python 示例
- `README.md` / `README_CN.md` / `README_DE.md` — 项目说明

## 规则

### 文档维护
- 本目录为**参考文档**，**不自动修改**（`docs/api-index.md` 与 `docs/versions/api-inventory.json` 是生成物除外，它们只由 `scripts/build_api_index.py` 从 `docs/original/` 原文生成，不得手改）
- 新增/更新 API 必须基于 PTrade 官方最新发布
- 策略开发时参考本目录 + `SimTradeLab/docs/PTrade_API_Complete_Reference.md`
- 官方文档原文保留在 `docs/original/`，编辑过的版本在 `docs/api-reference/`

### 跨项目角色
- 本目录是 PTrade API 的"事实标准"
- SimTradeLab 的 ptrade/ 沙箱实现必须与本文档**对齐**
- SimTradeData 的 `simtradedata/config/field_mappings.py` 必须映射到本文档定义的 PTrade 列名
- 三项目对 PTrade API 的理解必须**统一**

### 工具脚本
- `check_links.py` 检查文档内链与锚点完整性（剥代码块、解析相对路径/目录 README/#heading），0 broken 为过
- `scripts/build_api_index.py` 从 `docs/original/` 四份原文生成 `docs/api-index.md` 与 `docs/versions/api-inventory.json`；`--check` 做陈旧检测，原文变动后须重跑
- `skills/ptrade-strategy/scripts/check_strategy.py` 校验券商策略的语法、禁止导入、文档 API 清单与回调签名（仅静态检查，不证明平台兼容）
- `example.py` 是最小调用示例，运行前需先安装 SimTradeLab
- `tests/` 为上述工具的单元测试，`python3 -m unittest discover -s tests` 运行

## Out of Scope
- 🚫 永远不要推送到 upstream (kay-ou) 仓库
- 🚫 不自动生成或修改任何文档内容（除非用户明确要求）


<!-- gitnexus:start -->
# GitNexus — Code Intelligence

This project is indexed by GitNexus as **ptradeAPI**（统计数字随重建变化，以 `.gitnexus/meta.json` 现值为准）。

> Index stale? Run `node .gitnexus/run.cjs analyze --index-only` from the project root — it auto-selects an available runner. No `.gitnexus/run.cjs` yet? Bootstrap with `npx`, `bunx`, or `pnpm dlx` — e.g. `bunx gitnexus@latest analyze` (npm 11 npx crash; #1939).

## Always Do

- **MUST run impact before editing.** Use `impact({target: "symbolName", direction: "upstream"})` or `node .gitnexus/run.cjs impact "symbolName" --direction upstream --repo .`; report callers, processes, and risk. Never substitute grep for graph analysis.
- **MUST analyze graph changes before committing.** Use `detect_changes({scope: "all"})` (MCP) or `node .gitnexus/run.cjs detect-changes --scope all --repo .` (CLI fallback). `partial: true` or `truncated: true` is not a clean check — a zero means unseen, not unaffected; re-run it. For regression review: `detect_changes({scope: "compare", base_ref: "main"})` or `node .gitnexus/run.cjs detect-changes --scope compare --base-ref "main" --repo .`.
- MUST warn on HIGH/CRITICAL `risk` pre-edit; never use `riskSharedAxes` to waive a HIGH/CRITICAL `risk` warning. Compare File/symbol: MCP File omits axes; Graph-RAG expands File.
- **MUST treat `risk: UNKNOWN` as unresolved, not as low.** An empty caller set is not evidence the symbol is unused — it can also mean the callers are not resolvable by the index (plain-object property access, dynamic dispatch, cross-language calls). `impact` pairs `UNKNOWN` with a `riskNote` saying so. Confirm with a text search before treating the symbol as safe to change or delete; do not proceed on the strength of a zero.
- **MUST use `query({search_query: "concept"})` for concepts/flows, `context({name: "symbolName"})` for a named symbol, or `impact` for blast radius, on read-only callers, dependencies, imports, or execution flow.** Graph first; text search only for empty/`UNKNOWN`/literals.
- For security review, `explain({target: "fileOrSymbol"})` lists taint findings (source→sink flows; needs `analyze --pdg`).

## Never Do

- NEVER edit a function, class, or method before MCP/CLI impact analysis.
- NEVER ignore HIGH or CRITICAL risk warnings from impact analysis, and never read `UNKNOWN` as an all-clear — it means the walk could not answer, which is the one verdict that requires confirming by other means.
- NEVER rename symbols with find-and-replace — use `rename` which understands the call graph.
- NEVER commit before MCP/CLI graph change analysis.

## Resources

| Resource | Use for |
| --- | --- |
| `gitnexus://repo/ptradeAPI/context` | Codebase overview, check index freshness |
| `gitnexus://repo/ptradeAPI/clusters` | All functional areas |
| `gitnexus://repo/ptradeAPI/processes` | All execution flows |
| `gitnexus://repo/ptradeAPI/process/{name}` | Step-by-step execution trace |

## CLI

| Task | Read this skill file |
| --- | --- |
| Understand architecture / "How does X work?" | `.claude/skills/gitnexus-exploring/SKILL.md` |
| Blast radius / "What breaks if I change X?" | `.claude/skills/gitnexus-impact-analysis/SKILL.md` |
| Trace bugs / "Why is X failing?" | `.claude/skills/gitnexus-debugging/SKILL.md` |
| Rename / extract / split / refactor | `.claude/skills/gitnexus-refactoring/SKILL.md` |
| Tools, resources, schema reference | `.claude/skills/gitnexus-guide/SKILL.md` |
| Index, status, clean, wiki CLI commands | `.claude/skills/gitnexus-cli/SKILL.md` |

<!-- gitnexus:end -->
