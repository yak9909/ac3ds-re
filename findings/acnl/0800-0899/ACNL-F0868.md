---
id: ACNL-F0868
aliases: []
title: "途中で今のプレイヤーを替えた時、ロッカーは追随し、ゴキブリは部屋の持ち主で決まり、日替わりの一部は新しい人に走らない"
summary: 'ロッカーの画面は今のプレイヤーのポインタを毎回読むので、切り替えに追随する。ゴキブリの数は、今いる部屋の持ち主の家の記録から読むので、今のプレイヤーに依存しない。日替わりの処理のうち、留守の寝ぐせ・贈り物の手紙などは「その時の今のプレイヤー」だけに行うため、途中で替えた人には走らない。'
date: 2026-12-24
category: actor
build: acnl_jpn_v15
confidence: MEDIUM
tool: export
addresses: [0x0071A0B8, 0x00297B28, 0x002512A0, 0x001DECE8, 0x001187E4]
tags: [player, save-data]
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

確度 MEDIUM（静的解析だけ）。

| 物 | 読む元 | 途中で替えた時 |
|---|---|---|
| ロッカーの中身 | `[0xAA914C]` + 0x92F0 を、読む時も書く時も毎回引く | 新しい人の物になる |
| 部屋のゴキブリ | 今いる部屋 → その部屋の持ち主 → 庭のセーブの家の記録 | 変わらない（元から人でなく家の物） |
| 日替わりの「今のプレイヤーだけ」の処理 | `Save_GetCurrentPlayer() == この人` の時だけ | 新しい人には走らない |

日替わりで抜ける物（`Player_OnDayChange 0x1187E4` の中の 2 か所の判定）:
- 留守の日数 +36660 を寝ぐせに反映し（`Player_ApplyAbsenceBedHead`）、0 に戻す。`0x30CDA0(+35524, 日数)` も同じ判定の中。
- `0x106E84`・`0x2822C4`（贈り物の手紙など）。

残りの日替わり（銀行の利息、住民からの手紙、旗の片付け）は、判定の外にあり、住人なら誰にでも行う。

## 根拠

- `ChangeStockItem_GetItem 0x71A0B8`: `dword_AA914C + 4 * 9404`（9404 は 4 バイトのアイテム単位の添え字で、0x92F0 バイト）。`ChangeStockItem_SetItem 0x297B28` は `Save_GetCurrentPlayer()` から同じ所へ書く。
- `0x2512A0`（BsCockroachMgr の準備）: `Room_GetCurrentId` → `0x6F8954` → `0x6F9A44` で家の番号を求め、`Save_GetTownBase() + 383104` の家の一覧から `0x1DECE8(記録, 部屋)` で数を得る。
- `0x1187E4`: 上の 2 か所だけが `Save_GetCurrentPlayer(...) == a1` で囲まれている。

## 反証条件・未確認点

- 今のプレイヤーに関わる値の全数の洗い出しではない。セーブの外に写しを持つ物は、ほかにもありうる。
- 実機では確かめていない。
- 切り替えた後に、抜けた処理を呼び直してよいかは調べていない。
