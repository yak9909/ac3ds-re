---
id: ACNL-F0806
aliases: []
title: "タブ状態7の終了処理は入力欄・MenuFlow・終了要求を整えてタブ選択へ進む"
summary: "状態7はタブ入場完了と0x02を待ち、入力欄・MenuFlow完了・0x20解除・選択欄を更新する。同じ後始末を伴う外部遷移は持ち物終了時の実機でも成立した。"
date: 2026-12-10
category: ui
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: exports+codebytes+supplied-observation
addresses: [0x6D67F0, 0x6D474C]
tags: ["menu", "inventory"]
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

状態7を通らずタブ選択へ移すだけでは、状態7の後始末は実行されない。MEDIUM（後始末の静的命令列と ChangeState の静的命令列）。持ち物終了時に同じ後始末を伴わせた提供実機観察もあるが、生のログが添えられないので確度には数えない。

## 根拠

対象は acnl_jpn_v15。一次証拠は全関数書き出し（symbols_commit bc9e072a9256a96211dd2860ccbdae6983b745df）の ARM 命令列。過去コメントは根拠に数えない。抽出は _local/evidence/178/selected_functions.txt、表・文字列・vtable の原本バイトは tools/codebytes.py の read_bytes で読み _local/evidence/178/tables.json に保存した。

- 0x6D67F8〜0x6D6814がUpdateEnter完了とflags&0x02を待つ。
- 0x6D6820/24がタブ+4493/+4881へ1。0x6D682C〜54はMenuFlow kind7ならSignalKind7Complete、そうでなくkind13ならSignalKind13Complete。
- 0x6D6858〜6Cが0x20を解除。0x6D6878/80が+6422=1、+6427=0xFF。0x6D688Cがタブ選択0x6D474Cへ遷移。
- ChangeState0x81B41Cは新しい入口を呼ぶが、旧状態の終了処理は呼ばない。
- 実機: 2026-12-10 司令塔の GDB アタッチ・gohan の実装での利用者の実機確認。上記後始末を外部から行いタブ選択へ移す経路が、持ち物を開いた経路でも動いた。出所は _local/task/request.md。ここではゲームの更新対象と観察結果だけを記録する。

## 反証条件・未確認点

実機報告に後始末各欄を一つずつ省いた比較は無い。各欄が単独で必要十分とは言わない。入退場アニメ途中・MenuFlow全種・任意の画面への一般化は未確認。F0772/F0788の通知と完了の区別に実測を追加する。
