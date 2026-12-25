---
id: ACNL-F0882
aliases: []
title: "屋外の湾曲は物ごとの CPU 変換と、曲げ済みの地形モデルの組み合わせ"
summary: "屋外の湾曲は CPU が物ごとの行列に入れる。地形モデルは頂点が最初から曲げてある。係数は float[9] 0x9A55F4 で、場面の作成時に書かれる。"
date: 2026-12-25
category: render
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x9A55F4, 0x60BB30, 0x52CAEC, 0x75CAB4, 0x75C934, 0x75CA08, 0x52CDD8, 0x4DBFE8, 0x5B40B4]
tags: ["map", "model"]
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

- 変換は `0x75CAB4`: (x,y,z) → (x, cosθ·(y+R), sinθ·(y+R))、θ=c[1]·z 度(u16 角)。湾曲する部屋は `g_RoomFlagTable` の bit1(`0x5B40B4`)。
- 係数 c: [0]=半径 R、[1]=度/長さ、[2]=1.0、[3]=区画の角度、[4]=512、[6..8]=奥の追加の沈み込み。村は 60 度・R=376.92・(268, 0.3, 0.08)。商店街は 35 度・R=726.15・沈み込み 0。
- `0x75C934` は注視点.z−c[6] より奥をさらに沈める第 2 の湾曲。逆変換は `0x75CA08`。
- 地形 grd_* の頂点は 0〜60 度の円弧に曲げ済み。区画の行列 `0x4DBFE8` は x·512 の平行移動と、行×c[3] 度の X 軸回転。
- 確度は MEDIUM(式・表の値・モデルの頂点が独立に一致。実機では未確認)。

## 根拠

- 書き手 `0x60BB30` は `0x52CAEC`(組の表 0x94B6CC・0x94B708)から場面の作成時に呼ばれる。c[2] だけ `0x52CF88` が毎フレーム書く。
- R は F0507 の実測 377 と合う。grd_Ee_0 の頂点は y 最大 584.93、z 最大 506.56=584.93·sin60°。

## 反証条件・未確認点

- `0x22AF40`(粒子)は 0x75CAB4 を通らず自前で湾曲を計算する。粒子の種類と、R を読む `0x6EE424` の中身は未確認。
