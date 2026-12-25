---
id: ACNL-F0888
aliases: []
title: "描画の後段に視錐台カリングは無く、提出したモデルは全部描かれる"
summary: "描画の後段は、境界の箱や視錐台で物を捨てない。選ぶのはメッシュの可視の旗と層だけ。画角を広げて消える物は、遠クリップか、提出する側の判定で消えている。"
date: 2026-12-25
category: render
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x4ED630, 0x4AB21C, 0x4968E8, 0x498800, 0x498F20, 0x4EB840, 0x48D26C]
tags: ["camera", "model"]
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

- 場面へ提出したモデルは、`0x4ED630` から `0x498800`・`0x498F20` へ進み、無条件で一覧に積まれる。
- `0x4EB840` は、メッシュの可視の旗と層の番号だけで選んで `0x48D26C` で描く。境界の箱や視錐台との比較は無い。
- よって画角を広げた時に物が消える原因の候補は、遠クリップ 1750(F0884)、地形区画の範囲(F0885)、物ごとに提出を止める判定の 3 つ。
- 屋外の建物の描画(例: 00B289AC)は、+0x88 の旗だけを見て提出し、距離や画面の外の判定をしない。
- 確度は MEDIUM(提出から描画までの経路と、型の名前に Bound・Cull が無い事が一致。実機では未確認)。

## 根拠

- 00B289AC は ModuleOutdoor.cro の便宜番地(.text=0x00B00000)。`AcStrcFieldObj` の仮想関数 [48]。

## 反証条件・未確認点

- 木(`0x590034`)とエフェクトが、距離や範囲で提出を止めるかは未確認。
- 部品名 `m_treeB_cull_L`・`m_treeB_cull_R`・`m_fg_bush_cull` の用途は未確認。
- 読んだ建物の描画は代表の 1 つ。全クラスでは確かめていない。
