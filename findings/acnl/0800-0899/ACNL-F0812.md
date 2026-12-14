---
id: ACNL-F0812
aliases: []
title: "P6 の持ち物メニューと文字入力が呼ぶ番地の名前と型（BsMenuItem の状態機械・TextManager・画面の大域）"
summary: "持ち物メニュー（BsMenuItem 41784 B）の状態機械の切り替え 0x815E8C・入力待ち 0x19CB74・選択窓の決定 0x19ED80 などに名前と型を付け、BsMenuItem と TextManager（160 B）の型を作った。画面の大域 0x948486・0x9864FC・0x9863E4 とキーボードの大域 0x9580E0 にも名前を付けた。型にできない欄（セーブ・NetGameMgr・BsMenuMgr）は本文の表にまとめた。"
date: 2026-12-15
category: ui
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [8478348, 1690484, 1699200, 3167880, 7723012, 3148052, 2732900, 3108416, 1286132, 9733254, 9987324, 9987044, 9797856, 1685424, 5383736]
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
| 0x19ED80 | vc_BUTTON_FUNCTION_FUNC | BsMenuItem_SelectWindowDecide_Calc | `unsigned (BsMenuItem*)` | MEDIUM |
| 0x305688 | vc_GETMONEYFUNC | Item_GetSellPrice | `int (const ItemID*)` | MEDIUM |
| 0x75D804 | sub_75D804 | NetGameMgr_GetFlag132AD | `u8 (void *net_game_mgr)` | MEDIUM（意味は未確定。振る舞いどおりの名前） |
| 0x300914 | vc_GAMEKEYBOARD_FUNC5 | NetGame_GetFlag132AD | `u8 (void)` | MEDIUM（同上） |
| 0x29B364 | sub_29B364 | DragControl_FinishDrag | `void (void *control, int target_is_not_ground, AcnlCatalogSoundId_F015 sound)` | MEDIUM |
| 0x2F6E40 | sub_2F6E40 | ButtonActionControl_ResetAllButtons | `void (void *control)` | MEDIUM（振る舞いどおり） |
| 0x139FF4 | sub_139FF4 | （名前なし。コメントだけ） | — | LOW |
| 0x948486 | word_948486 | g_OpeningScreenId | `u16` | MEDIUM |
| 0x9864FC | unk_9864FC | g_MenuScreenList | — | MEDIUM |
| 0x9863E4 | word_9863E4 | g_MenuScreenIdTable | `u16[140]` | MEDIUM |
| 0x9580E0 | byte_9580E0 | g_KeyboardGuiStateBase | — | MEDIUM |

既にある名前の関数には型を付けた: ItemMenu_Build 0x19B7B0 `int (BsMenuItem*, unsigned slot)`、BsMenuItem_Update 0x19FC58・BsMenuItem_Dispose 0x19FF4C `int (BsMenuItem*)`、vc_LOADICON 0x26DB1C `int (void *icon_grid, unsigned slot)`、TextManager_SetText 0x522638 `void (TextManager*, const u16*, int)`、TextManager_InputChar 0x5216FC `int (TextManager*, u16 ch, int romaji_mode, int)`、TextManager_Backspace 0x5226EC `int (TextManager*, int)`、BsSkb_ReturnWait_Calc 0x57D720・BsSkb_Wait_Calc 0x57B778 `int (void*)`。

### 型 BsMenuItem（41784 B = 0xA338）

