---
id: ACNL-F0903
aliases: []
title: "CRO（ModuleOutdoor など）のコード領域は書き込めない。本体の関数の側を、戻り先で見分けて替える"
summary: "読み込まれた CRO の .text は、読み取りと実行だけ。書くとデータアボートで止まる。本体（code.bin）が書ける環境でも同じ。CRO の動きを変えるには、CRO が中継を通して呼ぶ本体の関数を替え、LR が CRO の先頭＋位置かで見分ける。"
date: 2026-12-25
category: system
build: acnl_jpn_v15
confidence: HIGH          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x30744C, 0x94A80C]
tags: [hook]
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

確度 HIGH（実機で止まった時の値と、直した後の実機の動きが一致）。

- 屋外のモジュールの .text へ書くと、その命令でデータアボートになる。本体の領域が書き込めるようにしてある環境でも、後から読み込まれる CRO には効いていない。
- CRO の .data は、別の場所に置かれ、書き込める。
- CRO から本体の関数は、CRO の中の中継（`LDR PC, [PC, #-4]` と番地の 2 語）を通して呼ばれる。中継は LR を変えないので、本体の関数の入口で、LR = CRO の .text の先頭 ＋ 呼び出しの次の位置、となる。これで、決まった呼び出しの時だけ動きを変えられる。
- 屋外のモジュールの .text の先頭は、背景の管理役 `*(0x94A80C)` の仮想表 +0x24（毎フレームの関数、.text の先頭から 0x4CEC8）から求められる。読み込む場所は変わり得るので、いくつかの語を照合してから使う。

## 根拠

- 実機: .text の先頭 0xB02180、書こうとした番地 0x00B46FCC（先頭 + 0x44E4C、描く範囲の定数）、書く値 7.14 で SIGSEGV。値は書き換わっていなかった。
- 実機: 中継（先頭 + 0x1258）の 2 語は E51FF004 と 0030744C。
- 本体の `0x30744C` を替え、LR が先頭 + 0x44CD0・0x44CE0 の時だけ値をずらす形にすると、実機で止まらずに同じ効果が出た。

## 反証条件・未確認点

- メモリの保護を変える命令で CRO を書けるようにできるかは、試していない。モジュールを外す時の処理が、保護の変わった領域を受け付けるかも分からない。
- ほかの CRO でも同じはずだが、確かめたのは ModuleOutdoor だけ。
