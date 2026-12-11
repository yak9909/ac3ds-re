---
id: ACNL-F0810
aliases: []
title: "P5 マップエディターが呼ぶ番地の名前と型（ItemSelectWindow の状態表、ItemSelectNameWindow の組み立て、fgobj の描画の変数、音程つきの効果音）"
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
- 2860356
- 2861996
- 2863040
- 2248716
- 3269296
- 1240148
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
- **0x8736F8 `kItemSelectWindowStateTable`**: 状態表。5 項目 × 20 B（ItemSelectWindow_Build 0x2BA990 が状態の数として `MOV R1,#5` を渡す）。各項目は {名前, enter の ptr, enter の adj, calc の ptr, calc の adj}。
  - [0] 「待機」: enter は 0x2B9F60 `ItemSelectWindow_Idle_Enter`、calc は 0x2B9F5C `ItemSelectWindow_Idle_Calc`（どちらも空の関数）
  - [1] "Select In": enter は 0x2BA070 SelectIn_Enter、calc は 0x2B9F9C `ItemSelectWindow_SelectIn_Calc`
  - [2] "Select Out": enter は 0x2BA564、calc は 0x2BA2A0
  - [3] 「選択待ち」: enter は 0x2BA7D4 `ItemSelectWindow_SelectWait_Enter`、calc は 0x2BA608 SelectWait_Calc
  - [4] 「決定」（名前の文字列は 0x906F2E）: enter は 0x2BA544 `ItemSelectWindow_Decided_Enter`、calc は 0x2BA29C `ItemSelectWindow_Decided_Calc`
- **0x2BA544 `ItemSelectWindow_Decided_Enter(self)`**: [self+0x5BC] に 8 を OR し、[self+0x4B8] が指す物の +0xB7 の bit0 を消して返る。
- **0x818528 `ItemSelectWindow_ChangeState(self, calc_ptr, calc_adj)`**: 状態を切り替える。
  - 形は BsMenuTab_ChangeState 0x81B41C と同じ。PMF の規則（adj の bit0 が仮想、this += adj>>1）で enter を呼ぶ。
  - 呼び出し元は ItemSelectWindow の関数だけ。
- **0x2BA29C `ItemSelectWindow_Decided_Calc`**: 空の calc。状態表の [4] の calc。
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
- **0x2FE9FC `ItemName_MakeWordFix(buf, item, design_owner)`**: buf の上に script::WordFix<33> を組む。ItemName_ResolvePhrase(buf, item, design_owner) を呼び、buf を返す。呼び出し元は 44。
  - `design_owner` は、ItemName_ResolvePhrase 0x56D274 が自作デザインの品（Item_IsCustomDesign か sub_76A1FC が真）のときだけ使う。0 でなければ sub_711B68(design_owner+0x2C+0x870*idx) でデザインの名前を引く（idx = sub_76B280(item)、10 未満）。0 なら sub_7694E8 の既定の名前を使う。
  - 呼び元 44 か所の第 3 引数を全部見た。43 か所が 0（ARM の `MOV R2,#0` が 41、Thumb の `MOVS R2,#0` が 2。0x105C10・0x109396）で、0 以外を渡すのは sub_23BDFC の 0x23BE50 だけ。そこでは部屋の旗 0x4000 のときに sub_6FA098 の結果（Save_GetTownBase から引いた、部屋の持ち主の記録と見られる）を渡す。

