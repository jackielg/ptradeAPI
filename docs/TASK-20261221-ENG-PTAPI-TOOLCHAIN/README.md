# README — TASK-20261221-ENG-PTAPI-TOOLCHAIN

ptradeAPI 工具链吸收（U5）交付胶囊。

## 任务概要

吸收上游 ptradeAPI 三个提交（`78306c4` / `cb64d6d` / `38221a8`）里有价值的部分到本地 `201dab8`：
锚点级链接检查器、API 索引生成器与生成物、文档单测、CI、策略技能与静态校验器，
并同批修复 API 文档的 36 处坏锚点、更新 AGENTS.md 定位。

## 目录

| 文件 | 内容 |
|---|---|
| `TOOLCHAIN_ABSORB.md` | 主报告：用户豁免、四笔提交、每笔改了什么、不吸收清单与理由、A1–A5 验收、已知未覆盖项 |
| `manifest.md` | 文件清单与 commit 映射 |
| `evidence/acceptance_output.txt` | 五条验收命令在交付头的原始输出 |
| `evidence/criteria_evidence.txt` | A1/A4/A5 判据证据 + 生成物可复现性 |

## 结论

- 四笔 commit（`b476214` / `2dd82d9` / `2754f0e` / `6d41f4d`），前缀 `absorb(ptapi):`，porcelain 空。
- 五条验收命令全 PASS；A1–A5 判据全绿。
- 禁区（`docs/original/`、`docs/versions/comparison.md`、`docs/version-differences.md`）零改动；
  本地独有事实（平台限制/性能/迁移）零丢失。
- 用户 2026-12-21 豁免「不改 API 文档」规则，范围限锚点修复与头部指针行（详见 TOOLCHAIN_ABSORB.md §0）。