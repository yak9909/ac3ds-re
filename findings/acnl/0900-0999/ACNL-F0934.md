---
id: ACNL-F0934
aliases: []
title: "オンライン島の参加中セッション番号と住人の識別情報"
summary: "島通信中に通信システムと管理側のセッション番号が一致し、各住人は保存先の村番号と住人番号で区別できた。"
date: 2026-12-29
category: network
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses: [0x002FEB60, 0x0096EA7C, 0x00A1C0B8, 0x00AA7990]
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

セッション番号は通信中の部屋を表す。住人の照合には個別の保存先にある村番号と住人番号の組を使える。この組は本体やアカウントの識別子とは区別する。

## 根拠

- ACNL-F0930、ACNL-F0931 の実機停止時の観測を補足。0xA1C0B8 が指す構造の +0x1C から通信システムを取得。+0x2D0 は7、+0x77 は1。+0x0C の領域内 +0x1C にある32ビットの番号が、0x96EA7C が指す管理構造の +0xC4+4*i と一致した。i は管理構造 +0xB5 のバイトで観測値は0。+0xB8+4*i が指すオブジェクトの関数表は 0x8F9530。
- 通信枠から 0x2FEB60 が返す保存先の +0x55A6 が住人番号、+0x55BC が村番号。いずれも16ビット。先着側と途中参加側で 0xAA7990 の対応表はともに 7, 4, 8, 8。本人と相手は別の保存先で、登録・成立マスクはいずれも3だった。参加時の交換順は ACNL-F0933 参照。

## 反証条件・未確認点

この観測は交換後の二人の状態に限る。検索一覧の段階で同じ情報がそろう根拠にはならない。村番号と住人番号の組が全世界で一意である保証は未確認。
