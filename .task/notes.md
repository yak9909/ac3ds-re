# #176 作業結果

## 現在の状態

新しい指定コピー A:/Disassemble/ac3ds-workspace/_local/worktrees/ac3ds-re/176/_local/idb/acnl_jpn_v15.i64 に適用済み。保存・閉鎖し、再度開いて名前・サイズ・ポインタ種別・記録IDコメントを確認して閉鎖。その後 export_symbols.py を実行し、symbolsへ対象差分を反映した。正本と旧 builds 配下の作業コピーは開いていない。

- 0x949D3B: g_MenuInputResult。指定 unsigned char はIDAの表記で unsigned __int8、1 byte。MEDIUM、refs ACNL-F0789。
- 0x94A654: g_BsSkb、void *、4 byte。指定コピーに既存BsSkb型がなかったためレイアウトを新設せずポインタだけを型付け。MEDIUM、refs ACNL-F0790。
- グローバルと関係する8関数のコメント先頭に記録IDを付与。既存symbolsのコメント本文を保持して接頭行だけを追加。
- 全量exportは新しい作業フォルダ内に保存。対象外の関数・グローバル・型などを取り込まないよう、symlibで対象2行と変更したコメントだけを反映した。
- application.json、export.log、保存前symbolsのコピーと検証スクリプトは新しい _local/idb 内。TMP/TEMP/IDAUSRも同フォルダ配下を使用。
- ゲームAPIの再生成・検証は司令塔が担当（ユーザー指示）。

## 検査

前回までの事前確認は指定Pythonで addr 2件と search（取消・keyboard・BsSkb）を完了。記録はkb.py newで作成済み。
今回の最終変更後、対象外の全行と型宣言の一致、2件の名前・型・サイズ・根拠IDを確認済み。kb.py index成功、lint --strictは809件エラーなし。auditは1073ファイル問題0件。変更ファイルと生成物の実ファイル追加監査も35ファイル問題0件。対象外CSVの書式だけの差分は元に戻し、行の内容が同一であることを再確認した。IDBは保存・閉鎖済み。残作業なし（司令塔が行うゲームAPI再生成・検証を除く）。

## 一次根拠

ACNL-F0789/ACNL-F0790に書き手・読み手の命令番地を記録。両方MEDIUM、今回実機追試なし。
- 共有byte: 57B778の条件付き書込み、6D5510のLDRBと0分岐、6D1BBCのカタログ要求2、21CF20の終了0/1、28C5C0の結果46かつ値1。
- BsSkb参照: 57E72Cの初期化完了時公開、57F944のReleaseで0化、1938D0の0待ちと親の破棄。
- 一次資料は指定の全関数書き出し・xrefs.tsv（commit 0544ce4a718860cc55ba7aefcd0800418d8f51c8）。旧コメントとxrefのkindsは一次根拠に数えない。
