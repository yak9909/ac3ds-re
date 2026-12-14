（ワーカーの最終の返答を司令塔が保存した）
DONE

## 未確認点
- 0x76BE04・0x313654 が見る旗の意味（`flags & 0x3FFF` と `flags & 0x3FF`）は分かっていません。旗が立つと葉のモデル（種類 8 は fg_leaf_R、種類 9 は fg_leaf_M）が選ばれるので、「葉の形で置かれた家具」を表す可能性があります。ただし推定にとどまり、R と M の違いの意味も確かめていません。
- 0x76B2F0 は値を 1・2・4・8 の区分に分けますが、各区分の意味は分かっていません。
- `Item_IsWrapped` が見る 0x4000 のビットについて、包み以外（手紙など）に使われていないかは確かめていません。呼び元 50 以上のうち一部しか見ていません。
- 実機では試していません（静的解析だけです）。

## 迷った判断
- 0x76BE04 と 0x313654 は、旗の意味が決まらなかったので、振る舞いどおりの名前 `FurnitureItem_HasVariantFlags` と `FurnitureItem_IsVariantClass8` にしました。名前は「家具の系統で、旗のビットが立っている／区分 8 である」ことだけを表し、葉のことは入れていません。確度は MEDIUM です。根拠は、本体の命令と、呼び元の BuildItemModel での使い方（種類 8・9 を選ぶ）の 2 つです。
- 0x2FCB40 の名前は `Item_IsInParamRange` にしました（`Item_HasParamRecord` も考えました）。記録が本当にあるかまでは見ていないので、範囲だけを表す名前を選びました。
- ACNL-F0810（0x76BE04・0x313654 を LOW として名前を付けなかった記録）は訂正ではなく補完と判断しました。そのため新しい記録 ACNL-F0811 で `supersedes` は使っていません。
- `tools/sync/export_symbols.py` は、スキルの手順どおりに実行すると動きませんでした。`--out` が必須で、さらに `idapro` の読み込みに失敗します。`--out symbols/acnl_jpn_v15` を付け、`PYTHONPATH="C:/Program Files/IDA Professional 9.3/idalib/python"` を指定して実行しました。書き出しの前に MCP の IDB の接続（w185）を保存して閉じています。スキル rename-and-type の手順の文は直した方がよいかもしれません。

## 依頼の範囲外の変更
- 0x76B2F0 と 0x767C60 には名前を付けず、`[ACNL-F0811]` で始まる LOW のコメントだけを入れました。
- `python tools/kb.py index` で索引を作り直しました（lint が「生成物が古い」と警告したためです）。

## 使ったゲームの事実
- 0x76BE04 `FurnitureItem_HasVariantFlags(const ItemID*)`: `sub_767C60(item) && (flags & 0x3FFF) != 0` を返します。根拠は本体の命令（`LDRH [R4,#2]`、`BICS #0xC000`）と、BuildItemModel の 0x58E9D4 です。MEDIUM。
- 0x313654 `FurnitureItem_IsVariantClass8(const ItemID*)`: 上の条件に加えて `sub_76B2F0 == 8`（`flags & 0x3FF` が 0x3D0 以上）を返します。根拠は本体と BuildItemModel の 0x58E9E8 です。MEDIUM。
- 0x2FCB40 `Item_IsInParamRange(const ItemID*)`: `(id & 0x7FFF)` が 0x2000〜0x372A の範囲にあるかを返します。この上限 0x172B は ItemParam_GetRecord 0x535188 の範囲の確認と同じです。BuildForItem の 0x58FDE4 では、この判定が真のとき BuildItemModel へ進みます。MEDIUM。
- 0x767930 `Item_IsWrapped(const ItemID*)`: `(id & 0x6000) == 0x4000` を返します。BuildForItem の 0x58FE14 では、真のとき "fg_wrapping"（屋外なら "fg_wrapping_out"）のモデルを引きます。ACNL-F0485 の sub_768FFC も同じ判定をしています。MEDIUM。
- ItemModel_NameForType 0x5350C0 の表 0x87244C（1 件 12 B: {屋外の名前, 屋内の名前, int}）の中身は次のとおりです。IDA で読みました。HIGH ではなく静的解析だけです。
  - 種類 8 = {fg_leaf_R_out, fg_leaf_R, 1}
  - 種類 9 = {fg_leaf_R_out, fg_leaf_M, 1}
  - 種類 0・1 = {fg_apple_out, fg_apple, 1}
- 0x767C60（LOW、コメントだけ）: ItemParam_GetRecord が NULL でなく、ItemParam_HasFurnitureActorFamily が真で、記録の +6 の u16 が 1〜0x25F のとき 1 を返します。
- 0x76B2F0（LOW、コメントだけ）: `flags & 0x3FF` の値を区分に分けます。0 → 0、1〜7 → 1、8〜0x2BC → 2、0x2BD〜0x3CF → 4、0x3D0 以上 → 8 です。

## 訂正の提案
- スキル rename-and-type の手順に書かれた `export_symbols.py` の実行例には `--out` がありません。idalib の `PYTHONPATH` の指定も要ります。手順の文を直すことを提案します。
