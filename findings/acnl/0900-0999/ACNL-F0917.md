---
id: ACNL-F0917
aliases: []
title: "ベストフレンドのチャットは、全体あてと個人あてで、サーバーへの送り方が違う"
summary: 'ベストフレンドのチャットの全体あては、フレンドへのお知らせの種類 102、個人あては、相手の番号を付けた TextMessage の DeliverMessage で送る。受けた後は、同じ関数へ、最後の引数 1（全体）・0（個人）で渡る。'
date: 2026-12-27
category: network
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses:
- 0x002AE4C8
- 0x00616DF4
- 0x0062B7DC
- 0x0062B88C
- 0x0062A900
- 0x0050C358
- 0x0050C36C
- 0x00517014
- 0x00511E50
- 0x00511EA0
- 0x00511C8C
- 0x0062ABE0
tags:
- chat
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

確度 MEDIUM（送る側の分かれ目と、受ける側の 2 つの入口が、独立に同じ組み分けになる。サーバーとの実測は無い）。

- 送り先は `0x949710`。-1 なら全体、ほかはベストフレンドの番号。チャットの窓の処理 `0x2AE4C8` が見分け、全体は `0x616DF4`、個人は `0x62B7DC` を呼ぶ。どちらも `0x62B88C` で文を組み、係（通信の管理役 +10476）の +996 に相手の番号（全体は 0）、+1000 に 2（送信待ち）を置く。
- 毎フレームの `0x62A900` が +996 を見て、全体は `0x50C358`（頼みの種類 18）、個人は `0x50C36C`（種類 19）を頼む。頼みは通信のスレッドの `0x517014` が受ける。
- 種類 18 は `0x511E50` → `0x513890`(種類 102, 0, 0, 文)。フレンド全員へのお知らせ。
- 種類 19 は `0x511EA0`。`TextMessage` を作り、受取人の種類 1・相手の番号で `0x378BB0` に渡す（MessageDelivery の DeliverMessage）。
- 受ける側: お知らせ 102 は `0x51355C`、個人あては `0x511C8C`（型の名前が TextMessage の時だけ）。どちらも部屋の係（`0x94D67C`）の +88 の関数を (番号の番地, 文, 長さ, 印) で呼ぶ。印は全体が 1、個人が 0。

## 根拠

- `0x2AE530`〜: `0x949710` を -1 と比べて分かれる。`0x62A9D0` 前後: +996 が 0 かで `0x50C358`・`0x50C36C` に分かれる。
- `0x511E7C`: R1 = 0x66（102）。`0x511EA0` は `vtbl_nn_nex_TextMessage`・`vtbl_nn_nex_MessageRecipient` を使う。
- `0x513864`: R3 = 1、`0x511D38`: R3 = 0。
- 症状との一致: 有志のサーバー（Pretendo）で、全体は届き、個人は届かないと利用者が報告（2026-12-27）。公開されているサーバーのコードは、DeliverMessage を記録して成功と返すだけで、配らない。

## 反証条件・未確認点

- 実機で、個人あての時に別の送り方が動いていれば誤り。
- 文の中の付け足し（名前など）の形は、ここでは扱わない。
