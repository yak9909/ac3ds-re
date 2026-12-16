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

---

## 続きの実行の報告（2026-12-16T16:42:50+09:00）

「直すべき点」の 1〜12 は全部直しました。結論は変えていません。

## 1〜12 の結果

| # | 結果 |
|---|---|
| 1 | 直した。F0818 の根拠を、1 を書くのは 0x31E438 と 0x31E9DC、0 を書くのは閉じ始めの 0x31E500 と Ctor に改めた。閉じ終わりの 0x31E4AC は +9288 を書かない事と、読む側の 0x19CB74 も書いた。 |
| 2 | 直した。F0818 の本文と 0x31EA74 のコメントで 9292 B を確定とし、根拠に 0x19F86C の 0x244C の確保を書いた。 |
| 3 | 直した。`B_btn` を使う関数を 0x31E8D0 にした。 |
| 4 | 直した。0x1CBBA8 の古いコメントから「Owner class identity unresolved; …」の文だけを除いた。残りの事実と ACNL-F0817 の行は残っている。 |
| 5 | 直した。新しい型 5 つに大きさのコメントを付けた。5 つとも大きさは全体と一致する。`SoundMgr` と `applet_ErrEulaMgrPrefix` には、欄が一部だけ判明している事も書いた。 |
| 6 | 直した。`LetterDragItemWindow` の +932 を `background_layout` にし、`layout_rest` を 296 B にした。F0818 の表にも足した。 |
| 7 | 直した。`applet_ErrEulaMgrPrefix` を 4020 B にし、F0815 に 0xFB4 の確保と 0x5CD7D8 の戻り値（1=開始、0=既に表示中）を書いた。分からない欄は `unk_` のまま。 |
| 8 | 直した。F0816 と 0x6B28A4 のコメントを「0 でないとき」にした。 |
| 9 | 直した。`InOutWindow` の `layout[412]` を、Layout 332 B（+4）と UiAnim 40 B × 2（+336・+376）に分けた。F0817 の欄にも書いた。 |
| 10 | 直した。F0819 と 0x6920CC のコメントに、座標が負のときに省く検査と、3・5 が含む場合を足した。 |
| 11 | 直した。F0820 に 0x4E5144 と 0x4E53B4（どちらも 0x4E4FD0 の中）を書いた。 |
| 12 | 直した。下の「名前・前提の訂正」の節で、その書き方にした。 |

## 確認の結果

- **型の大きさ**: 変更の前後で IDB の全部の型を比べた。変わったのは `applet_ErrEulaMgrPrefix` の 4016→4020 B だけ。
- **欄の位置**: 新しい型 5 つで、分けた欄と末尾の `unk_FAD`（3→7 B）のほかに動いた欄は無い。
- **IDB**: 保存して閉じた。展開ファイルは残っていない。
- **書き出しと検査**: `export_symbols.py` と `kb.py index` は成功。`lint` は 839 件でエラーなし、`audit.py` は 1104 ファイルで問題 0 件。
- **main の型との比較**: 違う型は指定の 7 つだけで、消えた型は無い。
  - 新しい型: `DragIconGroupSetupParams`・`InOutWindow`・`LetterDragItemWindow`・`SoundMgr`・`applet_ErrEulaMgrPrefix`
  - 中身が変わった型: `AcnlFurnitureLifecyclePrefix_F016`・`BsMenuItem`

## 未確認点

- 実機では何も確かめていない。
- `InOutWindow` の +336・+376 のアニメの役目は分からないので、`unk_anim_150`・`unk_anim_178` とした。
- `applet_ErrEulaMgrPrefix` と `SoundMgr` の `unk_` の欄の中身。

## 迷った判断

- `applet_ErrEulaMgrPrefix` は全体の大きさが決まったが、名前の Prefix は残した。依頼の 7 つの型名に入っているため。

## 依頼の範囲外の変更

- 0x5CD7D8・0x6B28A4・0x6920CC の関数コメントを、記録の直しに合わせて直した。報告が求めていたのは記録の本文だけ。

## 使ったゲームの事実

どれも静的解析だけで、確度は MEDIUM。

- `LetterDragItemWindow` の +9288: 0x31E438・0x31E9DC が 1、0x31E500・0x31EA74 が 0 を書く。
- `LetterDragItemWindow` は 9292 B で、+932 は背景の Layout へのポインタ: 0x19F86C。
- `applet::ErrEulaMgr` は 4020 B: 0x5CDE58 の中の 0x5CDE78。戻り値は 0x5CD7D8。
- `SoundMgr` は 3556 B: 0x121548。+3165 に 1 を書くのは 0x6B28A4。
- `InOutWindow` は 432 B で、+4 Layout、+336・+376 UiAnim: 0x1CBD9C。
- 家具を置けるかの判定: 0x6920CC。
- 状態を変える呼び出し: 0x4E5144・0x4E53B4。

## 名前・前提の訂正

既存の記録の誤りではありません。

- `LetterDragItemWindow` の +9288 は「開いている」旗（1=開、0=閉）。
- 0x2FF92C はセーブの番号 0〜7 を返し、8 は無効。紛らわしいのはラベル名 `vc_PLAYER_2_PPOFFSET`（F0388 の 70 行目と symbols）だけ。
