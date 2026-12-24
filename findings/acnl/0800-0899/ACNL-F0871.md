---
id: ACNL-F0871
aliases: []
title: "今のプレイヤーは 0xAA914C のポインタで決まり、本体で切り替える関数は vc_PLOAD 0x5C2D54(通信枠, save ID, 写し元)。枠の表 0xAA7990 も同時に書く"
summary: '今のプレイヤーは 0xAA914C（セーブ内の 1 人分へのポインタ）と 0xAA7990（u8[4]、通信枠→save ID）の 2 つで決まる。両方と派生の値をまとめて書くのが vc_PLOAD 0x5C2D54(通信枠, save ID, 写し元)。オフラインで住人 n にするなら vc_PLOAD(0, n, 0)。住人が居るかの検査は無い。'
date: 2026-12-24
category: save
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses:
- 0x005C2D54
- 0x00AA914C
- 0x00AA7990
- 0x002FB900
- 0x002FEB60
- 0x002FF92C
- 0x002FB920
- 0x0023DAC4
- 0x005C40E4
- 0x005C3808
- 0x00AA9140
- 0x002FBDB0
- 0x00A7E790
tags:
- player
- save-data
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

### 今のプレイヤーを決める値

| 番地 | 型 | 意味 |
|---|---|---|
| `0xAA914C` | u32 | 今のプレイヤーのセーブ（1 人 0xA480 バイト）へのポインタ。居なければ 0 |
| `0xAA7990` | u8[4] | 通信枠（0〜3）→ save ID。0〜3 は住人、4〜7 はキャッシュ、8 は無し |

- 通信枠と住人番号は別の番号。オフラインの自分は枠 0。
- 住人 n のポインタは「庭のセーブの基点 + 0x80 + 0x20 + n × 0xA480」（基点は `[0x955F8C]`）。
  **写しではなく庭のセーブの中を直接指す**。だから切り替える時に、前の人の持ち物やお金を書き戻す処理は要らない。
- 派生の値は、持ち物から作る `0x94DF80`〜`82`（u8 が 3 つ）と、日時の写し `0xAA9140/44/48`（u32 が 3 つ）。

### 切り替えの関数

`vc_PLOAD` `0x5C2D54` — `(u32 通信枠, u32 save ID, void *写し元)`。戻り値に意味は無い。

1. 通信枠が 4 以上か、save ID が 8 以上なら何もしない。
2. `0xAA7990[枠] = save ID`。
3. save ID が 4〜7 で写し元が 0 でなければ、キャッシュへ写す（住人なら写さない）。
4. 枠が自分なら `0xAA914C = 0x2FB920(save ID)`。0 でなければ `0x23DAC4` で派生の値を作り直し、日時の写しを今の時刻にする。

オフラインで住人 n（0〜3）にする呼び方は `vc_PLOAD(0, n, 0)`。

### 使う時の条件

- **住人が居るかは見ない**。居ない番号を渡すと、空のセーブを今のプレイヤーにする。
  呼ぶ側で「住人のセーブ + 0x55A6」を `0x2FBDB0` に渡し、0 でない事を確かめる
  （渡した所の +0 と +0x16 の u16 が、どちらも 0 でないかの判定）。
- `0xAA914C` だけを直に書くのは足りない。`vc_PLAYER_2_PPOFFSET` `0x2FF92C`（自分の save ID を返す）は
  `0xAA7990` を読むので前の人の番号を返し続け、外部ファイルの番号などが食い違う。
- 値だけの切り替えで、実体・見た目・外部ファイルの緩衝域は変わらない（別の記録）。

命名・型: `0x5C2D54` は `PlayerSave_SetSlot`、`0xAA7990` は `g_PlayerSaveIdByOnlineSlot`（u8[4]）、`0xAA914C` は `g_pCurrentPlayerSave`（`AcnlPlayerSave *`）を提案（MEDIUM）。

## 根拠

静的解析（acnl_jpn_v15）。実測は無い。

- `Save_GetCurrentPlayer` `0x2FB900` は `[0xAA914C]` を返す（全体の入出力の間は 0）。
  呼び出し元は約 503、`0xAA914C` を参照する関数は約 315。ほとんどの処理は毎回ここから読む。
- `0xAA914C` を書く本体の関数は 3 つ。`0x5C2D54`、`0x5C40E4`（通信で受けた複製）、`0x5C3808`（枠を空にする。ID = 8）。
- `0xAA7990` は `g_PlayerSaveCacheById4To7`（`0xA7E790`）+ 0x29200。
- `Save_GetPlayerByOnlineSlot` `0x2FEB60` は、自分の枠なら `[0xAA914C]`、他人の枠なら `0xAA7990` の表から引く。
- ゲーム自身の使い方（CRO の番地は .text の先頭から）
  - ModuleVillage `+0x181B4`: 起動時に選んだ住人番号で `vc_PLOAD(0, 番号, 0)`。
  - ModuleTrain `+0x58E4` 付近: 新しい住人の番号で `vc_PLOAD(0, 番号, 0)`。
  - 本体 `0x608A24`: セーブの再読み込みの後、覚えておいた番号で `vc_PLOAD(0, 番号, 0)`。
- 居るかの判定: 日付変更の処理 `Save_PlayersOnDayChange` `0x27AF84` が、4 人分を `0x2FBDB0(セーブ + 0x55A6)` で選んでいる。

## 反証条件・未確認点

- 遊んでいる途中に `vc_PLOAD(0, n, 0)` を呼び、`0xAA914C` と `0xAA7990[0]` が変わるかは実機で未確認。
- 通信中は枠と番号の対応が変わる。切断の処理 `0x617F00`・`0x618580` は、通信マネージャ +78492（u8）に覚えた番号
  （8 未満の時）で `vc_PLOAD(0, 古い番号, 0)` を呼ぶので、通信中に替えると終わった時に前の人へ戻される。
