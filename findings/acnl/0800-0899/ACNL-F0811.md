---
id: ACNL-F0811
aliases: []
title: "アイテムのモデルの引き方で使う判定 4 つ（家具の旗 0x3FFF、旗の区分 8、Item.bin の範囲、包み）"
summary: "fgobj_Object_BuildForItem / BuildItemModel が使う 4 つの判定関数に、振る舞いどおりの名前と const ItemID * の型を付けた。家具の旗が立つと葉のモデル fg_leaf_R（区分 8 なら fg_leaf_M）を引く。旗の意味そのものは未確定。"
date: 2026-12-14
category: item
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses:
- 7781892
- 3225172
- 3132224
- 7764272
- 7779056
- 7765088
tags:
- model
- furniture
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

アイテムの実体のモデルを引く処理（ACNL-F0478）で使う判定 4 つに、振る舞いどおりの名前と型を付けた。どれも引数は `const ItemID *`（{u16 id; u16 flags}）で、戻り値は BOOL。

| 番地 | 名前 | 中身 |
|---|---|---|
| 0x76BE04 | `FurnitureItem_HasVariantFlags` | `sub_767C60(item) && (item->flags & 0x3FFF) != 0` |
| 0x313654 | `FurnitureItem_IsVariantClass8` | 上と同じ条件に加えて `sub_76B2F0(item) == 8`（＝ `flags & 0x3FF` が 0x3D0 以上） |
| 0x2FCB40 | `Item_IsInParamRange` | `(item->id & 0x7FFF) - 0x2000 < 0x172B`（id が 0x2000〜0x372A） |
| 0x767930 | `Item_IsWrapped` | `(item->id & 0x6000) == 0x4000` |

名前を付けない補助（コメントだけ）:

- 0x767C60: `ItemParam_GetRecord(item)` が NULL でなく、`ItemParam_HasFurnitureActorFamily(record)` が真で、record の +6 の u16 が 1〜0x25F のとき 1。家具の系統かどうかの判定と見られる。
- 0x76B2F0: 0x767C60 が偽なら 0。`v = flags & 0x3FF` で、v=0 → 0、1〜7 → 1、8〜0x2BC → 2、0x2BD〜0x3CF → 4、0x3D0 以上 → 8 を返す。

モデルの引き方（写す側が必要な分）:

1. `fgobj_Object_BuildForItem` 0x58FB40 は、`Item_IsInParamRange` が真なら `fgobj_Object_BuildItemModel` 0x58E978 へ分かれる（0x58FDE4）。`Item_IsWrapped` が真なら、"fg_wrapping"（屋外 `g_FgobjIsOutdoor` 0x948E5F なら "fg_wrapping_out"）を `G3dResource_FindModelByName` で引く（0x58FE14）。
2. `fgobj_Object_BuildItemModel` は、Item.bin の記録の unknown_0B[0]（0xAA 以上なら 0）を種類とする。(+104 & 0x40000) かつ id 10585 なら 0xA3。続いて `FurnitureItem_HasVariantFlags` が真なら（0x58E9D4）、`FurnitureItem_IsVariantClass8` も真なら種類 9、そうでなければ 8 にする（0x58E9E8）。
3. 種類から `ItemModel_NameForType` 0x5350C0 の表 0x87244C（1 件 12 B {屋外の名前, 屋内の名前, int}）で名前を引く。種類 8 = {"fg_leaf_R_out", "fg_leaf_R", 1}、種類 9 = {"fg_leaf_R_out", "fg_leaf_M", 1}、種類 0・1 = {"fg_apple_out", "fg_apple", 1}。

## 根拠

- 4 関数の本体の命令と疑似C（書き出し `_local/builds/acnl_jpn_v15/export/functions/`）。0x76BE04 は `LDRH [R4,#2]` のあと `BICS #0xC000` で flags の下位 14 ビットを見る。
- `Item_IsInParamRange` の上限 0x172B は、`ItemParam_GetRecord` 0x535188 が Item.bin の記録を引く前の範囲の確認（`LDRNE R2,=0x172B; CMPNE R2,R0`）と同じ。BuildForItem でもこの判定の真の側だけが Item.bin の記録を使う BuildItemModel へ進む。この 2 つから MEDIUM。
- `Item_IsWrapped` は、真の側で包みのモデル "fg_wrapping" を引くこと（BuildForItem 0x58FE14）と、ACNL-F0485 の `Inventory_GetSlot` 0x723878 内の sub_768FFC が同じ 0x6000==0x4000 を判定することの 2 つから MEDIUM。呼び元は 50 以上（BsMenuItem_PlaceSelectedItem、ItemMenu_Build、ItemIconWidget_SetItem、ItemName_ResolvePhrase、Shovel_DecideState など）。
- 表 0x87244C の中身は IDA の作業用コピーで get_bytes / get_string で読んだ。
- `FurnitureItem_HasVariantFlags`・`FurnitureItem_IsVariantClass8` の名前は、本体の命令と、呼び元（BuildItemModel ほか 10 か所／15 か所）がどちらも家具の扱いで使うことに基づく。名前は振る舞いだけを表し、旗の意味は含めない。
- ACNL-F0810 で LOW として名前を付けずにコメントだけ置いた 0x76BE04・0x313654 を、本記録で補った（F0810 の訂正ではない）。

## 反証条件・未確認点

- flags の下位 14 ビット（0x3FFF）と下位 10 ビット（0x3FF）の意味は未確定。種類 8・9 で葉のモデル（fg_leaf_R / fg_leaf_M）を引くので、「葉の形で置いた家具」などの状態を表す可能性があるが、推定にとどまる。R と M の違いの意味も未確認。
- 0x76B2F0 の区分 1・2・4・8 の意味は未確認。
- `Item_IsWrapped` の 0x4000 のビットが、包み以外（手紙など）にも使われていないかは、50 以上の呼び元をすべては確かめていない。
- 実機での確認はしていない（静的のみ）。
