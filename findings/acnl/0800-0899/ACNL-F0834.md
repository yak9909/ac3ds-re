---
id: ACNL-F0834
aliases: []
title: "持ち物の画面から地面へ落とす 3 つの入口と、掴んだ品を元の枠へ戻す手順"
summary: '持ち物の画面から地面へ落とす入口は、引いて落とす（0x19CB74 の落とし先 18）、選択の「じめんにおく」（0x19AD30）、「うえる」（0x19ACA4）の 3 つ。落とさずに品を元の枠へ戻すには、DragIconControl_FinishDrag(制御, 1, 音) の後に入力待ち 0x19CB74 へ切り替える。'
date: 2026-12-23
category: actor
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses:
- 0x0019CB74
- 0x0019AD30
- 0x0019ACA4
- 0x0019DDB8
- 0x0019C4C8
- 0x0029B364
- 0x0026FDA8
- 0x00596084
- 0x00595FEC
- 0x00767200
tags: []
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: opus-5.6
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

**入口**
- 引いて落とす: 入力待ち 0x19CB74 が、制御（画面 +41392）が決まった時に、掴んだ枠を +204、落とし先を +208 に置く。落とし先 18 が地面。Item_CanPlaceHere 0x26FDA8(窓, 品, 枠の印) が真なら 0x19AD30、偽なら隣の穴へ埋める（0x598EC4 → 0x19A1C8）か、植える（0x595FEC）。
- 選択の「じめんにおく」: 0x19AD30(画面)。屋外では Player_DropItem 0x596084 を呼ぶ。
- 選択の「うえる」: 0x19ACA4(画面)。
- 枠の印が 0 でない品（包んだ品）は 0x26FDA8 が偽になる。

**成功と失敗**
- Player_DropItem・Player_PlantFlower が −1 なら、画面 +220 に案内の番号（46・28）を入れ、0x19DDB8 の状態へ移る。0 以上は 4 つの枠の番号で、0x19C4C8・0x19C424 が返事（0x596C84）を待ち、2 で枠を空にする。
- 0x19DDB8 は、案内が閉じた後に **DragIconControl_FinishDrag 0x29B364(制御, 1, 0x1000402) → 0x815E8C(画面 +164, 0x19CB74, 0)** を行う。品は枠に残り、アイコンが元の位置へ戻る。
- よって、入口でこの 2 つだけを行えば、案内を出さず、品も減らさずに、アイコンを元へ戻せる。

**植える品への変換**: 0x767200(品, 出力) が真なら、出力に植えた後の品（種 → 花、苗 → 木など）が入る。偽ならそのままの品。

確度: 3 つの入口と失敗時の道は、命令と疑似コードで確かめた（MEDIUM）。入口で横取りした時の動きは実機で未確認。

## 根拠

```
0019AE2C BL Player_DropItem / 0019AE38 MOVEQ R0,#0x2E / 0019AE50 STR R0,[R4,#0xDC]   ; 46 番の案内
0019DDB8: sub_29B364(a1 + 41392, 1, 16778242); … vc_SUB_8176E4(a1 + 164, sub_19CB74, 0)
0084A3C4 = 0x0019DDB8, 0084A424 = 0x0019C4C8                                          ; 0x19AD30 の移り先
```

- 0x5979E4（落とすマス探し）の第 4 引数 = 0 は置ける地面、1 は植えられる地面。

## 反証条件・未確認点

- 入口で戻した後に、持ち物の画面が操作できなくなる、またはアイコンが戻らないなら誤り。
- 0x2AEE10（別の画面の落とす処理）は、この 3 つを通らない。
