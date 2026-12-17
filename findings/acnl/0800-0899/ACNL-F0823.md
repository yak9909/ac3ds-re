---
id: ACNL-F0823
aliases: []
title: "プレイヤーのセーブの見た目の欄と、Mii を送る形にする・戻す関数"
summary: "セーブ +4 からの見た目の記録と +21946・+22286 の欄、+21656 の 168B の Mii を送る形にする 0x581FE0 と戻す 0x582154（thunk 0x6BC270）、AcPlayer の見た目関係の欄。"
date: 2026-12-17
category: save
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses: [0x581FE0, 0x582154, 0x582160, 0x6BC270, 0x689DDC, 0x5C25B4, 0x305F6C, 0x12EC54]
tags: []
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: sonnet-5.5
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

プレイヤーのセーブ（0xA480B）の欄（16 進）:

| 欄 | 中身 |
|---|---|
| +0x4 | 髪型（見た目の記録の先頭） |
| +0x5 | 髪の色 |
| +0x6 | 顔 |
| +0x7 | 目の色 |
| +0x8 | 日焼け |
| +0xA | 帽子（ItemID。以下 4B ずつ ItemID 8 個） |
| +0xE | 付ける物（ItemID） |
| +0x5498 | Mii（168B。直後の 1 バイト（Mii 先頭から +168）が状態） |
| +0x55BA | bit0 性別（0=男） |
| +0x570E | bit6 Mii マスク |

- `Save_PackPlayerMii` 0x581FE0 `(save)`: Mii の状態が 1 なら送る形にして状態を 2 にする。成功 1、失敗 0。状態が 1 でなければ何もせず 1。
- `Save_UnpackPlayerMii` 0x582154 `(save)`: 状態が 2 なら元に戻す（本体は 0x582160）。`Save_UnpackPlayerMii_thunk` 0x6BC270 はそこへの分岐。
- `vc_UPDATE` 0x689DDC `(AcPlayer*)`: 通信番号のセーブから、髪型・色・服・Mii マスクを AcPlayer と PlayerModel へ写し直す。
- `vc_SENDPACKETFUNC` 0x5C25B4 `(char 番号, const void* packet)`: 通信中なら 38B の状態パケットを送る。
- `vc_A_GETONLINEPLAYERINDEX` 0x305F6C `()`: 自分の通信番号。
- `Mem_CopyBytes` 0x12EC54 `(dst, src, bytes)`。

AcPlayer の欄（10 進）: +428 通信番号、+436 PlayerModel（埋め込み 624B）、+2236 状態パケット（38B。+1 状態、+8 通し番号、+14 引数）、+2336 服の控え、+2370 髪型、+2372 髪の色、+2376 目の色、+2380 Mii マスク。

## 根拠

- 0x581FE0・0x582160・0x582154・0x689DDC・0x5C25B4 の逆コンパイルと呼び出し元（0x6BC270 は NetTransfer の受信側、PlayerModel_Setup も 0x582160 を呼ぶ）。
- [ACNL-F0603]（通信相手への反映）、[ACNL-F0503]（髪型 +4・髪色 +5、長さ 0xA480）。
- 顔・目の色・日焼けの並びは [ACNL-F0596]・[ACNL-F0597] と事前の調べによる。

## 反証条件・未確認点

- 顔（+0x6）と目の色（+0x7）の並びは、今回は関数を読み直していない。
- 実機での確認はしていない。
