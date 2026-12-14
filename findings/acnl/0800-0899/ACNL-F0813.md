---
id: ACNL-F0813
aliases: []
title: "ItemMenu_Build の「じめんにおく」「たべる」を出す分岐（0x19BFB0・0x19C150）"
summary: "ItemMenu_Build 0x19B7B0 の 0x19BFB0 BEQ は置けない場所で「じめんにおく」を、0x19C150 BEQ は食べられない品で「たべる」を出さないための分岐。どちらも NOP にすると条件なしで項目が出る。"
date: 2026-12-15
category: item
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [1685424, 1687472, 1687888, 1687460]
tags: [menu, inventory]
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: opus-5.5
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

ItemMenu_Build 0x19B7B0（持ち物の品を選んだときの項目の並びを作る）の中の 2 つの分岐。

| 番地 | 命令（元の値） | 意味 | NOP にしたとき |
|---|---|---|---|
| 0x19BFB0 | `BEQ loc_19C014`（0x0A000017） | 部屋が 0x73 でなく、Item_CanPlaceHere(this+0x1EC0, slot, …)（0x19BFA4 で呼ぶ）が 0 なら「じめんにおく」（文字 0x16、動作 0x2A）の追加を飛ばす | 置けない場所でも「じめんにおく」が出る |
| 0x19C150 | `BEQ loc_19C17C`（0x0A000009） | 部屋が 0x77 でなく、sub_767798(item) が 0 なら「たべる」（動作 0x10、文字 0x2B）の追加を飛ばす | 食べられない品でも「たべる」が出る |

## 根拠

- 0x19BFA4 の呼び出しと 0x19BFB0 の BEQ の間に別の判定は無く、分岐先 0x19C014 は「じめんにおく」の並びの後ろ。分岐の距離の値 0x17 から分岐先の番地が合うことを道具で確かめた。続く 0x19BFBC の Pocket_CanOfferWallHang は別の分岐（0x19BFC8 BEQ）で、壁に掛ける項目のもの。
- 0x19C150 は旧版のラベル vc_EAT の所。分岐の距離の値 9 から分岐先 0x19C17C が合う。
- this+0x1EC0（+7872）は BsMenuItem のアイコンの格子（ACNL-F0812）。

## 反証条件・未確認点

- 静的解析だけで、NOP にした結果を実機で見ていない。
- sub_767798 が「食べられる品か」を判定するという読みは、この分岐の形と旧版のラベルからの推定。関数の中は詳しく読んでいない。
- 部屋の番号 0x73・0x77 がどの部屋かは未確認。
