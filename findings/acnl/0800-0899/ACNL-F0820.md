---
id: ACNL-F0820
aliases: []
title: "家具のアクターの +1892 の旗・vtable+144 と、室内カメラの欄の表"
summary: "家具のアクターの +1892 の 0x800 は ChangeState(6) の後回しの予約。vtable+144 は準備済み（+1528==2）かを返す。室内カメラの欄の表。"
date: 2026-12-16
category: actor
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x750BB8, 0x570BD4]
tags: ["furniture", "camera"]
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: opus-5.5
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

家具のアクター（`AcnlFurnitureLifecyclePrefix_F016`）:

| 欄 | 意味 |
|---|---|
| +15 | 破棄の要求 |
| +102 bit1 | 生成の最終化の完了（アクター共通の欄） |
| +1528 | 状態（2=準備済み） |
| +1892 u16 | 旗。0x800=準備が終わったら ChangeState(6) |
| +1972 | 今の層 |
| vtable+144 | 0x750BB8。+1528==2 を返す |

室内カメラ（`AcnlRoomCameraPrefix`、vc_CAMERA1 0x94A880 の先）:

| 欄 | 意味 |
|---|---|
| +4・+16 | 基準の位置・ずれ（各 3 float） |
| +28・+30・+32 | 仰角・向き（u16）・距離 |
| +36・+48 | 注視点・目の位置 |
| +242・+243 | 今のモード・次のモード |
| +276・+288 | 目標の基準・ずれ |
| +300・+302・+304 | 目標の仰角・向き・距離 |
| +309 s8 | 補間の番号（-1=無し） |
| +316 | 縦の段の表 |
| +340 | 補間の経過 |
| +424・+425 | 向きの段・縦の段 |
| +442 | 入力の固定 |

## 根拠

- 状態を変える 2 か所（どちらも 0x4E4FD0 の中。0x4E5144 と 0x4E53B4 の呼び出し）は、vtable+144 が真なら AcFtr_ChangeState(actor, 6)、偽なら +1892 に 0x800 を立てる。0x570BD4 が準備の終わりに 0x800 を見て、ChangeState(6) か準備済みにする。
- +102 は 0x5C3154・0x5C5200 がプレイヤーのアクターでも読む。
- カメラの欄は 0x1A15B0 の計算と、既存の型・ACNL-F0437 が合う。

## 反証条件・未確認点

- +1892 の他のビット（bit0・bit1・0x10・0x20・0x100・0x200）の意味は未確認。
- 実機では確かめていない。
