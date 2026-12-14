---
id: ACNL-F0813
aliases: []
title: "ItemMenu_Build の置く系の項目と「たべる」を出す分岐（0x19BFB0・0x19C150）"
summary: "ItemMenu_Build 0x19B7B0 の 0x19BFB0 BEQ は Item_CanPlaceHere が 0 のとき置く系の項目の塊の全体（壁掛けの 2 項目か、文字 0xF/0x15/0x16/0x31 の 1 項目）を、0x19C150 BEQ は食べられない品で「たべる」を出さないための分岐。どちらも NOP にすると条件なしで項目が出る。どの文字が「じめんにおく」かは確かめていない。"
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
| 0x19BFB0 | `BEQ loc_19C014`（0x0A000017） | Item_CanPlaceHere(icon_grid=this+0x1EC0, 品物, sub_7239AC の値)（0x19BFA4 で呼ぶ）が 0 なら、置く系の項目の塊の全体（下記）を飛ばす。部屋が 0x73 のときも、この手前で同じ 0x19C014 へ飛ぶ | 置けないと判定された品でも置く系の項目が出る（部屋 0x73 の飛び越しは残る） |
| 0x19C150 | `BEQ loc_19C17C`（0x0A000009） | 部屋が 0x77 でなく、sub_767798(item) が 0 なら「たべる」（動作 0x10、文字 0x2B）の追加を飛ばす | 食べられない品でも「たべる」が出る |

## 根拠

- 0x19BFA4 の呼び出しと 0x19BFB0 の BEQ の間に別の判定は無い。分岐の距離の値 0x17 から分岐先 0x19C014 が合うことを道具で確かめた。0x19C014 は置く系の塊の全体の後ろ。
- Item_CanPlaceHere の引数: R0 = this+0x1EC0（ItemDragWindow。ACNL-F0812）、R1 = R6（品物）、R2 = R8。R8 は 0x19BF84 で var_140 から読む値で、var_140 には 0x19B7CC〜0x19B7D8 で sub_7239AC(this+0x1EC0, slot) の戻り値を置いている。sub_7239AC は R0 を使わず、Save_GetCurrentPlayer()+0x6C10+slot の 1 B を返す（slot が 16 以上なら 0。0x7239C8 は NOP）。
- 塊の中身: Pocket_CanOfferWallHang（0x19BFBC。0x19BFC8 で分岐）が 0 以外なら、2 項目（文字 0x16・動作 R9 と、文字 0x31・動作 0x2A）を出す。0 なら 1 項目を出し、文字は既定 0xF で、Room_HasFlags(8)==0 なら 0xF、sub_30B7BC==0 なら 0x15、sub_303BA0==0 なら 0x16、それ以外は 0x31。項目を出す関数は sub_5E284C。動作 0x2A と組なのは文字 0x31（壁掛けの組の 2 つ目）。
- 0x19C150 は旧版のラベル vc_EAT の所。分岐の距離の値 9 から分岐先 0x19C17C が合う。
- this+0x1EC0（+7872）は BsMenuItem の中の ItemDragWindow で、アイコンの格子でもある（ACNL-F0812）。

## 反証条件・未確認点

- 静的解析だけで、NOP にした結果を実機で見ていない。
- 文字 0xF・0x15・0x16・0x31 の中身（どれが「じめんにおく」か）は、文字の表を引いていないので確かめていない。動作 R9 の値もこの塊の中では決めていない。
- sub_7239AC が返す持ち物の旗（player+0x6C10）の各ビットの意味は未確認。
- sub_767798 が「食べられる品か」を判定するという読みは、この分岐の形と旧版のラベルからの推定。関数の中は詳しく読んでいない。
- 部屋の番号 0x73・0x77 がどの部屋かは未確認。
