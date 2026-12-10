---
id: ACNL-F0796
aliases: []
title: "花の可否表は属性コード255未満のバイト値を返す"
summary: "FieldAttr_CanPlantFlower は0x957A35の255要素の表を引く。属性コードが255以上なら0番を引く。"
date: 2026-12-10
category: field
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x957A35]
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

FieldAttr_CanPlantFlower は0x957A35の255要素の表を引く。属性コードが255以上なら0番を引く。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

FieldAttr_CanPlantFlower 0x5CD55C のCMP R0,#0xFF / MOVCS R0,#0 / LDRB R0,[R1,R0] が範囲と要素幅を確定する。
呼び出し元 Field_CanPlantFlowerAt 0x2FEFA4 と花を植える操作、およびStructure_StampFootprint 0x526C14 の用途は既存 ACNL-F0511/F0512 の結論を利用。0は植えられない。
実データには0、1、2があるので、戻り値をboolそのものとはせず、バイト値を保つ。

命名・型:

- `0x957A35`: `const unsigned __int8 kFieldAttrCanPlantFlowerTable[255];`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
