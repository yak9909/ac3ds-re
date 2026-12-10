---
id: ACNL-F0800
aliases: []
title: "g_BsStrcMgrは建物管理役へのポインタ"
summary: "g_BsStrcMgrにはBsStrcMgr実体のアドレスが入り、未使用時は0となる。全体の構造を仮定しないvoid *型を付ける。"
date: 2026-12-10
category: field
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x94A6C0]
tags: ["building"]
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

g_BsStrcMgrにはBsStrcMgr実体のアドレスが入り、未使用時は0となる。全体の構造を仮定しないvoid *型を付ける。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

ACNL-F0527 はBsStrcMgrのRTTI、生成段と実体の一覧の対応を確認している。
今回もsub_265544がg_BsStrcMgrを読み0を検査してからsub_76EA84に渡し、+0x67CCの件数を読むこと、sub_262698が同じ実体を描画時に用いることを確認した。

命名・型:

- `0x94A6C0`: `void *g_BsStrcMgr;`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
