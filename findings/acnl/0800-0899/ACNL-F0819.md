---
id: ACNL-F0819
aliases: []
title: "家具・部屋・カメラ・画面の 18 関数の prototype と、Room_TryPutFurnitureAt の引数と戻り値"
summary: "家具・部屋・カメラ・画面の 18 関数の prototype。Room_TryPutFurnitureAt は置けるかを調べて記録を書くだけで、0=可、3・4・5=不可。vc_PLAYER_2_PPOFFSET は番号を返す。"
date: 2026-12-16
category: item
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x22C88C, 0x2C5FA8, 0x2C6CCC, 0x2D52D4, 0x2D5728, 0x2FF92C, 0x317090, 0x4E8650, 0x4E9314, 0x5B371C, 0x5CD50C, 0x6920CC, 0x6F8F24, 0x6F9728, 0x7449D4, 0x751220, 0x1A15B0, 0x19AAC0]
tags: ["furniture", "inventory", "camera"]
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: opus-5.5
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

| 番地 | prototype | 戻り値・補足 |
|---|---|---|
| 0x22C88C | `void (AcnlDragIconGroupF012 *group, const DragIconGroupSetupParams *params)` | params は 11 語。+12 は group+72 へ写すだけで意味は未確認 |
| 0x2C5FA8・0x2C6CCC | `int (const ItemID *item, int play_sound)` | 1=受け付けた、0=不可。部屋データの +754・+758 に書く。play_sound が 0 でなければ効果音 |
| 0x2D52D4・0x2D5728 | `ItemID *(void *room_data, const ItemID *item)` | +754・+758 への Item_Copy |
| 0x2FF92C | `unsigned int (unsigned int online_slot)` | セーブの番号 0〜7、8=無効。4 以上を渡すと自分の番号 |
| 0x317090 | `void (int *out_x, int *out_z, const float *world_pos)` | 32 単位のセル |
| 0x4E8650 | `AcnlFurnitureLifecyclePrefix_F016 *(int *index)` | 無ければ *index=-1 で 0 |
| 0x4E9314 | `AcnlFurnitureLifecyclePrefix_F016 **(void)` | 家具の表 dword_9C19F4 |
| 0x5B371C | `unsigned int (unsigned int room_id)` | 家具の上限（最大 48）。0xA5 以上は 0 |
| 0x5CD50C | `unsigned int (int x, int z, int layer)` | 0=壁でない、1〜4=壁の辺（向きは 1→2、2→3、3→0、4→1） |
| 0x6920CC | `int (AcnlFurniturePlacementRecord_F016 *out, int x, int z, unsigned int rotation, const ItemID *item, int layer, int player_x, int player_z, int player_quadrant, int search_pattern)` | 下に書く |
| 0x6F8F24 | `void *(int room_id)` | 部屋データ 770 B。対象外は 0 |
| 0x6F9728 | `int (int room_id)` | 部屋 2〜25 の持ち主の番号。対象外は 4 |
| 0x7449D4 | `int (AcnlFurnitureLifecyclePrefix_F016 **table)` | 空きの数 |
| 0x751220 | `void (const AcnlFurnitureLifecyclePrefix_F016 *actor, float *out_mtx34, const float *offset_xyz, const u16 *yaw_delta, int apply_draw_offset)` | offset_xyz は NULL 可 |
| 0x1A15B0 | `void (AcnlRoomCameraPrefix *camera)` | target と eye を計算する |
| 0x19AAC0 | `void (BsMenuItem *self)` | 窓の動きが終わったら閉じる処理を進める |

Room_TryPutFurnitureAt 0x6920CC:

- 戻り値は 0=可、3=壁側の制約（壁でない場合、プレイヤーの向きや手前側の条件に合わない場合も含む）、4=置けない、5=壁の家具の占有・向き（壁の家具とプレイヤーのセルの重なりも含む）。
- player_x・player_z はプレイヤーのセル。どちらかが負なら、プレイヤーとの重なり、壁の家具での向き・手前側、0x17C5A8 の検査を全部省く。
- player_quadrant は体の向きの四分円。壁の家具で `(q+2)&3` を壁の向きと比べる。
- search_pattern は探索の型 0〜4。4 のとき層 1 で 0x17C5A8 の検査が加わる。
- out は +0 item、+4 x、+5 z、+6 rotation、+7 layer、+8 要求の種類。

## 根拠

- 引数と戻り値は、各関数の本体と呼び手の両方で確かめた。
- 0x6920CC の後ろの 4 引数は、呼び手 Room_SearchPutSpot 0x691AD4 がプレイヤーの位置・向きと探索の番号を渡す事から決めた。
- 0x2FF92C は byte を返す。セーブのポインタを返すのは Save_GetPlayerByOnlineSlot 0x2FEB60。
- 0x1A15B0 は eye = target + distance × (cos(polar)sin(yaw), sin(polar), cos(polar)cos(yaw))。

## 反証条件・未確認点

- 実機では確かめていない。
- 0x2C5FA8・0x2C6CCC は、書く対象の部屋でないときも 1 を返す。
