（ワーカーの最終の返答を司令塔が保存した）
DONE_WITH_CONCERNS

名前・型・コメントを付けた IDB の作業用コピーは保存済みで、symbols への書き出しに全部出ることを確かめました。audit と `kb.py lint` は問題もエラーもありません。**コミットはしていません。** ワーカーの規則で git を禁じられているため、コミットは司令塔でお願いします。

## 未確認点
- 実測は一度もしていません。確度はすべて静的解析によります。
- 0x139FF4 は 0x1328D8 の正体がわからないので LOW とし、名前は付けずコメントだけ入れました。
- BsMenuItem の +7908・+41768・+41780 は意味がわからず、`unk` の欄にしています。
- name_window の大きさが、根拠によって 1262 B と 1260 B で食い違っています。どちらが正しいかは決めていません。
- 0x9580E0 の名前 `g_KeyboardGuiStateBase` は、+1 と +6 の使い方から付けた名前です。区画の全体は見ていません。
- NetGameMgr の +0x132AD の旗が何を意味するかはわかりません。名前を `GetFlag132AD` にしたのはそのためです。
- `Item_GetSellPrice`（0x305688）の戻り値を int にしました。以前の IDB では `const ItemParamRecord*` でした。値段として使われていることは確かめましたが、ほかの呼び出し元は全部は見ていません。
- prototype の表のうち、次の物には型を付けていません。どれもすでに `int a1` などの型を持っています。
  - ItemSelectWindow_IsIdle・DragIconGroup_Setup・Time_StoreToSave・ItemDragWindow_SetSlotDisabled
  - BsMenuChest_WaitPageOrTab・ChangeListBase_WaitInput・ChangeRentalBase_ExitUpdate・ItemDragWindow_ExitUpdate
  - BsMenuTab_WaitChatEndUpdate・BsMenuTab_WaitChatTabsEnter・vc_ACSYSTEM_DATA2

## 迷った判断
- 0x9864FC は、名前の無い 1 バイトの領域だったため、書き出しの道具がコメントを拾いませんでした。そこで `unsigned int`（4 B、0x986500 の手前まで）のデータ項目に作り直しました。
- 0x9864FC の書き出しの行は、前回の空の `refs` がそのまま引き継がれます。そのため `symbols/acnl_jpn_v15/globals/00900000.csv` の 1 行に、手で `ACNL-F0812` を入れました。
- `BsMenuItem_Dispose` の戻り値を int にしました（void かもしれません）。
- ItemSelectSystem は、既存の型 AcnlItemSelectSystemPrefixF010・AcnlItemSelectRowF010 が旧版の使う欄（+12・+16・行 +168）を覆っています。そのため新しい型は作らず、F0812 にその旨を書き足しました。器にあたる行 +8 だけは型がありません。
- 索引が古いと警告されたので、`kb.py index` で作り直しました。

## 依頼の範囲外の変更
- 0x75D804 に `NetGameMgr_GetFlag132AD` の名前と型を付けました。0x300914 が呼ぶ先だからです。
- `kb.py index` で、生成物の索引（24 ファイル）を作り直しました。

## 使ったゲームの事実
すべて静的解析で、確度は MEDIUM です（0x139FF4 だけ LOW）。

| 番地 | 名前 | 根拠 |
|---|---|---|
| 0x815E8C | BsMenuItem_ChangeState | 状態機械の calc を差し替える |
| 0x19CB74 | BsMenuItem_WaitInput_Calc | 入力を待つ状態の calc |
| 0x19ED80 | BsMenuItem_SelectWindowDecide_Calc | 選ぶ窓で決めたあとの処理 |
| 0x305688 | Item_GetSellPrice | 売値の計算 |
| 0x300914 | NetGame_GetFlag132AD | g_NetGameMgrPtr の +0x132AD を読む |
| 0x75D804 | NetGameMgr_GetFlag132AD | 同上 |
| 0x29B364 | DragControl_FinishDrag | ドラッグを終える |
| 0x2F6E40 | ButtonActionControl_ResetAllButtons | ボタンを全部戻す |
| 0x9864FC | g_MenuScreenList | Menu_* の 12 関数が使う。先頭は +4（0x986500、ACNL-F0757） |
| 0x9863E4 | g_MenuScreenIdTable（u16[140]） | MenuID から画面番号への表。sub_787004 が書く |
| 0x948486 | g_OpeningScreenId（u16） | UiScreen_OpenById 0x528C60 が入れ、開いたあと -1 に戻す |
| 0x9580E0 | g_KeyboardGuiStateBase | TextInput_PublishResult・g_guiButtonsBusy・sub_4FD73C |

