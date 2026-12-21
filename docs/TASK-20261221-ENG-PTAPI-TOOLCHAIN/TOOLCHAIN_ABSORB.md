# TOOLCHAIN_ABSORB — ptradeAPI 工具链吸收（U5）

任务：TASK-20261221-ENG-PTAPI-TOOLCHAIN
基点：`201dab8`（= 本地 main）
交付头：`6d41f4d`
分支：`task/TASK-20261221-ENG-PTAPI-TOOLCHAIN`
上游参考：`upstream/main` 领先 3（`78306c4` / `cb64d6d` / `38221a8`）

## 0. 用户豁免（必读）

本地规则「不修改 `ptradeAPI/` 下的 API 文档」由用户 2026-12-21 显式豁免（「U5 也吸收，文档豁免给你」）。
豁免范围**仅限**本任务吸收的：

- `docs/api-reference/*.md`、`docs/api-reference-en/*.md` 的**锚点修复**与**头部「版本核对」指针行**。

`docs/versions/*` 的整段重写**不在豁免内**，按 non_goals 不吸收（见 §5）。

## 1. 提交清单（每类一笔，前缀 `absorb(ptapi):`）

| # | commit | 内容 | stat |
|---|--------|------|------|
| B1 | `b476214` | 吸收上游锚点级链接检查与 API 索引工具链 | 6 files, +5248/−78 |
| B2 | `2dd82d9` | 修复 API 文档坏锚点并加版本核对指针行 | 28 files, +88/−36 |
| B3 | `2754f0e` | 吸收 Ptrade 策略技能与兼容性校验工具 | 6 files, +256/−0 |
| B4 | `6d41f4d` | 更新 AGENTS.md 项目定位与工具脚本清单 | 1 file, +19/−7 |

每笔提交前均跑 `python3 check_links.py` 与 `python3 -m unittest discover -s tests`。
B1 为「换工具」笔，提交后锚点尚未修，checker 报 36 broken 属预期（工具与锚点修复在任务内同批落地，B2 紧随其后）；B2/B3/B4 提交时 checker 均 0 broken。

## 2. B1 工具链（`b476214`）

从 `78306c4` **原样移植**（逐字节一致，已用 `git show <commit>:<file> | shasum` 逐一核对）：

| 文件 | 来源 | 作用 |
|---|---|---|
| `check_links.py` | `78306c4` | 锚点级重写：剥代码块、解析相对路径/目录 README/`#heading` |
| `scripts/build_api_index.py` | `78306c4` | 从四份原文生成签名清单，`--check` 做陈旧检测 |
| `docs/api-index.md` | `78306c4` | 生成物（143 个 API × 四版本） |
| `docs/versions/api-inventory.json` | `78306c4` | 生成物（签名/使用场景/原文路径/行号/SHA-256） |
| `tests/test_documentation.py` | `78306c4` | 文档与索引单测（5 例） |
| `.github/workflows/docs.yml` | `78306c4` | CI：索引陈旧检测 + 链接检查 + 单测 |

**关键改动**：旧 `check_links.py:51-52` 剥锚点只查文件存在（假绿，输出「328 链接 0 无效」）；
新 checker 解析 `#heading` 并核对目标文件实际 slug，输出 `Checked N local links; M broken.`。

**生成物一致性**：四份原文 `docs/original/Ptrade{社区,国盛,东莞,山西}.md` 本地与上游**逐字节相同**
（SHA-256 前 16 位：社区 `58f74d8793b54519`、国盛 `27c9ad5b53e4cfa1`、东莞 `b9df66601c3e71ed`、山西 `3c92c7b6202a36c5`），
故生成物在本地可直接复现。`python3 scripts/build_api_index.py --check` → `API index and version inventory match the original documents.`（rc=0）。
重跑生成器后 `git status` 对生成物为空 ⇒ 逐字节可复现。

## 3. B2 文档锚点修复（`2dd82d9`）

新 checker 扫本地现有文档实测 **36 broken**（全部 `missing heading`），分布：

| 文件 | 数量 | 典型 |
|---|---|---|
| `docs/advanced/version-changes.md` | 16 | `framework.md#initialize`、`#on_order_response`×2、`stock-info.md#get_fundamentals`×2 等 |
| `docs/api-reference/framework.md` | 10 | `objects.md#Context`×9、`objects.md#SecurityUnitData`×1 |
| `docs/api-reference-en/framework.md` | 5 | 同上（en 版） |
| `docs/api-reference/stock-trading.md` | 2 | `objects.md#Position` |
| `docs/api-reference-en/stock-trading.md` | 2 | `objects.md#position` |
| `docs/api-reference/README.md` | 1 | `stock-trading.md#持仓查询` |

