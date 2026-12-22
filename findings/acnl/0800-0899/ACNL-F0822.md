---
id: ACNL-F0822
aliases: []
title: "PlayerModel の欄・仮想関数・作成と片付けの関数の型、部品の表の型"
summary: "PlayerModel（624B）の欄と部品の組 15 個、仮想表 [2][4][5]（アニメ・位置の更新・部品の更新と描画の表への追加）、作成と片付けの関数の引数、BankTable と部品の表 12 個の位置。"
date: 2026-12-17
category: render
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses: [0x1D3854, 0x1D3980, 0x1CF090, 0x1CF0D8, 0x1CF474, 0x1CEC10, 0x1CE8D8, 0x1AC1E8, 0x1D2BE8, 0x1D33FC, 0x1D2CCC, 0x2137CC, 0x2138FC, 0x2711AC, 0x2711A4, 0x4ED630, 0x49AE18, 0x7C847C, 0x2722F4, 0x2718FC, 0x711F4C]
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

仮想関数（仮想表 0x8E5F74）:

- [2] `PlayerModel_UpdateAnims` 0x1D2BE8: 体のノードのアニメと、枠が有効な各部品の更新。
- [4] `PlayerModel_UpdateWorld` 0x1D33FC: 体の world 行列と骨格を更新し、部品を体へ取り付ける。
- [5] `PlayerModel_UpdateAndQueueParts` 0x1D2CCC: 部品を更新し、BsPlayerMgr の部品の表へ積む。

AcPlayer_UpdateModel 0x653AD4 は [2] → PlayerModel_CalcAnim → [4] の順に呼ぶ。

`PlayerModel_CreateStep` 0x1CF0D8 `(pm, look, isBoy, a4, miiMask, bothFaces, onlineIndex)`: 完了で 1。
- look: 見た目の記録（プレイヤーのセーブ +4）。isBoy: 男なら 1。
- a4: pm+572 の float を a4 が 0 でなければ 1.0、0 なら 0.0 にする（用途は未確認）。
- miiMask: Mii マスク。bothFaces が 0 の時、0 なら顔の組 +332 だけ、1 なら +340 だけを取る。bothFaces が 0 でなければ両方。
- onlineIndex: 通信番号。自分の通信番号と一致するかの控えも作る。
- pm+456（状態）: bit0 は CreateStep の末尾で isBoy（第 3 引数）が 0 でなければ 1、0 なら 0。bit1 が Setup 済み、bit2 が完了（0x1CF0D8 の末尾）。

`PlayerModel_CreateFromProfile` 0x1CF090 は `profile+4` と `(profile[21946]&1)==0` を渡して CreateStep を呼ぶ。`PlayerModel_Setup` 0x1CF474 は `(pm, look, isBoy, miiMask, bothFaces, onlineIndex)`。

PlayerModel の欄（10 進）:

| 欄 | 中身 |
|---|---|
| +120 | 体の TransformNodeHolder |
| +324 | 体の組（{BankTable*, 番号}） |
| +332, +340 | 顔の組 a, b |
| +348 | 頭の組 |
| +356〜+436 | 部品の組 11 個（下の表の位置に対応） |
| +448 | 日焼け（見た目の記録の値そのものではなく、vc_GETTANDATAOFFSET 0x711F4C の返り値 0..7。Setup 0x1CF474 が設定） |
| +452 | 見た目の記録へのポインタ |
| +456 | 作成の状態（bit0 isBoy、bit1 Setup 済み、bit2 完了） |
| +512〜+540 | ItemID 8 個（+512 帽子、+516 付ける物） |
| +548 | 髪型（u8） |
| +552 | 髪の色 |
| +556 | 目の色 |
| +572, +576 | float（意味は未確認） |

部品の管理役（BsPlayerMgr+24）の中の表の位置 → pm の組:
0→324、156（顔、1 枠 284B）→332/340、4148（頭、1 枠 1304B）→348、13292→364、21680→356、30348→372、39016→380、47376→388、51872→396、60624（1 枠 2216B）→404、76152→412/420、76448→428/436。
BsPlayerMgr+76768 から描画用の部品の表 8 本（32B ずつ、7 件、+28 に件数）。

`BankTable`: +0 仮想表（[2] 使用中か、[3] 使用中にする、[4] 空きにする）、+4 枠の数（u32）、+8 使用中の数（u16）、+10 前に扱った番号（s16）。
- `BankTable_Acquire` 0x2137CC `(表, 組)`: 組が有効ならそのまま 1。空きが無ければ 0。
- `BankTable_Release` 0x2138FC `(表, 組)`: 組が無効か、片付けが済めば 1（組は {0,-1} になる）。まだなら 0。

頭の枠（PlayerHeadSlot、1304B。StepDoubleBuffer 0x7C847C の逆アセンブルによる）:
- +36（u8）: 回数。LDRB 0x7C8490、LDRB・ADD #1・STRB 0x7C8648〜0x7C8650 で増やす。下位 1 bit が「今使っている側」で、読み込み先はその反対側。
- +40（20B）: 読み込み中の鍵。
- +60（u8）: 要求中の印（1 バイト、LDRB）。+61（s8、LDRSB・STRB）: a3 が 0 のとき完了で 1 になる印。+62（u8、STRB）: vtable[5]（+0x14）の戻り値で、0 なら中断。+61・+62 の意味は言い切れず、名前は `defer_flag`・`load_result` と控えめにした。
- +64: 読み込み済みの鍵（20B×2）。
- +668/+672: 顔の枠 a/b（`PlayerFaceSlot *`）。PlayerHeadBank_SetSources 0x2722F4 が設定し、LoadStep 0x2718FC が顔の枠として使う。
ノード +444 は model-view。ライトの組は +12、+16、+68〜+72 を使う。

その他の型: `PlayerFaceSlot_RequestLoad` 0x2711AC `(枠, look, isBoy, variant 0=a/1=b)`、`PlayerFaceSlot_Unload` 0x2711A4 `(枠)`、`Scene_SubmitNode` 0x4ED630 `(TransformNodeHolder*, Scene 番号)`、`LightState_Reset` 0x49AE18 `(文脈+64)`。

## 根拠

- 各番地の逆コンパイルと呼び出し元。
- [ACNL-F0502]・[ACNL-F0503]（複製と部品の表。F0503 は実機の BP あり）。
- 部品の表の位置は PlayerModel_Setup の Acquire の第 1 引数と一致。

## 反証条件・未確認点

- PlayerHeadSlot の +61・+62 の意味。
- a4 と PlayerModel_CalcAnim 0x1CE8D8 の第 3 引数の意味は未確認。
- 仮想関数 3 つの名前は中で呼ぶ処理から付けた（実行時の確認なし）。
