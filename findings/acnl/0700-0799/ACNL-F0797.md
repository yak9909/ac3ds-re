---
id: ACNL-F0797
aliases: []
title: "建物名の表は符号付きバイトをSTR_Fobj_nameの番号に変換する"
summary: "0x887B94 は建物IDに対応する符号付き8ビットのメッセージ番号。アクセス範囲はID<0xFCで、-1は名前なし。"
date: 2026-12-10
category: text
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x887B94]
tags: ["building", "message"]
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

0x887B94 は建物IDに対応する符号付き8ビットのメッセージ番号。アクセス範囲はID<0xFCで、-1は名前なし。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

sub_5C97B8 0x5C97B8 はCMP R0,#0xFC、LDRSBCC R0,[R1,R0]、範囲外は0xFFFFFFFFを返す。符号拡張するためu8としての直接利用とは区別が必要。
sub_56CDEC 0x56CDEC は戻り値が-1なら文字列を空にする処理へ、それ以外はSTR_Fobj_nameとその番号をvc_NPC_2_SETUPへ渡す。
型の範囲は実際のアクセスが確認できた252個に限定する。旧配列定義254個のうち末尾2個の用途は断定しない。

命名・型:

- `0x887B94`: `const signed __int8 kBuildingNameMessageIndexTable[252];`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
