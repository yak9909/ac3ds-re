---
id: ACNL-F0910
aliases: []
title: "会話の選択肢の一覧は SelectWindow。持ち主 ChoiceStandardWin の行に文を入れて開き、決めた行を読む"
summary: "会話中に下画面へ出る選択肢の一覧は `SelectWindow`（資源 `slct_win`、最大 6 行）で、会話の管理が持つ `script::ChoiceStandardWin` の中にある。行を会話の管理から入れておくと文の終わりに開き、選択が終わると管理 +33 が 0 になり、決めた行は `ItemSelectSystem_GetSelectedRow` で読む。B は取消の行がある時だけ、その行を選ぶ。窓の外のタッチでは閉じない。"
date: 2026-12-26
category: ui
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x20A194, 0x209854, 0x2098FC, 0x209CC8, 0x209BC0, 0x20A0CC, 0x208254, 0x208A64, 0x5E6D0C, 0x5E6AE8, 0x5E6B68, 0x5E6CAC, 0x5E6890, 0x602DE0, 0x602E38, 0x602DB0, 0x602D74, 0x602DA0, 0x601EBC, 0x60258C, 0x606708]
tags: [menu, layout, message, touch, button, rtti]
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

確度 MEDIUM（RTTI・状態表・資源名・複数の呼び元が合う。実機では測っていない）。

### 物の入れ子

会話の管理（0x957EC4 の指す物 +20。`ScriptTalkMgr_Create` 0x6032E4 が作る）→ +844 `script::ChoiceStandardWin` → +220 `SelectWindow`（vtable 0x8E7AEC）。

`ChoiceStandardWin` は、持ち物の選択欄 `ChoiceStandardItem` と同じ基底 `script::ChoiceStandard` を持つ。行（172 B、文字の器は +8、決定音の種類は +164、動作の番号 `action_id` は +168）と `ItemSelectSystem_*`・`ItemSelectRow_*` の関数は両方で共通。

### 見た目は 2 種（SelectWindow +1276）

| 種類 | 資源 | 行 | 登場・退場（+952・+992） |
|---|---|---|---|
| 0 | `Layout/selWin/slct_win.arc`（常駐。0x209C6C で読む） | 6 | 10・8 コマ |
| 1 | `Layout/selWin/cmn_slct_win.arc`（自分で読む） | 5 | 9・14 コマ |

- 会話の管理は種類 0 で組む（0x5E8DEC）。code.bin の中に種類 1 で組む所は見つからない。`ModuleMiniGame0.cro` は種類 1 の資源名を持つ。
- レイアウトは下画面、コマンド 0x9000、優先度 0x90。窓の幅は一番広い行＋90、高さは行の数で伸びる（0x208254）。文字が空の行は出ない。

### 出し方（会話の中）

1. 行を空にして準備する。数が先に決まっていれば 0x602DE0(管理, 行の数, 取消の行)、後で決めるなら 0x602E38(管理)。
2. 行を入れる: 0x602DB0(管理, 行, 記述子)。記述子（32 B）は、資源の文なら 0x5E284C(記述子, ファイル名, 文の番号, 0, 0, action_id, 音の種類)、文字列を直接渡すなら 0x5E2894(記述子, 文字列の器, …)。
3. 締める: 0x602DE0 の後は 0x602DA0(管理)、0x602E38 の後は 0x602D74(管理, 行の数, 取消の行)。
4. 会話の文が終わると一覧が開く（0x60258C が `ChoiceStandardWin` の vtable+8 を呼ぶ）。
5. 管理 +33 が 0 に戻ったら（0x75C640）終わり。`ItemSelectSystem_GetSelectedRow(管理 +844)` の行の `action_id` で分ける。

取消の行が −1 なら B は効かない。0 以上なら、その行のボタンに 8（B）が割り当たる。

