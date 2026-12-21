# ARCH 实测：ptradeAPI 上游吸收前提（U5）

日期：2026-12-21
基点：ptradeAPI `201dab8`（= 本地 main）
被检树：`/Users/jackie.liu/orca/workspaces/eng/task_worktrees/ptradeAPI-toolchain`
上游：`upstream/main` 领先 3（`78306c4` / `cb64d6d` / `38221a8`）

## 1. 本地 17 提交没碰文档，上游不会覆盖本地成果

```
git log --oneline 79bad26..main -- docs/ check_links.py README.md        → 空
git diff --stat 79bad26..main -- docs/ check_links.py README.md README_CN.md README_DE.md → 空
git merge-tree 79bad26 main upstream/main | grep -c "^changed in both"    → 0
```

## 2. 四份原文逐字节相同 ⇒ 生成物可复现

```
for f in Ptrade社区.md Ptrade国盛.md Ptrade东莞.md Ptrade山西.md; do
  a=$(git show upstream/main:docs/original/$f | shasum -a 256 | cut -c1-16)
  b=$(shasum -a 256 docs/original/$f | cut -c1-16)
  echo "$f upstream=$a local=$b"
done
```

输出：

```
Ptrade社区.md upstream=58f74d8793b54519 local=58f74d8793b54519 SAME
Ptrade国盛.md upstream=27c9ad5b53e4cfa1 local=27c9ad5b53e4cfa1 SAME
Ptrade东莞.md upstream=b9df66601c3e71ed local=b9df66601c3e71ed SAME
Ptrade山西.md upstream=3c92c7b6202a36c5 local=3c92c7b6202a36c5 SAME
```

## 3. 本地旧 checker 是假绿（只查文件存在，剥掉锚点）

`check_links.py:51-52` 原文：

```
            # 移除锚点
            clean_path = link_path.split('#')[0]
```

实测本地 checker 输出 `总链接数: 328 / 有效链接: 328 / 无效链接: 0`。
把上游新 checker（`ROOT` 改为 `Path.cwd()`）扫同一棵树：

```
python3.12 /tmp/ptapi_check_cwd.py   →  Checked 3489 local links; 36 broken.
```

36 broken 按文件分布（`sed 's/:[^:]*$//' | sort | uniq -c`）：

| 文件 | 数量 |
|---|---|
| `docs/api-reference/framework.md` | 10（`objects.md#Context` ×9 + `#SecurityUnitData` ×1） |
| `docs/api-reference-en/framework.md` | 6 |
| `docs/advanced/version-changes.md` | 15 |
| `docs/api-reference/stock-trading.md` | 2（`objects.md#Position`） |
| `docs/api-reference-en/stock-trading.md` | 2（`objects.md#position`） |
| `docs/api-reference/README.md` | 1（`stock-trading.md#持仓查询`） |

⇒ 工具与锚点修复必须同批，否则 CI 必红。

## 4. 上游整段重写会删掉本地独有事实（故不吸收）

`git show 78306c4:docs/versions/comparison.md | grep -icE "调包|requests|os 模块|SQLite|数据库"` → **0**
`git show 78306c4:docs/version-differences.md` 同判据 → **0**

被删的本地事实（`git diff 78306c4^..78306c4 -- docs/versions/comparison.md` 的 `-` 行）：
版本号表、功能需求矩阵（技术指标/期权/企业微信/可转债）、平台限制表（调包限制、单文件限制、os 模块、requests、
本地数据库、SQLite、外部 API）。本地 `docs/advanced/supported-libraries.md` 只覆盖 requests 与数据库驱动，
不覆盖平台限制 ⇒ 吸收即信息净损失。

## 5. `38221a8` 删掉的是真实实测证据

`git diff 38221a8^..38221a8` 显示它删除：

```
东莞在 2026-12-15 实际拒绝了含 `import sys`、`import os` 的验证策略。该失败只证明模块限制，未验证其他 API 行为。
```

并把「SimTradeLab 框架 Python」改成「本地框架 Python」。本地生态里 SimTradeLab 是真实项目，改名丢上下文；
东莞实测是真机证据。只取其边界句：「静态检查只能验证语法、导入限制和文档 API 清单，
不能证明参数、日期、返回容器及交易行为完全兼容。」

## 6. 用户豁免

本地规则「不修改 `ptradeAPI/` 下的 API 文档」由用户 2026-12-21 显式豁免（「U5 也吸收，文档豁免给你」）。
豁免范围限于本任务：`docs/api-reference/*.md`、`docs/api-reference-en/*.md` 的锚点修复与头部指针行。
`docs/versions/*` 整段重写不在豁免内。
