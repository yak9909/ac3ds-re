---
id: ACNL-F0913
aliases: []
title: "窓の文の色は印 0/3 の番号で選び、値は CTR_GARDEN.msbp の色の表。2 が大事な言葉"
summary: "文の中の `000E 0000 0003 0002 番号` が色の始まり、番号 FFFF が終わり。値は `Script/CTR_GARDEN.msbp` の色の表から読む。確認の窓では 2（Important、青）を大事な言葉と数に、1（桃）を注意書きに使う。ふりがなは `000E 0000 0000` で付く。"
date: 2026-12-26
category: ui
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x5D55E8, 0x5D58C8, 0x7551FC, 0x5D600C, 0x5D6074, 0x5D62F8, 0x5D5D08]
tags: [message, font, layout]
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

確度 MEDIUM（印を読む処理、設定ファイルの色の表、文の資源での使われ方が合う。実機では測っていない）。

### 印の並び（u16）

| 印 | 並び |
|---|---|
| 色の始まり | `000E 0000 0003 0002` ＋番号 |
| 色の終わり | `000E 0000 0003 0002 FFFF`（文字欄の元の色に戻る） |
| ふりがな | `000E 0000 0000` ＋（4＋ふりがなのバイト数）＋漢字のバイト数＋ふりがなのバイト数＋ふりがな、続けて漢字 |

番号が 7 以上なら、終わりと同じ扱いになる。

### 色の表（`Script/CTR_GARDEN.msbp` の CLR1・CLB1）

| 番号 | 名前 | RGB |
|---|---|---|
| 0 | Default | 255, 255, 255 |
| 1 | Town | 245, 90, 230 |
| 2 | Important | 0, 190, 220 |
| 3 | Player | 0, 195, 0 |
| 4 | NPC | 240, 140, 0 |
| 5 | Tweet | 165, 190, 220 |

### 確認の窓での使い分け（`SYS_2D_UI`・`SYS_2D_Dialog_Text`）

- **2**: 文の途中の大事な言葉と数。「1日5個まで」「本体更新」「ふるさとチケット」。
- **1**: 別の行の注意書き。「残り ○軒」「＊無人島脱出ゲームをやめても ゲームコインは消費されます。」
- **3・4**: 作品やソフトの名前。

### 好きな文を窓に流す手順

窓の文の器（`ComDialogA` +36。0x5D62F8 が作る）に、0x5D600C(器, 文字列の入れ物) と 0x5D6074(器) を続けて呼ぶ。入れ物からは仮想関数の +12（文字列の先頭を返す）だけを使う。番号で文を選ぶ 0x1A8888 も、最後はこの 2 つを呼ぶ。

## 根拠

- 0x5D55E8（文字欄の印を読む処理）: 組 0・種類 3 の時、番号を 0x7551FC(*0x957ECC + 272, 出力, 番号) に渡し、得た 4 バイトを文字の色にする。組 0・種類 2 は大きさ。
- 色の表は `_local/evidence/choice-ui/palette.py`、使われ方は `colour.py` で読んだ。
- 0x5D600C は入れ物の仮想関数 +12 の戻り値を 0x600D38 と `MsgStream_Emit` に渡す。

## 反証条件・未確認点

- 色の表は無印の romfs の物。更新の romfs に同じファイルは無い。
- 実機の画面の色とは比べていない。
