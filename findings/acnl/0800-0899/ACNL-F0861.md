---
id: ACNL-F0861
aliases: []
title: "頂点の要素は型の大きさの倍数の番地に要る。半端だと GPU が止まり、本線が待ち続ける"
summary: 'bcres の交互配置の頂点は、要素のずれも刻みも、いちばん大きい型の倍数でなければならない。float を含むのに刻み 38 の自作モデルを描くと、GPU が命令列の途中で止まり、本線は GpuCmd_WaitRunningList で待ち続けた。刻みだけ 40 に直した写しは正常に出た。元のモデル 15,841 本はすべてこの決まりを守る。'
date: 2026-12-24
category: render
build: acnl_jpn_v15
confidence: HIGH
tool: IDA+export
addresses: [0x007B1138]
tags: [model]
supersedes: []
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

確度 HIGH（実機の停止・1 か所だけ変えた写しの成功・元のモデルの全数の 3 つが合う）。

- 頂点の組（種類 0x40000002）の刻みは +0x24、要素の一覧は +0x28（個数）・+0x2C。要素は +0x24 が型（5120 byte、5121 ubyte、5122 short、5126 float）、+0x28 が個数、+0x30 が組の中のずれ。
- **ずれは型の大きさの倍数、刻みはいちばん大きい型の倍数**にする。半端だと 2 つ目からの頂点の float が 4 の倍数でない番地に来る。
- ゲームは読み込みでも組み立てでもこれを確かめない。描いた時に GPU が終わらず、画面が固まる（例外の画面は出ない）。
- 市販の道具（CTR Studio 1.0.883 など）は、要素を詰めて並べるので、この形のファイルを作ることがある。

## 根拠

- 実機（2026-12-24、IDA で停止中を読んだ）: 本線は `0x7B1138 GpuCmd_WaitRunningList` の中。命令列の依頼 13 件のうち 4 件が済み、番号 4 が終わらない。その中の描画は 2 つだけで、どちらも持ち物に当てた自作モデル（刻み 38、索引の数 0x276 と 0x1D4）。
- 同じファイルの刻みだけを 40 に直した写し（`_local/evidence/item-model/restride.py`）は、実機で見本の表示も適用もでき、止まらなかった（利用者）。
- 元のモデル 8,713 本の頂点の組 15,841 個・要素 53,188 個（`_local/evidence/item-model/layout_census.py`）: ずれ mod 型の大きさ、刻み mod いちばん大きい型は、どちらも全部 0。

## 反証条件・未確認点

- 半端な番地の float を持つモデルが、実機で正しく描ける。
- 止まる理由（PICA200 の読み出しの制限か、別の計算か）は、GPU の側では確かめていない。short が奇数の番地に来る場合も試していない。
