---
id: ACNL-F0810
aliases: []
title: "P5 マップエディターが呼ぶ番地の名前と型（ItemSelectWindow の状態表、ItemSelectNameWindow の組み立て、fgobj の描画の変数、音のマネージャ）"
summary: "gohan P5（マップエディター）が symbols の名前で呼べるよう、名前の無かった関数・表・変数に一次証拠で名前を付けた。0x31DECC の vc_FACE_EXPRESSION は ItemSelectNameWindow_Build へ直した。"
date: 2026-12-11
category: ui
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses:
- 3268300
- 3269508
- 8488232
- 8861432
- 2858844
- 2858848
- 2858908
- 2861012
- 2859676
- 3140092
- 3148420
- 5175448
- 5777360
- 9728128
- 7455544
- 4806596
- 3400868
- 8697084
- 9739452
- 9736080
- 9735775
- 9735828
- 9735832
- 9735836
- 7781892
- 3225172
tags:
- menu
- layout
- button
- model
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

静的解析だけで確かめた（実機での確認はしていない）。名前は IDB の作業用コピーに付けた。

### ItemSelectWindow（持ち物欄の選択の窓）の状態機械
- **0x8736F8 `kItemSelectWindowStateTable`**: 状態表。4 項目 × 20 B。各項目は {名前, enter の ptr, enter の adj, calc の ptr, calc の adj}。
  - [0] 「待機」: enter は 0x2B9F60 `ItemSelectWindow_Idle_Enter`、calc は 0x2B9F5C `ItemSelectWindow_Idle_Calc`（どちらも空の関数）
  - [1] "Select In": enter は 0x2BA070 SelectIn_Enter、calc は 0x2B9F9C `ItemSelectWindow_SelectIn_Calc`
  - [2] "Select Out": enter は 0x2BA564、calc は 0x2BA2A0
  - [3] 「選択待ち」: enter は 0x2BA7D4 `ItemSelectWindow_SelectWait_Enter`、calc は 0x2BA608 SelectWait_Calc
- **0x818528 `ItemSelectWindow_ChangeState(self, calc_ptr, calc_adj)`**: 状態を切り替える。
  - 形は BsMenuTab_ChangeState 0x81B41C と同じ。PMF の規則（adj の bit0 が仮想、this += adj>>1）で enter を呼ぶ。
  - 呼び出し元は ItemSelectWindow の関数だけ。
- **0x2BA29C `ItemSelectWindow_Decided_Calc`**: 空の calc。状態表には無い。
  - SelectWait_Calc は、決定のときに ChangeState(self, 0x2BA29C, 0) を呼ぶ（2 か所。PMF の定数 0x8736A8）。
  - sub_71C51C も、これを参照して決定済みを判定する。
- `ItemSelectWindow_IsIdle` 0x71C610 は、+12 == 0x2B9F5C かつ +16 == 0 かどうかを見る。0x2B9F5C を待機の calc とした根拠。

### ItemSelectNameWindow（持ち物欄の名前の吹き出し）
- **0x31DECC `ItemSelectNameWindow_Build(self, holder)`**: 組み立ての関数。
  - itm_slct_win.bclyt を +624 に組む。in と out の bclan を +972 と +1012 に読む。
  - 状態表は +28 = 0x87375C、+32 = 3。+4 に "ItemSelectNameWindow" を置く。
  - 旧名 `vc_FACE_EXPRESSION`（Vapecord から来た名前）は誤り。ACNL-F0483 も同じことを述べている。
  - gohan の spec と src は、旧名も番地も使っていない（2026-12-11 に Grep して確認）。
- **0x31E384 `ItemSelectNameWindow_Dtor`**: delete しない方の dtor。
  - vtbl 0x8EEB2C を置き、次の順に呼ぶ: sub_5E251C(+0x41C)、UiAnim_Dtor ×2、Layout_Dtor(+624)、ArcResAccReader_Dtor(+36)。

