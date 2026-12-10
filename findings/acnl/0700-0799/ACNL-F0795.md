---
id: ACNL-F0795
aliases: []
title: "部屋データ表の0番は現在の部屋を指す可変の別名"
summary: "0x9AEA04 は部屋データの32ビットアドレス表。[0] は現在の部屋への別名で、村専用の固定ポインタではない。"
date: 2026-12-10
category: field
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x9AEA04]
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

0x9AEA04 は部屋データの32ビットアドレス表。[0] は現在の部屋への別名で、村専用の固定ポインタではない。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

vc_GET_ROOM_DATA 0x2FE9D4 はR0をindexとして LDR R0,[R1,R0,LSL#2] で0x9AEA04から引く。
sub_6A55CC は現在の部屋のフラグによって既存の部屋データまたはdFieldFactory_Createの結果を選び、[0]へ書く。sub_6A5EF4 は現在の部屋の終了時に[0]を0に戻す。
sub_6A5DE8 はindex1および2..29を初期化し、sub_6A617C はindex31と32..41を初期化する。sub_6A60F0は同じ後半範囲を破棄する。
ACNL-F0619 は家の中で[0]を読んだ既存の実機記録。今回も村専用とはしない。

命名・型:

- `0x9AEA04`: `unsigned int g_RoomDataTable[42];`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
型の42要素は生成・破棄でアクセスされる0..41を表す。すべての部屋IDとの対応は断定しない。
