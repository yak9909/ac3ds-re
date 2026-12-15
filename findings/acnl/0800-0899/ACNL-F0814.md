---
id: ACNL-F0814
aliases: []
title: "タンスの収納の画面: 確保の 0x139FF4、ItemDragWindow と DragIconControl の配置、棚の状態の欄"
summary: "0x139FF4 は今のヒープから size バイトを 4 揃えで確保する Heap_AllocDefault。タンスの +80 は 33896 B の ItemDragWindow、+33976 は 280 B の DragIconControl（AcnlDragControlPrefixF010＋16 B）。棚 AcnlChangeStockItemPrefixF006 の +4..+32 は状態機械の欄。"
date: 2026-12-15
category: ui
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x139FF4, 0x1328D8, 0x1C3BCC, 0x1C42D4, 0x270110, 0x29BC78, 0x26F030, 0x26EC94, 0x2B79C4, 0x2FB900, 0x297BDC, 0x31C128, 0x132928, 0x1C38A0, 0x267878]
tags: [menu, inventory, layout]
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

- **0x139FF4 = `Heap_AllocDefault(unsigned int size)`**（size 0x14）。heap=NULL・alignment=4 で共通の確保 0x1328D8 に飛ぶ。0x1328D8 は heap が NULL なら sub_3046A0()（今のヒープ）を使い、heap->vtbl[+0x18] を (heap, size, align) で呼ぶ（dword_96F350==0 の間は sub_2F7614(size) で確保）。入口の R3=0 は R0 を 0 にするための一時値で、引数ではない（0x132928 の `LDR R3,[R1,#0x18]` で上書きされる）。
- **ItemDragWindow（33896 B）**: タンス AcnlBsMenuChestPrefixF006 の +80（item_drag_window）にある。配置は次の表。
- **DragIconControl（280 B）**: タンスの +33976（単体の drag_control）と ItemDragWindow の +33520 にある。先頭 264 B が AcnlDragControlPrefixF010（ACNL-F0812 の +180 source、+184/+188 状態、+216/+220 くり返し、+260 target）、後ろ 16 B は未確認。
- **棚 AcnlChangeStockItemPrefixF006（15528 B）** の +4..+32 は状態機械（+12 Calc、+16 調整値など）。+996 out_anim、+15520 setup_done、+15524 item_index_base は既存の型のまま。
- 12 関数に prototype を付けた（Save_GetCurrentPlayer 0x2FB900 は `AcnlPlayerSave *` を返し、NULL のこともある。BsMenuChest_WaitPageOrTab 0x1C38A0 は戻り値が経路ごとにばらばらで使われないので void。複数の派生で共有される ChangeListBase_WaitInput 0x267878・ChangeRentalBase_ExitUpdate 0x2B79C4・BsSkb_*・BsMenuTab_* は `void *self`）。

ItemDragWindow の配置（Ctor 0x270110 で確かめた）:

| 位置 | 大きさ | 欄 | 根拠 |
|---|---|---|---|
| +0 | 4 | vtable（vtbl_ItemDragWindow） | Ctor |
| +4..+32 | 32 | 状態機械（+4 名前、+8 動作中、+12 Calc、+16 調整値、+20 フレーム数、+24 変化した、+28 表、+32 数） | Ctor が 0 で初期化、状態機械の関数 sub_817478 などが +0x1C から表と数を読む |
| +36 / +368 | 332×2 | Layout（ExitUpdate 0x26EC94 が書く +326 は +36 の Layout の中の欄） | Ctor |
| +700 | 1168 | ArcResAccReader×2 | Ctor |
| +1868 | 40×3 | UiAnim×3 | Ctor |
| +1988 | 4 | active_anim（UiAnim *、Ctor で 0） | Ctor |
| +1992 | 40×5 | UiAnim×5 | Ctor |
| +2192 | 876×16 | ItemDragIconNode（sub_301C7C(ItemDragIconNode_Ctor, 876, 16)） | Ctor |
| +16208 | 304×4 | PartsDragIconNode（3 個の配列 sub_301C7C(PartsDragIconNode_Ctor 0x2D0660, 304, 3)＋単体 1 個（+0x42E0）。型では 4 個の配列にまとめた） | Ctor |
| +17424 | 916×16 | 別の部品（sub_301C7C(sub_3279B0, 916, 16)） | Ctor |
| +32080 | 1440 | sub_2CE254 の部品（480 B）、sub_32F2E8、DragIconGroup×2（未分解） | Ctor |
| +33520 | 280 | DragIconControl（DragIconControl_Ctor 0x29BC78） | Ctor |
| +33816 / +33824 | 4 / 4 | 初期値 10 / -1（意味は未確認） | Ctor |
| +33841 | 1 | use_variant_nodes（0 なら +2192、1 なら +17424 の部品を使う） | Ctor で 0、SetSlotDisabled 0x26F030 が分岐 |
| +33843 | 1 | 初期値 1（意味は未確認） | Ctor |
| +33884 | — | vc_SETUPSTACK(+33884, +33846, 19) の対象 | Ctor |

