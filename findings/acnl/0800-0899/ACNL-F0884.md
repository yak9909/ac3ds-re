---
id: ACNL-F0884
aliases: []
title: "屋外カメラの画角・近遠クリップと、注視点・距離の決まり方"
summary: "射影は 0x992520 の float[4](近 50、遠 1750、縦画角 22 度、縦横比 1.667)。場面の作成時に文脈へ入り、商店街だけ画角 29 度。注視点と視点は毎フレーム上書きされる。"
date: 2026-12-25
category: render
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x992520, 0x8543D4, 0x709C1C, 0x1A171C, 0x549DA8, 0x68EAB8, 0x68E2A8, 0x1A5124, 0x1A15B0, 0x94AC30]
tags: ["camera"]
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

- 元の表は 0x8543D4(画角は 0x8543DC)。`0x709C1C` と `0x1A171C` が部屋 1 の時だけ 29.0(定数 0x709C50・0x1A1758)にする。
- `0x549DA8` が文脈(*(0x948DE8)+36)へ書く: +0x94 近、+0x98 遠、+0x9C 画角(rad)、+0xA0〜A8 三角関数、+0xAC 縦横比、+4 更新の旗。呼ぶのは場面の作成(`BsCamera_CreateContexts` 0x68EAB8)だけで、毎フレームの上書きは見つからない。
- 注視点・距離は `0x1A5124`、視点は `0x1A15B0` が毎フレーム書く。距離などの元は 0x94AC30 の 20 バイトの表。
- 平らな村の奥行きは 3072 で、遠クリップ 1750 より長い。
- 確度は MEDIUM(表・書き手・呼び出し元が一致。実機では未確認)。

## 根拠

- 元のバイト: 0x8543D4 `00004842 00c0da44 0000b041 5555d53f`、0x709C50 と 0x1A1758 は `0000e841`。戻す時は書き戻して部屋に入り直す。
- `0x1A171C` は粒子の管理の作成(`0x208018`・`0x2C95A8`)でも使われ、画角から大きさの係数を作る。

## 反証条件・未確認点

- 実行中に画角だけ変えると、粒子の大きさが合わなくなる可能性(推測)。
- LOD は未確認。描画の後段に視錐台カリングは無い(F0888)。空と霧は画角を読まない(F0890)。
