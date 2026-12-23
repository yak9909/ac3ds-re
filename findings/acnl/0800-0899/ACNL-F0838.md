---
id: ACNL-F0838
aliases: []
title: "掴んだ枠が元の位置へ戻る動きは、枠の +268 のずれを毎フレーム縮める段 0x2F5EE8 で行う"
summary: 'DragIconControl_FinishDrag の後の「元へ戻る動き」は、制御 +184 = 0x2F5EE8（仮想表 +56 = 0x29B65C）の段で、掴んだ枠（制御 +180）の +268・+272・+276 のずれを毎フレーム 0x94D410 の長さずつ縮め、0 になったら後片付けをして待機へ戻す。ずれを 0 にすれば、その回で終わる。'
date: 2026-12-23
category: ui
build: acnl_jpn_v15
confidence: MEDIUM
tool: IDA
addresses:
- 0x002F5EE8
- 0x0029B65C
- 0x0029B364
- 0x001C32F4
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

- 0x29B364（DragIconControl_FinishDrag）は、第 2 引数が 0 でなければ、制御 +184/+188 を {0x2F5EE8, 0} にする。掴んだ枠 +180 と落とし先 +260 は残る。
- 0x2F5EE8(制御) は仮想表 +56 を呼ぶだけ。DragIconControl の表 0x8EABB8 では 0x29B65C。
- 0x29B65C(制御): 0x1FFABC(枠) で今のずれを絵の位置へ反映し、枠 +268・+272・+276（x・y・z のずれ）の長さが 0 なら、落とし先と枠を手放し、手のカーソルの用意ができていれば待機 0x2F6810 へ移す。0 でなければ、*(0x94D410) だけ短くする（それより短ければ 0 にする）。
- よって、この段に入った時に 3 つを 0 にして 0x2F5EE8 を 1 回呼べば、動きなしで元の位置に戻る。
- 収納の画面（BsMenuChest_WaitInput 0x1C32F4）は、品を入れ替えた後に必ず第 2 引数 1 で 0x29B364 を呼ぶ。落とし先が無くて戻る時も同じ段だが、+260 は 0。

確度: 命令と疑似コードで確かめた（MEDIUM）。0 にして省く事は実機で未確認。

## 根拠

- 0x29B364: `if (a2) v8 = 3104488 (= 0x2F5EE8) … *(_QWORD *)(a1 + 184) = v8`。
- 表 0x8EABB8 の 14 番 = 0x29B65C。
- 0x29B65C: `v5 = sqrtf(x² + y² + z²); if (v5 == 0.0) …; else if (flt_94D410 <= v5) ×(v5 − flt_94D410)/v5; else 0`。

## 反証条件・未確認点

- ずれを 0 にしても、絵が落とした位置から動いて見えるなら、ほかにも動かす所がある。
