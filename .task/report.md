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