### 部品・文字
- **0x33E4A4 `ButtonActionControlChoice_Ctor`**: ButtonActionControl_Ctor のあとで vtbl ButtonActionControlChoice（0x8F0F64）を置き、[228] と [229] を 0 にする。
  - 呼び出し元: ItemSelectWindow_Ctor・sub_20A194・sub_2EE98C。
- **0x71C338 `ButtonActionNode_PlayDecideSound`**: ButtonActionNode の vt+56。
  - +218 が真のときに働く。+212 が -1 でなければ sub_582E28(+212) を呼ぶ（word_948438 に置く）。
  - そのあと Game_PlaySound(+204) を呼ぶ。
- **0x2FE9FC `ItemName_MakeWordFix(buf, item, a3)`**: buf の上に script::WordFix<33> を組む。ItemName_ResolvePhrase(buf, item, a3) を呼び、buf を返す。呼び出し元は 44。

### 音
- **0x947080 `g_SoundMgr`**: Game_PlaySound 0x58C7D4 は sub_6B40B8(g_SoundMgr, id, word_948438) で鳴らす。
- **0x5827D0 `Game_PlaySoundChecked(id)`**: sub_6B1530(g_SoundMgr, id) を呼ぶ。
  - sub_6B1530 は、+0xC5C != 0・+0xC5D == 0・+0xCB8 == 2・+0xCCC != 0 の条件で鳴らすかどうかを決める。0x10003D4 と 0x10003DB は特別に扱う。
  - 呼び出し元は CommonScrollBar など 16。

### 入力・表
- **0x84B4FC `kBsMenuMgrButtonIndexTable`**: 19 B の表。BsMenuMgr_Init 0x6D3144 が sead_ControllerWrapper_SetIndexTable(self+68, 19, 表, 0) で使う。
- **0x949CBC `kBsMenuMapListAnimNameTable`**: アニメの名前（"in"、"ng" …）へのポインタの表。BsMenuMapList_SetupLayout が読む。

### 村の物体の描画（0x948E5C の構造体の中）
0x948E5C から始まる構造体の欄に、それぞれ名前を付けた（g_FgobjProc 0x948E70 = +0x14 と同じ扱い）。

| 番地 | 名前 | 構造体の中の位置 | 根拠 |
|---|---|---|---|
| 0x948E5F | `g_FgobjIsOutdoor` | +3（s8） | FieldSeasonResource_FindModel（屋内では探さない）・fgobj_Object_BuildItemModel などが読む |
| 0x948E94 | `g_FgobjLastShapeKey` | +0x38 | 種類 0 の描画 0x58F6B8 は、形状の鍵がこれと同じなら結び直しを省く |
| 0x948E98 | `g_FgobjLastMaterialNo` | +0x3C | 0x58F6B8 で材質の番号を置く。ACNL-F0475 |
| 0x948E9C | `g_FgobjBoundShape` | +0x40 | 0x58F6B8 で、前の形状を sub_48D318 で外してから新しい形状を置く |
| 0x948F90 | `g_FgobjDrawFuncTable` | +0x134 | fgobj_DrawList が obj+285 の番号で引く描画関数の表 {0x58F6B8, 0x58FA78} |

- fgobj_DrawList は、前後で 0x948E94 = -1、0x948E98 = -1、0x948E9C = 0 に戻す。
- **0x4EF898 `gfx_ResetDrawStateCache(mask)`**: sub_4947DC(off_94CA44, 263, mask) を呼ぶ。sub_4947DC は描画状態のキャッシュを、マスクのビットごとに消す。
- **0x4957C4 `gfx_BindShape(ctx, mesh)`**: 形状を結ぶ関数（gfx_DrawMesh から呼ばれる）。
  - mesh+96/+100 のコマンドと、mesh+48 の 0x30 B を GPU コマンドへ写す。
  - mesh+44 の bit0 と bit1 で、状態の +20 のビットを立てる。
