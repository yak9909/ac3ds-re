# 事前確認
司令塔のprecheck.md、F0785/F0786の正本、topics/acnl/bottom-screen-widgets.mdを採用。引継ぎprecheck.jsonに対象番地・日本語/英語/コード名検索済み。既存の結論は再定義しない。

# #171 再開後
F0787/F0788は前回prepare.pyで採番済みと確認し、重複採番せず本文反映。共通部分と型別入口、静止した通常チャットの949D3B byte0 + MENU_FLAGS word OR20、持ち物back静止時のタブ命令3、受付段、復帰列、trace全13行を記載。
verify.pyで引継ぎ39関数とexport原本の本文一致を検証（改行正規化）。追加24関数はextra-*.txt/verify-functions.txt。source-check.jsonとverify.logに根拠。全添付binを読取り、停止tabの+6419=1/+6420=0/M8080を再確認。既存コメントは根拠に不採用。
正常取消、二通知組合せ、命令3での正常復帰は実機未確認。確度MEDIUM。全メニュー/特殊部屋へ一般化しない。
finish.pyがstamp --self（環境変数欠落のため実行環境のgpt-6を明示）、index、audit、lintを実行しchecks.jsonへ保存。最初のverify.py構文ミスと1秒timeout、stamp環境欠落は修正済み。最終ジョブj640はexit 0で終了。checks.jsonにstamp/index/audit/lintの全結果を保存し、audit問題0・lintエラー0を確認。
git/gh直接実行・IDB操作なし。作業用出力は本ツリーの_local/evidence/171のみ。共有のchanged_filesに出る別プロジェクトは他作業のため触らない。
