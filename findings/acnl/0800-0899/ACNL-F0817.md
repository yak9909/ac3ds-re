---
id: ACNL-F0817
aliases: []
title: "0x1CBBA8 は InOutWindow の Layout を描画に登録する関数"
summary: "0x1CBBA8 は InOutWindow の Layout（+4）を描画に登録する。画面は +429 で選ぶ。"
date: 2026-12-16
category: ui
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x1CBBA8, 0x1CBD9C]
tags: ["layout", "menu", "rtti"]
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: opus-5.5
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

- `InOutWindow_AddLayout` 0x1CBBA8 は `void (InOutWindow *self)`。+429 が 0 でなければ画面番号 0、0 なら 1 で LayoutMgr_AddLayout を呼ぶ。
- `InOutWindow_Ctor` 0x1CBD9C は基底の ctor。大きさは 432 B。
- 欄: +4 Layout（332 B）、+336・+376 アニメ（UiAnim 40 B × 2。役目は未確認）、+416 今のアニメ、+428 初期化 0x1CBBE8 が 1 にする（意味は未確認）、+429 画面の選択。

## 根拠

- 0x1CBD9C が `vtbl_InOutWindow`（RTTI `11InOutWindow`）を書く。
- 呼び手は派生の部品を持つ窓の描画の関数: 0x1CBB8C（CensusWindow）、0x25CC98（BsMenuPassport）、0x2CEFCC（LifeSupportWindow）、0x6AEF20（Passport）。

## 反証条件・未確認点

- 画面番号 0 と 1 のどちらが上画面かは未確認。
- 実機では確かめていない。
