---
id: ACNL-F0914
aliases: []
title: "確認の窓のボタンは初め 2 つとも水色で、A と B は BsMenuMgr +508 が 0 の時だけ効く"
summary: "`ComDialogA` の 2 つのボタンは、出た時はどちらも選ばれていない色（水色）で、触れるか A・B で決めた時だけ橙になる。A と B の割り当ては、BsMenuMgr +508 がボタンの制御の +204（この窓では 0）と同じ時だけ働く。会話や持ち物の選択の一覧は +508 を 11 にするので、その後に窓の部品だけを動かすと A・B が効かない。"
date: 2026-12-26
category: ui
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x5687BC, 0x2B71E0, 0x2B7244, 0x2F6B1C, 0x2F7B04, 0x208CC8]
tags: [menu, button, touch]
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: opus-5.6
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

確度 MEDIUM（命令と仮想関数の表を読んだ。実機では測っていない）。

- 窓が出る時、2 つのボタンに 0x5687BC が呼ばれ、触れた形と選んだ形の両方を外した絵になる。**右のボタンが初めから橙になる事は無い。**
- 触れている間は `ButtonActionNode_SetTouch` 0x2B7244 が、触れた形（下がる）と選んだ形（橙）を一緒に掛ける。左右とも同じ。
- A と B は `ButtonActionControl_CheckShortcuts` 0x2F6B1C が見る。制御の +208 の 8 が立っていて、次のどちらかの時だけ働く。
  - 制御の +212 の 0x40 が立っている。
  - BsMenuMgr +508（u8）が、制御の +204 と同じか、+204−1。
- 確認の窓の +204 は 0。会話の選択肢 `SelectWindow` と持ち物の選択肢は 11 で、選択待ちに入る時に +508 へ 11 を書く。

## 根拠

- 0x1A8284（窓の登場の開始）→ 0x2CD608 → ボタンごとに 0x5687BC → 0x2B71E0(ボタン, 0) → 仮想関数 +28（0x2B7244）に 0 を渡す。
- `ButtonActionControl_Ctor` 0x2F7B04 が +204 を 0 にする。`ComDialogA` の組み立て 0x1A9FDC は +204 を書かない。+208 は 9。
- 0x208CC8 が BsMenuMgr +508 に 11 を書く。一覧の組み立て 0x209CC8 は、制御に渡す設定の中で 11 を指定する。

## 反証条件・未確認点

- 確認の窓を画面として開いた時に、誰が +508 を 0 にするかは調べていない。
- 実機では確かめていない。
