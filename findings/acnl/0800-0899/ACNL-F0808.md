---
id: ACNL-F0808
aliases: []
title: "パスポートはNeutralで0x20を受けてOutへ移り、入口で要求を消す"
summary: "パスポートはNeutralの更新で0x20を読み、Out入口で0x20を解除し、退場完了で0x08/0x10を解除して終了を通知する。"
date: 2026-12-10
category: ui
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: exports+codebytes+supplied-observation
addresses: [0x8E91EC, 0x84F6E0, 0x25BBC0, 0x25C0B8, 0x25BFF8, 0x25CCD8, 0x25CEB4, 0x25CE18]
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

0x20の受け方と解除時点は画面型と状態に依存する。パスポートではNeutral→Out入口が0x20を消す。MEDIUM（更新・入口・完了の独立した命令列と原本の状態表/vtable）。

## 根拠

対象は acnl_jpn_v15。一次証拠は全関数書き出し（symbols_commit bc9e072a9256a96211dd2860ccbdae6983b745df）の ARM 命令列。過去コメントは根拠に数えない。抽出は _local/evidence/178/selected_functions.txt、表・文字列・vtable の原本バイトは tools/codebytes.py の read_bytes で読み _local/evidence/178/tables.json に保存した。

- vtbl_BsMenuPassport0x8E91ECの+12/+24/+36は初期化0x25CCD8/解放0x25CEB4/更新0x25CE18。
- 初期化0x25CD8C〜98が表0x84F6E0、件数11を設定。表のNeutral calc0x25BBC0の0x25BBD8でTST #0x20、0x25BBECでOut calc0x25BFF8へ切替。
- 表のOut enter0x25C0B8は0x25C0C8でBIC #0x20し退場を開始。
- Out calc0x25BFF8はアニメ等の終了を待ち、0x25C040でBIC #0x18、byte_949D2B=1、Idleへ切替しvc_UPDATE_MENUを呼ぶ。
- 次表は原本の11状態。Commentでの待機は別記録のコメント入力actorの寿命を参照。

| index | ゲームの名前 | 名前の番地 | enter | calc |
|---|---|---|---|---|
| 0 | In | 0x928579 | 0x25bf8c | 0x25bd74 |
| 1 | Neutral | 0x9091f9 | 0x25bd00 | 0x25bbc0 |
| 2 | Out | 0x9299ca | 0x25c0b8 | 0x25bff8 |
| 3 | ChangeWindowDelete | 0x90b044 | 0x25cc50 | 0x25cbdc |
| 4 | ChangeWindowCreate | 0x90b031 | 0x25cc40 | 0x25ca60 |
| 5 | CommentIn | 0x90b062 | 0x1cbcd0 | 0x25c9bc |
| 6 | Comment | 0x9296af | 0x25c880 | 0x25c81c |
| 7 | DialogIn | 0x908fed | 0x25bf70 | 0x25bd48 |
| 8 | Dialog | 0x9091ea | 0x25bbbc | 0x25bae8 |
| 9 | PlusDialog | 0x90b057 | 0x25c228 | 0x25c110 |
| 10 | Idle | 0x906fcd | 0x25b8e4 | 0x25b8e0 |


## 反証条件・未確認点

Neutral以外の全状態が0x20を読むとは言わない。提供実機のコメント取消後にパスポートも閉じた観察はコメント入力の記録に限定して記載する。全ウィジェットに同じ解除手順があるとの主張ではない。
