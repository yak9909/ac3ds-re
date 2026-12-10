---
id: ACNL-F0809
aliases: []
title: "コメント入力の親は結果通知からキーボードを閉じ、子消滅後に終了する"
summary: "BsMenuInputCommentは入力結果1/2を受け、自分で子キーボードを閉じて消滅を待つ。キーボードだけの閉鎖では親とパスポートのComment待ちが残る。"
date: 2026-12-10
category: ui
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: exports+codebytes+supplied-observation
addresses: [0x2DA198, 0x2DA304, 0x2DA460, 0x2DA47C, 0x25C81C, 0x9499EA, 0x9580E1, 0xAD0278, 0x522D40, 0x57B778, 0x57B238]
tags: ["menu", "keyboard"]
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

キーボードの閉鎖要求と、呼び出した親への入力結果通知は別の契機。MEDIUM（親・子・パスポートの静的命令列）。ソパカのコメント入力の提供実機観察もあるが、生のログが添えられないので確度には数えない。

## 根拠

対象は acnl_jpn_v15。一次証拠は全関数書き出し（symbols_commit bc9e072a9256a96211dd2860ccbdae6983b745df）の ARM 命令列。過去コメントは根拠に数えない。抽出は _local/evidence/178/selected_functions.txt、表・文字列・vtable の原本バイトは tools/codebytes.py の read_bytes で読み _local/evidence/178/tables.json に保存した。

- ctor0x2DA47Cがvtbl_BsMenuInputCommentを設定。初期化0x2DA198はword_88163A=574をUiScreen_OpenByIdへ渡し子を+200へ保持（0x2DA2BC/C0）、byte_9499EA=1（0x2DA2C8）。
- 更新0x2DA304は+204==1ならg_BsSkb==0を待ちActor_RequestDestroy(this)（0x2DA348〜5C）。それ以外ではbyte_9580E1を検査し、dword_AD0278が2なら決定処理、1なら取消枝へ進む。
- 決定枝0x2DA3F4〜40C、取消枝0x2DA424〜43Cは子+200のvt+68を呼び、+204を加算して1にする。子側実体は0x57B238の閉鎖要求。
- 解放0x2DA460がbyte_9499EAを0にする。パスポートComment calc0x25C81Cは0x25C824〜30で同byteが0になるまで待つ。
- TextInput_PublishResult0x522D40はready byte_9580E1を第1引数へ更新し、第1引数非0かつ第2引数!=-1のとき結果dword_AD0278も更新する。
- BsSkb_Wait_Calc0x57B778の取消枝0x57B8BC〜D8は+4424!=0ならg_MenuInputResult=0とし、条件の外でTextInput_PublishResult(1,1)を呼ぶ。この入力待ちは0x20を見ない。0x20を読む通常チャット親との区別はF0787/F0788。
- 実機: 2026-12-10 司令塔の GDB アタッチ・gohan の実装での利用者の実機確認。ソパカのコメント入力中に子vt+68を直接呼ぶと子だけ閉じ、親が残ってパスポートはCommentで停止。取消結果TextInput_PublishResult(1,1)とg_MenuInputResult=0を知らせると親が子を閉じて片付き、その後0x20でパスポートも閉じた（利用者の実機でpass）。出所は _local/task/request.md。

## 反証条件・未確認点

全キーボード呼出元を網羅した一般則ではない。確認した親はBsMenuInputComment、既存の通常チャット親はF0787/F0788。g_MenuInputResult=0のコメント入力単独での必要性を分離した実機比較はない。結果の全値・全入力段の即時取消は未確認。
