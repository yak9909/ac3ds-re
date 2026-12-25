---
id: ACNL-F0886
aliases: []
title: "建物と住民は順変換の行列だけで湾曲し、地面のカーソルは屋外に出ない"
summary: "屋外の建物と住民は、毎回 0x75CAB4 系の順変換で作る行列だけで湾曲する。地面のカーソルのモデルは室内専用で、屋外の湾曲とは関係しない。"
date: 2026-12-25
category: render
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x52CE30, 0x52CDD8, 0x52D1CC, 0x52D0C8, 0x52D094, 0x1ACBFC, 0x579894, 0x306480, 0x68C784, 0x1AB590, 0x611928]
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
corrected_by: ["ACNL-F0905"]
---
## 結論

- 屋外の建物(ModuleOutdoor の AcStrc*)は、`0x52CE30`(`0x52CDD8`→`0x75CAB4` の位置と角度→平行移動→X 回転→Y 回転)でモデルの行列を作る。頂点は曲げ済みではない。
- 桟橋・橋の一部・掲示板の鳥・公共物・プレイヤーの家の一部は、角度だけの `0x52D094`(→`0x75CC6C`)も使う。
- 行列を作るのは主に初期化(仮想関数 [224])。毎フレーム作り直すのは電車・踏切・募金箱など一部だけ。変換を変えた効果を建物に出すには、場面を作り直す必要がある。
- 住民は `0x579894`・`0x306480`・`0x68C784` が毎フレーム `0x1ACBFC` を呼び、引数が 0.0 なら `0x52CDD8`、1.0 なら `0x52D1CC`(第 2 の湾曲 `0x75C934`)、その間なら `0x52D0C8` で位置を変換する。足元の付属物 `0x1AB590` は `0x52D094`。
- 屋外の虫・花・葉(AcIsFd*)も `0x52CDD8` か `0x52D1CC` を通る。
- 地面のカーソル(`Ftr/Chip/UnitCursor.bcres`)は `0x611928`(室内の読み込み)だけが読み、使うクラスも ModuleIndoor.cro だけにある。
- 確度は MEDIUM(呼び出しグラフ、仮想関数表、行列の計算が一致。実機では未確認)。

## 根拠

- CRO の番地は ModuleOutdoor.cro の便宜番地(.text=0x00B00000)。`0x52CE30` を呼ぶ例: 郵便局 00B07F28、役場 00B14CF4、住民の家 00B2914C、プレイヤーの家 00B539EC、橋 00B12680、電車 00B0C76C、踏切 00B23218、募金箱 00B53588、リサイクルショップ 00B54C9C。
- `0x52D094` を呼ぶ例: 桟橋 00B0742C、橋 00B126FC、公共物 00B24684、プレイヤーの家 00B5382C。
- 本体での呼び元: `0x75CAB4` は `0x52CDD8` だけ、`0x75C934` は `0x52D0C8` と `0x52D1CC` だけ、`0x75CC6C` は `0x52D094` だけ。

## 反証条件・未確認点

- 商店街の建物(ModuleDowntown.cro)がどの変換を通るかは未確認。
- 自分で行列を計算する建物が残っていないかは、全クラスの全関数では確かめていない。