各部品の +301 は無効の byte（ItemDragWindow_SetSlotDisabled 0x26F030 は +33841 が 0 なら this+0x890+876×slot、0 でなければ this+0x4410+916×slot を選び、ItemIconWidget_SetDisabled 0x2B9470 に渡す）。

## 根拠

1. **0x139FF4 の命令列**: `MOV R3,#0; MOV R1,R0; MOV R2,#4; MOV R0,R3; B loc_1328D8`。入口の R1/R2/R3 は読まれる前に上書きされるので、引数は size だけ。loc_1328D8 では R4=size・R5=align で、0x132928 の `LDR R3,[R1,#0x18]` で R3 を heap の vtbl+0x18 に上書きし `BX R3` で (heap, size, align) を渡す。途中で呼ぶ sub_3046A0・sub_139AA8・sub_136468 も入口の R3 を読まない。Heap_Alloc 0x2FD0CC（ACNL-F0766）も同じ形で、その `MOV R3,#1` も同じく捨てられる。
2. **確保の大きさの一致**: BsMenuChest_LoadStep 0x1C3BCC は `LDR R2,=0x3CA8`（15528）を 0x139FF4 に渡す（3 か所）。0x1C3C04・0x1C3C28 の後は ChangeStockItem_Ctor 0x297BDC、3 か所目 0x1C3CA4（状態 0x89）の後は ChangeStockWarehouse_Ctor 0x31C128 に渡し、結果を [R4+0x4C] に入れる。AcnlChangeStockItemPrefixF006 の大きさ 15528 と一致する（型とは独立した根拠）。
3. **BsMenuChest_Ctor 0x1C42D4** は各 Ctor が返す this に足して次の Ctor を呼ぶ（0x1C4320〜0x1C4338: +0x8468、+0x118、+0xC64）。絶対の位置は sub_270110(self+80) → DragIconControl_Ctor 0x29BC78(self+33976) → sub_5E7CBC(self+34256) → ItemSelectNameWindow_Ctor(self+37428)。+80 から +33976 までの 33896 が ItemDragWindow の大きさ、+33976 から +34256 までの 280 が DragIconControl の大きさになる。DragIconControl の 280 B は、ItemDragWindow の中で +33520 の次の欄が +33800 から始まることとも合う（独立した 2 つの根拠）。
4. **ItemDragWindow の Ctor 0x270110** が上の表のとおりに各部品の Ctor を呼ぶ。
5. **Save_GetCurrentPlayer 0x2FB900** は SaveIo_DbgIsWholeIo89A60 が 0 なら [0xAA914C] を、0 でなければ NULL を返す。Save_GetPlayerByOnlineSlot 0x2FEB60（ACNL-F0746）が自分の枠で返す物と同じなので `AcnlPlayerSave *` にした。
6. 参照のみ: g_MenuOpenState 0x949D1E の値は ACNL-F0757（1＝待機、2＝開く要求、3＝作成中）。vc_MENU_FLAGS の 0x08＝EnterStarted、0x20＝CloseRequested は ACNL-F0771。ButtonActionNode の +112 anim_a、+152 anim_b、+200 index と UiAnim +24 transform（ACNL-F0767）は既存の型のまま。

## 反証条件・未確認点

- ItemDragWindow の unknown の欄（+32080..+33519、+33800..+33840、+33842..）と DragIconControl の後ろ 16 B は未分解。
- ChangeListBase_WaitInput 0x267878 の this は棚の先頭が有力だが未確定（`void *` にした）。中で this+0xC/+0x10 のメンバ関数ポインタを呼び +0x14 を更新する、つまり内側の状態機械を 1 歩進める処理で、棚の +0xA40（2624）にある 2 つ目の状態機械の状態として走る。this が棚の先頭なら +0xC は基底の状態機械、駆動の関数が +0xA40 の部分を this に渡すなら +0xA4C（自分の状態の欄）を読むことになる。駆動の関数は確かめていない。名前の WaitInput は中身と合っていない可能性がある。
- 実機での確かめはしていない（静的解析だけ）。