- 型 BsMenuItem（41784 B）・TextManager（160 B）の欄は F0812 にあります。TextManager の vtable は 0x8FDAB4 です。
- 0x19BFB0 は BEQ（0x0A000017）で、「じめんにおく」を飛ばします（Item_CanPlaceHere、room!=0x73）。0x19C150 も BEQ（0x0A000009）で、「たべる」を飛ばします（sub_767798、room!=0x77）。どちらも NOP にすると、その項目が常に出ます（F0813）。

---

## 続きの実行の報告（2026-12-15T02:49:07+09:00）

DONE

## 未確認点
- 4 つの関数（0x19ED80・0x300914・0x305688・0x815E8C）の line コメントには、F0812 の文を残しています。repeatable は「元の Vapecord の 3 行＋改行＋F0812 の文」に戻しました。F0812 の文が line と repeatable の両方に出る形は、ほかの F0812 の関数と同じです。この重なりを残してよいかは、まだ確かめていません。
- `line,item` だけのコメントが、ほかに 4 か所あります（0x105AE2・0x5984E8・0x62D500・0x691BD4）。前回の差分には出ておらず、今回の作業より前からあったと考えられるので、触っていません。

## 迷った判断
- 元の文は git を使わずに復元しました。出どころは前のセッションの書き出しの差分（`-` 行）と、`_local/builds/acnl_jpn_v15/export/`（data.txt）の 2 つです。
- 0x9863E4 の 2〜7 行目の行頭にある空白 2 つは、元の文の一部と判断して残しました。根拠は、export_all.py が行頭に「`  ; `」を付けて出すことと、data.txt の各行がこの記号のあとにさらに空白 2 つで始まることです。
- 5 か所の `item`（0x17E6A0・0x2FFD7E・0x33F43C・0x33F514・0x6FE998）は、意図して付けたものではありません。ItemID などの型を付けた時の副作用と判断して、消しました。
- set_comments では line と repeatable を分けて書けません。そのため、IDB の作業用コピーを idalib の Python で直接開いて書き込みました（スクリプトは `_local/evidence/187/fix_comments.py`）。書き込む前に、今の文が想定どおりであることを assert で確かめています。書き出しの CSV でも、元の文が先頭に戻り、新しい文がその後ろに来ていることを確かめました。
- コミットはしていません（ワーカーの規則によります）。

## 依頼の範囲外の変更
- なし

## 使ったゲームの事実
- 今回は新しい事実を使っていません。コメントを元に戻し、すでにある F0812・F0813 の文を後ろに足しただけです。

---

## 続きの実行の報告（2026-12-15T07:39:54+09:00）

DONE_WITH_CONCERNS

指摘の 8 点は、IDB の作業用コピー・symbols・F0812・F0813 で直しました。`audit` と `kb.py lint` はエラーなしで通りました。コミットはしていません。ワーカーは `git` を使えない決まりなので、コミットは司令塔でお願いします。

## 未確認点
- すべて静的解析だけで、実機では確かめていません。
- 文字 0xF・0x15・0x16・0x31 の中身を、文字の表で引いていません。このため、どれが「じめんにおく」かは確かめられていません。F0813 と 0x19BFB0 のコメントにも、そう書きました。壁掛けの組の動作 R9 の値も決めていません。
- BsMenuItem の +216 は Player_PlantFlower の戻り値で、-1 なら失敗の段へ進みます。+220 には、+216 が -1 のとき 28 が入ります。この 28 が何の番号かは分かっていません。
- +212 を「品名の窓に出す枠の番号」とするのは、使われ方からの推定です。
- sub_7239AC は持ち物の旗（player+0x6C10 の 1 B）を返します。各ビットの意味は分かっていません。
- 次の 3 つは部分型のままです。
  - script_ChoiceStandardItem: 中の ItemSelectWindow は本当は 2832 B ですが、型は既存の 1484 B の部分型を使いました。
  - ItemDragWindow: 型は立てず、BsMenuItem の中に先頭 33520 B をバイト配列で置きました。
  - DragIconControl: AcnlDragControlPrefixF010（264 B）に、残り 112 B を足しました。