> 注：ARCH findings 表记 `version-changes.md` 为 15，实测为 16（`framework.md#on_order_response` 在 V202101.04 与 V202101.03 两节各出现一次）；总数 36 一致。

修法（目标 slug 用新 checker 的 `heading_anchors` 实算，非臆造）：

- `objects.md#Context` → `objects.md#context---上下文对象`（×9+en）
- `objects.md#SecurityUnitData` → `objects.md`（去锚点，目标无此 slug）
- `objects.md#Position` → `objects.md#position---持仓对象`；`#position` → `objects.md#position---position-object`
- `stock-trading.md#持仓查询` → `stock-trading.md`（去锚点）
- `version-changes.md` 16 处 → 有稳定 slug 者用 slug（`margin_trade---担保品买卖`、`get_user_name---获取用户名`、`send_qywx---发送企业微信`、`ipo_stocks_order---新股新债申购`），其余去锚点
- `docs/api-reference{,-en}/` 每文件头部加「版本核对」指针行（指 `../api-index.md` 与 `../versions/comparison.md`）

**只取锚点修复与指针行**。不吸收上游对 `docs/api-reference{,-en}/README.md` 版本说明段的整段重写
（三版本→四版本、删「功能最全」推荐语），也不吸收 `version-changes.md` 的标题重写（「当前版本」→「历史记录来源版本」）
与「未来规划」整段删除——这些属文档重写，不在豁免范围。

**结果**：`python3 check_links.py` → `Checked 4188 local links; 0 broken.`（rc=0）。
（链接总数 3489→4188 因新增 `docs/api-index.md` 的 143 个 API 锚点与原文锚点，均被 checker 覆盖且无坏链。）

## 4. B3 策略技能（`2754f0e`）

从 `cb64d6d` **原样移植**（逐字节一致），保留 cb64d6d 原文里的真实证据：

| 文件 | 作用 |
|---|---|
| `skills/ptrade-strategy/SKILL.md` | 策略编写/审查技能主文档 |
| `skills/ptrade-strategy/scripts/check_strategy.py` | 静态校验器（语法/禁止导入/文档 API 清单/回调签名） |
| `skills/ptrade-strategy/references/broker-contracts.md` | 四版本契约差异 + 本地证据边界 |
| `skills/ptrade-strategy/LICENSE` | MIT |
| `skills/ptrade-strategy/agents/openai.yaml` | 技能接口声明 |
| `tests/test_strategy_skill.py` | 技能行为单测（5 例） |

**不吸收 `38221a8` 正文**：它把「SimTradeLab 框架 Python」改成「本地框架 Python」（改名丢 SimTradeLab 上下文）、
删掉东莞 2026-12-15 实际拒绝 `import sys`/`import os` 的真实实测证据。本地生态里 SimTradeLab 是真实项目，东莞实测是真机证据，均保留。

**只取 `38221a8` 的边界句**，补进 `broker-contracts.md`「本地证据的边界」节首（东莞实测保留在其后）：

> 静态检查只能验证语法、导入限制和文档 API 清单，不能证明参数、日期、返回容器及交易行为完全兼容。

核对：东莞实测句保留（grep×1）、SimTradeLab 表述保留（SKILL×1、contracts×1）、
38221a8 的「本地框架 Python」「## 验证边界」标题 0 命中（未带入）。

**冒烟**：`check_strategy.py` 对好例（`get_price` 合规调用）`passed: true`；对坏例（`import os`）
`passed: false, errors: ['line 1: forbidden strategy import: os']`。

## 5. B4 AGENTS.md 定位更新（`6d41f4d`）

`AGENTS.md` 原写「没有可执行 Python 代码，仅 `check_links.py` 与 `example.py` 两个工具脚本」。
合入后新增三个 Python 组件，同步更新四处定位（**本地规则更新，非上游内容**）：

