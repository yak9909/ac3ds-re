---
id: ACNL-F0805
aliases: []
title: "通常の下画面復帰はタブ状態18へ合流し、待機への置換で地図生成も止まる"
summary: "通常の命令2・メニューアウト・チャット終了・メニュー終了監視は状態18へ合流する。チャット終了の遷移を待機へ置換した実機では退場済みの下画面が静止した。"
date: 2026-12-10
category: ui
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: exports+codebytes+supplied-observation
addresses: [0x6D3F04, 0x6D4E5C, 0x6D5AB8, 0x6D7194, 0x6D701C, 0x6D6F60, 0x850754]
tags: ["menu", "map", "chat"]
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

通常フィールドの4経路は状態18（地図同期タブ入場）へ合流する。MEDIUM（4経路の参照元と遷移の静的命令列）。チャット終了時の置換と命令2による復帰には提供実機観察があるが、生のログが添えられないので確度には数えない。全経路・全部屋の実測ではない。

## 根拠

対象は acnl_jpn_v15。一次証拠は全関数書き出し（symbols_commit bc9e072a9256a96211dd2860ccbdae6983b745df）の ARM 命令列。過去コメントは根拠に数えない。抽出は _local/evidence/178/selected_functions.txt、表・文字列・vtable の原本バイトは tools/codebytes.py の read_bytes で読み _local/evidence/178/tables.json に保存した。

- _local/evidence/178/state18-xrefs.tsv: off_850754の参照元は0x6D3F04、0x6D4E5C、0x6D5AB8、0x6D7194の4関数。
- 命令2の通常枝0x6D40CC、MenuOutUpdateの0x6D4EA8、ChatTabsInUpdateの0x6D5AD8、WaitMenuEndUpdateの0x6D7214がcalc0x6D6F60のPMFへChangeStateする。
- 0x6D701C入口は、部屋フラグ4があり0x10000000が無ければ地図命令1、それ以外ならflagsの0x06を落とし0x01を立てる。続いて部屋命令1、manager+508=14、sub_58BA10(sub_583554(),33)、タブ+6422=0。
- sub_583554の0x583554/58はLDR R0,=0x984030; BX LR。従って上記第1引数は0x984030である。
- 0x6D6F60は0x01を待ち状態7へ。0x6D68A0後半・0x6D6C4Cの復帰は別の小状態を持ち、命令2の0x4000/0x20000000部屋分岐もこの合流の対象外。
- 実機: 2026-12-10 司令塔の GDB アタッチ・gohan の実装での利用者の実機確認。チャット終了時の状態18への切替を待機0へ替えると、下画面は退場したまま静止し地図の自動生成も無かった。その後命令2で待機→18→…→タブ選択へ復帰した。出所は _local/task/request.md。

## 反証条件・未確認点

提供観察のフレーム単位ログは今回未添付。全部屋・全終了経路で自動生成が存在しないとは言わない。既存地図・通信帰還・画像投稿は条件が異なる。F0771/F0772/F0780/F0788への実測追加であり既存の静的結論を撤回しない。
