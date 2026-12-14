---
id: ACNL-F0812
aliases: []
title: "P6 の持ち物メニューと文字入力が呼ぶ番地の名前と型（BsMenuItem の状態機械・TextManager・画面の大域）"
summary: "持ち物メニュー（BsMenuItem 41784 B）の状態機械の切り替え 0x815E8C・入力待ち 0x19CB74・選択窓の決定 0x19ED80 などに名前と型を付け、BsMenuItem と TextManager（160 B）の型を作った。BsMenuItem の中の物は、script::ChoiceStandardItem（3172 B）×2・ItemSelectNameWindow（1262 B）・ItemDragWindow（33896 B。中に DragIconControl）で、それぞれの構築関数に名前を付けた。TextManager +0x84 は携帯電話式のキー入力の物（CellPhoneKeyCycle）へのポインタ。画面の大域 0x948486・0x9864FC・0x9863E4 とキーボードの大域 0x9580E0 にも名前を付けた。型にできない欄（セーブ・NetGameMgr・BsMenuMgr）は本文の表にまとめた。"
date: 2026-12-15
category: ui
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [8478348, 1690484, 1699200, 3167880, 7723012, 3148052, 2732900, 3108416, 1286132, 9733254, 9987324, 9987044, 9797856, 1685424, 5383736, 6192316, 2556176, 2735224, 2735140, 7447100, 7447176]
tags: [menu, inventory, keyboard, chat, layout]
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

持ち物メニューと文字入力が使う番地に、次の名前と型を付けた（静的解析のみ）。

| 番地 | 旧名 | 新しい名前 | 型 | 確度 |
|---|---|---|---|---|
| 0x815E8C | vc_SUB_8176E4 | BsMenuItem_ChangeState | `void (void *state_machine, unsigned calc_function, int calc_adjustor)` | MEDIUM |
| 0x19CB74 | sub_19CB74 | BsMenuItem_WaitInput_Calc | `int (BsMenuItem*)` | MEDIUM |
| 0x19ED80 | vc_BUTTON_FUNCTION_FUNC | BsMenuItem_SelectWindowDecide_Calc | `unsigned (BsMenuItem*)` | 名前と引数は MEDIUM。戻り値の型は LOW（下記） |
| 0x305688 | vc_GETMONEYFUNC | Item_GetSellPrice | `int (const ItemID*)` | MEDIUM（呼び出し 35 件すべてを確かめた。下記） |
| 0x75D804 | sub_75D804 | NetGameMgr_GetFlag132AD | `u8 (void *net_game_mgr)` | MEDIUM（意味は未確定。振る舞いどおりの名前） |
| 0x300914 | vc_GAMEKEYBOARD_FUNC5 | NetGame_GetFlag132AD | `u8 (void)` | MEDIUM（同上） |
| 0x29B364 | sub_29B364 | DragIconControl_FinishDrag | `void (AcnlDragControlPrefixF010 *self, int target_is_not_ground, AcnlCatalogSoundId_F015 sound)` | MEDIUM |
| 0x5E7CBC | sub_5E7CBC | script_ChoiceStandardItem_Ctor | `script_ChoiceStandardItem *(script_ChoiceStandardItem *self)` | MEDIUM |
| 0x270110 | sub_270110 | ItemDragWindow_Ctor | `void *(void *self)` | MEDIUM |
| 0x29BC78 | sub_29BC78 | DragIconControl_Ctor | `AcnlDragControlPrefixF010 *(AcnlDragControlPrefixF010 *self)` | MEDIUM |
| 0x29BC24 | DragControl_AppendIconGroup | DragIconControl_AppendIconGroup | 既存のまま | MEDIUM（実体の名前に合わせた改名だけ） |
| 0x71A23C | DragControl_GetTargetIndex | DragIconControl_GetTargetIndex | 既存のまま | MEDIUM（同上） |
| 0x71A288 | DragControl_GetSourceIndex | DragIconControl_GetSourceIndex | 既存のまま | MEDIUM（同上） |
| 0x2F6E40 | sub_2F6E40 | ButtonActionControl_ResetAllButtons | `void (void *control)` | MEDIUM（振る舞いどおり） |
| 0x139FF4 | sub_139FF4 | （名前なし。コメントだけ） | — | LOW |
| 0x948486 | word_948486 | g_OpeningScreenId | `u16` | MEDIUM |
| 0x9864FC | unk_9864FC | g_MenuScreenList | — | MEDIUM |
| 0x9863E4 | word_9863E4 | g_MenuScreenIdTable | `u16[140]` | MEDIUM |
| 0x9580E0 | byte_9580E0 | g_KeyboardGuiStateBase | — | MEDIUM |

