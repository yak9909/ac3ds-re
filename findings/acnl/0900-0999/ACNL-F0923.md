---
id: ACNL-F0923
aliases: []
title: "モデルの無い品を演出付きで置くと、飛ぶ物のモデルが 0 のまま大きさを変えようとして止まる"
summary: '空（0x7FFE）や、モデルの無い番号を、品が飛ぶ種別で置くと、飛ぶ物のモデルが作られず、大きさを変える所で 0 の近くへ書いて止まる。'
date: 2026-12-27
category: field
build: acnl_jpn_v15
confidence: HIGH
tool: IDA
addresses:
- 0x0059A4A0
- 0x005A155C
- 0x004ED6B4
tags:
- model
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: opus-5.6
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

確度 HIGH（静的な読みと、実機の止まった記録が合う）。

- 岩を砕く種別（0x12）は、砕けた後の `0x5A155C`（`0x5A1640`）で、品を飛ばす `0x59A4A0` を呼ぶ。落とす種別（0x0A・0x22）も、記録が始まる時に同じ関数を呼ぶ。
- 空や、モデルの無い番号では、モデルが作られず、入れ物の番地が 0 のまま、大きさを変える `TransformNodeHolder_SetScale`（`0x4ED6B4`）へ渡る。
- ゲームのふつうの操作では、そういう品を置かないので起きない。

## 根拠

- 実機の記録（2026-12-27 14:34、置く品 0x7FFE、岩を砕く）: PC = `0x4ED758`（R0 へ書く。R0 = 0x4C）、LR = `0x593438`、積まれた戻り先 `0x59A650`・`0x5A1644`。R5 の近くが、作りかけの飛ぶ物。
- `0x4ED750` 前後: 受け取った番地 + 0x4C へ書くので、元の番地が 0。

## 反証条件・未確認点

- 埋める・植える・はるでも止まるかは、コードを読んだだけ。