| 欄 | 名前 | 中身 |
|---|---|---|
| +0 | vtbl | |
| +40 | vtbl_1 | 2 つ目の基底 |
| +164 | state_vtbl | 状態機械（BsMenuItem_ChangeState の第 1 引数） |
| +176 / +180 | state_calc_fn / state_calc_adj | 今の段（calc の関数と調整値） |
| +204 | selected_slot | 選んだ枠（DragControl の元） |
| +208 | drag_target_index | ドラッグ先（16/17/18 は地面に置くなど） |
| +224 | select_system | ItemSelectSystem（AcnlItemSelectSystemPrefixF010） |
| +444 | select_window[1484] | 選択窓 |
| +6568 | name_window[1260] | 品名の窓 |
| +7828 | name_shown | |
| +7836 | hang_on_wall | 動作 42 のとき 1 |
| +7856 / +7860 | hole_x / hole_z | |
| +7872 | icon_grid | アイコンの格子（vc_LOADICON の grid。Item_CanPlaceHere の this） |
| +7908 | （unk） | 背景の Layout（旧版の使い方。型では名前を付けていない） |
| +41392 | drag_control | DragControl |
| +41768 | unk_A328 | 手紙（旧版の使い方） |
| +41780 | unk_A334 | 段の数（旧版の使い方） |

### 型 TextManager（160 B）

+8 length、+0xC max_length、+0x10 buffer（u16*。文字の器）、+0x14 cursor、+36 romaji_pending、+40 extra、+132 cellphone_pending。vtable 0x8FDAB4。

### 型にしなかった欄（大域・別の物の先）

| 物 | 欄 | 意味 |
|---|---|---|
| ItemSelectSystem | +12 行の配列（1 行 172 B、AcnlItemSelectRowF010）、+16 行の上限 | 行 +8 が文字の器で、その vtable+24 が文字を入れる。行 +168 が行の動作の番号。+12・+16・行 +168 は既存の型 AcnlItemSelectSystemPrefixF010・AcnlItemSelectRowF010（IDB の既存の型）が覆うので、新しい型は作らなかった。行 +8 の器だけ型が無い |
| 記述子（AcnlItemOptionDescriptorF010） | +24 動作の番号、+28 区分 | 旧版は区分 7 を使う |
| セーブ | +27600（0x6BD0）持ち物 16 枠、+27664（0x6C10）持ち物の旗、+0x92F0 収納 180 枠、+0x6B94 ローン、+0x6B8C 貯金 | 旧版の使い方どおり。今回は欄の位置を確かめただけ |
| g_NetGameMgrPtr の先 | +78440（0x13268）自分の番号、+78444（0x1326C）相手のビット、+0x132AD 旗 | 旗は NetGameMgr_GetFlag132AD が読む |
| g_BsMenuMgr の先 | +480 タブ、+492 チャットの窓 | 窓 +220 キーボード（+4424・+4580）、タブ +6427 |

## 根拠

- 0x815E8C: sm+28 の表（1 項目 20 B）から calc・adj が一致する項目を探し、sm+12・sm+16 に置いて enter を呼ぶ。ItemSelectWindow_ChangeState 0x818528（ACNL-F0810）、BsMenuTab_ChangeState 0x81B41C と同じ形。呼び出しは約 40 件で、どれも BsMenuItem の関数から this+164 を渡す。
- 0x19CB74: DragControl（+41392）の GetSourceIndex を +204、GetTargetIndex を +208 に置き、先が 16/17/18 なら地面に置く処理などに分ける。決定の番号 19 は手紙の処理、それ以外は 0x19ED80 へ BsMenuItem_ChangeState する。最後に 0x29B364(control, target!=16, sound) を呼ぶ。
- 0x19ED80: 選択窓の決定の動作を振り分ける。動作 42 は 0 に替え、+7836=1 と置く。PMF の表 0x9499FC で呼び分ける。
- 0x29B364: +212 の bit1 を消し、元と先の節を戻して音を鳴らし、+184 に 0x2F5EE8 か 0x2F6810 を置いて +260=0 と置く。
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
- ItemSelectNameWindow の型は 1262 B だが、+6568 に置くと +7828 の旗と重なる。そこで BsMenuItem の型では name_window[1260] にした。どちらが正しいかは未確認。
- +7908・+41768・+41780 の意味は旧版の使い方から引いた。今回は型の中で名前を付けていない。
- +0x132AD の旗の意味（何を許すか）は決まっていない。
- 0x9580E0 の塊の範囲と、各欄の意味（+1・+6 以外）は未確認。
