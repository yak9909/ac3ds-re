---
id: ACNL-F0818
aliases: []
title: "持ち物の画面の手紙の窓 LetterDragItemWindow と、BsMenuItem・ドラッグの部品の欄"
summary: "持ち物の画面の手紙の窓は LetterDragItemWindow で、BsMenuItem の +41768 が指す。+9288 は「開いている」旗（1=開）。"
date: 2026-12-16
category: ui
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x31EA74, 0x19F86C, 0x31F2B8]
tags: ["menu", "inventory", "layout", "touch", "button"]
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

BsMenuItem の欄:

| 欄 | 意味 |
|---|---|
| +7908 | 背景の Layout（item_drag_window +7872 の +36） |
| +41392 | ドラッグの制御 |
| +41768 | LetterDragItemWindow へのポインタ |
| +41780 | 組み立ての段（5=完了） |

LetterDragItemWindow（9292 B）の欄:

| 欄 | 意味 |
|---|---|
| +600 | Layout |
| +632 | 根のペイン |
| +932 | 背景の Layout へのポインタ（BsMenuItem の +7908） |
| +976 | 付ける先の親のペイン |
| +980 | 枠 692 B × 10 |
| +7900 | 枠のグループ |
| +8544・+8584・+8624 | 開く・閉じる・種類のアニメ |
| +8664 | 手紙のボタンの node（+12 当たりのペイン、+217 有効） |
| +8968 | ボタンのグループ |
| +9288 u8 | 開いている（1=開、0=閉） |

ドラッグの制御（`AcnlDragControlPrefixF010`）: +180 掴んだ node、+248 掴んだ後か、+260 落とし先の node。
group（`AcnlDragIconGroupF012`）: +4 node の列、+12 一覧のつなぎ、+316 有効、+317 掴み始めを許す、+318 クリック、+319 受け取り。
node: +12 当たりのペイン、+217 有効。**+221 の意味は LOW**（掴む処理が読んで分岐する事だけを確認。名前は付けない）。

## 根拠

- BsMenuItem_LoadStep 0x19F86C が +41780 を進め、0x19F950 で Ctor 0x31EA74、0x19FAE8 で AttachToPane 0x31F2B8 を呼ぶ。
- 0x19F86C が Heap_Alloc に 0x244C（9292 B）を渡し、確保した所を Ctor に渡す。+932 も 0x19F86C が書く。
- Ctor が名前 `item_scrn_ltr`・`P_ltr` を使う。`B_btn` は 0x31E8D0（LetterDragItemWindow_SetupOpenButton）が使う。
- +9288 に 1 を書くのは、in のアニメを始める 0x31E438 と、すぐに開いた状態にする 0x31E9DC。
- +9288 に 0 を書くのは、out のアニメを始めて受け取りを 0 にする 0x31E500（閉じ始め）と Ctor。閉じ終わりの処理 0x31E4AC は +9288 を書かない。0x19CB74 などが読む。
- node の +217 と +221 の初期値は ctor 0x2B72A0 で 1 と 0。当たりのペインは 0x2B6EC0 が書く。

## 反証条件・未確認点

- 実機では確かめていない。手紙の欄を開いた状態で +9288 が 0 なら誤り。
