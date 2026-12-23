---
id: ACNL-F0845
aliases: []
title: "持ち物から地面へ置けるかは Item_CanPlaceHere 0x26FDA8 の 1 か所で決まる"
summary: '足元が落とし先になるか・選択の窓に「じめんにおく」が出るか・落とした後の分かれ道は、どれも Item_CanPlaceHere 0x26FDA8(窓, 品, 枠の印) を聞く。断られるのは、品の区分の表 0xA12380 の印が無い品。ここを真にすれば、屋外で何でも足元へ引いて置ける見込み。'
date: 2026-12-23
category: item
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses:
- 0x0026FDA8
- 0x00769FB4
- 0x0026FD6C
- 0x0019B3E4
- 0x0019CB74
- 0x0019B7B0
- 0x0019AD30
tags: []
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

F0834 の補足。
- 聞く所は 4 つ: 掴んだ時の印 0x19B3E4、選択の窓 0x19B7B0・0x2AE860、落とした後 0x19CB74。
- 0x19B3E4 は、掴んだ枠について 3 つの印を書く（0x9499EC の指す先 + 24256 の +125 = 品の区分 2（お金）、+429 = 着る・使うなど、+733 = 地面に置ける）。+733 = 部屋 115 以外で Item_CanPlaceHere、または Item_CanPlant 0x26FD6C。
- Item_CanPlaceHere は、空・枠の印（包んだ物など）・屋内で模様替えできない部屋・屋外で 0x313654 が真の品を断り、残りを 0x769FB4 に任せる。0x769FB4 は、番号が 0x4000 台の品は屋外と自分の部屋で通し、ほかは区分ごとの 3 バイトの表（0xA12380 の指す先）の印を見る。記録の無い番号（0x2000 未満など）は断る。
- 0x19CB74 は、真なら 0x19AD30（そのまま置く）、偽なら、隣の穴へ埋めるか 0x595FEC で植える。種と苗は偽になるのが正しい流れ。
- 置く側（0x596084 → 種別 0x0A）は、品の種類を見ない。マスが空かだけを見る。

**外部のチート 0x19B504 = E3A07000・0x19CF5C = E1A00000 の中身**
- 1 つ目は MOV R6,#0 を MOV R7,#0 に変える。R6 に前の値が残り、R5・R7 もそれを写すので、3 つの印が全部真になる。残る値に頼っている。
- 2 つ目は 0x26FDA8 が偽の時の分岐を消す。種と苗も、植わらずに品のまま落ちる。
- よって、0x26FDA8 の戻り値だけを直す方が、余分な印が立たず、種も植えられる。その時は、Item_CanPlant が真の品と、枠の印のある品は断るままにする。

確度: 命令と疑似コードが一致（MEDIUM）。戻り値を直した時の動きは実機で未確認。

## 根拠

```
0019B504 MOV R6,#0 / 0019B510 MOV R5,R6 / 0019B514 MOV R7,R6
0019CF50 BL Item_CanPlaceHere / 0019CF5C BEQ loc_19CF70（穴・植える）/ 0019CF6C B BsMenuItem_PlaceSelectedItem
```
先頭 32 バイトの CRC32: 0x26FDA8 6EDC40BA、0x26FD6C A1F29080。どちらも ARM。

## 反証条件・未確認点

- 0x26FDA8 を真にしても、足元が落とし先にならない品があるなら誤り。
- 記録の無い番号の品を、飛んで落ちる演出で描いた時の見え方。
