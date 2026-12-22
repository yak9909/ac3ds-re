---
id: ACNL-F0824
aliases: []
title: "GPU の色書き・深度アクセス値の大域、BsPlayerMgr の大域、空の ItemID"
summary: "0x96F088/8C/90 は材質の適用が決めて GPU コマンドに写す色書き・深度読み・深度書きの許可値。0x94A374 は BsPlayerMgr へのポインタ、0x955FF4 は空の品の ItemID。"
date: 2026-12-17
category: render
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses: [0x96F088, 0x96F08C, 0x96F090, 0x94A374, 0x955FF4]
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

- `g_GfxColorWriteAccess` 0x96F088（u32、0 か 15）、`g_GfxDepthReadAccess` 0x96F08C、`g_GfxDepthWriteAccess` 0x96F090（u32、ビット 1 と 2）。材質の適用の末尾で決め、0x96F070 からの 40B の GPU コマンドの雛形として写す。
- `g_BsPlayerMgr` 0x94A374: BsPlayerMgr へのポインタ。部品の管理役は +24。
- `g_EmptyItem` 0x955FF4: 空の品の ItemID（4B）。

## 根拠

- gfx_MaterialActivator_Activate 0x49C08C の末尾（値を作り、Mem_CopyBytes で 0x28 バイトを g_GpuCmdPtr へ写す）。同じ大域へは 0x4A17B8、0x4A2838 も書く。
- BsPlayerMgr_SetGlobal 0x1C4688・BsPlayerMgr_ClearGlobal 0x1C4778 が 0x94A374 に書き、HumanBankMgr_Get 0x1C489C が読む。
- Player_SetHeadGoodsWithSound 0x68B238 などが 0x955FF4 を空の品として写す（参照元は 500 以上）。

## 反証条件・未確認点

- 雛形のヘッダ（どの PICA レジスタか）は静的な初期値に無く、レジスタ番号との対応は値の範囲と並びからの推定。
