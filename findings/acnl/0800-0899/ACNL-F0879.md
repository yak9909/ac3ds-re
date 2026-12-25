---
id: ACNL-F0879
aliases: []
title: "複数アイテム選択の画面 BsMenuItemSelect の欄と段と、選択の状態を持つ大域"
summary: "複数選択の画面は普段の持ち物欄ではなく BsMenuItemSelect（画面555）。複数かどうかは大域 0x949D36、選んだ枠は画面+90、決定後は 0x949D44 の16ビットのマスク。個数の上限は画面に無い。"
date: 2026-12-25
category: ui
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x2B12F8, 0x2B0970, 0x2B0B88, 0x2B0D74, 0x2B0DCC, 0x2B0488, 0x949D42, 0x949D44, 0x949D35, 0x949D36, 0x949D94]
tags: [menu, inventory]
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
- 複数選択の画面は `BsMenuItemSelect`（画面 555、41464 バイト、vtable 0x8EB91C、ctor 0x2B12F8）。普段の持ち物欄 `BsMenuItem`（画面 544）とは別のクラス。
- 複数かどうかを決めるのは menuId ではなく `0x949D36`（u8、1＝複数）。ctor が画面 +41448 へ写す。

| 大域 | 型 | 意味 |
|---|---|---|
| 0x949D42 | u16 | 選べない枠のマスク。LoadStep が画面 +88 へ取り込み 0 に戻す |
| 0x949D44 | u16 | 複数選択の結果のマスク（bit n＝枠 n） |
| 0x949D35 | u8 | 単数選択の結果の枠（0xFF＝無し） |
| 0x949D36 | u8 | 複数選択の旗 |
| 0x949D94 | 関数 | 決定時の検査。引数は選んだ個数、戻り値 584＝可、他はエラー文の番号。Dispose で 0 に戻る |
| 0x986514 | 4 バイト×16 | 決定時に写した ItemID |
| g_MenuInputResult | - | 開いた時 2、決定 1、取消と強制終了 0 |

| 画面の欄 | 型 | 意味 |
|---|---|---|
| +36 | u8 | menuId |
| +76 | s32 | 単数選択の枠（-1＝無し） |
| +88 | u16 | 選べない枠のマスク |
| +90 | u16 | 複数選択で今選んでいる枠のマスク |
| +92 | s32 | 決定時の検査の結果 |
| +41448 | u8 | 複数選択か |

- 画面に個数の上限は無い。制限は +88 と 0x949D94 の検査だけ。
- 画面自体が持ち物を変えるのは menuId 43（包む）だけ。

## 根拠
- LoadStep 0x2B0970: +88←0x949D42、0x949D42←0、+90←0、結果←2、各枠に `ItemDragWindow_SetSlotDisabled`。
- 段の表 0x84A878（20 バイト×9）: 0 In、1 Out、2 Btn In、3 Btn Out、4 Wait、5 error in、6 error wait、7 wrapping、8 待機。
- Wait 0x2B0488: +41448 が 1 なら押した枠の bit を +90 で反転、0 なら +76 を置き換える。
  - 決定: 0x949D94 があれば呼び、584 以外なら error in へ。通れば 0x949D44←+90、`sub_6D1C98` で ItemID を写し、結果←1、Btn Out へ。
  - 取消: 結果←0、Btn Out へ。0x949D44 は開いた時の 0 のまま。
  - `vc_MENU_FLAGS & 0x20` でも Btn Out へ進む。
- Update 0x2B0B88: 0x20 が立つと Btn Out へ移し、結果←0。
- Btn Out → Out → 待機と進み、Out（0x2B03F0）が `vc_UPDATE_MENU` で画面を閉じる。
- 0x2B0DCC は menuId で見出しと下のボタンの文字を決めるだけ。
- 読み出す側: 0x6D2674（個数）、0x75A1A4（k 番目の枠番号）、0x75A2EC（複数の旗）。

## 反証条件・未確認点
- 実機では確かめていない。
- 開いている途中に +41448 を書き換えた時の表示は未確認（Wait は毎フレーム読む）。
