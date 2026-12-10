---
id: ACNL-F0803
aliases: []
title: "Building_GetFootprintの引数は座標x,y,建物IDで戻り値は足元データ"
summary: "Building_GetFootprintはR0=x、R1=y、R2=建物IDを受け、足元テンプレートの先頭または0をR0に返す。"
date: 2026-12-10
category: field
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x1B1720]
tags: ["building", "map"]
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

Building_GetFootprintはR0=x、R1=y、R2=建物IDを受け、足元テンプレートの先頭または0をR0に返す。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

0x1B1724/0x1B1728/0x1B172CはR0/R1/R2をR4/R6/R5へ保存し、予定地記録のx,y,idと比較する。通常はidをR0としてBuilding_GetFootprintByCategoryへ末尾分岐、建設中の対象では予定地テンプレート取得へ分岐する。
Building_WriteOccupancy 0x526A0Cはこの関数へx,y,idを渡し、戻り値の0を検査してから16×16マスを各10バイトのstrideで読む。
ACNL-F0516の未ロード時0という既存結論と一致。const u8 *は読み手の契約であり、割り当て全体や寿命を保証しない。

命名・型:

- `0x1B1720`: `const unsigned __int8 *__fastcall Building_GetFootprint(unsigned int x, unsigned int y, unsigned int building_id);`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
