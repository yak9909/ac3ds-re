---
id: ACNL-F0821
aliases: []
title: "メニューの 3D（Scene 1）の切り替え・戻しと、描画の文脈へのカメラの結び付け"
summary: "0x4EF5DC / 0x4EF27C は今描く Scene（0x94CA2C、0=世界 1=メニュー3D）を切り替える・戻す。0x494D3C は描画の文脈の +40 にカメラを結ぶ。0x94CA44 は描画の文脈、0x94CA58 は結んだ Scene のカメラ。"
date: 2026-12-17
category: render
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses: [0x4EF5DC, 0x4EF27C, 0x494D3C, 0x94CA2C, 0x94CA44, 0x94CA58, 0x494B4C]
tags: [menu]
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

- `Render_BeginMenuScene` 0x4EF5DC（引数なし）: vc_POINT1 があれば +0x1A8 に vc_POINT1+768 を入れ、0x94CA2C=1。0x94CA2D に `*(0x24F098 が返す物)+360` を退避して、その欄を 1 にする。
- `Render_EndMenuScene` 0x4EF27C（引数なし）: vc_POINT1+0x1A8=0。0x94CA2C が 1 なら 0 に戻し、退避値が 0 なら +360 も 0 に戻す。
- `g_RenderActiveScene` 0x94CA2C（1 バイト）: 0=世界、1=メニューの 3D。
- `gfx_RenderContext_BindCamera` 0x494D3C `(文脈, カメラ, int force)`: 文脈 +40 が同じカメラで force=0 なら何もしない。違えば +40 に入れ、カメラ +328 の view（3x4）と +424 の projection（4x4）をシェーダー定数へ送る。
- `g_RenderContext` 0x94CA44: 描画の文脈へのポインタ。`g_CurrentSceneCamera` 0x94CA58: Render_DrawSceneIndexed が Scene 番号から得て結んだカメラ。

描画の文脈の欄（オフセットは 10 進）:

| 欄 | 中身 |
|---|---|
| +8 | BindMaterial 0x494B4C が `*(+8)+8` を材質 +32 と比べ、違えば sub_496298(+8, 材質+32) を呼ぶ物（中身は未確認） |
| +20 | ビット0 が 0 なら材質のモデルの MaterialActivator を呼ぶ。ビット1 が 0 なら材質の状態を適用する（BindMaterial） |
| +28 | 材質を替える時、`*(+8)+8` の +16 が 0 以上かつ新材質の +32 の +16 が負なら 0 を入れる値（0x494BD4。ほかの意味は未確認） |
| +32 | DrawMesh が入れる材質（今の材質） |
| +36 | 前に適用した材質。BindMaterial が +32 と比べ、違えば適用して、最後に +32 を +36 へ写す（0x494B58、0x494C3C〜0x494C40） |
| +40 | 今のカメラ |
| +64 | ライトの状態（+144 に組の表、+156 に前の組の番号） |
| +160 | 霧（ライトの状態 +96） |
| +164, +184 | ライトの状態の欄（+184 の初期値は -1） |
| +256〜+296 | 直前に送った状態の鍵 11 個（4 バイトずつ） |

## 根拠

- 0x4EF5DC・0x4EF27C の逆コンパイル。呼び出し元は持ち物（0x1959D0, 0x195D38）とカタログ（0x21B1CC, 0x21CF20）など。
- Render_DrawSceneIndexed の逆コンパイル（g_SceneContexts[番号] からカメラを得て 0x94CA58 へ入れ、0x494D3C を force=1 で呼ぶ）。0x494D3C の別の呼び出し元は 0x264B70。
- gfx_RenderContext_BindMaterial 0x494B4C の逆コンパイル（+32 と +36 の比較、末尾で +36=+32）。
- [ACNL-F0599]（MEDIUM）: Scene 0/1 の排他。

## 反証条件・未確認点

- 0x24F098 が返す物（`*0x94C9D4`）と、その +360 の欄の意味は未確認。
- +8 が指す物の型と、+28 の本来の意味は未確認。
- 実機での確認はしていない。