### 音
- **0x5827D0 `Game_PlaySePanRepeatVaried(sound_id, float pan)`**: sub_6B1530(*0x947080, sound_id) を呼ぶ。s0（float）は触らずに素通しし、sub_6B1530 が 0x6B1544 の `VMOV.F32 S16,S0` で受け取る。戻り値は無い（呼び元は r0 を読まない）。左右の位置つきで効果音を鳴らし、続けて鳴らすと音量・音程と見られる値を 12 段の周期表で揺らす。
  - 鳴らす条件（sub_6B1530）: +0xC5C != 0・+0xC5D == 0・+0xCB8 == 2・+0xCCC != 0。0x10003D4 と 0x10003DB は sub_6B12EC を先に呼ぶ（0x10003DB はさらに sub_2E7A28）。
  - pan の経路: sub_6B1530 は鳴らした音（sub_7CF830 の結果）について sub_6B2584 を呼ぶ。sub_6B2584 は一部の音では 0、それ以外は s16 を [-1,1] に収めて ×0.8 し、sub_53F4F8 → sub_4C3DF4 で鳴っている音の +0xCC に入る。
  - 呼び元の一つ（IDB に前からあるコメント。印は「IDA-opus-5.5-F053」で ACNL の記録番号ではない）は模様替えの移動音で、s0 は行き先の世界 x × 0.00625。ほかの呼び元の s0 は見ていない。
  - 連打の揺らし: +0xCCC（前回からのフレーム数）が 6 以下なら、idx = +0xCC8 % 12 で表 0x83B3B8 の値（0x6B1648 で読む）を sub_4C4478(音, 0) の s0 に渡し、表 0x83B3E8 の値を +0xD0（0x6B1678）に置く。6 を超えていれば +0xCC8 を 0 に戻す。どちらの場合も最後に +0xCCC を 0 にする。+0xCC8 と +0xCCC は sub_6B3A90 が 1 ずつ足す（0x6B3B08〜0x6B3B1C）。
    - sub_4C4478 は s0 を 0 未満なら 0 にして 0x4C44A8 で +0xBC に書く。+0xB8 には 0x4C44A4 で sub_135B4C の戻り値、+0xC0 に r1（ここでは 0）、+0xC4 に 0 を書く。+0xB8 が今の値・+0xBC が行き先・+0xC0 が掛ける長さの組と見られる（LOW）。
    - 0x83B3B8（+0xBC へ、音量と見られる）= [1.0, 0.96, 0.85, 0.7, 0.55, 0.44, 0.4, 0.44, 0.55, 0.7, 0.85, 0.96]
    - 0x83B3E8（+0xD0、音程と見られる）= [1.005, 1.0043, 1.0025, 1.0, 0.9975, 0.9957, 0.995, 0.9957, 0.9975, 1.0, 1.0025, 1.0043]
    - どちらも 12 段で一周する。音程は ±0.5% で揺れるだけで、上がり続けはしない。
  - **訂正**: F053 のコメントにある「連続すると音程表 0x83B3E8 で上がる」は不正確。音程と見られる値は ±0.5% の周期で揺れるだけで、+0xCC8 は連打の回数ではなく sub_6B3A90 が進める数で引く。IDB の F053 のコメントは消さずに残し、0x5827D0 のコメントの先頭（ACNL-F0810 の部分）にこの訂正を書いた。
  - 名前の根拠（MEDIUM）: 互いに独立した静的根拠 3 つ。(1) s0 が sub_6B2584 を通って音の +0xCC（左右の位置）に入る経路、(2) 2 つの 12 段の表を +0xCCC ≤ 6 のときに引く処理、(3) sub_6B3A90 が +0xCC8・+0xCCC を 1 ずつ足すこと。
  - 呼び出し元は CommonScrollBar など 16。
- 0x947080（Game_PlaySound 0x58C7D4 も sub_6B40B8(*0x947080, id, word_948438) で使う）は音を受け持つ物へのポインタらしいが、型を確かめていないので名前を付けなかった。試行 1 で付けた `g_SoundMgr` と `Game_PlaySoundChecked` は、根拠が足りないので外した。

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
| 0x948F90 | `kFgobjDrawFuncTable` | +0x134 | fgobj_DrawList が obj+285 の番号で引く描画関数の表。型は `FgobjDrawFuncPmf[2]`（{void *fn; int adj;} の 8 B）で、中身は {0x58F6B8, 0}, {0x58FA78, 0}。書き換える命令は無い |

- 0x948FA0 からは別の表として扱う（{0x592AE0, 0, 0x592488, 0} が続く）。名前は付けていない。

- fgobj_DrawList は、前後で 0x948E94 = -1、0x948E98 = -1、0x948E9C = 0 に戻す。
- **0x4EF898 `gfx_ResetDrawStateCache(mask)`**: sub_4947DC(off_94CA44, 263, mask) を呼ぶ。sub_4947DC は描画状態のキャッシュを、マスクのビットごとに消す。
- **0x4957C4 `gfx_BindShape(ctx, mesh)`**: 形状を結ぶ関数（gfx_DrawMesh から呼ばれる）。
  - mesh+96/+100 のコマンドと、mesh+48 の 0x30 B を GPU コマンドへ写す。
  - mesh+44 の bit0 と bit1 で、状態の +20 のビットを立てる。
- **0x300A84 `Field_GetCollisionClassAtCellXZ(x, z, layer)`**: Field_GetAttrAtCellXZ(x, z-1, layer) か (x, z-2, layer) の属性が 3 なら 2 を返す。それ以外は FieldAttr_CollisionClass(Field_GetAttrAtCellXZ(x, z, layer)) を返す。
  - 引数の並びは、r0〜r2 を Field_GetAttrAtCellXZ 0x315688 にそのまま渡すことから決めた。0x315688 は座標をセルに換える 0x6A6468 を通して属性を返す。0x300A84 は `MOV R4,R1` のあと `SUB R1,R1,#1` と `SUB R1,R4,#2` で r1（z）だけを変えて呼ぶ。
  - 旧版の注記「砂浜か」は不正確。

