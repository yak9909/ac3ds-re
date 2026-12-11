（ワーカーの最終の返答を司令塔が保存した）
DONE_WITH_CONCERNS

依頼された名前・prototype・型・誤名の訂正は、IDB の作業用コピーと symbols の両方に入れました。記録は ACNL-F0810 です。

- 書き出しを前の基準と比べ、消えた行が 0 件、関数の refs 欄が減っていないことを確かめました。
- `kb.py lint` と `audit.py` は、どちらもエラーと問題が 0 件でした。
- ただし、prototype の引数の意味など、確かめきれていない点が残っています（下に書きます）。

## 未確認点
- **50 関数の prototype の引数**: 型を決めたのは self だけです（上の構造体へのポインタ）。残りの引数（arg2 など）の型と意味は、逆コンパイラの推定のままです。
- **fgobj_\* と nwlyt_\* の第 1 引数**: int のままです。中身の構造が決まっていません。
- **0x948F90 `g_FgobjDrawFuncTable`**: unsigned int[4] とし、中身は {0x58F6B8, 0, 0x58FA78, 0} です。
  - 0x948FA0 から先にも {0x592AE0, 0, 0x592488, 0} が続きます。同じ表の続きかどうかは確かめていません。
  - 1 項目が 8 B かどうかも確かめていません。
- **0x949CBC `kBsMenuMapListAnimNameTable`**: 項目の数を一次証拠で決められないため、型を付けていません（大きさは 4 のままです）。
- **Game_PlaySoundChecked 0x5827D0**: sub_6B1530 の 4 つの条件（+0xC5C != 0、+0xC5D == 0、+0xCB8 == 2、+0xCCC != 0）が何を意味するかは分かっていません。
- **0x76BE04 と 0x313654**: 確度が LOW なので、名前は付けずコメントだけにしました。
- **globals の finding 欄**: 新しい globals の行は、この欄が空です。F0804 などの表は欄が埋まっていますが、何から作られる欄なのかは突き止めていません。export のコードに "finding" を作る処理は見つかりませんでした。
- **実機**: すべて実機では確かめていません（静的解析だけです）。
- **confidence 欄**: export が空で出すので、functions の confidence 欄は空のままです。
- **0x2FE9FC の表記**: コメントでは引数を (buf, item, a3)、prototype では (ctx, arg1, arg2) と書いていて、揃っていません。

## 迷った判断
- **0x8736F8 の型**: 整数の配列にすると、表から enter・calc の関数への参照が消えるおそれがありました。そこで要素を `ItemSelectWindowStateEntry`（20 B）とし、enter と calc は void * にしました。比較では、関数の refs 欄は変わっていません。
- **上書きされた旧コメント 3 件**: 消さずに「 / IDA-opus-5.5-F05x: …」として後ろに残しました。
- **0x300A84 の引数**: 前の記録とコメントは「(field, x, z)・x-1 と x-2」と書いていて、誤りでした。Field_GetAttrAtCellXZ の prototype (x, z, layer)（ACNL-F013）に合わせて「(x, z, layer)・z-1 と z-2」に直しました。

## 依頼の範囲外の変更
- 書き出すたびに出る「変数名だけのコメント」30 件を、symbols の comments から除きました（基準と比べて余分に増える分です）。
- 本体の checkout の symbols を、比較の基準として読むだけに使いました（書き込みはしていません）。
- `kb.py index` で索引を作り直しました（lint の「生成物が古い」という警告を消すためです）。

## 使ったゲームの事実
すべて確度 MEDIUM（静的解析だけ）です。

| 事実 | 番地 | 根拠 |
|---|---|---|
| ItemSelectWindow の状態表は 4 項目 × 20 B。項目は {名前, enter の ptr, enter の adj, calc の ptr, calc の adj} | 0x8736F8 | get_int・get_bytes で直接読んだ |
| PMF の定数 | 0x8736A8 | 同上 |
| 19 B の表を sead_ControllerWrapper_SetIndexTable(self+68, 19, 表, 0) で使う | 0x84B4FC | BsMenuMgr_Init 0x6D3144 |
| ItemSelectWindow_IsIdle | 0x71C610 | — |
| BsMenuTab_ChangeState | 0x81B41C | — |
| fgobj の描画関数の表 | 0x948F90 | fgobj_DrawList |
| (x, z-1, layer) か (x, z-2, layer) の属性が 3 なら 2、そうでなければ FieldAttr_CollisionClass(Field_GetAttrAtCellXZ(x, z, layer)) | 0x300A84 | Field_GetAttrAtCellXZ 0x315688（ACNL-F013） |
| Game_PlaySound | 0x58C7D4 | — |
| Item_GetFieldObjDef は r0 を sub_768B58 にそのまま渡す | 0x2FD064 | 関数本体 |
| Field_GetMapManager は dword_9AEA04 を返すだけ | 0x6A53DC | 関数本体 |
| 0x31DECC は vc_FACE_EXPRESSION ではなく ItemSelectNameWindow_Build | 0x31DECC | ACNL-F0483 が前から誤りを述べている。あわせて ACNL-F0475 も参照 |

## 訂正の提案
- **0x31DECC の誤名**: `vc_FACE_EXPRESSION` を `ItemSelectNameWindow_Build` に改めました。F0483 が前から誤りとしていた件です。
- **0x300A84**: 旧版の「砂浜か」という説明は不正確です。ACNL-F0810 に書いたので、旧版の説明に頼っている記録があれば、見直してください。
