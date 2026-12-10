---
id: ACNL-F0794
aliases: []
title: "影の管理役と建物ごとのコマンド表は生成時に対応付けられる"
summary: "0x94A44C は BsShadowMapMgr の実体へのポインタ。0x94A458 は {コマンド列のポインタ, 語数} 8バイト単位の表へのポインタ。"
date: 2026-12-10
category: render
build: acnl_jpn_v15
confidence: "MEDIUM"          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x94A44C, 0x94A458]
tags: ["building", "model"]
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: gpt-6.1-sol
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

0x94A44C は BsShadowMapMgr の実体へのポインタ。0x94A458 は {コマンド列のポインタ, 語数} 8バイト単位の表へのポインタ。

確度 MEDIUM。生成・使用側を照合した静的根拠による。実機での新規確認はしていない。

## 根拠

BsShadowMapMgr_CreateResources 0x264C08 はヒープ名 BsShadowMapMgr を指定し、コールバック sub_262698 をthisと共に登録し、最後に0x94A44Cへthisを保存する。DestroyResources 0x265438 は0に戻す。
sub_265544 は sub_76EA84 が読む BsStrcMgr+0x67CC の件数をthis+0x64に保存し、count*8+8バイトを確保、配列ヘッダの後の先頭を0x94A458に保存する。
sub_262698 は i<this+0x64 で回り、entry+0をコピー元、entry+4を語数として4倍のバイトをGpuCmdの出力列へ写す。sub_6D9E58とsub_76EB48は同じ建物一覧のindexを用いる。
DestroyResources は0x94A458の値から8を引いた確保ブロックを解放し、ポインタを0にする。ACNL-F0461 の既存結論と一致。

命名・型:

- `0x94A44C`: `void *g_BsShadowMapMgr;`
- `0x94A458`: `BsShadowMapCommandEntry *g_BsShadowMapCommands;`

書き出しは acnl_jpn_v15、元の commit bc9e072a9256a96211dd2860ccbdae6983b745df。命令は全関数の書き出しと索引の各関数に基づく。生バイトは tools/codebytes.py の読み取り関数で取得し _local/evidence/179/codebytes.json に保存した。

## 反証条件・未確認点

今回のIDB反映について実機試験はしていない。別ビルドへの適用は対象外。表の範囲・型の意味が呼び出し側と異なる例があれば再検証が必要。
