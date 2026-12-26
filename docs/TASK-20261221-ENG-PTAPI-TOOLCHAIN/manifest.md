# manifest — 文件清单与 commit 映射

基点 `201dab8` → 交付头 `6d41f4d`，共 4 笔 commit、41 个文件变更。

## B1 `b476214` 吸收上游锚点级链接检查与 API 索引工具链

来源 `78306c4`，原样移植（逐字节一致）：

| 文件 | 状态 |
|---|---|
| `check_links.py` | M（锚点级重写） |
| `scripts/build_api_index.py` | A |
| `docs/api-index.md` | A（生成物） |
| `docs/versions/api-inventory.json` | A（生成物） |
| `tests/test_documentation.py` | A |
| `.github/workflows/docs.yml` | A |

## B2 `2dd82d9` 修复 API 文档坏锚点并加版本核对指针行

照 `78306c4` 修法，只取锚点修复与头部指针行：

| 文件 | 状态 | 改动 |
|---|---|---|
| `docs/api-reference/framework.md` | M | 10 锚点 + 指针行 |
| `docs/api-reference/stock-trading.md` | M | 2 锚点 + 指针行 |
| `docs/api-reference/README.md` | M | 1 锚点（`#持仓查询` 去锚点） |
| `docs/api-reference/{basic-info,financial-data,futures,margin-trading,market-data,objects,options,settings,stock-info,technical-indicators,utilities}.md` | M | 各 +2 行指针行 |
| `docs/api-reference-en/framework.md` | M | 5 锚点 + 指针行 |
| `docs/api-reference-en/stock-trading.md` | M | 2 锚点 + 指针行 |
| `docs/api-reference-en/{basic-info,financial-data,futures,margin-trading,market-data,objects,options,settings,stock-info,technical-indicators,utilities}.md` | M | 各 +2 行指针行 |
| `docs/advanced/version-changes.md` | M | 16 锚点（仅锚点，无标题/删段重写） |

## B3 `2754f0e` 吸收 Ptrade 策略技能与兼容性校验工具

来源 `cb64d6d`，原样移植（保留东莞实测与 SimTradeLab 表述）；不吸收 `38221a8` 正文，只补边界句：

| 文件 | 状态 |
|---|---|
| `skills/ptrade-strategy/SKILL.md` | A |
| `skills/ptrade-strategy/scripts/check_strategy.py` | A |
| `skills/ptrade-strategy/references/broker-contracts.md` | A（+1 边界句） |
| `skills/ptrade-strategy/LICENSE` | A |
| `skills/ptrade-strategy/agents/openai.yaml` | A |
| `tests/test_strategy_skill.py` | A |

## B4 `6d41f4d` 更新 AGENTS.md 项目定位与工具脚本清单

| 文件 | 状态 |
|---|---|
| `AGENTS.md` | M（本地规则更新，非上游内容） |

## 禁区（零改动，vs `201dab8`）

`docs/original/`、`docs/versions/comparison.md`、`docs/version-differences.md`、
`docs/versions/{README,version-comparison-table,financial-data-comparison}.md`、
`docs/advanced/supported-libraries.md`。