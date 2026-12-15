（ワーカーの最終の返答を司令塔が保存した）
DONE_WITH_CONCERNS

0x139FF4 に名前と型を付け、残りの 12 関数にも prototype を付けました。タンスの部品とドラッグの制御は新しい型にし、棚の状態の欄も型に入れました。IDB の作業用コピーに保存して symbols に書き出してあり、記録は ACNL-F0814（MEDIUM）です。`kb.py lint` と `audit.py` はどちらもエラー 0 件で通りました。書き出しの前後を比べると、関数は依頼した 13 件の型と名前だけ、型は AcnlBsMenuChestPrefixF006・AcnlChangeStockItemPrefixF006・DragIconControl・ItemDragWindow の 4 つだけが変わっていました。

## 未確認点
- 0x139FF4 が共通の確保 0x1328D8 に渡す第 4 引数 R3 の意味が分かりません。0x139FF4 は 0、Heap_Alloc 0x2FD0CC は 1 を渡します。
- ItemDragWindow に、まだ分けていない欄が残っています（+32080..+33519、+33800..+33840、+33842 以降）。+33816 と +33824 の初期値（10 と -1）、+33843 の初期値（1）の意味も分かりません。
- DragIconControl の後ろ 16 B（+264..+279）の中身が分かりません。
- ChangeListBase_WaitInput 0x267878 の this が、派生の先頭か、その中の基底の部分（例: +2624）かを確かめていません。そのため `void *self` にしました。0x2B79C4・BsSkb_*・BsMenuTab_* も、基底クラスの関数として `void *self` にしています。
- 実機では確かめていません（静的解析だけ）。

## 迷った判断
- `[ACNL-F0814]` のコメントは 0x139FF4 と 0x2FB900 にだけ入れました。ほかの 11 関数には「IDA-gpt-6-F00x」などの既存のコメントがあり、上書きを避けました。このため、その 11 関数は symbols の記録の欄が空のままです。
- 入れた 2 つのコメントは、symbols では関数のコメントではなく line と repeatable として出ました。
- 0x139FF4 の symbols の記録の欄が ACNL-F0812 から ACNL-F0814 に替わりました。F0812 が名前の無い関数として挙げ、F0814 で名前を付けたためです。
- 0x57B238（BsSkb_RequestClose、F0809）は symbols に名前が既にあったので、改名せず prototype だけ付けました。
- ItemDragWindow の部品の配列は、個数の根拠（sub_301C7C の第 3 引数 16 など）はありますが、要素の型は付けずに byte 配列のままにしました。
- 索引が古いという lint の警告は残っています。`kb.py index` は record-finding の手順に無いので実行していません。

## 依頼の範囲外の変更
- 無し。

## 使ったゲームの事実
- **0x139FF4 = Heap_AllocDefault(size)**（MEDIUM）
  - 命令列は `MOV R3,#0; MOV R1,R0; MOV R2,#4; MOV R0,R3; B 0x1328D8` です。heap が NULL のときは sub_3046A0（今のヒープ）を使います。
  - 呼び出し元 BsMenuChest_LoadStep 0x1C3BCC は、0x3CA8＝15528 を渡します（0x1C3C04・0x1C3C28・0x1C3CA4）。この大きさは AcnlChangeStockItemPrefixF006 と一致します。
  - 結果は ChangeStockItem_Ctor 0x297BDC（menu 137 なら 0x31C128）に渡され、[R4+0x4C] に入ります。
- **BsMenuChest_Ctor 0x1C42D4**（MEDIUM）
  - 0x1C4320〜0x1C4338 で、各 Ctor が返す this に足して次の Ctor を呼びます。
  - 呼ぶ相手は +80 の ItemDragWindow、+33976 の DragIconControl_Ctor 0x29BC78、+34256 の sub_5E7CBC、+37428 の ItemSelectNameWindow_Ctor です。
  - ここから ItemDragWindow は 33896 B、DragIconControl は 280 B と分かります。
- **ItemDragWindow の Ctor 0x270110**（MEDIUM）
  - 部品の配列: +2192 は 876 B×16、+17424 は 916 B×16、+16208 は 304 B×4。
  - +1988 は active_anim、+33520 は DragIconControl。
  - 280 B は、+33520 の次の欄が +33800 から始まることとも合います（上の Ctor とは独立した根拠）。
- **ItemDragWindow_SetSlotDisabled 0x26F030**（MEDIUM）
  - [this+0x8431]（+33841）が 0 なら this+0x890+876×slot、0 でなければ this+0x4410+916×slot を選びます。
  - 選んだ部品を ItemIconWidget_SetDisabled 0x2B9470 に渡します。
- **Save_GetCurrentPlayer 0x2FB900**（MEDIUM）: [0xAA914C] を返します。Save_GetPlayerByOnlineSlot 0x2FEB60（F0746）が自分の枠で返す物と同じです。
- **参照だけの事実**
  - g_MenuOpenState 0x949D1E（F0757、格付け A）: 1＝待機、2＝開く要求、3＝作成中。
  - vc_MENU_FLAGS（F0771）: 0x08＝EnterStarted、0x20＝CloseRequested。
  - node の +112・+152・+200、drag_controls の +180〜+260、棚の +996・+15520・+15524 は既存の型のまま使いました。

## 訂正の提案
- 旧版の g_MenuOpenState の解釈「1＝失敗、2＝閉じる途中」は、F0757 の「1＝待機、2＝開く要求」と合いません。派生の移植で旧版の解釈を使っていれば、F0757 に合わせて直す方がよいです。
