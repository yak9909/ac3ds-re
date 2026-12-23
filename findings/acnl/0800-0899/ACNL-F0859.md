---
id: ACNL-F0859
aliases: []
title: "プレイヤーの状態の表は 1 行 0x1C バイト（F0832 の一部の訂正）"
summary: 'プレイヤーの状態の表 0x843634 は、1 行 0x1C バイト（7 語）。始め・毎フレーム・終わりの 3 つのメンバー関数ポインタ（2 語ずつ）と、もう 1 語からなる。F0832 の「1 行 0x38 バイト、PMF が 7 つ」は誤り。'
date: 2026-12-24
category: actor
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses:
- 0x00843634
- 0x00653038
tags:
- player-state
supersedes:
- ACNL-F0832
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

**1 行は 0x1C バイト。** 状態 N の行は 0x843634 + 0x1C × N。F0832 のほかの結論（持ち物の戻り方、9 コマ目の確定、状態 0x5A の行の番地 0x84400C）は変わらない。

| 行の中 | 中身 |
|---|---|
| +0・+4 | 始めの関数と調整値 |
| +8・+0xC | 毎フレームの関数と調整値 |
| +0x10・+0x14 | 終わりの関数と調整値 |
| +0x18 | もう 1 つの関数の番地（役割は未確認） |

オノの 3 つの状態: 0x55（振る）= 0x66861C・0x65980C・0x65F334、0x56（返事待ち）= 0x679A54・0x66B138・0x670D60、0x5A（当たる）= 0x671848・0x660B80・0x6811E0。

## 根拠

- `0x653038 PlayerState_UpdateFrame` は、状態の番号が 0xEB 未満の時に「表 + 7 語 × 状態」を引き、3 語目と 4 語目（+8・+0xC）を、調整値の最下位ビットで仮想かを見て呼ぶ。
- 表の中身を 0x55・0x56・0x5A の 3 行で読むと、調整値が全部 0 で、関数が上のとおり並ぶ。0x843634 + 0x1C × 0x5A = 0x84400C で、F0832 の番地と合う。
- F0046（1 行 0x1C）と一致する。

## 反証条件・未確認点

- +0x18 の関数の役割は読んでいない。
