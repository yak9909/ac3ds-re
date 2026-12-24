---
id: ACNL-F0866
aliases: []
title: "草の表を書いた後に区画ごとの VRAM の写しへ写し直すと、部屋を移らずに見た目が変わる（F0860 の手順の実機確認）"
summary: 'ACNL-F0860 の「その場で変える手順」が実機で効いた。草の濃度の表を書き、メモリへ書き戻してから、区画の画像が持つ VRAM の写しへ 0x7B0044 で 0x4000 バイトを写し直すと、村の草の見た目がその場で変わる。元の値に戻す時も同じ。'
date: 2026-12-24
category: field
build: acnl_jpn_v15
confidence: HIGH
tool: export+capstone
addresses: [0x007B0044, 0x0018EBE4, 0x0094A80C]
tags: [map]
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

確度 HIGH（実機で確認。手順の番地と形は ACNL-F0860 のまま）。

- 村の屋外で、F0860 の手順 1〜4 を行うと、部屋を読み直さずに地面の草の見た目が変わる。元の濃度に戻した時も、その場で戻る。
- 写しを探す時は、次の全部が合う物だけを選ぶと安全だった: 資源の先頭が `CGFX`、画像の種類が 0x20000011、幅と高さが 128、画像の元（image +0x0C の相対の先）が**今の**草の表、写しの番地（image +0x18）が VRAM の仮想番地 0x1F000000〜0x1F600000 の中。
- 区画の holder は 7×7 個を全部見て、準備の済んでいない物（資源が無い、写しが 0）は飛ばす。

## 根拠

- 実機（2026-12-24、利用者）: 表を書いて書き戻すだけの版では、部屋を移るまで変わらなかった。写し直しを足した版では、カーソルの範囲の変更も「元に戻す」も、その場で反映された。違いは写し直しの有無だけ。

## 反証条件・未確認点

- 島など、村の屋外でない部屋。
- 建物を建てるなど、ゲーム自身の書き換えの後の見た目。
