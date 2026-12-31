---
id: ACNL-F0967
aliases: []
title: "持ち主を指定した参加は FindByOwner で、Pretendo の公開ソースは対応していない"
summary: "命令 8（0x5129F4）は、相手の通信の番号（プリンシパル ID）が持ち主の部屋を 1 件探して入る。頼みは MatchMaking の 22 番 FindByOwner。純正では、島の先頭が変わる時の合流に使う。Pretendo の公開ソースはこの頼みに対応していない。"
date: 2026-12-31
category: network
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses:
- 0x005129F4
- 0x00517D10
- 0x00618074
- 0x0040B32C
- 0x003F8468
- 0x00385C78
- 0x003B5F0C
- 0x00623504
tags:
- island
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

確度 MEDIUM（ゲームの頼みの番号と引数が、公開されている NEX の決まりと一致。サーバーは公開ソースのみ）。

- 命令 8 は、4 バイトの番号を受けて、その人が持ち主の部屋を 1 件探し、見つかった部屋の番号で参加する。
- 番号は本体のフレンドの機能の通信の番号（`0x4896FC`）で、IP でも住人番号でもない。
- 純正での使い所は、島の先頭の人が変わる時（状態 0x40）。新しい先頭が島を作り、ほかの人がその人の番号で探して合流する。
- 見つかるのは持ち主の時だけで、客として島にいる人は見つからない。

## 根拠

- 状態 0x40 は NetGameMgr の状態機械の +0x5C（新しい先頭の番号）を `0x618074` → `0x517D10` で命令 8 に渡す。
- 条件の種類が持ち主の時、`0x40B32C` は FindSessionByOwner へ進み、`0x3F8468` → `0x385C78` → `0x3B5F0C` が 22 番で、4 バイトの番号と範囲を送る。
- NEX の MatchMaking の 22（0x16）は FindByOwner（番号と範囲を受ける）。Pretendo の公開ソースでは、共通の部品（nex-protocols-common-go dd749d3）にも、どうぶつの森用（6174d2c）にも受け手の登録が無く、その場合は NotImplemented を返す。

## 反証条件・未確認点

- 動いているサーバーが公開ソースと違い、対応している場合。
- 部屋の持ち主と今の先頭がいつも同じ人か（F0919 の未確認点と同じ）。
