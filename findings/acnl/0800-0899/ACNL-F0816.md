---
id: ACNL-F0816
aliases: []
title: "SoundMgr の単一体 0x947080 と、音を全部止めている旗 +3165"
summary: "g_SoundMgr（0x947080）は SoundMgr の単一体（3556 B）。+3165 が 0 でない間は新しい音を鳴らさない。"
date: 2026-12-16
category: sound
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x947080, 0x6B28A4, 0x6B3D80]
tags: ["rtti"]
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

- `g_SoundMgr` 0x947080 は `SoundMgr` の単一体へのポインタ。
- +3165 は中断で音を全部止めている旗。

| 欄 | 意味 |
|---|---|
| +3092 | 再生口 18 本 |
| +3164 u8 | 準備済み（0 だと鳴らさない） |
| +3165 u8 | 全部止めている |
| +3168 | 止めている理由のビット |
| +3172 | 再生口ごとの理由のビット 18 本 |

## 根拠

- `vtbl_SoundMgr_SingletonDisposer`。生成 0x121548、ctor 0x126738。
- +3165 に 1 を書くのは 0x6B28A4 の第 2 引数が 0 でないときだけ（経路 0x58C79C、呼び手 0x758EA0）。0 に戻すのは 0x6B3D80 と ctor。
- 読み手 0x6B40B8・0x582518・0x5825C0・0x582658・0x582998・0x6B1AE4・0x6B1D78 は、0 でないと鳴らさずに戻る。
- Game_PlaySound 0x58C7D4 は 0x6B40B8 に g_SoundMgr を渡す。

## 反証条件・未確認点

- 実機では確かめていない。+3165 が 1 の間に新しい音が鳴れば誤り。
- 理由のビットの一つ一つの意味は未確認。