既にある名前の関数には型を付けた: ItemMenu_Build 0x19B7B0 `int (BsMenuItem*, unsigned slot)`、BsMenuItem_Update 0x19FC58・BsMenuItem_Dispose 0x19FF4C `int (BsMenuItem*)`、vc_LOADICON 0x26DB1C `int (void *icon_grid, unsigned slot)`、TextManager_SetText 0x522638 `int (TextManager*, const u16*, int)`、TextManager_InputChar 0x5216FC `int (TextManager*, u16 ch, int romaji_mode, int)`、TextManager_Backspace 0x5226EC `int (TextManager*, int)`、BsSkb_ReturnWait_Calc 0x57D720・BsSkb_Wait_Calc 0x57B778 `int (void*)`。

戻り値の型の根拠の範囲:

- TextManager_SetText: 戻り値は int で、いつも 1（0x5226E0 `MOV R0,#1`）。MEDIUM。
- vc_LOADICON: 引数は確かめた（呼び出し 46 件。BsMenuItem 以外の 0x1C42CC・0x26F6B4 からもある）。戻り値は `MOV R0,#0` か、ItemIconWidget_SetItem への尾呼び出しの値なので、int は LOW。
- BsSkb_Wait_Calc: 戻り値は、直前の呼び出しの R0 か、0x57BA58〜0x57BA68 の [this+0x568] の vtable+0x18 への尾呼び出しの値。int は LOW。BsSkb_ReturnWait_Calc の int は MEDIUM。
- BsMenuItem_SelectWindowDecide_Calc: 戻り値は尾呼び出しの値で、unsigned は LOW。名前と引数（BsMenuItem*）は MEDIUM。

### 型 BsMenuItem（41784 B = 0xA338）

| 欄 | 名前 | 中身 |
|---|---|---|
| +0 | vtbl | |
| +40 | vtbl_1 | 2 つ目の基底 |
| +164 | state_vtbl | 状態機械（BsMenuItem_ChangeState の第 1 引数） |
| +176 / +180 | state_calc_fn / state_calc_adj | 今の段（calc の関数と調整値） |
| +204 | selected_slot | 選んだ枠（DragIconControl の元） |
| +208 | drag_target_index | ドラッグ先（16/17/18 は地面に置くなど） |
| +212 | name_target | 品名の窓に出す枠の番号とみられる。0x19CB74 で sub_7229B0 の値と比べ、違えば置く。sub_72336C(this+6568) の条件のもとで、sub_7233D8/sub_7233BC(+41768, +212) か sub_26D3B0(+7872, …, +212) に渡して名前を引く。外れたら -1 に戻す |
| +216 | unk_D8 | 0x19CFBC で Player_PlantFlower の戻り値を置く（-1 なら失敗の段へ） |
| +220 | unk_DC | 0x19D00C で 28 を置く（+216 が -1 のとき）。意味は未確認 |
| +224 | choice_item | script::ChoiceStandardItem（3172 B）。型は部分型 script_ChoiceStandardItem（先頭 220 B は AcnlItemSelectSystemPrefixF010） |
| +444 | （choice_item.select_window） | choice_item +0xDC の ItemSelectWindow。本当は 2832 B だが、型は既存の 1484 B の部分型 |
| +3396 | choice_item_2 | 2 つ目の script::ChoiceStandardItem（3172 B） |
| +6568 | name_window | ItemSelectNameWindow（1262 B）。+7828 は窓の +0x4EC（別の欄ではない） |
| +7836 | hang_on_wall | 動作 42 のとき 1 |
| +7856 / +7860 | hole_x / hole_z | |
| +7872 | item_drag_window | ItemDragWindow（33896 B）。アイコンの格子（vc_LOADICON の第 1 引数・Item_CanPlaceHere の第 1 引数）でもある。型では先頭 33520 B をバイト配列で置いた。+7908（窓の +0x24）は背景の Layout（旧版の使い方） |
| +41392 | drag_icon_control | DragIconControl（ItemDragWindow の +0x82F0）。型は AcnlDragControlPrefixF010（264 B）＋残り 112 B の部分型 |
| +41768 | unk_A328 | 手紙（旧版の使い方）。ItemDragWindow の直後 |
| +41780 | unk_A334 | 段の数（旧版の使い方） |