- **0x300A84 `Field_GetCollisionClassAtCellXZ(x, z, layer)`**: Field_GetAttrAtCellXZ(x, z-1, layer) か (x, z-2, layer) の属性が 3 なら 2 を返す。それ以外は FieldAttr_CollisionClass(Field_GetAttrAtCellXZ(x, z, layer)) を返す。
  - 引数の並びは Field_GetAttrAtCellXZ 0x315688（ACNL-F013 の (x, z, layer)）にそのまま渡すことから決めた。1 つ目と 2 つ目の呼び出しでは r1 だけを 1 と 2 減らす。
  - 旧版の注記「砂浜か」は不正確。

### 名前を付けなかった物（コメントだけ）
- **0x76BE04**: sub_767C60(item)（家具の系統で、+6 の番号が 1〜0x25F）かつ (flags & 0x3FFF) != 0 のときに真。
- **0x313654**: 上の条件に加え、sub_76B2F0(item) == 8（flags & 0x3FF が 0x3D0 以上）のときに真。
- 旗の意味が決まらないので、どちらも LOW とした。

### 型と prototype
- 構造体 6 つを宣言した: `ButtonActionNode`・`ButtonActionControl`・`BsMenuMapList`・`ItemSelectWindow`・`ItemSelectNameWindow`・`FgobjObject`。分かる欄だけを置き、残りは unk で埋めた。
- 表 2 つに大きさの型を当てた: `kBsMenuMgrButtonIndexTable` 0x84B4FC は `unsigned __int8[19]`、`kItemSelectWindowStateTable` 0x8736F8 は `ItemSelectWindowStateEntry[4]`（{const char *name; void *enter; int enter_adj; void *calc; int calc_adj;} の 20 B）。enter と calc は void * のままにして、表から関数への参照を残した。
- 名前はあるが prototype の無かった関数 50 に prototype を当てた。BsMenuMapList_*・ItemSelectWindow_*・ItemSelectNameWindow_*・ButtonActionNode_StartDecide の self は、上の構造体へのポインタにした。
  - `Item_GetFieldObjDef` 0x2FD064 は r0 を sub_768B58 にそのまま渡すので (unsigned __int16 *item) とした。
  - `Field_GetMapManager` 0x6A53DC は dword_9AEA04 を返すだけなので、引数なしとした。
  - fgobj_* と nwlyt_* の第 1 引数は int のまま（構造体の型を決めていない）。

## 根拠
- 書き出しの疑似 C と callers を読んだ: 上記の各関数、BsMenuTab_ChangeState、ItemSelectWindow_IsIdle、BsMenuMgr_Init、BsMenuMapList_SetupLayout、fgobj_DrawList、0x58F6B8。
- 状態表 0x8736F8 と PMF の定数 0x8736A8 は、IDA の get_int と get_bytes でじかに読んだ。名前の文字列は UTF-8。
- 構造体の型は分かる欄だけを宣言し、残りは unk で埋めた。大きさは、最後の既知の欄までしか保証しない。

## 反証条件・未確認点
- どれも実機では確かめていない。
- Game_PlaySoundChecked の条件（+0xC5C など）が何を意味するかは分かっていない。
- 0x948F90 は 16 B（unsigned int[4]）とした。中身は {0x58F6B8, 0, 0x58FA78, 0}（codebytes で読んだ）。0x948FA0 から先にも {0x592AE0, 0, 0x592488, 0} が続くが、同じ表の続きか別の表かは確かめていない。項目が {関数, 0} の 8 B かどうかも、fgobj_DrawList の添字の掛け算までは見ていない。
- 「名前はあるが prototype の無い関数」に当てた prototype の引数は、逆コンパイラの推定のまま（self だけ構造体へのポインタにした）。引数の意味は確かめていない。
- 0x76BE04 と 0x313654 の旗（0x3FFF、種類 8）の意味は分かっていない。