### 名前を付けなかった物（コメントだけ）
- **0x76BE04**: sub_767C60(item)（家具の系統で、+6 の番号が 1〜0x25F）かつ (flags & 0x3FFF) != 0 のときに真。
- **0x313654**: 上の条件に加え、sub_76B2F0(item) == 8（flags & 0x3FF が 0x3D0 以上）のときに真。
- 旗の意味が決まらないので、どちらも LOW とした。
- コメントは関数の先頭ではなく、中の命令（0x76BE08 と 0x313658）に置いた。名前も型も無いので、symbols の functions と globals には行が出ない（comments にだけ出る）。

### 型と prototype
- 構造体 6 つと PMF の対 1 つを宣言した: `ButtonActionNode`・`ButtonActionControl`・`BsMenuMapList`・`ItemSelectWindow`・`ItemSelectNameWindow`・`FgobjObject`・`FgobjDrawFuncPmf`。分かる欄だけを置き、残りは unk で埋めた。unk の欄名は位置の 16 進（unk_D8 など）。
  - 部分だけの型: `ItemSelectWindow` は先頭 0x5CC まで（全体は 0xB10。+0x5D0 から 0xE0 × 6 のボタン節は含めない）。`ItemSelectNameWindow` は 0x4EE まで。`BsMenuMapList` は 0x2948 まで（Ctor が +0x292C まで書く。全体の大きさは確かめていない）。各 Ctor のコメントにも書いた。
  - `ItemSelectWindow` +0x14 は `state_frame`: Ctor と Update が 0 にし、状態が変わらない間 Update が 1 ずつ足す。
  - `BsMenuMapList` +0x2304 は `ButtonActionNode node`（1 つ）。
- 表 2 つに大きさの型を当てた: `kBsMenuMgrButtonIndexTable` 0x84B4FC は `unsigned __int8[19]`、`kItemSelectWindowStateTable` 0x8736F8 は `ItemSelectWindowStateEntry[5]`（{const char *name; void *enter; int enter_adj; void *calc; int calc_adj;} の 20 B）。enter と calc は void * のままにして、表から関数への参照を残した。
- 名前はあるが prototype の無かった関数 50 に prototype を当てた。BsMenuMapList_*・ItemSelectWindow_*・ItemSelectNameWindow_*・ButtonActionNode_StartDecide の self は、上の構造体へのポインタにした。
  - `Item_GetFieldObjDef` 0x2FD064 は r0 を sub_768B58 にそのまま渡すので (unsigned __int16 *item) とした。
  - `Field_GetMapManager` 0x6A53DC は dword_9AEA04 を返すだけなので、引数なしとした。
  - fgobj_* と nwlyt_* の第 1 引数は int のまま（構造体の型を決めていない）。
