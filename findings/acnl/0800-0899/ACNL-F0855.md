---
id: ACNL-F0855
aliases: []
title: "草の濃度の日替わりの増減と、踏んだ回数の格子"
summary: "草の濃度は日替わりに、踏んだ回数の少ないマスで +8、中央の値と同じマスで +5、多いマスで −5 変わり、属性ごとの上限に収められる。踏んだ回数は TownBase+0x58458 の別の格子（1 マス 1 バイト）に貯まり、日替わりに 0 へ戻る。"
date: 2026-12-24
category: field
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: export+capstone
addresses: [0x1182C8, 0x103A18, 0x4DBC10, 0x169234, 0x6A54F8, 0x1E086C, 0x64CFA4, 0x612C78, 0x75D328, 0x70E97C, 0x3013AC, 0x5CD3D8]
tags: [map, save-data]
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

**踏んでもその場では草は減らない。踏んだ回数だけが別の格子に貯まり、日替わりにまとめて濃度（ACNL-F0854）へ反映される。** 確度 MEDIUM（数える側と日替わりの側の、別々の関数が同じ格子を使う。実測は無い）。

### 踏んだ回数の格子

- 場所: `Save_GetTownBase()` + **0x58458**、`u8[4][5][256]`。村の内側の 5×4 エーカーだけで、外周は無い。
- 位置: `256*ax + 1280*az + 16*tz + tx`（ax は 0〜4、az は 0〜3。濃度の格子と違いタイル並びではない）。
- 自分の足元のマスが変わるたびに +1、255 で止まる。村（部屋の旗 0x20）だけ。島では数えない。

### 日替わりの増減（`0x1182C8`、進んだ日数が 1 以上の時だけ）

| 条件 | 変化 |
|---|---|
| `0x169234(時刻)` が真 | +20 |
| 回数 < 中央の値 | +8 |
| 回数 = 中央の値 | +5 |
| 回数 > 中央の値 | −5 |
| 日数が 2 以上 | さらに +(日数−1)×8 |

その後、0〜資源 `GrassBaldness.bcres` の同じマスの画素、0〜属性の上限（ACNL-F0854）の順に収めて書き、回数の格子を全部 0 にする。

したがって、濃度に書いた値は次の日替わりから普通に増減し、上限を超えた分は消える。

## 根拠

- 数える側: `AcPlayer_UpdateFieldTouch`（0x64CFA4）が、足元のマス（+1148・+1152）が前のマス（+1156・+1160）と違う時だけ `0x6A54F8(x, z)` を呼ぶ。0x6A54F8 は部屋の旗 0x20 と範囲を確かめ、`0x1E086C` で 255 未満なら +1 する。濃度の格子には触れない。
- 場所: `0x612C78`・`0x75D328` は `town + 1280*az + 256*ax + 0x5058` を返し、`0x70E97C(p, x, z)` は `p[16*z + x]`。town は TownBase + 0x53400 なので先頭は 0x58458。
- 日替わりの側: `Town_OnDayChangeLate`（0x103A18）→ `0x1182C8`。`0x4DBC10` が 5×4×256 個を並べ替えて中央の値を返す。各マスを上の表で増減し、`0x317E98` で 2 回収め、`0x6A21FC` で書き、最後に `0x3013AC` で回数を消す。

### 名前の案（IDB には付けていない）

- `Town_GetTrampleCountsForAcre`（0x612C78）、`Field_AddTrampleCount`（0x6A54F8）、`Town_GetMedianTrampleCount`（0x4DBC10）

## 反証条件・未確認点

- `0x169234` が真になる条件。D_GARDEN+401970 の 4 番のビットと季節の区分 9 を見る所までは読んだ。条例（美しい村）と時期の組み合わせというのは**推測**。
- 実機で、同じマスを何度も通った後に TownBase+0x58458 の側の値が増え、日替わりに濃度が 5 減るか。
- 通信中に、訪問者の足跡が村の持ち主の側で数えられるか。
