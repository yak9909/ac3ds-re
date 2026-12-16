（ワーカーの最終の返答を司令塔が保存した）
BLOCKED

記録 6 件（ACNL-F0815〜F0820、どれも MEDIUM）は書けました。IDB の変更は保存できていません。原因は A: ドライブの空き不足とみられます（残り 62 MB、100% 使用）。

**残っている作業**
1. **IDB の保存**: 型・名前・コメントは、作業用コピーの `acnl_jpn_v15.id0` などの展開ファイルにだけあります（2 つの名前とコメントの文字列を確認）。`.i64` は変更前のままです。**展開ファイルを消さず、`.i64` で上書きしないでください。** 空きを作ってから作業用コピーを開き直して保存します。復元できるかは未確認です。
2. **名前の書き出し**: `export_symbols.py` は `--out` を付け忘れて失敗しました。保存後に実行が要ります。
3. **検査**: `kb.py lint` はエラーの行が 1 行残り、内容は未確認です。`kb.py index` も未実行です。`audit.py` は結果を見ていません。

## 未確認点
- 実機の確認は全くしていません。
- IDB 上の型の大きさは、`type_query` が空を返したため未確認です。LetterDragItemWindow の 9292 B は推定です。
- node +221 の意味（LOW）、InOutWindow の画面 0/1 の上下、家具 +1892 の 0x800 以外のビットは不明です。

## 迷った判断
- ErrEulaMgr の型は、読んだ欄まで（4016 B）の部分の型にしました。
- 予算が足りず、advisor は使っていません。

## 依頼の範囲外の変更
- 0x5CD7D8 と 0x1CBD9C にも名前を付けました（IDB は未保存）。

## 使ったゲームの事実
すべて MEDIUM です。
- 0x5CDAE4: エラー画面が入力を止めているか（呼び手の GameInput_IsMaskPressed など）。
- 0x947080: SoundMgr の単一体。+3165 は音の全停止（0x6B28A4、0x6B3D80）。
- 0x1CBBA8: InOutWindow の Layout の登録（0x1CBD9C）。
- 0x6920CC: 0=可、3・4・5=不可。後ろの 4 引数はプレイヤーのセル x・z、向き、探索の型（0x691AD4）。

## 訂正の提案
- 手紙の窓の +9288 は「隠れている」ではなく「開いている」旗です。
- 0x2FF92C が返すのはセーブの先頭ではなく、番号 0〜7（8=無効）です。

## 統合・重複の提案
- 型 AcnlDragIconGroupF010 と F012、AcnlPartsDragNodeF010 と F012 が重複しています。

## 新しいタグの提案
- `sound`

---

## 続きの実行の報告（2026-12-16T14:38:16+09:00）

型 2 件を作業用コピーに入れ直し、書き出しと検査まで終わりました。main との違いは、依頼にある 7 型だけです。

| 型 | 入れる前 | 入れた後 |
|---|---|---|
| `ItemDragWindow` | 前方宣言だけ（大きさなし） | 33896 B |
| `AcnlBsMenuChestPrefixF006` | 38708 B（古いバイト配列） | 38708 B（+80 `ItemDragWindow item_drag_window`、+33976 `DragIconControl drag_control`） |

- **取り込み**: `parse_decls` の誤りは 2 件とも 0 件です。ほかの型の大きさは変わっていません。
- **保存**: 保存して閉じました。展開ファイル（.id0・.id1・.nam・.til）は残っていません。
- **main の型との比較**: main は 309 型、書き出しは 314 型です。
  - 新しい型: `DragIconGroupSetupParams`・`InOutWindow`・`LetterDragItemWindow`・`SoundMgr`・`applet_ErrEulaMgrPrefix`
  - 中身が違う型: `AcnlFurnitureLifecyclePrefix_F016`・`BsMenuItem`
  - 消えた型: なし
- **書き出しの前との差**: `symbols/acnl_jpn_v15` で変わったのは、`types/local_types.h` と `meta.toml`（書き出しの時刻だけ）です。
- **lint**: 839 件の記録、エラーなし。
- **audit**: 1104 ファイル、問題 0 件。

## 未確認点
なし（今回の作業の範囲）。

## 迷った判断
なし。

## 依頼の範囲外の変更
- 記録の中身は変えていません。
- `_local/evidence/191/` に、作業用の `fix_types.py`（型の取り込み）と `cmp_types.py`（比較）を置きました。

## 使ったゲームの事実
新しく決めた事実はありません。入れた型の根拠は、既存の記録と main の定義の注釈のままです。
- `ItemDragWindow` は 33896 B。根拠は ctor 0x270110 と `BsMenuChest_Ctor`（ACNL-F0814、MEDIUM）。
- `DragIconControl` は 280 B。根拠は `DragIconControl_Ctor` 0x29BC78 と上の 2 つの ctor（ACNL-F0814、MEDIUM）。
