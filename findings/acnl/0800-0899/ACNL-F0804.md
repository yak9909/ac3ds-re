---
id: ACNL-F0804
aliases: []
title: "BsMenuTabの状態表は27件の名前と入口・更新PMFを持つ"
summary: "タブ+20の状態機械は27件の状態表をcalc PMFで引き、入口を即時実行する。同族の切替関数も表検索を使うがthis補正値が異なる。"
date: 2026-12-10
category: ui
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: exports+codebytes+supplied-observation
addresses: [0x8508FC, 0x81B41C, 0x81B310, 0x817154, 0x818B70, 0x81A7A0, 0x6D67F0, 0x6D7728, 0x6D783C, 0x6D76E4]
tags: ["menu"]
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: gpt-6.1-sol
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

タブの状態機械はタブ+20、表は0x8508FCの27件。各行は名前・enter PMF・calc PMFの20バイト。MEDIUM（初期化・切替命令列と独立した原本の表値）。

## 根拠

対象は acnl_jpn_v15。一次証拠は全関数書き出し（symbols_commit bc9e072a9256a96211dd2860ccbdae6983b745df）の ARM 命令列。過去コメントは根拠に数えない。抽出は _local/evidence/178/selected_functions.txt、表・文字列・vtable の原本バイトは tools/codebytes.py の read_bytes で読み _local/evidence/178/tables.json に保存した。

- 初期化0x6D7E58の0x6D7EB4〜0x6D7ECCが表と件数27を状態機械へ設定する。
- 0x81B424〜0x81B44C: sm+28から表、sm+32から件数を読む。entry+12/+16を引数calc PMFと比較し、20バイトずつ走査。
- 0x81B4C4/CCでsm+16/+12へcalcの調整語/関数を書き、0x81B51Cで対応する入口を即時BLX。一致しないPMFでは現在状態を変更しない。入口呼出中のsm+24を1、その後0へ戻す。
- 0x81B310（地図ラッパ0x6D0118などから呼ぶ）、0x817154（パスポートから呼ぶ）、0x818B70、0x81A7A0も同じ検索・保存・入口即時呼出の形。this復元の減算は前3者が0x28、0x81A7A0が0xA4、タブが0x14。単一の同じthis型とはしない。
- 書き出しに独立関数として載らない入口3箇所は原本命令語で補完した（_local/evidence/178/entry-extras.json）。0x6D666Cと0x6D6BD4はNOPから、それぞれ0x6D6670/0x6D6BD8へそのまま続く。0x6D5804はタブ+6580に0xC0をORし、末尾NOPの後に0x6D581C（BeginEnter）へ続く。独立した戻り命令を持つ空関数ではない。
- 次表はゲームの文字列をそのまま転記。全行のenter/calc調整語は0。

| index | ゲームの名前 | 名前の番地 | enter | calc |
|---|---|---|---|---|
| 0 | 待機 | 0x90b92a | 0x6d4448 | 0x6d4444 |
| 1 | タブＩＮ | 0x90b979 | 0x6d666c | 0x6d4610 |
| 2 | タブＯＵＴ | 0x90ba5c | 0x6d6bd4 | 0x6d4c88 |
| 3 | タブ選択 | 0x90b905 | 0x6d4d8c | 0x6d474c |
| 4 | メニューイン | 0x90b9c8 | 0x6d4cb4 | 0x6d4700 |
| 5 | メニュー切り替え | 0x90b897 | 0x6d62ac | 0x6d6060 |
| 6 | メニューアウト | 0x90b8e5 | 0x6d4ee8 | 0x6d4e5c |
| 7 | メニューアウト待ち | 0x90b94a | 0x6d6ac4 | 0x6d67f0 |
| 8 | 待機 | 0x90b92a | 0x6d77e0 | 0x6d7728 |
| 9 | チャット用タブ退場 | 0x90b9f3 | 0x6d6440 | 0x6d6214 |
| 10 | チャット用タブ入場 | 0x90ba40 | 0x6d5b14 | 0x6d5ab8 |
| 11 | タブ出現待ち | 0x90b966 | 0x6d72c0 | 0x6d70f8 |
| 12 | メニューアウト待ち | 0x90b94a | 0x6d78f4 | 0x6d783c |
| 13 | チャット終了待ち | 0x90b931 | 0x6d5648 | 0x6d5510 |
| 14 | 下メニュー切り替え | 0x90b894 | 0x6d7784 | 0x6d76e4 |
| 15 | もどる | 0x90b8fb | 0x6d626c | 0x6d5fb0 |
| 16 | Mydesign用タブ退場 | 0x90b9db | 0x6d77e4 | 0x6d7758 |
| 17 | Mydesign用タブ入場 | 0x90ba28 | 0x6d7228 | 0x6d70c0 |
| 18 | 地図同期タブ入場 | 0x90ba0f | 0x6d701c | 0x6d6f60 |
| 19 | 上タブをすべてイン | 0x90b9ac | 0x6d6388 | 0x6d61e8 |
| 20 | 上タブをすべてアウト | 0x90b8c6 | 0x6d6b88 | 0x6d6a98 |
| 21 | 上タブをイン | 0x90b986 | 0x6d4ff8 | 0x6d4ebc |
| 22 | 上タブをアウト | 0x90b8b0 | 0x6d5658 | 0x6d55ec |
| 23 | 下タブをイン | 0x90b999 | 0x6d5804 | 0x6d5ae8 |
| 24 | メニュー終了まで待機 | 0x90b912 | 0x6d73a8 | 0x6d7194 |
| 25 | 画像投稿 | 0x90ba6c | 0x6d6b18 | 0x6d68a0 |
| 26 | ランダムマッチ帰還 | 0x90b878 | 0x6d6f90 | 0x6d6c4c |

