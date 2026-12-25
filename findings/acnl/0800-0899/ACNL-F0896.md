---
id: ACNL-F0896
aliases: []
title: "橋のモデルは頂点が村の丸みに乗った高さで作られ、平らに開くと高さ 59〜153 になる"
summary: "村の橋 24 本の頂点は全部、中心から半径 376.92 より外にあり、奥行き 0 を中心に丸みに沿って曲げてある。行列は平行移動 (x,0,0) と回転だけ（CRO 00B126DC〜00B1276C）。平らにする時は、地形と同じ式で開き、平行移動を (x,0,z) にすると正しい位置に出る。"
date: 2026-12-25
category: render
build: acnl_jpn_v15
confidence: HIGH          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x52D094, 0x56689C, 0x4ED794]
tags: [building, model, map]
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

確度 HIGH（モデル 24 本の頂点、行列を作る命令、平らにした改造の実機の表示が一致）。ACNL-F0507 の「半径はモデルが持つ」を、頂点の側から確かめて広げた物。CRO の番地は ModuleOutdoor.cro の便宜番地（.text=0x00B00000）。

- `Strc/fobj/fobj_bridge_00〜05_<向き>` の 24 本は、全部の頂点が半径 376.92 の外にある。
- 高さ = hypot(y, z) − 376.92、奥行き = atan2(z, y)・512/60 度 で開くと、高さは 59〜153、奥行きは −107〜108 に収まる。頂点の形式は地形と同じ（float の位置と法線）。
- 行列は、作成（vtable+224、00B1232C）の中の 00B126DC〜00B1276C で 1 度だけ作る。`0x52D094`((0, 0, z)) で角度を取り、平行移動 (x, 0, 0) に X 軸の回転を掛け、`0x4ED794` で入れる。
- よって、丸みの問いを「いいえ」にすると、角度が 0 になり、橋は (x, 0, 0) に置かれて村の奥の端へ飛ぶ。
- 直すには、頂点を上の式で開き、行列を平行移動 (x, 0, z) にする。
- `sobj_plan_bridge_*`（予定地）と `fobj_base_bridge` は、普通のモデルで、曲げてない。「全部の頂点が半径より外」で 24 本だけを見分けられる。

## 根拠

- 基本のゲームの romfs から取り出した 27 本の頂点を、全部計算した。
- 00B126DC〜00B1276C の逆アセンブル。平行移動の y と z に、定数 0.0 を入れている。
- 頂点を開き、行列を置き直した改造で、実機で橋が正しい場所と高さに出た。

## 反証条件・未確認点

- 00B12680 の `0x52CE30` を使う枝（普通の建物と同じ置き方）が、どの番号の時に通るかは確かめていない。
- 商店街など、別の丸みの場所の橋は見ていない。
