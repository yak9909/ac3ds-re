---
id: ACNL-F0912
aliases: []
title: "訂正: 会話の選択肢の登場・退場は SelectBase ではなく SelectWindow の +952・+992"
summary: "ACNL-F0870 の表の「会話の選択肢 SelectBase」と、ACNL-F0869 の「会話の選択肢 0x1C59C8・0x1C5A58」は、カタログなどの一覧の基底 `SelectBase` を会話の選択肢と取り違えた物。会話の選択肢は `SelectWindow` で、登場は +952、退場は +992。コマ数（slct_win 10・8、cmn_slct_win 9・14）は `SelectWindow` の物として正しい。"
date: 2026-12-26
category: ui
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x1C513C, 0x1C59C8, 0x1C5A58, 0x2098FC, 0x2088E4, 0x208C10]
tags: [menu, layout, rtti]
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

確度 MEDIUM（クラスの RTTI と、それぞれの組み立てが読む資源名が合う）。

| 画面 | 登場 | 退場 | 速さの場所 | 終わりの判定 | コマ数 |
|---|---|---|---|---|---|
| 会話の選択肢 `SelectWindow`（窓の先頭から） | +952 | +992 | +0x3C8、+0x3F0 | 0x2088E4、0x208C10 | slct_win 10・8、cmn_slct_win 9・14 |
| 一覧の基底 `SelectBase`（カタログ・公共事業など） | +376 | +416 | +0x188、+0x1B0 | 0x1C59C8、0x1C5A58 | 一覧ごとの資源で決まる |

ACNL-F0870・F0869 のほかの行と結論は、この訂正の対象ではない。

## 根拠

- `SelectBase_SetupStep` 0x1C513C は、一覧ごとの名前（+36）から `%s_%s.bclan` を作り、+376 と +416 に読む。`slct_win` の名前は使わない。
- 0x2098FC は表 0x881C08（`slct_win_in`・`slct_win_out`・`cmn_slct_win_in`・`cmn_slct_win_out`）を +952 と +992 に読む。
- 2 つは別のクラス: `vtbl_SelectBase` 0x8E5704、`vtbl_SelectWindow` 0x8E7AEC。会話の側が持つのは後者（ACNL-F0910）。
- 速さは `UiAnim` の +0x10（ACNL-F0870 と同じ数え方）。

## 反証条件・未確認点

- `SelectBase` の派生ごとのコマ数は測っていない。
- 実機では確かめていない。