- CellPhoneKeyCycle は 44 B の部分型です。確かめた欄は +4・+0x24・+0x28 だけです。

## 迷った判断
- 名前は、既にある `vtbl_script_ChoiceStandardItem` に合わせて、`script_ChoiceStandardItem` と `script_ChoiceStandardItem_Ctor` にしました。
- DragIconControl の型として、既存の `AcnlDragControlPrefixF010` を名前を変えずに使いました。ほかの記録や関数で使われているためです。
- 戻り値の型は IDB では変えず、記録で確度を LOW にしました。対象は SelectWindowDecide_Calc の unsigned、vc_LOADICON の int、BsSkb_Wait_Calc の int の 3 つです。どれも戻り値が尾呼び出しや直前の呼び出しの値で、決めきれません。
- TextManager +40 の名前を `romaji_commit_extra` にしました。ローマ字の確定で増える文字数として使われているためです。

## 依頼の範囲外の変更
- 既存の legacy の関数 3 つも DragIconControl_* に改名しました。0x29BC24 AppendIconGroup、0x71A23C GetTargetIndex、0x71A288 GetSourceIndex です。依頼の 4 で求められた名前の統一に合わせたものです。
- 新しく名前を付けた関数が 3 つあります。0x270110 ItemDragWindow_Ctor、0x29BC78 DragIconControl_Ctor、0x5E7CBC script_ChoiceStandardItem_Ctor です。

## 使ったゲームの事実
- BsMenuItem の中の物の配置（MEDIUM）。根拠は BsMenuItem_Ctor 0x1A0214 です。
  - 0x1A0284・0x1A0290 で、script_ChoiceStandardItem_Ctor を +224 と +3396 に呼ぶ。
  - 0x1A029C で、ItemSelectNameWindow_Ctor を +6568 に呼ぶ。
  - 0x1A031C で、ItemDragWindow_Ctor を +7872 に呼ぶ。
- script::ChoiceStandardItem は 3172 B（MEDIUM）。0x5E7CBC で vtable 0x9036D8（RTTI N6script18ChoiceStandardItemE）を置き、+0xDC に ItemSelectWindow を作ります。
- ItemSelectNameWindow は 1262 B 以上（MEDIUM）。ItemSelectNameWindow_Ctor 0x31E2B0 が、0x31E330・0x31E334 で +0x4EC・+0x4ED に書きます。+7828 は別の欄ではなく、窓の +0x4EC です。
- ItemDragWindow は 33896 B（MEDIUM）。0x270110 の 0x270214 で、DragIconControl_Ctor を +0x82F0 に呼びます。DragIconControl は vtable 0x8EABB8（RTTI 15DragIconControl）です。
- BsMenuItem_ChangeState 0x815E8C の呼び出しは 120 件・77 関数で、全部が Rx+0xA4 を渡します（MEDIUM）。
- Item_GetSellPrice（MEDIUM）
  - 参照 36 件のうち 1 件は 0x305684 からの流れ込みで、呼び出しは 35 件です。35 件すべてで、戻り値を数として使っていることを確かめました。
  - 0x6BAF10 の 1 件だけは、符号なしの比較です。
- TextManager_SetText は int を返し、いつも 1 です（0x5226E0、MEDIUM）。
- TextManager +0x84 は、携帯電話式のキー入力の物へのポインタです（MEDIUM）。0x5221C4・0x5224B8・0x522574 で確かめました。
- 0x19BFB0 の BEQ は、置く系の項目の塊の全体を飛ばします（MEDIUM）。
  - Item_CanPlaceHere の引数は (this+0x1EC0, 品物, sub_7239AC の値) です。
  - 動作 0x2A と組なのは文字 0x31 です。
  - 部屋が 0x73 のときは、この手前で同じ 0x19C014 へ飛びます。

## 訂正の提案
- docs/glossary.md:164 にある DragControl の行は、DragIconControl に直すのがよいと考えます。
- 型 `AcnlDragControlPrefixF010` も、いずれ DragIconControl に改名することを提案します。
