---
id: ACNL-F0954
aliases: []
title: "匿名到着テロップの通常表示開始時は親paneが透明で後続アニメ更新で初めて非零になる"
summary: "通常の通知採用で文字を準備しても、BsTelopの入場アニメーションは時刻0で局所alpha 0を評価する。後続の通常stepで非零になるが、実際の描画や画面初出とは別である。"
date: 2026-12-29
category: ui
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x0060AE20, 0x0060AA6C, 0x0081A8AC, 0x0060A6AC, 0x0060A65C, 0x00568B94, 0x00568C00, 0x00568964, 0x004B65E4, 0x004B6154, 0x008539F0, 0x004B5140, 0x004B5EA0]
tags: ["island", "message", "layout"]
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: dot
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

通知を採用し文字を準備した通常の入場開始時は、テロップ親paneのalphaが0となる。後続のアニメーションstepで非0になる。画面の見える初出にはさらに描画処理が必要。MEDIUM（純正の状態表、開始/step関数、bclanのキー、paneに適用される原命令を独立照合）。

## 根拠

- 0x0060AE20→0x0060AA6C は待機番号を採用し、文字を準備する。0x0081A8AC は状態変更時に開始コールバックを呼ぶ。状態表 0x008539F0 の入場状態は開始 0x0060A6AC と更新 0x0060A65C。
- 0x0060A6AC は親paneのalphaを初期設定し入場アニメをbind、0x00568C00 に0.0を渡し、0x00568030 でレイアウトを評価する。次のアニメ更新 0x0060A65C は終了前なら 0x00568964 のstep とレイアウト評価を呼ぶ。
- 純正 base/romfs/Layout/Telop/telop.arc（SHA256 6394665e6844523f274dbbde10328d33a6cd85b196d995aaf5840f5d8d4e2ee3）DARC の telop_in.bclan は0x1A0からの0xACバイト。pai1 の frameSize は6、N_telop のCLVC target16、Hermiteキー(0,0,0)と(5,255,0)。0x004B65E4/0x004B65E8 はtarget16をpane+0xB4のalphaに適用。telop.bclyt のN_telopは子へのalpha伝播ビットを持ち、通常表示の文字paneはその子孫。0x004B6154 のglobal alpha計算により時刻0で文字も透明になる。
- 通常rate1.0の初期化と曲線評価から、局所alphaは内部時刻0〜5に対して計算値0、27、90、165、228、255。時刻1が非零の最初の評価だが、これは実機の60Hz/秒数やフレーム提示の測定値ではない。

## 反証条件・未確認点

更新頻度、描画登録との実際の相対時刻、画面の遮蔽・出力、可読性の初出は未測定。途中復帰は別経路を持つ。ACNL-F0948 の要求と画面の分離をアニメーション資源で補足する。