- 同名の状態と、名前の付け方（関数名は状態番号でなく役割で分ける。全関数書き出しと IDB の参照で確認）:
  - 状態7のcalc 0x6D67F0は、状態18のcalc 0x6D6F60（MapSyncTabsInUpdate）が off_8507FC 経由で移る先。入口0x6D6AC4（MenuOutWaitEnter）と対にして `BsMenuTab_MenuOutWaitUpdate` とする（旧名 TabsInFinishUpdate は F0756 の名前。表の役割「メニューアウト待ち」に合わせて改めた）。
  - 状態8（待機）は、タブ選択0x6D474Cの選択結果が2のとき off_8507AC 経由で入る（0x6D4A3C〜0x6D4AC0）。calc 0x6D7728は dword_949D98 が0になるのを待ってタブ選択へ戻り、入口0x6D77E0は空。状態0（0x6D4444、何もしない待機）と分けて `BsMenuTab_WaitBeforeTabSelectEnter/Update` とする。dword_949D98 の意味は未確認。
  - 状態12（メニューアウト待ち）の入口0x6D78F4は、g_BsMenuMgr+0x1E4 が0なら MENU_FLAGS の0x01を落とし0x02を立てる。calc 0x6D783Cは状態7と同じく UpdateEnter と0x02を待つが、MenuFlowの完了通知は kind7 だけで、+0x568/+0x6EC の0x08を落とし +0x10B4/+0x1238 に sub_2E016C を呼ぶ。状態7と分けて `BsMenuTab_MenuOutWaitKind7Enter/Update` とする。この状態へ移す参照元は見つかっていない。
  - 状態14（下メニュー切り替え）は、チャット終了待ち0x6D5510が off_8507EC 経由で入る（0x6D5590）。入口0x6D7784は選択欄+6427が6/7なら+6580に0x40/0x80を立て、BeginExitの後 MENU_FLAGS に0x20（終了要求）を立てる。calc 0x6D76E4は UpdateExit と Menu_IsIdleAndEmpty を待ち、タブ+0x618 の ButtonActionControl_ClearDecided（0x2F72C4）で決定を消してからタブ出現待ち（状態11）へ移る。状態5の既存名 LowerMenuSwitch と分けて `BsMenuTab_ChatEndMenuCloseEnter/Update` とする。

## 反証条件・未確認点

全状態の実機追跡ではない。表中の同名状態（待機0/8、メニューアウト待ち7/12）は別のPMFを持つ。用途で付けた既存名は、状態表の名前と異なっても置換しない（例外は表の役割に合わせた 0x6D67F0）。状態8/12/14 の旧名 State8/12/14 は同じ #178 で付けた番号だけの仮の名前で、用途名ではないので役割の名前へ改めた。状態8の待つ dword_949D98、状態12の入り口、sub_2E016C の役割は未確認。
