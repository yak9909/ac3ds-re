---
id: ACNL-F0929
aliases: []
title: "村訪問リストの生成と駅モジュールのリンク"
summary: "村訪問リストはメニュー 0x77 と 0x78 でプロファイル 595 を共有し、駅モジュールのコンストラクタを呼ぶ。駅モジュールと MatchingList を準備すれば村の屋外でも一覧を表示できる。"
date: 2026-12-29
category: ui
build: acnl_jpn_v15
confidence: HIGH
tool: IDA
addresses: [0x0022F2E8, 0x006D1DE0, 0x007EAA04, 0x001504F4, 0x001504F8, 0x0094D63C]
tags: []
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: gpt-6
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

村訪問リストは駅モジュールに実装されている。画面生成に必要なのはリンク済みの生成先と訪問先データなどの準備で、駅に滞在していること自体は必須ではない。HIGH。日本版のメニュー表・生成コード・再配置表を照合し、駅でリンク先を実測した。駅内と村の屋外で同じ一覧にセッション情報を表示できた。

## 根拠

- 0x0022F2E8 は 0x00126D90 の結果を 0x006D1DE0 に渡し、メニュー 0x77 または 0x78 を要求する。0x00787604 と 0x0078760C は共通の半語 0x00881664（595）を使う。0x006D1330 の要求受付後、0x006D10A8 が画面生成を進める。
- 0x007EAA04 は 0x77B8 バイトの確保に成功すると 0x001504F4 に分岐する。直後のスロット 0x001504F8 は static.crs の ModuleStation のセグメント 0、text +0x2938 に対応する。駅の実測でヘッダ 0x00BDC000、text 0x00BDC180、スロット値 0x00BDEAB8。0x0094D63C の MatchingList は 0x308B20D0。
- 駅でこのコード領域を svcQueryMemory で調べた際の MemInfo は base=0x00BDC000、size=0xC000、perm=1、state=0xA（AliasCode）。同時にデバッガの getmemregions は r-x と表示した。この環境では svcQueryMemory の実行ビットだけでリンクの成否を判断できない。
- 以下は ModuleStation.cro の text 先頭基準。+0x1E88 は MatchingList を画面 +0xF98 に保存する。+0x1EB0 から Layout/TripList/trip_list.arc を読み、+0x2088 で 0x78 の場合に更新ボタンを加える。+0x9D00 が行を設定する。
- 2026-12-29 の実機確認では、0x77 の画面で行の供給を島セッション用に差し替え、駅内と村の屋外で一覧が開き、セッションも表示された。村では駅モジュールと MatchingList を別途準備した。解析メモは _local/evidence/gohan-275/controller-island-static-20261229.md。

## 反証条件・未確認点

村で純正の村検索や渡航を完了できることは確認していない。0x78 の更新操作や参加者名の取得も今回の実機確認には含まれない。実測アドレスと権限の値は駅での一例であり、別のロード先や実行環境での一致は前提にしない。
