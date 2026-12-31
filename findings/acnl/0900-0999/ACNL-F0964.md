---
id: ACNL-F0964
aliases: []
title: "通信相手の IP アドレスは、相手 1 人ごとの Station（0x78 間隔）に入る"
summary: "インターネット通信の相手は、nn::pia::transport::Station を 0x78 バイト間隔で人数分並べて持つ。IP は各要素の +0x10。届いた接続の応答は、この IP とポートで相手を探すので、0 に変えると応答が捨てられ、接続は時間切れになる。"
date: 2026-12-31
category: network
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses:
- 0x0044E49C
- 0x0045E4C4
- 0x0044E908
- 0x0044E660
- 0x00429F74
- 0x003FF1DC
- 0x0044E434
- 0x007301BC
- 0x00450D3C
- 0x004522E4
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

確度 MEDIUM（確保の大きさ・要素の作り・利用者が見た番地の間隔が一致。応答が捨てられる所は静的のみ）。

- 利用者が IP の置き場として挙げた 4 つの番地 `0x082C5BE4`・`0x082C5C5C`・`0x082C5CD4`・`0x082C5D4C` は、どれも 0x78 間隔。StationManager（`off_96EA84`）が確保した Station の並びと合う。
- 要素は、一覧用の 8 バイト ＋ Station。Station の +4 が StationAddress で、その +4 に IP、+8 にポート。要素の先頭からは IP が +0x10。
- この IP は接続先の控えであり、行き先の島を選ぶ値ではない。島（セッション）が決まった後に書かれる。

## 根拠

- `0x44E49C` は `120 * 人数` バイトを確保し、120 バイトごとに一覧へつなぎ、`0x45E4C4` で Station の関数表を入れる。
- `0x45E4C4` は Station +4 に `0x425BD0`（StationAddress）を作る。`0x425B00` は StationAddress の +4（4 バイト）・+8・+12（2 バイト）を 0 にする。
- 参加の時は、`0x4470D4` が `0x44E908` で自分の Station を取り、`0x429F74`（文字列 JoinMeshJob::WaitUntilConnectToHost）が `0x44E660` でホストの Station を取って +4 に宛先を写す。`0x3FF1DC` は、NAT 越えの後に決まった宛先をもう一度 +4 へ写す。
- 接続の応答の受信 `0x450D3C` は、`0x44E434` で送り主の宛先と Station +4 を比べて相手を探す（比べるのは `0x7301BC`）。宛先で探す通常の応答では、見つからなければ何もせずに返る（第 3 引数が立つ時だけ、Station の番号でも探す）。見つかった時だけ、状態 +32 を 5（接続済み）にする。
- `0x4522E4`（WaitRequestAck）は、期限までに状態が 5 にならなければ `0xD941482D` で失敗にする。期限のもとの値は `0x45130C` の 15000。

## 反証条件・未確認点

- 追ったのは、ホストへつなぐ途中で IP を 0 にした場合だけ。ホストにつながった後や、ほかの参加者の IP を 0 にした時の失敗の番号は追っていない。番号によっては、同じ部屋へ入り直す道がある（F0965）。
- 並びの番地はヒープなので、実機のメモリで、要素の先頭 +8 に関数表 `0x8FB328` があるかは見ていない。
- 空きの取り方（後ろから取る）から、つなぎ始めの 1 つ目は自分、2 つ目がホストと読める。一度外れた要素は次に先に使われるので、順番は固定ではない。実機では未確認。
