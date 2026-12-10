---
id: ACNL-F0793
aliases: []
title: "住民の家の建物ID表は0x8887A0から10個を走査する"
summary: "住民の家の分類は0x8887A0の先頭10バイトで行う。既存の44バイトの配列定義全体を住民の家のID表とは扱わない。"
date: 2026-12-10
category: field
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x8887A0]
tags: ["building", "villager"]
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

住民の家の分類は0x8887A0の先頭10バイトで行う。既存の44バイトの配列定義全体を住民の家のID表とは扱わない。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

Building_IsNpcHouse 0x6CA0AC は2個ずつ比較し、index<0xAだけを走査する。
Building_GetFootprintByCategory 0x6C9E60 も同じ10個の一致を条件に住民の家のテンプレート取得へ分岐する。
sub_6CA770 は一致時 sobj_plan_fence_npc を返す。Building_MapIconSkip 0x6CB3EC は一致時だけ住民スロットを調べる。
ACNL-F0527 のid8..17という既存結論と、codebytes.jsonの先頭10バイトを照合する。後続34バイトの用途は本記録の対象外。
生バイトは08 09 0A 0B 0C 0D 0E 0F 10 11。直後には00 00と32ビットの語が続くため、旧44要素の末尾をIDとは解釈しない。

命名・型:

- `0x8887A0`: `const unsigned __int8 kNpcHouseBuildingIdTable[10];`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
