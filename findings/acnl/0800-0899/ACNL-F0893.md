---
id: ACNL-F0893
aliases: []
title: "持ち物欄の入力が選択窓に合流する所と、決定状態の後始末・掴みの旗"
summary: "普段の持ち物欄では、タッチも A も入力待ち 0x19CB74 の 0x19D154 に合流し、this+204 の枠の選択窓を作る。決定状態は段の入口 0x19D200 が片づける（control+212 の bit0 か bit1 が立つ時だけ効く）。掴めるかは DragIconControl+268 で決まり、選択画面だけが 0 にする。"
date: 2026-12-25
category: ui
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x19CB74, 0x19D154, 0x199E50, 0x19D200, 0x26EFA0, 0x29BAB4, 0x2F72C4, 0x2F6C28, 0x2F6694, 0x2F7744, 0x19FC58, 0x26FC18, 0x29BBB0, 0x29A22C, 0x29BC78, 0x29AAB0, 0x2B0970, 0x19F86C, 0x19AB74, 0x199F9C, 0x199F44, 0x26DB1C, 0x84A4AC]
tags: [menu, inventory, touch, button]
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
this は `BsMenuItem`、control は `DragIconControl`（this+41392）。

### 枠を決めてから選択窓を開くまで
- 入力待ちの段 0x19CB74 は、決まった枠を this+204 に入れ、**0x19D154** で `0x199E50(this)`（選択窓を作る）を呼び、次の段（段の表の行 6、更新 0x19ED80）へ移る。タッチ、A、決定アニメの途中の先回りの 3 つが、この 1 か所に合流する。0x199E50 の呼び出し元はここだけ。
- this+204 は 0〜15 が持ち物の枠。16・17・手紙の番号でも同じ所に来る。0〜15 かは `sub_717F10(win, 番号)`、手紙かは `sub_7233D8(this[41768], 番号)` が見分ける。
- 掴んで離した時は合流しない。this+204 と +208 に元と先を入れ、枠同士 0x19A3CC、手紙同士 0x19B674、落とし先 16〜18 の処理へ分かれる。

### 決定状態の後始末
- 入力待ちの段は、段の表 0x84A4AC の行 5（0x84A510、入口 0x19D200、更新 0x19CB74）。入口は `0x26EFA0(win)` を呼び、this+204 と +212 を -1 に戻す。
- 0x26EFA0 は、control が待ちの段でなければ `DragIconControl_FinishDecided`（掴んで離した決定なら `FinishDrag`）を呼ぶ。タッチの時、その先の `ClearDecided` 0x2F72C4 は **control+212 の bit0 か bit1 が立っている時だけ**待ちに戻す。手カーソルの時は無条件で戻る。
  - bit1: `ButtonActionControl_Decide` 0x2F6C28 が立て、次のフレームの決定アニメの段 0x2F6694 が消す。
  - bit0: 決定アニメが終わると立つ。
- `BsMenuItem_Update` 0x19FC58 の順番は、窓と control（0x26FC18）が先、段の更新が最後。そのため決定したのと同じフレームに 0x19CB74 が動き、bit1 が立っている間に合流点へ来る。
- 例外は、名前の窓の旗 this+7828 が 0 でない時。決定アニメの途中の先回りはこのフレームでは戻り、後のフレームでは bit0 も bit1 も立っていない間がある。

### 掴みの旗
- `0x29A22C`（control のタッチ処理）は、control+268 と、枠の群（group）+317 の両方が 0 でない時だけ掴みを始める。決定（クリック）は control+269 と group+318 で決まる。
- ctor 0x29BC78 が control+268・+269 を 1 にする。準備 0x29AAB0 は触らない。
- 選択画面の LoadStep 0x2B0970 は control+268（this+33884）を 0 にする。ゲーム自身が「決定だけできて掴めない欄」を作る方法。
- 普段の持ち物欄（this+41660）は 1 のまま。LoadStep 0x19F86C は書かない。他の書き手は見つけていない。

### 欄を離れる時と、枠の中身が変わる時
- 欄を離れる時は必ず段の表の行 3（入口 0x19AB74、更新 0x19AAC0）を通る。X・B で閉じる、別のタブへ移る（どちらも `vc_MENU_FLAGS` の 0x20）、包装紙（0x19D3FC）、手紙を書く（0x19EBB0・0x19F45C）で共通。次に開く時は BuildStep が枠を作り直す。
- 登場は行 1（入口 0x199F9C、更新 0x199F44）。登場が終わると 0x10 が立ち、入力待ちへ移る。
- 欄を開いたまま枠の中身が変わる時は `0x26DB1C(win, 枠)`（枠の読み直し）が呼ばれる。持ち物欄の中の呼び出し元は次の 25 関数。
  - 0x199550、0x199618、0x1997EC、0x199AFC（食べる）、0x199FBC、0x19A3CC（枠の入れ替え）、0x19AA48、0x19AE60、0x19AF8C、0x19B30C、0x19C424・0x19C4C8（地面に置く）、0x19C57C（壁紙）、0x19C714、0x19C7B4、0x19C8A0（逃がす）、0x19D2BC、0x19D35C、0x19DF78（床）、0x19E47C、0x19E580、0x19E754、0x19ECF0、0x19F6F4、0x1A003C（室内に飾る）

## 根拠
- 0x19D154〜0x19D170 の逆アセンブル。`MOV R0,R4` → `BL 0x199E50` → 段の対 → `BL BsMenuItem_ChangeState` → 復帰。0x19CB74 の中の分岐がここに集まる。
- 段の表 0x84A4AC の全行と、各段の擬似コード。
- 0x2F6C28（bit1 を立てる）、0x2F6694（毎フレームの最後に bit1 を消し、終わりで bit0 を立てる）、0x2F72C4（bit0・bit1 を見る）は F0471・F0766 の読みと合う。0x2F7744 は今の段を 1 回だけ呼ぶので、決定と決定アニメの段は同じフレームに続けて動かない。
- 掴みの旗は、読む側（0x29A640 と 0x29A654）、1 を書く側（0x29BCB0・0x29BCB4）、0 を書く側（0x2B09F8）の 3 か所を逆アセンブルで確かめた。
- 0x26DB1C の呼び出し元は、書き出しの全関数の本文の検索。

## 反証条件・未確認点
- 全体が静的な読みで、実機では確かめていない。
- 決定と同じフレームに合流点へ来る、という順番は、control+212 と this+204 をフレームごとに読めば確かめられる。
- 名前の窓の旗 this+7828 が、普通のタッチで決めた時に 0 でない事があるかは未確認。
- 0x26DB1C の呼び出し元のうち、名前を添えていない物が何の操作かは調べていない。
