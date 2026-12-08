---
id: ACNL-F0787
aliases: []
title: "下画面の退場入口は型別であり共通の破棄要求は入退場を代行しない"
summary: "下画面はactorの生成・破棄や状態切替を共有するが、表示退場と完了通知は型別である。共通の破棄要求はチャット・メニュー終了後の地図とタブの復帰を代行しない。"
date: 2026-11-24
category: ui
build: acnl_jpn_v15
confidence: MEDIUM
tool: exports+supplied-trace
addresses: [0x81B41C, 0x193988, 0x57B238, 0x19FC58, 0x6D1428, 0x2257E8, 0x6D5DA8, 0x6D5110, 0x6D41B0, 0x6D5B4C, 0x1939B8, 0x193C3C]
tags: ["menu","layout","map","chat","keyboard"]
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: gpt-6.1-sol
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

対象の生成・破棄フェーズ、状態機械、UiAnimは共通するが、全対象に同じClose命令・段・完了旗を適用する契約は確認できない。退場入口と完了通知は型別であり、actorの破棄要求だけでは表示退場と地図・タブ復帰を代行しない。
確度MEDIUM（各型の入口・消費側・解放側の独立した静的根拠）。

## 根拠

対象acnl_jpn_v15。offset・状態・命令は十進、mask/flagsは16進。
根拠はexportの関数本文と命令列。既存コメントは根拠に数えない。
抽出は_local/evidence/171/fn-*.txtとextra-*.txt、照合はsource-check.json、補足はanalysis.md。
登録先とactor寿命はF0779、命令と通知の基礎はF0756/F0771/F0780、40/80はF0786を採用する。

actor の生成/破棄フェーズと UiAnim、enter/calc の状態機械は共有する。
Actor_RequestDestroy は破棄要求であり、型別の表示退場やタブ/地図復帰を自動実行する「全ウィジェットClose」ではない。
0x81B41C の r0 は tab+20、r1 は登録calc番地、r2 はadjustor。新enterを即時呼ぶが旧calcの残務を実行しない。
メニュー一覧のnodeと常設タブの+20は同一の構造ではない。
全対象で同一の命令番号・In/Out段・完了flagを持つ共通契約は、確認した生成・更新・解放経路にはない。

|対象|入場|退場入口|完了|
|---|---|---|---|
|通常メニュー（持ち物）|Menu_RequestOpen後の型別Open。199F9Cが08、199F44が10（08を残す）|949D68へ20をOR。19FC58が毎フレーム読み、型別状態切替815E8C(self+164,19AAC0,0)が19AB74をenterとして実行|19AB74で20消費、ItemDragWindow_BeginExit。19AAC0で遷移終了後08/10解除・破棄|
|チャット親|193A40がmgr+492を公開、193890が子23E生成、193850が80待ち|入力待ち193764の結果ready=1/result=1、又は20の別入口。20時はparent+DC/live94A654が両方非0なら815C74(parent+40,1938D0,0)がenter193988を実行。一方でも0なら1939B8で両参照が揃うのを待つ|1938D0はlive keyboard=0待ちで自身の破棄要求、193C3Cがmgr+492=0、MenuFlagsの800解除|
|keyboard|WindowIn57CDC8→57CB20→ButtonsIn57CC9C/57CA00→Wait57B778|親193988(parent)が子vt+68を呼ぶ。通常の実体は57B238(keyboard)、追加引数なし|+4549=1、入力lock→ButtonsOut57CE64→WindowOut57CF04→破棄→57F944でlive=0、08/10/20解除|
|地図|949D25=1、6D1428で型別生成。村2B2720/2B266Cが01/02通知|949D25=0、6D1428→6D0B54→村2B3A98（他型は別関数）|型別Out完了・子破棄後、6D0E30がmgr+484=0/04|
|補助|949D29=1、6D1E14→22556Cが部屋別の子を生成|949D29=0、ready条件下で2257E8が子へ退場要求、+69=1|2252E8が子の終了監視。225778がmgr+488=0/04|
|タブ|6D581C BeginEnter→6D5B4C UpdateEnter|949D24=7は表示タブの一括Out（6D5DA8→6D6528）。通常メニューの戻るは命令3→6D4EE8/6D4E5C（back単独）|一括の実アニメ完了枝は+6580=0とmask/binding解除。8000なしの即完了枝は下位対象を残す。back単独は6D5110(tab,10)で+6578の400だけ解除しMを変えない。常設actorは残る|

地図/補助の命令待機値は2、タブは11。命令の消費はアニメ完了ではない。
08/10/20は登録メニューの通知、01/02/04は地図/補助通知。40/80はkeyboard側であり全体の遷移中ではない。
タブのM=+6580とS=+6578は別であり、Mの8000とMenuFlagsの80を混同しない。
F0466の状態3でM=1DF/S=81DFという実測と6D41B0/6D5B4Cの即完了経路により、静止にM=0を要求できない。M&8000=0かつ+6419/+6420=0に、型別calc・back/背景・actor寿命等を併せる。M==0待ちは復帰済みでも終わらない場合がある。
チャットの外部二通知（949D3B=0/flags20）はネイティブ取消の組（949D3B=0/522D40(1,1)）と別で、57D720のvc_NUMBERS 10/20分岐を経由しない。詳細な差と受付条件はF0788。追加一次根拠は_local/evidence/171/review-*.txt。


具体的な受付段と正常復帰列は[ACNL-F0788](ACNL-F0788.md)。

## 反証条件・未確認点

全地図型・補助子・全メニュー・特殊部屋の全経路の網羅ではない。
確認範囲を横断して型別退場・画面一覧空待ち・地図同期復帰まで行う共通入口が見つかれば結論を再検討する。
Actor_RequestDestroyが担う寿命管理と、型別Outアニメを混同しない。