### 型 TextManager（160 B）

+8 length、+0xC max_length、+0x10 buffer（u16*。文字の器）、+0x14 cursor、+36 romaji_pending、+40 romaji_commit_extra、+132 cellphone_key。vtable 0x8FDAB4。

- +40 romaji_commit_extra: ローマ字の確定で増える文字数。TextManager_FinishRomajiPending 0x521970 の 0x521A18 以降で、新しい長さ = length − romaji_pending + (romaji_pending + extra) を max_length と比べ、はみ出しを DeleteRange で消す。
- +132 cellphone_key: 携帯電話式のキー入力の物へのポインタ（型 CellPhoneKeyCycle*、44 B の部分型: +4 u16 の文字表、+0x24 文字数、+0x28 位置）。InputCellPhoneKey 0x5221C4 が 0x522404 で置く。FinishCellPhonePending 0x5224B8 が `[obj+4+pos*2]` を読み、0xE057 を空白に替え、0x522574 で 0 に戻す。

### 型にしなかった欄（大域・別の物の先）

| 物 | 欄 | 意味 |
|---|---|---|
| ItemSelectSystem | +12 行の配列（1 行 172 B、AcnlItemSelectRowF010）、+16 行の上限 | 行 +8 が文字の器で、その vtable+24 が文字を入れる。行 +168 が行の動作の番号。+12・+16・行 +168 は既存の型 AcnlItemSelectSystemPrefixF010・AcnlItemSelectRowF010（IDB の既存の型）が覆うので、新しい型は作らなかった。行 +8 の器だけ型が無い |
| 記述子（AcnlItemOptionDescriptorF010） | +24 動作の番号、+28 区分 | 旧版は区分 7 を使う |
| セーブ | +27600（0x6BD0）持ち物 16 枠、+27664（0x6C10）持ち物の旗、+0x92F0 収納 180 枠、+0x6B94 ローン、+0x6B8C 貯金 | 旧版の使い方どおり。今回は欄の位置を確かめただけ |
| g_NetGameMgrPtr の先 | +78440（0x13268）自分の番号、+78444（0x1326C）相手のビット、+0x132AD 旗 | 旗は NetGameMgr_GetFlag132AD が読む |
| g_BsMenuMgr の先 | +480 タブ、+492 チャットの窓 | 窓 +220 キーボード（+4424・+4580）、タブ +6427 |

## 根拠

