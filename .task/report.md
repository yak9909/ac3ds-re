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

---

## 続きの実行の報告（2026-12-22T10:41:00+09:00）

DONE

差し戻しの 6 項目はすべて直しました。IDB を保存して閉じ、symbols を書き出し直しました。`kb.py index` を通し、`kb.py lint`（843 件、エラーなし）と `audit.py`（問題 0 件）も通りました。

## 項目ごとの結果

1. **PlayerHeadSlot: 直した。**
   - 1304 B と他の欄の位置は変わっていません（type_inspect で確認）。
   - +36 は u8 `swap_count` にしました。根拠は StepDoubleBuffer 0x7C847C の LDRB 0x7C8490 と、0x7C8648〜0x7C8650 の LDRB・ADD・STRB です。下位 1 bit が今使う側で、読み込み先は反対側です。
   - +40 は `loading_key[20]`（読み込み中の鍵）にしました。
   - +60 は u8 `loading`、+61 は s8 `defer_flag`、+62 は u8 `load_result` にしました。
   - +61 は a3==0 のとき完了で 1 になる印です。+62 は vtable[5] の戻り値で、0 なら中断します。この 2 つは意味を言い切れないので控えめな名前にしました。
   - +668・+672 は `PlayerFaceSlot *` にしました。根拠は PlayerHeadBank_SetSources 0x2722F4 が設定し、LoadStep 0x2718FC が顔の枠として使うことです。
   - F0822 の頭の枠の項と、未確認点（+61・+62）も直しました。
2. **AcnlPlayerSave: 直した。** 型の説明と、bank・medals・wallet・meow_coupons の 4 件の注釈を元の文のまま戻しました。サイズ 42112 は不変です。symbols の `local_types.h` の 752・764・766・768・770 行に出ていることを確認しました。型の説明は「Only the four resource fields and the player look/Mii fields ([ACNL-F0823]) are interpreted」に変えた 1 文だけが元と違います。
3. **GfxRenderContext: 直した。** +36 は `prev_material`（前に適用した材質）にしました。根拠は BindMaterial 0x494B4C の 0x494B58 での +32 と +36 の比較と、0x494C3C〜0x494C40 の +32→+36 の写しです。+8・+28・+20 も同じ関数から言える範囲を書きました。+8 の中身と +28 の本来の意味は未確認と書いています。サイズ 300 B は不変です。F0821 の表と addresses（0x494B4C を追加）と根拠も直しました。
4. **F0822 の pm+456 と pm+448: 直した。**
   - bit0 は CreateStep 0x1CF0D8 の末尾で、第 3 引数が 0 でなければ 1、0 なら 0 になります。bit1 は Setup 済み、bit2 は完了です。
   - pm+448 は vc_GETTANDATAOFFSET 0x711F4C の返り値（0..7）で、Setup 0x1CF474 が 0x1CF4A8 の呼び出しで設定します。
   - 記録と、PlayerModel の `tan`・`state_flags` の型注釈の両方に書きました。サイズ 624 B は不変です。
5. **F0823 の並び: 確認できたので根拠に足した。** 顔 +0x6・目の色 +0x7・日焼け +0x8 の並びは、LookRecord_GetFace 0x711F0C・LookRecord_GetEyeColor 0x711F2C・vc_GETTANDATAOFFSET 0x711F4C の逆コンパイルで確かめました。見た目の記録はセーブ +4 なので位置が合います。「読み直していない」の未確認点は外しました。
6. **0x6BBE30: 直した。** `Save_PackPlayerMii_thunk` に改名し、型は `int __fastcall(struct AcnlPlayerSave *save)`、コメントは `[ACNL-F0823] Save_PackPlayerMii への thunk。` にしました。0x6BC270 と同じ形で、symbols の CSV にも反映されています。F0823 の本文と addresses にも足しました。

## 未確認点
- PlayerHeadSlot の +61・+62 の意味。
- GfxRenderContext の +8 が指す物の型と、+28 の本来の意味。
- 実機での確認はしていません。

## 迷った判断
- +61・+62 は、言い切れないので名前を控えめにしました（`defer_flag`・`load_result`）。
- 依頼文の「isBoy」は、CreateStep の第 3 引数が非 0 のときに bit0 が 1 になるという意味で書きました。CreateFromProfile 0x1CF090 は `(profile+0x55BA の bit0)==0` を渡します。人形 0x2ECB30 は 0 を渡します。
- F0821〜F0824 は未コミットの自作の記録なので、直接編集しました。F0824 は影響がなく、変更していません。

## 依頼の範囲外の変更
なし。

## 使ったゲームの事実
- 0x7C847C StepDoubleBuffer: +36 の回数、+40 の鍵、+60〜+62、+64 の loaded_keys（HIGH、静的に読んだ範囲）。
- 0x2722F4 SetSources と 0x2718FC LoadStep: +668・+672 は顔の枠（MEDIUM）。
- 0x494B4C BindMaterial: +32 と +36 の関係（MEDIUM）。
- 0x1CF0D8 CreateStep の末尾と 0x1CF474 Setup: pm+456 の bit0〜2 と pm+448（MEDIUM）。
- 0x711F0C、0x711F2C、0x711F4C: 見た目の記録の顔・目の色・日焼けの並び（MEDIUM）。
- 0x6BBE30: `B 0x581FE0` だけの 4 B の thunk（HIGH）。

## 訂正・統合・新タグの提案
なし。
