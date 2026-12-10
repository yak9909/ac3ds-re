---
id: ACNL-F0799
aliases: []
title: "CameraGameの削除デストラクタはvc_CAMERA1を解除して実体を解放する"
summary: "0x1A7C1C はCameraGameの削除デストラクタ。vc_CAMERA1を0にし、埋め込みの参照を解除した後に実体を解放する。"
date: 2026-12-10
category: render
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x1A7C1C]
tags: ["camera"]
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

0x1A7C1C はCameraGameの削除デストラクタ。vc_CAMERA1を0にし、埋め込みの参照を解除した後に実体を解放する。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

0x1A7C1C はvtbl_CameraGameを先頭に書き、vc_CAMERA1を0にする。this+0xA0をsub_825384へ渡す。
sub_825384 は対象の参照解除と0への初期化を行い、その引数を返す。0x1A7C3Cは戻り値から0xA0を引いてthisに戻し、sub_2FFA58へ末尾分岐する。
sub_2FFA58 は所属ヒープを調べて解放する処理であり、ここは単なる基底dtor呼び出しではない。返り値を契約としないvoid型を付ける。

命名・型:

- `0x1A7C1C`: `void __fastcall CameraGame_Dtor(AcnlRoomCameraPrefix *camera);`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
