---
id: ACNL-F0930
aliases: []
title: "オンライン島の通信状態と出発処理"
summary: "島通信中に部屋番号 0x67、通信モード 2、参加済みの状態を観測した。本人の一時枠と元の村の保存枠は異なる。"
date: 2026-12-29
category: network
build: acnl_jpn_v15
confidence: HIGH
tool: IDA
addresses: [0x00617E74, 0x0061CEA8, 0x0075D83C, 0x0061CEE0, 0x0095133A, 0x00AA7990, 0x0021C24C, 0x0021BF80]
tags: []
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: gpt-6
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

オンライン島で通信中でも現在の部屋番号は 0x68 とは限らない。島の通信モード、サービス稼働、参加完了とセッション番号の一致を併せて確認する。村での本人の保存枠と旅行中の一時枠を区別する。

## 根拠

- 実機を島通信中に停止。0x95133A は 0x67。NetGameMgr +0x13266 は 2、次のバイトは 6。+0x132AC と +0x132AE はともに 1。+0x7874 のサービス管理領域の +9 は 0x0C。通信システムは段階 7、参加済み 1 でセッション番号は管理側と一致した。受信済みの二人分の村と住人の組が読めた。
- 本人の通信枠は 0。0xAA7990 の先頭は 7、NetGameMgr +0x1329C は 0。一時枠が村の保存枠の範囲外であっても本人が不在とはいえない。
- 静的に 0x617E74 で接続進行、0x61CEA8 で島のマッチング開始、0x75D83C で結果取得、0x61CEE0 で後続処理を確認。島の処理対象は NetGameMgr +0x27A0。
- カタログ検索は 0x21C24C で入力先を 0x958100、0x958108 に指定して画面 574 を開く。0x21BF80 は 0x9580E1 と終了を確認する。0xAD0278 は 1 が取消、2 が決定。

## 反証条件・未確認点

観測は島での一時点。部屋番号と屋内外の対応、通信エラー時の終了順序、港の会話を経ず出発した場合の保存処理と帰還は未確認。
