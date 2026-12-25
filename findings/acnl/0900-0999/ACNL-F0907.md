---
id: ACNL-F0907
aliases: []
title: "カタログの見本は、身に着ける物をマネキンの頭の骨 set に載せ、傘は 1 コマの骨のアニメで開いて置く"
summary: 'カタログの見本は Item.bin +17 の家具の族で決まる型の家具が出す。族 31（帽子・かぶり物・アクセサリー）は AcFtrStand で、台 Ftr/Mannequin/mq_stndA・B・C の骨 set に品を載せる。族 32（傘）は AcFtrUmbrella で、ファイルの中の 1 コマの骨のアニメを付ける。どれも等倍で y = -18、初めの向きは 0xF1C7。'
date: 2026-12-26
category: render
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses: 
- 0x00690E28
- 0x0079ED34
- 0x00573600
- 0x0056DE24
- 0x0056D66C
- 0x0056FD70
- 0x00744E9C
- 0x0074519C
- 0x00572978
- 0x007EA6E8
- 0x007EC3DC
tags: 
- catalog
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
corrected_by: ["ACNL-F0909"]
---
## 結論

見本は `CatalogPreview_UpdateActor` 0x690E28 が、Item.bin の記録 +17（家具の族）で引いた型の家具として出す。確度は MEDIUM（命令の読みと、ゲームの関数を PC で動かした結果が一致。実機の見え方は未確認）。

| 族 | 型 | クラス | 出す物 |
|---|---|---|---|
| 0 | 0xBB | AcFtr | 手に持つ道具。モデルをそのまま |
| 1・2 | 0xBC | AcFtrLoop | 髪や顔に付ける花・風船など |
| 31 | 0xD2 | AcFtrStand | 帽子・かぶり物・アクセサリー 300 本 |
| 32 | 0xD0 | AcFtrUmbrella | 傘 37 本 |

**AcFtrStand**（ModuleFtr.cro。屋内だけで読まれる）
- 主の実体（+0x1B4）が台、+0x940 の実体が品。台の骨 `set` の番号を 0x74519C で引いて +0x94C に持ち、毎フレーム 0x744E9C で世界の行列を取り、品の行列にする。
- 台は Item.bin +15（種類）で選ぶ。部屋 0x3E では `_grc`、0x40 では `_kte` の付くモデル（C を除く）。

| 種類 | 台 |
|---|---|
| 0x29 | `Ftr/Mannequin/mq_stndA`（帽子） |
| 0x01・0x2A・0x2C〜0x30 | `mq_stndB` |
| 0x2B（hlmt_Fai など 10 個） | `mq_stndC`（メッシュも材質も 0。骨だけ） |

- 骨 `set` は、どの台も「縦の軸で −0.524 rad → Z で 1.571 rad」。A・B は位置 0、C は y = −1。品のモデルは +X が上。

**AcFtrUmbrella**
- 傘のファイルは全部、骨のアニメを 1 つ（1 コマ、4 本）持つ。0x572978 が付け、開いて地面に置いた姿勢になる。付けないと、軸が +Z へ水平に伸びる。

**置き方（見本の時。家具の +0x5EC が 2）**
- 位置は (0, 記録[2] − 18, 0)、大きさは 記録[1] × 0.01（ItemIndoor.bin の 5 バイトの記録）。族 31・32 は全部 100 と 0 なので、等倍で y = −18。
- 初めの向きは 0xF1C7（0x56DE24 が +0x578 へ書く）。毎フレーム +256。

**LUT の名前と部位**: 帽子（cap）は `Lut_cap`、かぶり物（hlmt）は `Lut_hlmt`（2 本だけ `Lut_cap`）、アクセサリー（acc）は `Lut_acc`、傘は `Lut_umb`、道具は `Lut_tool`、花・風船・家具は `Lut_furniture`。

## 根拠

- 族から型への表は 0x79ED34 が作る。型の番号とクラスの名前は 0x94E890 からの記述子、作る関数は 0x950424 からの表（型 0xD2 → 0x7EA6E8、0xD0 → 0x7EC3DC）。
- ModuleFtr.cro（.text = 0x00B00000 とした番地）: AcFtrStand の表 0xC01ECC、台の選択 0xB1A094、骨の番号 0xB02D10、毎フレームの行列 0xB02B44。AcFtrUmbrella の表 0xC04B48、アニメ 0xB0A14C。逆アセンブルは `_local/evidence/catalog-preview/ModuleFtr.asm`。
- `_local/evidence/catalog-preview/build_check.py`: 元の 337 本で、台と品・傘とアニメの組み立てから片付けまでを動かし、全部成功。0x744E9C の答えは上の `set` の値と一致。
- `pose.py` の絵で、帽子が頭に載り、傘が開いて置かれる。
- 傘のアニメの骨ごとの欄は、旗が 0x40EFC0・0x3F801C0・0x37821C0 の 3 通りで、どれも動かない値。旗・名前・大きすぎる角度を 1 語壊すと、組み立てか計算で落ちるか、終わらない。

## 反証条件・未確認点

- 実機のカタログの見え方と並べて比べていない。台の角度が違って見えたら、`set` の合成の順が誤り。
- 種類 0x2B の物が台なしで見えるのは、モデルにメッシュが無い事からの結論。
- 屋外では ModuleFtr.cro が読まれないので、この 2 つのクラスは使えない。
