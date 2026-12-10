（ワーカーの最終の返答を司令塔が保存した）
DONE

指定の14対象を作業用IDB・symbolsへ反映し、根拠を記録しました。git・ghは使用していません。

## 未確認点

新規の実機試験は未実施です。今回の命名・型付けはすべて MEDIUM（静的根拠）です。

## 迷った判断

- カメラはプレイヤー専用処理ではないため、既存名 `CameraGame_ApplyTarget` を保持しました。
- 定数表は命名規則に合わせて `k...Table` にしました。
- 住民の家は10要素、建物名は符号付き252要素に限定しました。
- 部屋表の `[0]` は現在の部屋への別名です。`vc_U0DATA` はインラインの `u16[3]` です。

## 依頼の範囲外の変更

標準exportによる既存注釈の再出力差分があります。変更前IDBとの比較では、対象外への新たな名前・型の変更はありません。

## 使ったゲームの事実

以下すべて確度 MEDIUM です。

| 番地 | 確定した名前・型 | 主な根拠 |
|---|---|---|
| `0xAB1DE4` | `g_FieldOccupancyLayers`：`u8 *[4]` | `Building_RebuildOccupancy`、`OccupancyLayer_SetCell` |
| `0x6DE560` | `g_BsStrcBridgeSpawnLift`：`float`、32.0 | `BsStrcMgr_SpawnStructures`、生バイト |
| `0x8887A0` | `kNpcHouseBuildingIdTable`：`const u8[10]` | `Building_IsNpcHouse`、足元取得・地図処理 |
| `0x94A44C` | `g_BsShadowMapMgr`：`void *` | `BsShadowMapMgr_CreateResources`、破棄処理 |
| `0x94A458` | `g_BsShadowMapCommands`：8バイト構造の配列へのポインタ | `sub_265544`、`sub_262698` |
| `0x9AEA04` | `g_RoomDataTable`：`u32[42]` | `vc_GET_ROOM_DATA`、生成・破棄処理 |
| `0x957A35` | `kFieldAttrCanPlantFlowerTable`：`const u8[255]` | `FieldAttr_CanPlantFlower` |
| `0x887B94` | `kBuildingNameMessageIndexTable`：`const s8[252]` | `sub_5C97B8` の符号拡張、`STR_Fobj_name` の使用 |
| `0x1A5124` | `CameraGame_ApplyTarget`：S0にfloatを返す既存型 | 本体と `CameraGame_Calc` |
| `0x1A7C1C` | `CameraGame_Dtor`：削除デストラクタ | カメラ解除、参照解除、実体の解放 |
| `0x94A6C0` | `g_BsStrcMgr`：`void *` | F0527、影表の生成・描画処理 |
| `0x94CC68` | `g_BsStrcMgrParentHeap`：`SeadExpHeapPrefix *` | F0765、StrcHeapの生成・破棄 |
| `0x96FC06` | `vc_U0DATA`：`const u16[3]` | `vc_RELOADFUNC` のLDRH、`vc_PRELOAD` のコピー |
| `0x1B1720` | `Building_GetFootprint`：`const u8 *(u32 x,u32 y,u32 id)` | 引数の保存・比較、`Building_WriteOccupancy` |

## 訂正の提案

F0516の「カメラ関数の戻り値を使わない」は、F0798で訂正しました。呼び出し元はS0を後続の判定に使います。

`0x1A5128` は `E2805C01`（`ADD R5,R0,#0x100`）と確認しました。早期returnへの置換ではS0の返り値は確立されません。今回は命令を変更していません。
