---
id: ACNL-F0807
aliases: []
title: "カタログは終了要求0x20で破棄され、取消相当の結果を親へ返す"
summary: "カタログの更新は0x20で破棄を要求する。カタログ機から開いた実機では取消と同じ会話へ進み、0x20は残った。"
date: 2026-12-10
category: ui
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: exports+codebytes+supplied-observation
addresses: [0x21CC10, 0x21CF20, 0x8489C8]
tags: ["menu", "catalog"]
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

0x20はカタログにも届く終了要求である。MEDIUM（更新・終了の静的命令列と原本の状態表）。カタログ機からの提供実機観察もあるが、生のログが添えられないので確度には数えない。消費時に必ず自分で0x20を下ろす契約ではない。

## 根拠

対象は acnl_jpn_v15。一次証拠は全関数書き出し（symbols_commit bc9e072a9256a96211dd2860ccbdae6983b745df）の ARM 命令列。過去コメントは根拠に数えない。抽出は _local/evidence/178/selected_functions.txt、表・文字列・vtable の原本バイトは tools/codebytes.py の read_bytes で読み _local/evidence/178/tables.json に保存した。

- 0x21CC18〜34: vc_MENU_FLAGSの0x20を検査しActor_RequestDestroy(this)後、2を返す。
- End0x21CF20は決定index1ならg_MenuInputResult=1、それ以外は0。byte_949D23=1を通知する（0x21CF5C、0x21D038など）。
- 初期化0x21C928〜が状態表0x8489C8と件数15を設定する。次表は原本の名前とPMF。
- 実機: 2026-12-10 司令塔の GDB アタッチ・gohan の実装での利用者の実機確認。カタログ機から開いたカタログに0x20を立てると閉じ、取消と同じ「ご利用ありがとうございました」の会話へ進んだ。flagsは0x84→0xA4のまま残った。出所は _local/task/request.md。
- 同実機でタブのcalcはゲーム自身の待機0x6D4444。タブの27状態と11ボタンにカタログの項目は無く、カタログactorは別の状態表を持つ。

| index | ゲームの名前 | 名前の番地 | enter | calc |
|---|---|---|---|---|
| 0 | 待機処理 | 0x90a99c | 0x21ac68 | 0x21ac64 |
| 1 | 選択入場 | 0x909a2a | 0x21bf20 | 0x21be08 |
| 2 | 選択退場 | 0x909a02 | 0x21c430 | 0x21c1b0 |
| 3 | 選択待機 | 0x9099e0 | 0x21b9b8 | 0x21b738 |
| 4 | list初期化 | 0x9099af | 0x21be74 | 0x21bd44 |
| 5 | list入場 | 0x909a1f | 0x21b874 | 0x21b5b0 |
| 6 | list退場 | 0x9099f7 | 0x21bc88 | 0x21ba4c |
| 7 | ボタン入場 | 0x909a37 | 0x21b414 | 0x21b1cc |
| 8 | ボタン退場 | 0x909a0f | 0x21b820 | 0x21b504 |
| 9 | 監視 | 0x909a8f | 0x21b464 | 0x21b26c |
| 10 | 検索内容入力 | 0x9099cd | 0x21c24c | 0x21bf80 |
| 11 | 検索中 | 0x9099ed | 0x21c388 | 0x21c05c |
| 12 | ヒットなし | 0x9099bd | 0x21beb8 | 0x21bdb4 |
| 13 | 購入確認 | 0x9099a2 | 0x21c590 | 0x21c4ac |
| 14 | カタログ購入処理 | 0x909989 | 0x21c67c | 0x21c53c |


## 反証条件・未確認点

購入を決定済みの枝では結果1を返すので、0x20がどの段でも無条件に取消結果0を作るとは言わない。全起動元・購入処理中の実機追試はない。F0785/F0789の共有通知とは整合する。