「はい・いいえ」を一覧で出す見本は 0x606708。`SYS_2D_UI` の 80（はい）と 81（いいえ）を入れ、「はい・いいえ、取消は 1」と「いいえ・はい、取消なし」の 2 通りがある。

### 状態

状態表 0x881C18（7 件、1 件 20 B）、切り替え 0x8168FC(窓, calc, 0)。

| 状態 | calc | 開始処理 |
|---|---|---|
| 待機 | 0x2088DC | 0x2088E0 |
| 登場 | 0x2088E4 | 0x208960（幅と高さ、音 0x10003C2） |
| 選択待ち | 0x208A64 | 0x208CC8 |
| 決定済み | 0x2093A4 | 0x2093A8 |
| 退場 | 0x208C10 | 0x208D10 |
| つまみの登場 | 0x2093E4 | 0x209460 |
| つまみの選択 | 0x209518 | 0x20982C |

後ろの 2 つは、行の代わりに左右のつまみで 0〜1 の値を選ぶ形（種類 0 だけ。「けってい」のボタンが付く）。`ChoiceStandardWin` +6 が 0 でない時に使い、結果は境目の表 0x88BAFC で 0〜7 に直す（0x75A92C）。

### 窓の外のタッチ

選択待ち 0x208A64 には、窓の外のタッチを見る処理が無い。持ち物の選択欄 `ItemSelectWindow` は外のタッチで閉じる（0x2BA608）ので、ここが違う。

## 根拠

- RTTI: `ti_SelectWindow` 0x8C4B00、`ti_script_ChoiceStandardWin` 0x8CCC74（基底は `ChoiceStandard`）。0x2098FC は状態機械の名前に "SelectWindow" を入れる。
- 0x5E6D0C（`ChoiceStandardWin` の構築）が +220 で 0x20A194（`SelectWindow` の構築）を呼ぶ。0x5E6B68 が +220 を 0x209BC0 で更新し、0x5E6CAC が 0x20A0CC（つまみは 0x208DA4）で開く。
- 0x209854 の呼び元は 0x5E6B00 と 0x5E8DEC の 2 つ。後者は第 2 引数が 0。前者を持つ 0x5E6AE8 は種類を引数で受けるが、code.bin の中に呼び元もポインタも無い。
- 0x2098FC: 種類 1 の時だけ `Layout/selWin/%s.arc` を +368 に読み、0 の時は 0xAB8188 を共有する。資源名の表は 0x881A60〜0x881C08。
- 取消: 0x208254 が +1296（取消の行）のボタンに 8 を書く。0x208A64 は決めた行が +1296 と同じなら +1300 を 1 にする。
- 決定: 0x208A64 が決定を見て状態を 0x2093A4 へ。0x5E6B68 がそれを見て持ち主を「閉じる」段へ移し、vtable+52（0x20A124）が退場へ移す。
- 会話の側: 0x601EBC が `ChoiceStandardWin` の待機（vtable+12）を待ち、決めた行の文の番号で次の文を頼み、約 15 回後に 0x602D00 が管理 +33 を 0 にする。
- 行の数を決める関数の呼び元: 0x602DE0 は 0x1EE004・0x1F0430、0x602E38 は 0x238964・0x606708・0x635B24・0x638318・0x642400。0x1EE004 は 6 行・取消の行 5 で、`action_id` を読むのは 0x1F0430。
- 抜き出しと表は `_local/evidence/choice-ui/`（`select_window.txt`・`choice.txt`・`flow.txt`・`rows.txt`・`tables.py`・`msg.py`）。

## 反証条件・未確認点

- 実機では何も測っていない。
- 種類 1 を実際に使う場面は確かめていない。0x5E6AE8 が CRO から種類 1 で呼ばれていれば、それが使い手になる。
- 会話の管理を通さずに `ChoiceStandardWin` を単独で作って使えるかは確かめていない。
- 管理 +33 と +12 の bit0 は、選択の予約・終わりとして読めるが、ほかの意味があるかは調べていない。
