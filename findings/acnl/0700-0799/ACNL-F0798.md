---
id: ACNL-F0798
aliases: []
title: "CameraGame_ApplyTargetは全モードの目標値を適用しS0に補間率を返す"
summary: "0x1A5124の既存名CameraGame_ApplyTargetを保持する。0x1A5128はADD R5,R0,#0x100。S0の戻り値は呼び出し元で使用される。"
date: 2026-12-10
category: render
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x1A5124, 0x1A5128]
tags: ["camera", "hook"]
supersedes: ["ACNL-F0516"]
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

0x1A5124の既存名CameraGame_ApplyTargetを保持する。0x1A5128はADD R5,R0,#0x100。S0の戻り値は呼び出し元で使用される。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

CameraGame_ApplyTarget はcamera+0x114の目標値をbase+4等へコピーし、遷移中はcamera+0xF4の前値との間で補間する。プレイヤーを取得せず、CameraGame_Calc 0x1A6B3C はモード別calcの後で共通に呼ぶ。FollowPlayerへの改名は行わない。
先頭命令はPUSH {R4-R8,LR}、2語目はADD R5,R0,#0x100。生バイトは_local/evidence/179/codebytes.jsonで確認。
関数末尾はS0に補間率（直接コピー時1.0）を返す。CameraGame_Calc はそれを後続の0.5との比較に使う。ACNL-F0516の『戻り値を使わない』という部分を訂正する。占有マップ等の他の結論は訂正対象ではない。
2語目をPOP {R4-R8,PC}に置換すると入口PUSHと釣り合うが、S0の正しい返り値は作られない。この解析では実行コードを変更していない。

命名・型:

- `0x1A5124`: `float __usercall CameraGame_ApplyTarget@<S0>(AcnlRoomCameraPrefix *camera@<R0>);`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
