---
id: ACNL-F0801
aliases: []
title: "建物用StrcHeapの実体に既存のExpHeap前半型を適用する"
summary: "g_BsStrcMgrParentHeapはStrcHeapとして生成されるExpHeapへのポインタ。既存の部分型SeadExpHeapPrefix *を適用する。"
date: 2026-12-10
category: system
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x94CC68]
tags: ["heap", "building"]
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

g_BsStrcMgrParentHeapはStrcHeapとして生成されるExpHeapへのポインタ。既存の部分型SeadExpHeapPrefix *を適用する。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

sub_10C338 0x10C338 はStrcHeapという名前でsub_2F6D7Cを呼び、結果を0x94CC68に保存する。sub_10C3CCはvirtual+16で破棄し、0に戻す。
ExpHeapであることはACNL-F0765の既存の実機/静的根拠を利用する。既存SeadExpHeapPrefix型の根拠はACNL-F0713で、型はヒープ全体ではなく前半だけを表す。0x94CC48とは別の変数である。

命名・型:

- `0x94CC68`: `SeadExpHeapPrefix *g_BsStrcMgrParentHeap;`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