- 引数の数と戻り値を、本体と呼び元で見直して直した:
  - `ItemSelectWindow_Ctor` 0x2BAFC0・`BsMenuMapList_Ctor` 0x22500C・`ItemSelectNameWindow_Ctor` 0x31E2B0 は self を返す（戻り値はそれぞれの型へのポインタ）。
  - `ItemSelectWindow_Update` 0x2BABAC は self だけを取り、値を返さない。
  - `fgobj_Object_DrawCached` 0x58F6B8 は 3 引数（r3 を読まない）。
  - `BsMenuMapList_BindAnim` 0x224F18 は (self, anim_index, float frame) で値を返さない。`BsMenuMapList_AddEntry` 0x224700 は (self, unused, entry_id, char entry_kind, char icon_index) で値を返さない。
    - count（+0x2934）が 28 未満のときだけ、entry_id を +0x1CD8+8n（dword）、icon_index を +0x1CDC+8n（byte）、entry_kind を +0x1CDD+8n（byte）に書く。r1（unused）は読まない。
    - 読み手: SelectById 0x22392C は +0x1CDD を種類、+0x1CD8 を id として比べる。FillListRows 0x2B2368 は +0x1CDD が 0・10・それ以外かで分ける。SetRow 0x224B88 は +0x1CDC を sub_60D400(pane+272, +0x1CDC + (種類が 8 なら 15)) でアイコンの番号に使う。
    - 呼び元は BsMenuMapVillage_FillListEntries 0x2B2DEC の 3 か所で、(i, 0, src+0x26C の byte)・(i, 2, +0x2D84 の byte)・(0, 10, 14) を渡す。本体は r0 に count+1 を残して返るが、3 か所とも r0 を読まない（0x2B2E70 と 0x2B2EE0 の直後は `ADD R5,R5,#1`、0x2B2F2C の直後は `MOV R0,R9`）。
  - 呼び元がどれも r0 を読まない（呼んだあと r0 を先に書く）11 を void にした: UpdatePageButtons 0x224334、Release 0x224DE8、OpenFixed 0x224E4C、UpdatePosition 0x31D908、TevStage_Init 0x34A178、gfx_DrawShapePrimitives 0x48D51C、gfx_RenderContext_BindMaterial 0x494B4C、gfx_BindShape 0x4957C4、nwlyt_Pane_AppendChild 0x4B60DC、nwlyt_Pane_InsertChild 0x4B6100、nwlyt_Pane_RemoveChild 0x4B6130。呼び元は全件を数えた（AppendChild 45、RemoveChild 63）。
    - RemoveChild の本体は r0 に定数 0 を置いて返る（0x4B6144 `MOV R0,#0` は +0xC に 0 を書くため）。0x23F4C8 の呼び元は直後の 0x23F4D4 `LDM R6,{R0,R1}` で r0 を書き直す。
    - AppendChild・InsertChild の本体は、sub_13EEE8 の戻り値（子の +4 のリストのつなぎ）を r0 に残したまま返る。0x6E580C の呼び元の次の sub_585A2C は引数を取らない。ただし末尾呼び出しで r0 を上へ渡す呼び元（0x2CE2E4・LetterDragWindowBase_AttachToPane 0x31F2B8 など 4）と、呼んだ直後に分岐する呼び元 5 の、その先は見ていない。
  - `ItemName_MakeWordFix` 0x2FE9FC の引数名を (buf, item, design_owner) にした（上の「部品・文字」を参照）。
- `Mem_CopyBytes` 0x12EC54 の prototype は依頼の範囲外だったので、型を消して元（型なし）に戻した。

## 根拠
- 書き出しの疑似 C と callers を読んだ: 上記の各関数、BsMenuTab_ChangeState、ItemSelectWindow_IsIdle、BsMenuMgr_Init、BsMenuMapList_SetupLayout、fgobj_DrawList、0x58F6B8。
- 状態表 0x8736F8 と PMF の定数 0x8736A8 は、IDA の get_int と get_bytes でじかに読んだ。名前の文字列は UTF-8。
- 構造体の型は分かる欄だけを宣言し、残りは unk で埋めた。大きさは、最後の既知の欄までしか保証しない。

## 反証条件・未確認点
- どれも実機では確かめていない。
- sub_6B1530 の条件（+0xC5C など）が何を意味するかは分かっていない。0x947080 の正体も確かめていない。
- 音の +0xBC（sub_4C4478 経由）が音量、+0xD0 が音程というのは、表の値の形からの推定。sub_6B3A90 が毎フレーム呼ばれることも確かめていない（「フレーム」は推定）。sub_6B1A1C の呼び元と、0x5827D0 のほかの呼び元の s0 は見ていない。
- `design_owner` の実体（sub_6FA098 の結果）がプレイヤーの記録だというのは推定。
- 0x948FA0 からの {0x592AE0, 0, 0x592488, 0} を何が引くかは見ていない。
- `fgobj_Object_DrawCached` 0x58F6B8 の戻り値 int は確かめていない（呼び元は表 0x948F90 を通した間接呼び出しだけ）。0x58FA78 の戻り値とも揃えていない。
- AppendChild・InsertChild を void にしたのは、呼び元の大半が r0 を読まないからで、上に書いた末尾呼び出しと分岐の先の 9 か所は見ていない。
- 「名前はあるが prototype の無い関数」に当てた prototype の引数の意味は確かめていない（数と戻り値は上のとおり見直した）。
- SetSelected・SetupButtons・SetupRows・SetupLayout・SetRow・Hide・BuildForItem・TransformNodeHolder_SetScale・gfx_ResetDrawStateCache・nw_lyt_Picture_Ctor・KeyMode は、r0 を読む呼び元と読まない呼び元が混ざるので、戻り値の有無を決めていない。
- `ItemSelectNameWindow` の全体の大きさと、`BsMenuMapList` の全体の大きさは確かめていない。
- 0x76BE04 と 0x313654 の旗（0x3FFF、種類 8）の意味は分かっていない。
