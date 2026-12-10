---
id: ACNL-F0792
aliases: []
title: "橋の生成位置に加える持ち上げ量は0x6DE560のfloat 32.0"
summary: "BsStrcMgr_SpawnStructures は橋の場合、基点の地面の高さに0x6DE560の32.0を加える。"
date: 2026-12-10
category: field
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x6DE560]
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

BsStrcMgr_SpawnStructures は橋の場合、基点の地面の高さに0x6DE560の32.0を加える。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

BsStrcMgr_SpawnStructures 0x6DE198 の0x6DE1F0が32.0をS16に読む。
0x6DE6C0で地面の高さをS0に取得し、0x6DE6CCのBuilding_IsBridgeで判定。0x6DE6DC..0x6DE6E4が高さにS16を加える。
_local/evidence/179/codebytes.json にリテラルのバイトとfloat解釈を保存。ACNL-F0505/F0527 の既存結論を利用。今回の追加は静的検証のみ。

命名・型:

- `0x6DE560`: `float g_BsStrcBridgeSpawnLift;`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