- 项目类型：改述为「文档为主 + 四个 Python 组件 + `tests/`」
- 关键命令：补 `build_api_index.py --check`、`unittest discover`、`check_strategy.py`
- 内容结构：补 `docs/api-index.md`、`scripts/`、`tests/`、`skills/`、`.github/workflows/`
- 工具脚本节：列出四个 Python 组件各自职责
- 文档维护规则：补生成物例外（`docs/api-index.md` / `docs/versions/api-inventory.json` 只由脚本从原文生成，不得手改）

## 6. 不吸收清单（理由）

| 项 | 理由 |
|---|---|
| `docs/versions/{README,comparison,version-comparison-table,financial-data-comparison}.md`、`docs/version-differences.md` 整段重写 | 上游把「平台限制表」（调包限制/单文件限制/os 模块/requests/SQLite/外部 API）与性能基准、迁移指南整段删除，改后关键词命中数为 **0**；本地 `docs/advanced/supported-libraries.md` 只覆盖 requests/数据库驱动，不覆盖平台限制 ⇒ 吸收即信息净损失 |
| `38221a8` 正文 | 改名丢 SimTradeLab 上下文、删东莞 2026-12-15 实测拒绝 `import sys/os` 的真实证据；只取边界句 |
| `README*`（根目录三件）的「最新/最全」推荐语删除与目录树改动 | 属文档重写，不在本次豁免范围 |
| `docs/examples.md`、`docs/getting-started/README.md`、`docs/original/README.md` 的重写 | 不在任务吸收清单；其中 `technical-indicators.md` 的 get_CCI 示例修订属 API 内容改动，亦不吸收（只取指针行） |
| `docs/api-reference{,-en}/README.md` 版本说明段重写 | 豁免范围仅「锚点修复与头部指针行」，版本说明段重写不在内 |

## 7. 验收结果（A1–A5）

| 判据 | 结果 | 证据 |
|---|---|---|
| A1 新 check_links 本地 docs 0 broken（基点 36 broken） | ✅ | `Checked 4188 local links; 0 broken.`（`evidence/criteria_evidence.txt`） |
| A2 `build_api_index.py --check` rc=0 且生成物与原文一致可复现 | ✅ | `API index and version inventory match the original documents.`；重跑生成器 git 状态为空 |
| A3 `python3 -m unittest discover -s tests` 全绿 | ✅ | `Ran 10 tests ... OK`（5 文档 + 5 技能） |
| A4 `docs/original/` 四份原文 SHA 不变 | ✅ | 四份 base=head（`58f74d87…`/`27c9ad5b…`/`b9df6660…`/`3c92c7b6…`） |
| A5 平台限制/性能/迁移指南等本地独有事实未被删除 | ✅ | 独有事实文件 vs 基点零改动；关键词命中数 6/6/2 与基线一致；行数全等 |

五条验收命令（`acceptance_commands.txt`）在交付头全部 PASS（`evidence/acceptance_output.txt`）；
基点 201dab8 时 2–5 条均红（开工前实测确认），符合 `EXPECT_FAIL_AT_BASE: 2,3,4,5`。

## 8. 已知未覆盖项（主动披露）

- **公共 git exclude 追加了三行**：为让 worktree 验收的 `git status --short` 干净（AC5），
  在主仓共享的 `.git/info/exclude` 追加了 `/data/`、`/research/`（派单工具产生的工作产物，不入库）
  与 `__pycache__/`（与 `.gitignore` 重复，无害）。主仓无 `data/`、`research/` 目录，此改动对主仓零副作用。
  备份原 exclude 于任务临时目录（已清）；如需还原，删掉这三行即恢复为仅 `.gitnexus/`。
- `cb64d6d` 对 `docs/README.md` 有 +1 行指向 skills 的指针，但本地 `docs/README.md` 与上游不同构，
  且该文件不在任务吸收清单 ⇒ 未加。skills 入口仍可由 `skills/ptrade-strategy/SKILL.md` 与
  `check_strategy.py` 的自动文档定位覆盖，缺此行不影响功能。
- `.github/workflows/docs.yml` 用 Python 3.11；本地验收用 3.12。两者对所用标准库（ast/re/json/hashlib）行为一致，
  未在 3.11 实跑（本机无 3.11 解释器）。CI 首次在 GitHub 跑时若 3.11 有差异会暴露。
- 生成物 `docs/api-index.md` / `api-inventory.json` 的可复现性依赖四份原文逐字节不变；
  若未来原文更新，须重跑 `build_api_index.py`（无 `--check`）再提交，否则 `--check` 会报陈旧。