---
id: ACNL-F0877
aliases: []
title: "今のプレイヤーを替えた後の見た目は、部屋を移らずに作り直せる。体のモデルは男女共通で、性別は顔の絵の読み先に効く"
summary: '髪・目の色・服は vc_UPDATE、肌は PlayerModel +448、顔は顔の枠を借りて読み直し、頭の鍵を壊して入れ替えさせると、その場で変わる。体は PlayerModel_CreateBody が共通の資源から作り、性別を見ない。ACNL-F0873 の「顔は前の人のまま残る」は、vc_UPDATE だけを呼んだ時の話。'
date: 2026-12-24
category: actor
build: acnl_jpn_v15
confidence: MEDIUM
tool: export
addresses: [0x00689DDC, 0x001CF0D8, 0x001CF474, 0x001D01F4, 0x002711AC]
tags: [player, model]
supersedes: [ACNL-F0873]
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

確度 MEDIUM（同じ人の見た目を変える時の手順は使われている物。別の人へ替えた後に行うのは未確認）。

| 見た目 | その場で変える方法 |
|---|---|
| 髪型・髪の色・目の色・服 | `vc_UPDATE 0x689DDC(実体)`（セーブから写し直す） |
| 肌 | `PlayerModel +448` にセーブの日焼け÷2 を書く（体を作る時にしか読み直されない） |
| 顔 | 顔の倉庫（管理役 +156）の枠を借り、`PlayerFaceSlot_RequestLoad 0x2711AC(枠, 見た目の記録, 性別, 0 か 1)` で読む。頭の枠が指す顔を替え、頭の読み込み済みの鍵を壊して `vc_UPDATE` を呼ぶと、ゲームが頭を入れ替える。入れ替わってから古い枠を返す |

- **体は男女共通**: `PlayerModel_CreateBody 0x1D01F4` は `0x5C1270` の共通の資源から作り、性別も見た目の記録も受け取らない。
- 性別が効くのは、顔の絵の読み先（`Player/face_tex/` の boy か girl）と、`PlayerModel +456` の bit0（`PlayerModel_CreateStep 0x1CF0D8` が作成の終わりに書く）。
- ACNL-F0873 の「体・顔が前の人のまま残る」のうち、顔は上の方法で変えられ、体は替える必要が無い。同じ記録の、場面の側の状態と外部ファイルの番号についての結論は変わらない。

## 根拠

- `0x2711AC`: 引数 3 が 0 なら "girl"、それ以外は別の文字列（boy）を、`Player/face_tex/%s%02d%s.bcres` に入れる。番号は `LookRecord_GetFace`。
- `0x1D01F4`: 引数は PlayerModel だけ。`0x5C1270() + 8` の資源の最初のモデルから実体を作る。
- `0x1CF0D8`: 性別の引数は、2 枚の顔の読み込みと、最後の +456 の bit0 だけに使う。
- 肌をその場で変える方法は ACNL-F0597（実機）、髪と装備は ACNL-F0106。

## 反証条件・未確認点

- 別の人に替えた後にこの手順を行い、顔・髪・服・肌が全部新しい人の物になるか。
- 実体 +369 の旗（作成の時に性別として渡される）と、`PlayerModel +456` の bit0 を読む所。性別の違う人へ替えた時は、ここも書き直す必要があるかもしれない。
- Mii のマスクをかぶっている時、または替える前後で有無が違う時の頭の作り直し。
