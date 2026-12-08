（ワーカーの最終の返答を司令塔が保存した）
DONE

2 件を symbols に書き出しました。IDB は保存・閉鎖済み。厳格 lint・audit と対象外の差分検査も成功しました。

## 未確認点

実機追試なし。ゲーム API の再生成・検証は司令塔担当です。

## 迷った判断

`g_MenuInputResult` は `unsigned char`（IDA 表記 `unsigned __int8`）。既存の BsSkb 型がなかったため、`g_BsSkb` は `void *` とし、理由を記録しました。

## 依頼の範囲外の変更

なし。

## 使ったゲームの事実

- 0x949D3B／MEDIUM：0x57B778・0x6D1BBC・0x21CF20 が書き、0x6D5510・0x28C5C0 が読む共有結果 byte。
- 0x94A654／MEDIUM：0x57E72C が自身を公開し、0x57F944 が0化。0x1938D0 が0化を待つキーボード参照。
