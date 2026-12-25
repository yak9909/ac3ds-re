---
id: ACNL-F0909
aliases: []
title: "マネキンの骨 set と傘の 1 コマのアニメで作った見本は、実機で正しく見える"
summary: 'ACNL-F0907 の置き方（マネキンの台の骨 set に品を載せる、傘は 1 コマの骨のアニメで開く）を同じ値で組み立てると、実機でも正しく見える。家具の族とクラスの対応は、静的な根拠のまま。'
date: 2026-12-26
category: render
build: acnl_jpn_v15
confidence: HIGH
tool: IDA
addresses: [0x0074519C, 0x00744E9C, 0x00572978]
tags: [catalog, model]
supersedes: [ACNL-F0907]
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: opus-5.6
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

確度 HIGH（ACNL-F0907 の命令の読みと、2026-12-26 の利用者による実機の確認が一致）。対象は次の置き方だけ。ACNL-F0907 のほかの部分（族とクラスの対応など）は MEDIUM のまま使う。

- 身に着ける物は、台 `mq_stndA`・`B`・`C` の骨 `set` の世界の行列を品の行列にすると、マネキンの頭に正しく載る。
- 傘は、ファイルの中の 1 コマの骨のアニメを付けると、開いて置いた姿勢になる。

## 根拠

- `0x74519C` で骨 `set` の番号、`0x744E9C` でその行列を取り、傘は `0x572978` でアニメを付ける組み立てを実機のカタログの画面で動かし、利用者が見え方を合格と判断した。

## 反証条件・未確認点

- 組み立てたのは同じ関数と値を使う別のコードで、ゲーム自身の見本と画像を並べて比べてはいない。
- 台 3 種の全部と、部屋 0x3E・0x40 用の台を 1 つずつ見たかは、聞いていない。
