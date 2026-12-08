---
id: ACNL-F0789
aliases: []
title: "メニュー共有入力結果はチャット・カタログ・時計設定に使われる"
summary: "0x949D3Bは複数画面の共有入力結果・通知byteである。カタログ要求2・終了0/1、時計の結果46との組合せ、キーボードからタブへの通知に使われる。"
date: 2026-12-08
category: ui
build: acnl_jpn_v15
confidence: MEDIUM
tool: exports+idalib
addresses: [0x949D3B, 0x57B778, 0x6D5510, 0x6D5FB0, 0x6D1BBC, 0x21CF20, 0x28C5C0]
tags: ["menu", "keyboard", "chat"]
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

0x949D3Bを `g_MenuInputResult`、型を `unsigned char` とする。チャット、カタログ、時計設定などが共有する入力結果・通知の1 byteである。値の意味は画面と処理段に依存するため、boolやチャット専用のenumにはしない。
確度MEDIUM（キーボード・カタログの書き手とタブ・時計の独立した読み手を静的に確認。今回の実機追試なし）。

## 根拠

対象acnl_jpn_v15。一次資料は全関数書き出しのARM命令と疑似C、索引のsymbols_commitは0544ce4a718860cc55ba7aefcd0800418d8f51c8。過去コメントとxrefのkindsは一次根拠に数えない。

- 書き手 `BsSkb_Wait_Calc` 0x57B778: 0x57B79Cで通知先をR10に取得。2ボタンindex0の枝0x57B8BC〜0x57B8CCはkeyboard+4424が非0のときだけbyte 0をSTRBNE。親への結果1の通知（0x57B8D8）はこの条件の外にある。別枝0x57B988〜0x57B9A0も同じ欄を検査し、非0ならkeyboard+1424が指す制御+920に対するsub_71E37Cの返値をSTRBする。単一の取消フラグではない。
- 書き手 `vc_CFUNCTION` 0x6D1BBC: カタログのMenu_RequestOpen成功後だけ、0x6D1C00でR2=2、0x6D1C0Cで通知byteへSTRB。要求受付時の値2を確認。
- 書き手 `BsMenuCatalog_End` 0x21CF20: 決定indexが1なら0x21D038で1、それ以外なら0x21CF5Cで0をSTRB。0x21CF38が通知先、0x21CF44/48が書込み値1/0を準備する。
- 読み手 `BsMenuTab_WaitChatEndUpdate` 0x6D5510: 0x6D5528〜0x6D553Cが通知byteをLDRBし0を検査。0なら0x6D55B4〜0x6D55CCで `BsMenuTab_ChatReturnUpdate` 0x6D5FB0へ進む。非0ならtab+1560の決定を待ち、別の出口へ進む。
- 0x6D5FB0自体は通知byteを再読せず、0x6D5FB8〜0x6D5FCCでタブ退出完了とMenu_IsIdleAndEmptyを両方待つ。従ってbyte 0は全画面の解放・復帰完了ではない。
- 読み手 `BsMenuSetupTime_Update` 0x28C5C0: 0x28C640の結果コード46の検査と0x28C658〜0x28C660のLDRB/CMP1を満たす枝がTime_SetFromDate/Time_StoreToSave（0x28C69C/0x28C6A8）を呼ぶ。

F0785の追加書き手一覧およびF0788のチャット通知契約と整合する。既存記録の訂正ではない。

## 反証条件・未確認点

全画面の全値の意味、別名ポインタ経由を含む全書き手、実機での同時通知の順序は未確認。
値0/1/2を全画面で同じ意味のenumとして扱う根拠はない。結果コード46は別の欄の値であり、このbyteの値ではない。
