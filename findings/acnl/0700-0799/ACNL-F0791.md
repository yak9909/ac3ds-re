---
id: ACNL-F0791
aliases: []
title: "占有マップは4層のバイト配列ポインタで、層1に建物スロットを記す"
summary: "0xAB1DE4 は112×96バイトの占有層へのポインタ4個。層1の値は建物のスロット番号、0xFFは空き。"
date: 2026-12-10
category: field
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0xAB1DE4]
tags: ["map", "building"]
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

0xAB1DE4 は112×96バイトの占有層へのポインタ4個。層1の値は建物のスロット番号、0xFFは空き。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

Building_CreateManagers 0x2440A8 は層1..3に0x2A00バイトを確保し、Building_RebuildOccupancy 0x24220C は4層を走査して OccupancyLayer_Clear に渡す。
OccupancyLayer_SetCell 0x2E5EB8 は112*y+xに1バイトを書き、Clear 0x2E5ED4 は112×96バイトを0xFFにする。
Building_WriteOccupancy 0x526A0C は第一引数の層を選び第五引数のスロットを各占有マスに書く。既存 ACNL-F0516 の用途と一致する。

命名・型:

- `0xAB1DE4`: `unsigned __int8 *g_FieldOccupancyLayers[4];`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