- 0x815E8C: sm+28 の表（1 項目 20 B）から calc・adj が一致する項目を探し、sm+12・sm+16 に置いて enter を呼ぶ。ItemSelectWindow_ChangeState 0x818528（ACNL-F0810）、BsMenuTab_ChangeState 0x81B41C と同じ形。呼び出しは 120 件（77 関数、すべて 0x199550〜0x19F6F4 の中）で、R0 はすべて Rx+0xA4（BsMenuItem+164）。内訳は `ADD R0,R4,#0xA4` 108 件、R0 を基にするもの 6 件、R5 5 件、R6 1 件。
- 0x19CB74: DragIconControl（+41392）の GetSourceIndex を +204、GetTargetIndex を +208 に置き、先が 16/17/18 なら地面に置く処理などに分ける。決定の番号 19 は手紙の処理、それ以外は 0x19ED80 へ BsMenuItem_ChangeState する。最後に DragIconControl_FinishDrag(+41392, target!=16, sound) を呼ぶ。+212 は 0x19CBEC・0x19CC00・0x19CC5C・0x19CCC0・0x19CD5C・0x19CD78・0x19CD9C・0x19CE00 で読み書きする。+216 は 0x19CFBC、+220 は 0x19D00C で置く。
- BsMenuItem の中の物: BsMenuItem_Ctor 0x1A0214 が、0x1A0284・0x1A0290 で script_ChoiceStandardItem_Ctor を +224・+3396 に呼び、0x1A029C で ItemSelectNameWindow_Ctor を +6568 に、0x1A031C で ItemDragWindow_Ctor を +7872 に呼ぶ（戻り値から 6568・7872 を引いて this に戻す）。224+3172=3396、3396+3172=6568。
- script_ChoiceStandardItem_Ctor 0x5E7CBC: vtable 0x9036D8（RTTI N6script18ChoiceStandardItemE）を置き、+0xD8=0、+0xDC に ItemSelectWindow（2832 B）を作り、+0xC04 に sub_81D240 を呼ぶ。大きさ 3172 B は BsMenuItem の中の並びから。
- ItemSelectNameWindow の大きさ: ItemSelectNameWindow_Ctor 0x31E2B0 が 0x31E330・0x31E334 で +0x4EC・+0x4ED に STRB するので、窓は 1262 B 以上。6568+0x4EC=7828 なので、旧版の +7828 の旗は窓の中の +0x4EC（型では unk_4EC）。
- ItemDragWindow_Ctor 0x270110: vtbl_ItemDragWindow を置き、Layout 2・ArcResAccReader 2・UiAnim 3 を作り、0x270214 で DragIconControl_Ctor を +0x82F0（=+33520）に呼ぶ。7872+33896=41768 で、次の欄 +41768 の手前で終わる。
- DragIconControl_Ctor 0x29BC78: ButtonActionControl_Ctor のあと vtable 0x8EABB8（RTTI 15DragIconControl）を置く。7872+0x82F0=41392。
- Item_GetSellPrice: 参照 36 件のうち 1 件は 0x305684 からの流れ込みなので、呼び出しは 35 件。35 件すべてで戻り値を数として使う。符号付きの扱い（ASR #31）が 0x633C84・0x767EF8、上限との比較が 0x11A33A・0x2BFC68・0x2C02F0・0x322354・0x639108・0x645DF8・0x7675B4、VMOV で小数にするものが 0x63D0EC・0x767618・0x76F44C、0x66666667 の割り算が 0x7688D0・0x76913C。0x6BAF10 だけは符号なしの比較（BCS）。
- 0x19ED80: 選択窓の決定の動作を振り分ける。動作 42 は 0 に替え、+7836=1 と置く。PMF の表 0x9499FC で呼び分ける。
- 0x29B364（self は DragIconControl）: +212 の bit1 を消し、元と先の節を戻して音を鳴らし、+184 に 0x2F5EE8 か 0x2F6810 を置いて +260=0 と置く。
- 0x2F6E40: (control+4) の連結リストを辿り、各節の vtable+12 を呼ぶ。呼び出し元は約 10 件（BsSkb_ReturnWait_Calc を含む）。
- 0x75D804 は `*(u8*)(a1+0x132AD)` を返す。0x300914 はこれを g_NetGameMgrPtr に対して呼ぶ。+0x132AD は sub_617CF8（通信の開始の初期化）で 1 になり、別の所で 0 に戻る。sub_75D5B4・sub_75D630 は、これが 0 なら 1 を返す。
- 0x948486: UiScreen_OpenById 0x528C60 が id（0x29D 未満）を置いてから UiScreen_OpenChild を呼び、終わったら -1 に戻す。
- 0x9864FC: Menu_* の 12 関数が参照する。0x986500 は +4 の先頭。0x9863E4: MenuID→画面 ID の u16×140 の表（ACNL-F0095）で、sub_787004 が書く。
- 0x9580E0: キーボードの GUI の大域の塊の先頭で、参照は 97 件。+1 は TextInput_PublishResult が置く ready の旗、+6 は g_guiButtonsBusy で sub_4FD73C が 0 にする（この関数は 0x9580E0 を返す）。TextManager_FinishRomajiPending の第 2 引数にも渡る。
- BsMenuItem の大きさ: 確保する側が sub_528DBC(41784) を呼び、続けて BsMenuItem_Ctor 0x1A0214 を呼ぶ。
- TextManager の大きさ・vtable: ACNL-F043 の 0x522D68 の注記。

## 反証条件・未確認点

- すべて静的解析で、実機で値を見ていない。
- 0x139FF4 は 0x1328D8 への中継で、呼び出しは (560, v1)・(16, v1)・(12, v1) の形。確保の関数とみられるが、0x1328D8 を読んでいないので名前は付けていない。
- script_ChoiceStandardItem・ItemDragWindow・DragIconControl の型は部分型。ChoiceStandardItem の中の ItemSelectWindow は 2832 B だが型は 1484 B、ItemDragWindow は先頭 33520 B をバイト配列にした。ItemDragWindow の型は立てていない。
- +216・+220 の意味（+220 の 28 が何の番号か）は未確認。+212 が品名の窓の枠の番号というのは使われ方からの推定。
- +7908・+41768・+41780 の意味は旧版の使い方から引いた。今回は型の中で名前を付けていない。
- +0x132AD の旗の意味（何を許すか）は決まっていない。
- 0x9580E0 の塊の範囲と、各欄の意味（+1・+6 以外）は未確認。
