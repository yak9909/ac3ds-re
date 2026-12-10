---
id: ACNL-F0802
aliases: []
title: "vc_U0DATAは部屋遷移へ渡す16ビット値3個の定数"
summary: "vc_U0DATAはポインタ変数ではなく、16ビット値3個の並び。vc_RELOADFUNCの第4引数にはその先頭アドレスを渡す。"
date: 2026-12-10
category: field
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x96FC06]
tags: ["map"]
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: gpt-6.1-sol
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

vc_U0DATAはポインタ変数ではなく、16ビット値3個の並び。vc_RELOADFUNCの第4引数にはその先頭アドレスを渡す。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

vc_RELOADFUNC 0x5B4F98 は0x5B4FE8/0x5B4FF0/0x5B4FF8でR3+0/+2/+4をLDRHし、this+0x54/+0x56/+0x58へSTRHする。
vc_PRELOAD 0x5B5034 はvc_U0DATAの先頭4バイトとword_96FC0Aの2バイトを連続するローカルにコピーし、その先頭をvc_RELOADFUNCへ渡す。
sub_5B527C等は直接その先頭アドレスを渡す。生バイトはcodebytes.json。16ビット値の符号や角度としての意味は本記録では断定しない。
0x96FC06から6バイトの生データはすべて0。

命名・型:

- `0x96FC06`: `const unsigned __int16 vc_U0DATA[3];`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
16ビット値の符号と角度としての意味は断定しない。実体の先頭アドレスを引数に渡し、ポインタ変数として逆参照しない。
