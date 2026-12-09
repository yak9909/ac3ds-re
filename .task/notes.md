# ac3ds-re#178 完了メモ

## 事前確認
- AGENTS.md、依頼文、precheck / record-finding / rename-and-type / report、docs/naming.mdを読了。
- kb.py addr/search（日本語・英語・コード名）/showとtopicsを確認。指定の既存10記録は全て格付けA。今回の結論と整合するためsupersedesなし。既存記録本文は変更していない。
- git・ghは直接実行していない。audit.py内部の読み取りだけはAGENTS.mdの例外に従った。

## 作成・反映
- ACNL-F0791: タブ27状態と表駆動PMF切替（MEDIUM）。同族4関数のthis補正の違いも確認。
- ACNL-F0792: 通常4経路の状態18への合流、チャット終了遷移を待機へ置換した実機観察（HIGHは観察条件限定）。
- ACNL-F0793: 状態7の後始末と持ち物経路の提供実機観察（HIGH）。
- ACNL-F0794: カタログの0x20終了、残留、15状態（HIGH）。
- ACNL-F0795: パスポートNeutral→Outの0x20消費と11状態（MEDIUM）。
- ACNL-F0796: コメント入力親の結果待ち・子閉鎖・親破棄と実機観察（HIGH）。
- 全関数書き出しall_functions.txt/xrefs.tsvをrgで検索。codebytes.read_bytesで表・文字列・vtableと入口命令語を確認。
- 作業用IDBだけに40関数・6データの名前と記録IDコメントを追加。symbolsへ書き出し、46件の名前/記録IDと旧名の保持を検証。型の推測は追加していない。
- 0x6D666C/0x6D6BD4はNOPから既存関数へ続く入口。0x6D5804は+6580へ0xC0をORしNOPの後BeginEnterへ続く。原本確認後、この3入口をIDBの関数として区切った。
- topics/acnl/bottom-screen-widgets.md §6と生成索引を更新。

## 検査
- 通常 tools/audit.py: 1079ファイル、問題0（checks.json / audit.log）。
- 最終作業ツリーをtools/audit.pyのscan_fileで監査: 1079ファイル、問題0。
- 最終 tools/kb.py lint: 815記録、エラーなし、警告なし。
- final-checks.jsonは全段exit0。export-final.log / audit-final.log / lint-final.log参照。

## 依頼文との差・未確認点
- 0x6D7098の第1引数はsub_583554が返す0x984030。依頼文の0x983F30は原本命令と合わず採用していない。報告で指摘する。
- 実機の出所は「2026-12-10 司令塔の GDB アタッチ・gohan の実装での利用者の実機確認」。生ログは今回未添付。全状態・全部屋の実機追跡、各通知を単独で省いた必要性比較は未確認。
- 報告は最終返答のみ。.task/report.mdは作成していない。

## 証拠
_local/evidence/178/ のprecheck.txt / existing.txt / selected_functions.txt / state18-xrefs.tsv / tables.json / entry-extras.json / records.json / names-applied.json / symbols-preservation.json / final-checks.json。symbols-preservation.jsonは空配列。補助スクリプトと途中の失敗ログも同所に保存。最終状態はfinal-checks.jsonの全段成功を正とする。
