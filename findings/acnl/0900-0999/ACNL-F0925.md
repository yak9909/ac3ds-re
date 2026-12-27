---
id: ACNL-F0925
aliases: []
title: "通信のライブラリに、サーバーから 1 人あてに届く「つなぐ合図」の受け口がある（NATTraversal の 1〜3 番）"
summary: '0x3C9E74 が NATTraversal の頼みを番号で分け、2 番（InitiateProbe）は接続先の文字列 1 つを受けて 0x3BFEC0 へ渡す。サーバーは、送る側が指定した接続の番号の 1 人にだけこれを送る。'
date: 2026-12-27
category: network
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses:
- 0x003C9E74
- 0x003BFEC0
- 0x003B00A0
- 0x003B936C
tags: []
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

確度 MEDIUM（型の名前・番号・引数の読み方が、公開されている NEX の決まりと合う）。ゲームの側で 1 人あての文を運べるかは調べていない。

- `NATTraversalRelayProtocolImpl` は `0x3B00A0` で作られ、送り手の `NATTraversalProtocolClient`（`0x3B936C`、プロトコル番号 3）を +68 に持つ。
- サーバーから届いた頼みは `0x3C9E74` が番号で分ける。1 番（RequestProbeInitiation）と 3 番（RequestProbeInitiationExt）は接続先の一覧、2 番（InitiateProbe）は接続先 1 つを読む。
- 2 番は、関数表の +96 の `0x3BFEC0` へ渡り、係（+64）があれば、その +16 の物の +32 の関数を呼ぶ。
- 使い道は、本体どうしが直接つながる準備。頼む側が接続先の一覧と自分の接続先を渡し、サーバーは一覧の相手へ 2 番を送る。

## 根拠

- 関数表 `nn_nex_NATTraversalRelayProtocolImpl`（0x8F8594）の 20 番目が `0x3C9E74`、24 番目が `0x3BFEC0`。
- `0x3C9E74` は番号 2 で `0x3834BC`（接続先を読む）の後に +96 を呼び、返事の番号に 0x8002 を入れる。
- 有志のサーバー（Pretendo）の公開コードは、3 番を受けると、一覧の文字の中の RVCID（接続の番号）で 1 人ずつ探し、渡された文字をそのまま 2 番で送る（2026-12-27 に読んだ）。

## 反証条件・未確認点

- 3 番を送る関数と、いつ送るか。
- フレンドの接続の番号を、部屋に入らずに知る方法。
- 接続先でない文字を渡した時の、`0x3834BC` と `0x3BFEC0` の先の動き。
