---
id: ACNL-F0922
aliases: []
title: "しずえ画面の準備のスレッドは BossSys を使うので、先に作っておかないと止まる"
summary: 'しずえ画面の準備のスレッドは、いつの間に通信などの受け取りで BossSys（0x948D5C）を使う。0x604FD4 で作らずに始めると、0x605B2C が 0 番地の近くを読んで止まる。'
date: 2026-12-27
category: system
build: acnl_jpn_v15
confidence: HIGH
tool: IDA
addresses:
- 0x00604FD4
- 0x0012668C
- 0x00605B24
- 0x005254C0
tags:
- save-data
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

確度 HIGH（静的な読みと、実機の止まった記録が合う）。ACNL-F0916 の手順への付け足し。

- BossSys は `0x604FD4`(親のヒープ) で作り、`0x948D5C` に置く。既にあれば何もしない。消すのは `0x12668C`。
- 準備のスレッド（`0x1D3C38`）は、セーブを読んだ後の段（頼む物の +32）で `0x5254C0` を呼ぶ。セーブの旗が立っている時は、`0x948D5C` の中身を確かめずに `0x605B24` へ渡す。
- だから、準備だけを頼む時も、始める前に BossSys を作り、終わったら消す必要がある。

## 根拠

- 実機の記録（2026-12-27 16:50、部屋 0x63）: PC = `0x605B2C`（R0 + 0x20 を読む）、R0 = 0、LR = `0x5254F4`、R8 などのほか積まれた値に `0x948D5C`、`0x1D3F40`。
- `0x5254C0`: 旗を見てから `0x948D5C` を読み、そのまま呼ぶ。

## 反証条件・未確認点

- 先に作れば止まらない事の、実機での確認（直しは入れたが、結果はまだ聞いていない）。
- どのセーブの旗か（受け取りを許す設定と読めるが、確かめていない）。
