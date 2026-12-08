# 深い検証の指摘を反映
F0466（Opus/S/HIGH）の実測と6D41B0/6D581C/6D5B4C/6D6AC4を一次命令列で再照合。M下位残留は静止と両立し、M0は必要条件でない。F0787/F0788の境界・入口・表をM&8000=0かつ+6419/+6420=0（他の完了条件も併用）へ修正。旧analysis.mdのM0断定は現記録で訂正したため採用しない。
必須1/2と推奨a〜eを反映。20入口はnative結果1と区別、参照欠落なら1939B8待ち。57D720のNUMBERS分岐非経由、949D3B!=0の決定は14、193C3Cの800解除、命令3とbackの決定側更新の差を明記。6D41B0内の80解除の直接条件は6D5C70のplayer有無/715C2Cであり、部屋条件単独とは断定しない。
根拠追加は_local/evidence/171/review-*.txt。review-check.pyが追加precheck、index、audit、lintを実行、review-checks.jsonへ保存。ジョブj648はexit0、audit1072ファイル/問題0、lint807件/エラーなし（索引更新警告あり）。根拠アドレス追加後の索引再生成とlint、2記録のworking fileへのaudit.scan_fileはreview-final.py（j650）でexit0、警告なし。review-final.json参照。初回の追加検査はローカルinspect.pyの標準モジュール衝突で失敗し、sys.pathから作業資料ディレクトリを外して解決済み。F0466等の既存記録は未変更。F0785にもM0必須の境界が残るため司令塔へ訂正提案を報告する。

# 事前確認
司令塔のprecheck.md、F0785/F0786の正本、topics/acnl/bottom-screen-widgets.mdを採用。引継ぎprecheck.jsonに対象番地・日本語/英語/コード名検索済み。既存の結論は再定義しない。

# #171 再開後
F0787/F0788は前回prepare.pyで採番済みと確認し、重複採番せず本文反映。共通部分と型別入口、静止した通常チャットの949D3B byte0 + MENU_FLAGS word OR20、持ち物back静止時のタブ命令3、受付段、復帰列、trace全13行を記載。
verify.pyで引継ぎ39関数とexport原本の本文一致を検証（改行正規化）。追加24関数はextra-*.txt/verify-functions.txt。source-check.jsonとverify.logに根拠。全添付binを読取り、停止tabの+6419=1/+6420=0/M8080を再確認。既存コメントは根拠に不採用。
正常取消、二通知組合せ、命令3での正常復帰は実機未確認。確度MEDIUM。全メニュー/特殊部屋へ一般化しない。
finish.pyがstamp --self（環境変数欠落のため実行環境のgpt-6を明示）、index、audit、lintを実行しchecks.jsonへ保存。最初のverify.py構文ミスと1秒timeout、stamp環境欠落は修正済み。最終ジョブj640はexit 0で終了。checks.jsonにstamp/index/audit/lintの全結果を保存し、audit問題0・lintエラー0を確認。
git/gh直接実行・IDB操作なし。作業用出力は本ツリーの_local/evidence/171のみ。共有のchanged_filesに出る別プロジェクトは他作業のため触らない。
