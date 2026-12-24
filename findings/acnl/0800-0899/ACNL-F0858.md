---
id: ACNL-F0858
aliases: []
title: "アイテムの部位の番号は、種類の番号から Outfit.bin を引いて決まる"
summary: 'アイテムの部位の番号（1 = かぶり物、2 = アクセサリー、3〜6 = 服・ズボン・くつした・くつ、7 = 道具）は、Item.bin の記録 +15 の種類の番号（0x32 未満）で Outfit.bin の 14 バイトの行を引き、その +13 の上位 4 ビットで決まる。'
date: 2026-12-24
category: item
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses:
- 0x0076A2E4
- 0x00534A48
- 0x00311938
- 0x00535188
- 0x0053477C
- 0x0086BD78
tags:
- model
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

`0x76A2E4(品)` が部位の番号を返す（8 以上は 0）。Item.bin を直接見ても部位は分からない。

1. `0x535188`: Item.bin の 30 バイトの記録（番号 − 0x2000。先頭から並ぶ）。
2. 記録 +15 = 種類の番号。0x32 以上は 0 とみなす。
3. `0x534A48`: Outfit.bin（ポインタは 0xA12390）の先頭 + 14 × 種類の番号。
4. その行の +13 の上位 4 ビットが部位の番号。

| 番号 | 部位 | モデルの名前の頭（個数） |
|---|---|---|
| 0 | 身に着けない物 | int・rmk・brm など |
| 1 | かぶり物 | cap 133、hlmt 109、flw 35、myd 3 |
| 2 | アクセサリー | acc 58、flw 9 |
| 3 | 上着・ワンピース | tops 1211 |
| 4 | ズボン・スカート | btms 129 |
| 5 | くつした | sock 40 |
| 6 | くつ | nml 46、botH 14、botL 11 |
| 7 | 手に持つ物 | umb 37、balloon 24、windmill 8、道具 |

- 種類の番号の例: 1 = めがねなど、2 = オノ、5 = スコップ。花（flw）は、髪に付ける物と、顔に付ける物に分かれる。
- 同じモデルの名前（0x86BD78 の表）を使う番号は、まとめて同じモデルになる。

## 根拠

- `0x76A2E4`・`0x534A48`・`0x311938` の疑似コードと、`0x53477C` が Item.bin・Kind.bin・Outfit.bin を読む順。
- 更新版の Item.bin（177,952 B）と Outfit.bin（704 B。14 × 50 = 700）を上の式で全部の番号について引き、モデルの名前の頭と突き合わせた。部位ごとに名前の頭がきれいに分かれた。
- 帽子の欄の判定 `0x719AF0` は 1、アクセサリーの欄 `0x719B24` は 2 を見る。

## 反証条件・未確認点

- Outfit.bin の行の、ほかの欄は読んでいない。
- 部位 3〜6 の呼び名は、モデルの名前の頭からの推定。
