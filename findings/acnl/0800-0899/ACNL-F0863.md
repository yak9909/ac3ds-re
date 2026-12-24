---
id: ACNL-F0863
aliases: []
title: "メニューの 3D より手前に 2D を出すには、Render_DrawScene1 の後で自前の Layout の一覧を再生する（実機で確認）"
summary: '上画面は「世界の 3D → 2D → メニューの 3D」の順に描かれ、メニューの 3D は優先度 0xFF の Layout よりも手前に出る。0x4EA01C の本来の処理の後に、LayoutMgr とは別の一覧を記録・再生すると、その 2D がいちばん手前に出る。F0599 で未確認だった順を実機で確かめた。'
date: 2026-12-24
category: ui
build: acnl_jpn_v15
confidence: HIGH
tool: export
addresses: [0x004EA01C, 0x00566DF8, 0x005692DC, 0x00566E30, 0x00566EA0, 0x001B71C4]
tags: [layout, menu]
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

確度 HIGH（ACNL-F0599 の静的な結論が、実機の見え方と、割り込みの結果の両方で確かめられた）。

- 上画面の順は、世界（`Render_DrawScene0`）→ 2D（`0x566DF8`）→ メニューの 3D（`Render_DrawScene1 0x4EA01C`）。カタログや持ち物の 3D が出ている間は、`LayoutMgr` に載せた 2D は優先度に関係なく 3D の奥になる。
- 手前に出す手順: `0x4EA01C` に割り込み、本来の処理の後に
  1. 自前の `LayoutList`（`LayoutMgr` の +4 と同じ形）を `0x566EA0(一覧)` で記録し、
  2. `0x5692DC(LayoutMgr, 400, 240)` で描く範囲を合わせ、
  3. `0x566E30(一覧, display)` で再生する。`display` は `0x4EA01C` の引数のまま（目ごとに呼ばれる）。
- `0x4EA01C` は、メニューの 3D が無い時も毎回呼ばれるので（中で `byte_94CA2C` を見て帰る）、3D の有無で割り込み先を変えなくてよい。

## 根拠

- `0x4EA01C`: `byte_94CA2C == 1` かつ `sub_5CD770() == 0` の時だけ `Render_DrawSceneIndexed(引数, 1)`。
- `0x566DF8`: 上画面の一覧 mgr +4 を記録し、400×240 にして、display 0x400 で再生する。上の手順はこれと同じ 3 つを、別の一覧に対して行う。
- 実機（2026-12-24、利用者）: 割り込む前は、カタログの 3D が自前のメニューより手前に出た。割り込んだ後はメニューが手前に出て、村・カタログのどちらでも表示が続いた。

## 反証条件・未確認点

- 画面を切り替える暗転（フェード）より手前に出るか。
- 立体視を入れた時の、左右の目での位置の差。
