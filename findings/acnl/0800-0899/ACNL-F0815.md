---
id: ACNL-F0815
aliases: []
title: "ErrEulaMgr の単一体 0x9483D8 と、ゲームの入力を止めているかの判定 0x5CDAE4"
summary: "g_ErrEulaMgr（0x9483D8）は applet::ErrEulaMgr の単一体。0x5CDAE4 は、エラー画面を出していて入力を止める指定があるときに真を返す。"
date: 2026-12-16
category: system
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x5CDAE4, 0x5CD7D8, 0x9483D8]
tags: ["rtti", "button", "touch"]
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

- `g_ErrEulaMgr` 0x9483D8 は `applet::ErrEulaMgr` の単一体へのポインタ。
- `applet_ErrEulaMgr_IsInputBlocked` 0x5CDAE4 は `state(+16)==0 && block_input(+4012)!=0` を返す。引数は無い。
- `applet_ErrEulaMgr_ShowError` 0x5CD7D8（エラー番号, 入力を止めるか）が両方の欄を書く。戻り値は 1=開始した、0=既に表示中（state が 0 か 1。何も書かない）。
- 全体の大きさは 4020 B（0xFB4）。型は `applet_ErrEulaMgrPrefix`（欄は一部だけ判明）。

| 欄 | 意味 |
|---|---|
| +16 u8 | 状態。0=エラー、1=EULA、2=待機 |
| +20〜+35 | 段の関数の組 |
| +36 s8 | applet の戻り（63=未設定） |
| +40 | applet の種類（0=エラー、2=EULA） |
| +44 | エラー番号 |
| +4012 u8 | 入力を止める |

## 根拠

- RTTI の文字列 `_ZTSN6applet10ErrEulaMgr18SingletonDisposer_E`（0x8E2F81）。生成は 0x5CDE58 で、0x5CDE78 が 0xFB4 を確保する。
- 状態を書く関数: 0x5CD7D8 が 0、0x5CD87C が 1、0x5CDF8C が 2。
- 0x5CDAE4 の呼び手は 90 件。GameInput_IsMaskPressed などは真なら 0 を、GameInput_GetTouchPixelPosition は真なら無効の点を返す。

## 反証条件・未確認点

- 型の `unk_` の欄（+0〜+15、+48〜+4011、+4013〜+4019 など）の中身は未確認。
- 実機では確かめていない。待機中（+16=2）に真が返れば誤り。
