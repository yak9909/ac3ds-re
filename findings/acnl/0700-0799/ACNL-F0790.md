---
id: ACNL-F0790
aliases: []
title: "BsSkbの公開ポインタは初期化完了時に自身を指しReleaseで消える"
summary: "0x94A654はBsSkbの初期化完了時に自身が公開されReleaseで0になるポインタである。親ChatWindowはこの参照の0化を待って破棄へ進む。"
date: 2026-12-08
category: ui
build: acnl_jpn_v15
confidence: MEDIUM
tool: exports+idalib
addresses: [0x94A654, 0x57E72C, 0x57F944, 0x1938D0, 0x193764]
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

0x94A654を `g_BsSkb`、型を `void *` とする。指定されたIDB作業コピーには既存の `BsSkb` 型がなく、未解析のレイアウトを新設しないためポインタ型だけを付ける。初期化完了からReleaseまで公開される生存キーボード自身の4 byteの参照である。キーボードの参照が0になっても、親チャットの退場完了とは限らない。
確度MEDIUM（初期化時の公開、Releaseでの解除、独立した親の待ち処理の静的根拠。今回実機追試なし）。

## 根拠

対象acnl_jpn_v15。一次資料は全関数書き出しのARM命令と疑似C、索引のsymbols_commitは0544ce4a718860cc55ba7aefcd0800418d8f51c8。旧コメントとxrefのkindsは一次根拠に数えない。

- 書き手 `BsSkb_InitStep` 0x57E72C のcase4: 自身+168へ文字列BsSkbを設定し、状態を設置した後、0x57F6D4〜0x57F6D8で公開先をロードして自身R4をSTRする。疑似Cもdword_94A654=a1を示す。生成要求時点から常に公開済みと解釈しない。
- 書き手 `BsSkb_Release` 0x57F944: 0x57FDB4〜0x57FDBCで同じ公開先へwordを保存し、疑似Cはdword_94A654=0を示す。その後MenuFlagsの終了関連bitを解除する。
- 読み手 `ChatWindow_WaitKeyboardGone` 0x1938D0: 0x1938D0〜0x1938E0は公開先をLDRしてCMP0、非0なら戻り、0のときだけ親のActor_RequestDestroyへ分岐する。
- 読み手 `ChatWindow_ConsumeInputResult` 0x193764は親+220の子参照とこの公開ポインタの両方を検査する。親の参照欄と公開ポインタは別物である。

F0489のBsSkb自身の公開、F0781の子Releaseと親破棄の分離、F0788の終了経路と整合する。既存記録の訂正ではない。
構造体の全体レイアウトをこのポインタの証拠だけから定義しない。

## 反証条件・未確認点

実機の生成・解放順序、すべての画面種別、ChatBound側との照合は今回未確認。
BsSkbの全体サイズ・未解析メンバーは断定しない。親actorやメニューリストの消失をこのポインタ単独から判定しない。
