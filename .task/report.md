（ワーカーの最終の返答を司令塔が保存した）
DONE

## 未確認点
- 全体が静的解析だけで、実機では確かめていません。`PlayerModel` の仮想関数3つ（0x1D2BE8・0x1D33FC・0x1D2CCC）の名前も、実行時には確認していません。
- `CreateStep` 0x1CF0D8 の第4引数は、`pm+572` の float を 1.0 か 0.0 にしますが、用途は不明です。`CalcAnim` 0x1CE8D8 の第3引数の意味も不明です。
- 0x24F098 が返す物と、その `+360` の意味は未確認です。
- 0x94CA2D の意味は未確認です（`BeginMenuScene` が値の退避に使います）。
- 描画の文脈の `+8`・`+28`・`+36` の意味は未確認です。
- セーブの顔（`+6`）と目の色（`+7`）の並びは、今回セーブ側の関数を読み直していません。`PlayerModel` 側の `+548` 髪型・`+552` 髪の色・`+556` 目の色は確かめました。
- GPU の大域3つ（0x96F088・0x96F08C・0x96F090）と PICA レジスタの対応は推定です。
- `PlayerPartBanks` の枠の内部は、型が部分的です。
- `AcPlayer` 全体、ノード、ライトの組は型を作らず、記録の欄の表にしました。
- `Scene_SubmitNode` の第1引数は、IDB に `TransformNodeHolder` 型が無いため `void*` です。

## 迷った判断
- 既存の行コメントと繰り返しコメントは残し、関数コメントに記録 ID 付きで追記しました。
- 型だけを付けた関数は、symbols の `source=legacy-idb`・`refs` 空のままです。書き出しの道具が既存の行から引き継ぐ仕様で、記録との結びつきは関数コメントの ID と記録側にあります。
- 依頼の「14番地」「18関数」は、事前確認に列挙された数と合いません。列挙された番地（1節16件、2節16件）はすべて対象にしました。

## 依頼の範囲外の変更
- 0x582154 を `Save_UnpackPlayerMii` と命名しました（0x581FE0・0x6BC270 の相手です）。
- `PlayerModel_CreateFromProfile` 0x1CF090 と `PlayerModel_Setup` 0x1CF474 に型を付けました。
- IDB の `AcnlPlayerSave` の型を定義し直しました（大きさは 0xA480 のまま）。
- 0x94CA2D にコメントだけを付けました。

## 使ったゲームの事実
| 番地 | 内容 | 根拠の関数 | 確度 |
|---|---|---|---|
| 0x4EF5DC・0x4EF27C・0x94CA2C | メニュー3D の Scene への切り替えと戻し、今描く Scene | 呼び出し元、`Render_DrawSceneIndexed`、F0599 | MEDIUM |
| 0x494D3C・0x94CA44・0x94CA58 | カメラの結び付け、描画の文脈、今のカメラ | `Render_DrawSceneIndexed`、0x264B70 | MEDIUM |
| 0x581FE0・0x582154・0x582160・0x6BC270 | 送受信の形と Mii の欄の相互変換 | 呼び出し元（`NetTransfer` 受信側、`PlayerModel_Setup`）、F0603 | MEDIUM |
| 0x1D2BE8・0x1D33FC・0x1D2CCC | `PlayerModel` の仮想表の [2]・[4]・[5] | 仮想表 0x8E5F74、`AcPlayer_UpdateModel` 0x653AD4 | MEDIUM |
| `PlayerModel` の欄と部品の表 | 見た目・装備の欄と部品の確保 | `PlayerModel_Setup` 0x1CF474、0x3298E8、F0502・F0503 | MEDIUM |
| 0x94A374 | `BsPlayerMgr` のポインタ | 0x1C4688・0x1C4778・0x1C489C | MEDIUM |
| 0x96F088・0x96F08C・0x96F090 | 色書き・深度読み・深度書き | `gfx_MaterialActivator_Activate` 0x49C08C | MEDIUM |
| 0x955FF4 | 空の品の `ItemID` | `Player_SetHeadGoodsWithSound` 0x68B238 ほか | MEDIUM |
| プレイヤーのセーブの欄 | 見た目、帽子、付ける物、性別、Mii マスク、Mii | 0x689DDC、0x582160、F0503・F0596・F0597 | MEDIUM |
| 0x689DDC・0x5C25B4・0x305F6C・0x12EC54 | 更新、状態パケット送信、自分の通信番号、バイトコピー | 各関数とその呼び出し元 | MEDIUM |
