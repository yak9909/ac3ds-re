---
id: ACNL-F0924
aliases: []
title: "ドロップの頼みの種別 0x10 は、枠を取ってすぐ「通った」になり、マスには何も起きない"
summary: 'Item_PlaceItem（0x59E5B4）は、種別 0x10 の時だけ、枠（4 つ）の状態を 2（通った）にして返る。記録も作らず、ホストへも頼まない。'
date: 2026-12-27
category: field
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses:
- 0x0059E5B4
- 0x00596084
tags:
- hook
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

確度 MEDIUM（頼む関数の分岐と、呼び手の枠の見方が合う）。マスの記録（32 件）の作り・演出は ACNL-F0051 と関数のコメントにある。ここは頼みの枠だけ。

- `0x59E5B4` は、空いている枠（4 つ）に「今の物・置く物・見せる物・マス・種別」を写し、状態を 1（待ち）にする。
- 種別が 0x10 なら、状態を 2 にして終わる。ほかは記録を組み、ホストでなければ種類 58 の知らせで頼み、ホストなら自分で処理する。
- 持ち物から落とす `0x596084` は、落とすマスと置く時の番号を決めてから、この関数を種別 0x0A で呼ぶ。呼び手は枠が「通った」になるのを待って、品を減らす。だから、種別だけを 0x10 に替えると、選ばれたマスと品が枠に残り、品は減り、マスは変わらない。

## 根拠

- `0x59E5B4`: 種別と 16 を比べ、同じなら状態に 2 を書いて抜ける。
- `0x596178`: 種別 0x0A を入れる命令。

## 反証条件・未確認点

- 0x10 を、ゲームがどこで使うか。
- 屋内での動き。
