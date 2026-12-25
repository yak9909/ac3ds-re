---
id: ACNL-F0892
aliases: []
title: "持ち物の枠の選択の印（im_slctCircle）と、普段の欄・複数選択の欄で違う枠のクラス"
summary: "ItemDragWindow は枠を 2 種類（普段用 876 バイト、複数選択用 916 バイト）とも作り、BuildStep の第 3 引数（win+33841）で使う方を選ぶ。丸の印 im_slctCircle_00 はどちらの枠の Layout にもある（slot+668、初めは非表示）。点け消しする関数 0x327974 は複数選択用だけが持つ。"
date: 2026-12-25
category: ui
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x270110, 0x26F098, 0x26FF88, 0x2B9900, 0x3279B0, 0x2B94E4, 0x327854, 0x327974, 0x32781C, 0x327838, 0x327928, 0x1FFD10, 0x1FFDDC, 0x1FFA80, 0x1FFB1C, 0x1FFB2C, 0x26DB1C, 0x2B8EAC, 0x2B8E18, 0x2B0488, 0x568030, 0x8EBCD8, 0x8EF5BC]
tags: [menu, inventory, layout]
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
- 普段の持ち物欄 `BsMenuItem`（+7872）と選択画面 `BsMenuItemSelect`（+96）は、同じ部品 `ItemDragWindow` を持つ。ctor 0x270110 はどの画面でも枠を 2 種類とも 16 個ずつ作る。
- どちらを使うかは `ItemDragWindow_BuildStep(win, 種類, 複数か)`（0x26F098）の第 3 引数で決まり、win+33841 に入る。`BsMenuItem` は 0、`BsMenuItemSelect` は this+41448（複数選択か）を渡す。

| | 普段用 `ItemDragIconNode` | 複数選択用 `ItemMultiDragIconNode`（派生） |
|---|---|---|
| 大きさ・場所 | 876 バイト、win+2192+876×枠 | 916 バイト、win+17424+916×枠 |
| vtable | 0x8EBCD8 | 0x8EF5BC |
| 準備 | 0x2B94E4 | 0x327854（0x2B94E4 の後、丸のアニメを読む） |
| vt+72(slot, 入れる) | 0x1FFDDC カーソルの枠を隠す・動かす | **0x327974 丸の印を点け消しする** |
| vt+76(slot, 印) | 0x1FFD10 カーソルの枠 | 同じ |
| vt+100 / +104 | 0x1FFA80 / 0x1FFB1C（カーソルと効果音） | 0x32781C 印を付ける / 0x327838 印を外す |

- 枠の実体は `0x26FF88(win, 枠)` が返す（複数かを見て選ぶ）。
- 丸の印は Pane `im_slctCircle_00`（64×64）。枠のレイアウト `item_icon.bclyt` にあり、**両方の枠の Layout（slot+308）に入っている**。Pane の番地は slot+668。資源では「非表示・alpha 255」。
- 複数選択用だけが `item_icon_in_Select.bclan`（150 コマ・繰り返し。対象は丸だけで、表示と Z 回転 0→-360 度）を slot+876 に読み、丸の alpha を 0 にして始める。印の点け消し 0x327974 は alpha（Pane+180）を 0xFF か 0 にし、slot+872 に印の有無を入れる。
- 普段用の枠はこのアニメを読まないので、丸は非表示のまま。普段用の枠に vt+72・+76・+100 を呼んでも、丸は変わらない（カーソルの枠と効果音だけ）。
- 選択画面の入力待ち 0x2B0488 は、複数の時は this+90 の bit を反転し、vt+76(slot, 印)、アニメの完了時に vt+72(slot, 印) を呼ぶ。単数の時は `0x26E7E4(win, 枠, 入れる)`。
- 手紙の枠は別のレイアウト `ltr_icon.bclyt` で、丸の部品が無い。

### 普段用の枠で丸に触る処理
- 準備 0x2B94E4 は slot+668 に番地を入れるだけ。毎フレームの更新 0x2B9620、描画 0x1FFB2C、枠の中身の読み直し 0x26DB1C → 0x2B8EAC は、丸の表示・alpha に触れない。
- Pane の表示は Pane+183 の bit0。0x2B8E18 と 0x2B8EAC が、枠のルート Pane をこの bit で隠す・出す。変えた直後に 0x568030(slot+308) を呼んで Layout を計算し直す。
- 空の枠はルート Pane が隠れる。丸はその子なので、一緒に見えなくなる。
- 掴んで動かす時は Layout 全体の位置が動く。

## 根拠
- ctor 0x270110 の 2 つの配列の初期化（要素の大きさ 876 と 916、個数 16）と、0x26F098・0x26FF88 が win+33841 で配列を選ぶ所。
- 2 つの vtable の比べ。違う欄は +0・+4・+16・+72・+84・+100・+104・+116 だけ。+108・+112 などは共通。
- `item_icon.arc`（本体・更新データとも同じ内容）のレイアウトとアニメを直接読んだ。丸の flag が 0、アニメの対象が丸だけ、という内容が、0x2B94E4・0x327854・0x327974 の読みと合う。
- Pane+183 bit0 が表示であることは、枠のルート Pane（0x2B8E18・0x2B8EAC）と、下画面の背景の重ね（0x6941AC・0x6942C0）で同じ使い方。

## 反証条件・未確認点
- 普段用の枠で丸の bit0 を立てて 0x568030 で計算し直すと、回転しない丸が見えるはずだが、実機では確かめていない。見えなければ、丸の材質や親の alpha など別の条件がある。
- 丸の描画の重なり順（品のアイコン・個数の文字との前後）は、複数選択用と同じ Layout なので同じと見られるが、未確認。
- slot+204 に入る 16778244／16778243 は効果音の番号と見られるが、未確認。
