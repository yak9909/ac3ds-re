---
id: ACNL-F0966
aliases: []
title: "自分で作った島も、着くまでに自動の募集から見つかる状態になる"
summary: "命令 7 で作った島は、作った直後は属性 2 が 2 だが、受付は開いており、状態 0x17 の命令 11 で属性 2 を 1 に変える。Pretendo の公開ソースは属性 2 を検索で見ない。誰も来ない島を作る仕組みは、ゲームにもサーバーのソースにも見つからない。"
date: 2026-12-31
category: network
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses:
- 0x00513328
- 0x0050FC8C
- 0x00513C28
- 0x0050C524
- 0x00516C38
- 0x00622440
- 0x0045E420
- 0x0045D7D8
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

確度 MEDIUM（ゲームの命令の流れと、サーバーの公開ソースを別々に確認。実機とサーバーの実際の動きは未確認）。

- 命令 7 で作った島（F0965）も、作った所で受付を開け、着く前に自動の募集の対象へ変わる。命令 6 が作る島は、初めから対象。
- 相手を受け入れる側も、つなぎに来た相手の IP を Station（F0964）に入れて、そこへ返事を送る。番地を 0 に書き続けている間は、来た人への返事が届かず、参加は成立しない。

## 根拠

- `0x515EB0` の命令 7 は、`0x513328` の成功の後に `0x50FC8C`（受付を開ける）を呼ぶ。
- 状態 0x17 は `0x50C524` で命令 11 を頼む。`0x516C38` の命令 11 は `0x513C28` で属性 2 を 1 にする。命令の成功と、先頭の番号の写しは、同じ `0x1364A0` で公開されるので、この頼みが飛ばされる隙間は見つからない。
- 受付を閉める理由の印は NetGameMgr +0x7886 で、0 なら開いている（`0x622440`）。
- 受け入れ: `0x450540` → `0x45E420` が Station +4 へ相手の宛先を写し、`0x45D7D8`（WaitResponseAck の手前）が Station +4 あてに返事を送る。
- サーバー（Pretendo の公開ソース。animal-crossing-new-leaf 6174d2c、nex-protocols-common-go dd749d3。2026-12-31 に読んだ）: 検索の前に属性 2 の条件を空にする。残る条件は、受付が開いている・空きがある・種類などの一致。直前に抜けた部屋を外す条件は無い。GetIntegerSettings が返す値は 0→1、1→2、2→0、3→4 で、F0965 の上限は 2、`0x94D688` は 0 になる。

## 反証条件・未確認点

- 動いているサーバーが、公開ソースと同じ版か。
- 番地への書き込みを止めた状態で、別の本体から見つかって入れるか。
