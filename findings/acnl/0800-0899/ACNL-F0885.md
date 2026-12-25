---
id: ACNL-F0885
aliases: []
title: "村の地形の表示範囲は注視点から左右 7 マス・奥 8 マス・手前 3 マスで決まる"
summary: "地形の区画は、注視点から左右 7・奥 8・手前 3 マスの範囲に掛かる物だけが描かれる。画角を広げるなら、この判定も広げる必要がある。"
date: 2026-12-25
category: render
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x30744C]
tags: ["map", "camera", "hook"]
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

- 番地は ModuleOutdoor.cro の便宜番地(.text=0x00B00000)。判定 00B44A84 は区画が範囲 int[4](00BDC05C)に入るかを返す。範囲は 00B44C04 が毎フレーム書く。
- 範囲はマス(32.0)単位で (x−7, z−8)〜(x+7, z+3)。`0x30744C` で 512 の区画番号に直す。条件により手前は +4、特別な区画は広がる。
- 判定は地形の描画と影の両方が使う。モデルは遠い区画も読み込み済み(F0853)なので、広げて増えるのは主に描画の負荷の見込み(推測)。
- 確度は MEDIUM(判定・書き手・利用者を静的に確認。実機では未確認)。

## 根拠

- 全区画を描く案: 00B44A84(ファイル位置 0x44C04)の `f05f2de9 00a0a0e1` を `0100a0e3 1eff2fe1`(常に 1)にする。戻す時は書き戻す。
- 実機の番地=CRO のロード先+(便宜番地−0x00B00000)。

## 反証条件・未確認点

- 住民の「画面の外」の判定は別の固定の箱(F0889)。
- 第 2 の範囲(00BDC06C)の用途、全区画を描いた時の処理落ちと描画命令のメモリは未確認。
