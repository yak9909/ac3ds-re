---
id: ACNL-F0864
aliases: []
title: "モデルの LUT は、材質が使う項目がある時だけ要る。項目の表そのものが無いと組み立てで落ちる"
summary: '材質の光の設定（材質 +648）の +40 は 6 項目の表。項目が全部 0 なら LUT が無くても動く（元のモデルにも 1,749 個ある）。項目があって LUT が見つからないと、組み立ては通り、描く時に NULL を読む。表そのものが無い（+40 = 0）と、組み立ての gfx_LutTable_Setup で落ちる。'
date: 2026-12-24
category: render
build: acnl_jpn_v15
confidence: MEDIUM
tool: export+capstone
addresses: [0x004A7554, 0x004B09F4, 0x004A583C]
tags: [model]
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

確度 MEDIUM（静的解析と、元のモデルの全数。落ちる 2 つの場合は実機で起こしていない）。

| 材質の光の表 | 組み立て | 描画 |
|---|---|---|
| 表があり、6 項目が全部 0 | 通る | 通る（LUT を送らない） |
| 項目があり、LUT が見つかる | 通る | 通る |
| 項目があり、LUT がどこにも無い | 通る | 結び付け先が NULL のままで、`0x4B0C54` などで読んで落ちる |
| 表そのものが無い（+40 = 0） | `0x4A7554 gfx_LutTable_Setup` が NULL から読んで落ちる | — |

- LUT は、モデルと同じファイルの中の物でもよい。名前（ファイル名と表の名前）が材質の参照と合えばよく、名前そのものは自由。
- 自作モデルで LUT を使わないなら、「全部 0 の表」を残す。設定ごと消すと落ちる。

## 根拠

- `0x4A7554`: 引数の表 `v7 = *a1` を確かめずに `v7[3]`・`(*a1)[4]` … を順に読む。項目が 0 なら、その項目の結び付けは飛ばす。
- `MaterialActivator_SendFragmentLuts 0x4B09F4`: 6 項目のそれぞれを、相対が 0 なら飛ばす。0 でなければ `0x4A583C` で参照をたどり、結果の +8 を確かめずに読む（例: `0x4B0C50 BL 0x4A583C` → `0x4B0C54 LDRB R1,[R0,#8]`）。
- 元のモデル 8,713 本の材質 15,306 個（`_local/evidence/item-model/layout_census.py`）: 項目 2 つ 12,468、0 個 1,749、1 つ 987、3 つ 102。光の設定や表が無い物は 0。
- 参照の外し忘れで落ちる件は ACNL-F0476・ACNL-F0477 を参照。

## 反証条件・未確認点

- 表が無いモデルが組み立てを通る、または、LUT の無い項目を持つモデルが描ける。
- 項目が全部 0 の自作モデルを、実機で出してはいない。
