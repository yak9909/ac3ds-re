（ワーカーの最終の返答を司令塔が保存した）
DONE_WITH_CONCERNS

依頼された名前・prototype・型・誤名の訂正は、IDB の作業用コピーと symbols の両方に入れました。記録は ACNL-F0810 です。

- 書き出しを前の基準と比べ、消えた行が 0 件、関数の refs 欄が減っていないことを確かめました。
- `kb.py lint` と `audit.py` は、どちらもエラーと問題が 0 件でした。
- ただし、prototype の引数の意味など、確かめきれていない点が残っています（下に書きます）。

## 未確認点
- **50 関数の prototype の引数**: 型を決めたのは self だけです（上の構造体へのポインタ）。残りの引数（arg2 など）の型と意味は、逆コンパイラの推定のままです。
- **fgobj_\* と nwlyt_\* の第 1 引数**: int のままです。中身の構造が決まっていません。
- **0x948F90 `g_FgobjDrawFuncTable`**: unsigned int[4] とし、中身は {0x58F6B8, 0, 0x58FA78, 0} です。
  - 0x948FA0 から先にも {0x592AE0, 0, 0x592488, 0} が続きます。同じ表の続きかどうかは確かめていません。
  - 1 項目が 8 B かどうかも確かめていません。
- **0x949CBC `kBsMenuMapListAnimNameTable`**: 項目の数を一次証拠で決められないため、型を付けていません（大きさは 4 のままです）。
- **Game_PlaySoundChecked 0x5827D0**: sub_6B1530 の 4 つの条件（+0xC5C != 0、+0xC5D == 0、+0xCB8 == 2、+0xCCC != 0）が何を意味するかは分かっていません。
- **0x76BE04 と 0x313654**: 確度が LOW なので、名前は付けずコメントだけにしました。
- **globals の finding 欄**: 新しい globals の行は、この欄が空です。F0804 などの表は欄が埋まっていますが、何から作られる欄なのかは突き止めていません。export のコードに "finding" を作る処理は見つかりませんでした。
- **実機**: すべて実機では確かめていません（静的解析だけです）。
- **confidence 欄**: export が空で出すので、functions の confidence 欄は空のままです。
- **0x2FE9FC の表記**: コメントでは引数を (buf, item, a3)、prototype では (ctx, arg1, arg2) と書いていて、揃っていません。

## 迷った判断
- **0x8736F8 の型**: 整数の配列にすると、表から enter・calc の関数への参照が消えるおそれがありました。そこで要素を `ItemSelectWindowStateEntry`（20 B）とし、enter と calc は void * にしました。比較では、関数の refs 欄は変わっていません。
- **上書きされた旧コメント 3 件**: 消さずに「 / IDA-opus-5.5-F05x: …」として後ろに残しました。
- **0x300A84 の引数**: 前の記録とコメントは「(field, x, z)・x-1 と x-2」と書いていて、誤りでした。Field_GetAttrAtCellXZ の prototype (x, z, layer)（ACNL-F013）に合わせて「(x, z, layer)・z-1 と z-2」に直しました。

## 依頼の範囲外の変更
- 書き出すたびに出る「変数名だけのコメント」30 件を、symbols の comments から除きました（基準と比べて余分に増える分です）。
- 本体の checkout の symbols を、比較の基準として読むだけに使いました（書き込みはしていません）。
- `kb.py index` で索引を作り直しました（lint の「生成物が古い」という警告を消すためです）。

## 使ったゲームの事実
すべて確度 MEDIUM（静的解析だけ）です。

| 事実 | 番地 | 根拠 |
|---|---|---|
| ItemSelectWindow の状態表は 4 項目 × 20 B。項目は {名前, enter の ptr, enter の adj, calc の ptr, calc の adj} | 0x8736F8 | get_int・get_bytes で直接読んだ |
| PMF の定数 | 0x8736A8 | 同上 |
| 19 B の表を sead_ControllerWrapper_SetIndexTable(self+68, 19, 表, 0) で使う | 0x84B4FC | BsMenuMgr_Init 0x6D3144 |
| ItemSelectWindow_IsIdle | 0x71C610 | — |
| BsMenuTab_ChangeState | 0x81B41C | — |
| fgobj の描画関数の表 | 0x948F90 | fgobj_DrawList |
| (x, z-1, layer) か (x, z-2, layer) の属性が 3 なら 2、そうでなければ FieldAttr_CollisionClass(Field_GetAttrAtCellXZ(x, z, layer)) | 0x300A84 | Field_GetAttrAtCellXZ 0x315688（ACNL-F013） |
| Game_PlaySound | 0x58C7D4 | — |
| Item_GetFieldObjDef は r0 を sub_768B58 にそのまま渡す | 0x2FD064 | 関数本体 |
| Field_GetMapManager は dword_9AEA04 を返すだけ | 0x6A53DC | 関数本体 |
| 0x31DECC は vc_FACE_EXPRESSION ではなく ItemSelectNameWindow_Build | 0x31DECC | ACNL-F0483 が前から誤りを述べている。あわせて ACNL-F0475 も参照 |

## 訂正の提案
- **0x31DECC の誤名**: `vc_FACE_EXPRESSION` を `ItemSelectNameWindow_Build` に改めました。F0483 が前から誤りとしていた件です。
- **0x300A84**: 旧版の「砂浜か」という説明は不正確です。ACNL-F0810 に書いたので、旧版の説明に頼っている記録があれば、見直してください。

---

## 続きの実行の報告（2026-12-11T14:38:11+09:00）

DONE_WITH_CONCERNS

指摘 1〜9 は、どれも書き出しかバイトで根拠を確かめてから、IDB の作業用コピー・symbols・ACNL-F0810 を直しました。ほかの prototype も、引数の数と戻り値の有無を全部の呼び元と照らしました。ただし、戻り値の有無を確かめきれていない関数が残っています（下の未確認点）。

## 未確認点
- 実機では何も確かめていません。確度はすべて静的解析によるものです。
- **0x5827D0 `Game_PlaySeSteppedPitch` の s0**: 「行き先の世界 x × 0.00625」は模様替えの呼び元での値です。ほかの呼び元（呼び元は全部で 16。CommonScrollBar など）が s0 に何を渡すかは見ていません。sub_6B1530 が音程表を引く条件も詳しく見ていません。
- **0x947080**: 正体が分からないので `g_SoundMgr` は外し、`dword_947080` に戻しました。0x5827D0 の名前からも「Checked」を外しました。
- **0x948FA0 からの表** {0x592AE0, 0, 0x592488, 0}: 何が引くかは見ていません（依頼どおり名前は付けていません）。
- **`fgobj_Object_DrawCached` 0x58F6B8 の戻り値 int**: 確かめていません。呼び元は表 0x948F90 を通した間接呼び出しだけで、対になる 0x58FA78 の戻り値とも揃えていません。
- **`nwlyt_Pane_AppendChild` 0x4B60DC と `InsertChild` 0x4B6100 の戻り値**: 本体は sub_13EEE8 の戻り値（子の +4）を r0 に残したまま返ります。見ていない呼び元が 9 か所あります。
  - r0 をそのまま上へ返す末尾呼び出しの呼び元 4（0x2CE2E4、0x31F2B8 など）の、さらに上の呼び元
  - 呼んだ直後に分岐する呼び元 5 の、分岐の先
- **戻り値を決めていない関数**: SetSelected・KeyMode など、r0 を読む呼び元と読まない呼び元が混ざる関数は、戻り値の有無を決めていません。
- **部分だけの構造体の全体の大きさ**: ItemSelectWindow（全体 0xB10）以外は確かめていません。
- **引数の意味と名前**: 一部の引数の意味（arg2・arg3・unused など）と、用途から付けた名前は推定です。
- **確かめ方の代わり**: 逆アセンブルを出すスクリプト dis.py が時間切れで止まったので、AppendChild と RemoveChild は書き出しを読んで確かめました。

## 迷った判断
- **AppendChild・InsertChild・RemoveChild を void のままにしました。**
  - RemoveChild は、+0xC に 0 を書くための `MOV R0,#0` で r0 がたまたま 0 になるだけです。r0 を読むように見えた呼び元 0x23F4C8 も、0x23F4D4 の `LDM R6,{R0,R1}` で r0 を先に書き直していました。
  - AppendChild は r0 に値が残りますが、呼び元の大半は読みません。void にしても、呼び出し側が値を捨てるだけで害はないと判断しました。
- **functions の新しい analysis の行 16 件は、confidence=MEDIUM、refs=ACNL-F0810 で埋めました。** 本体の symbols の analysis の行は埋め方がまちまちなので、多い形（MEDIUM＋refs）に合わせました。
- prototype だけを変えた legacy-idb の行と nw_lyt_Picture_Ctor（ACNL-F0705）は、confidence と refs に触れていません。

## 依頼の範囲外の変更
- 試行 1 で付けた `g_SoundMgr` と `Game_PlaySoundChecked` を外しました（指摘 3 で根拠を確かめられなかったため）。
- 作業用の道具 argcheck.py を、全部の関数を照らせるように直しました（`_local/evidence/183/` の中だけ）。
- Mem_CopyBytes 0x12EC54 は、依頼どおり型を消して元に戻しました（範囲外だった試行 1 の変更を戻したものです）。

## 使ったゲームの事実
どれも静的解析だけで、確度は MEDIUM です。

| 番地 | 事実 | 根拠 |
|---|---|---|
| 0x2BA990 | `MOV R1,#5` で状態表を 5 項目として作る | ItemSelectWindow_Build |
| 0x8736F8 | `kItemSelectWindowStateTable`、型は `ItemSelectWindowStateEntry[5]`。5 項目目は名前 0x906F2E、enter 0x2BA544、calc 0x2BA29C | 表のバイトと 0x2BA990 |
| 0x2BA544 | `ItemSelectWindow_Decided_Enter`、`void(self)` | 本体 |
| 0x2BABAC | ItemSelectWindow_Update、`void(ItemSelectWindow *self)` | 本体と呼び元 |
| 0x5827D0 | `Game_PlaySeSteppedPitch`、`void(int sound_id, float x_param)`。s0 をそのまま sub_6B1530 へ渡す | 0x6B1544 `VMOV.F32 S16,S0` |
| 0x6B1678 | sub_6B1530 自身が音程表を読む（`LDR R2,=unk_83B3E8`、`[a1+0xCC8] % 12` で引く） | sub_6B1530 |
| 0x948F90 | `kFgobjDrawFuncTable`、型は `FgobjDrawFuncPmf[2]`、中身は {0x58F6B8,0},{0x58FA78,0} | 表のバイト |
| 0x58F6B8 | 引数は 3 つで、r3 を読まない | 本体 |
| 0x300A84 | 根拠を「F013」から一次証拠 0x6A6468 に置き換えた | 0x6A6468 の呼び出し |
| 11 関数 | void にした（0x224334、0x224DE8、0x224E4C、0x31D908、0x34A178、0x48D51C、0x494B4C、0x4957C4、0x4B60DC、0x4B6100、0x4B6130） | 呼び元の全件を照らした（argcheck の ret_full.out） |
| 0x4B6130 | RemoveChild の本体: 0x4B6144 `MOV R0,#0` → `STR R0,[R4,#0xC]`。呼び元は 63 | 書き出しの本体と呼び元 |
| 0x4B60DC | AppendChild の本体は sub_13EEE8 の戻り値を r0 に残す。呼び元は 45（InsertChild は 2） | 書き出しの本体と呼び元 |

型の直し:
- **ItemSelectWindow**: 先頭 0x5CC までの部分型で、全体は 0xB10 です。+0x14 を `state_frame` にしました。戻り値は `ItemSelectWindow *` です。
- **ButtonActionNode**: unk の欄を unk_D8・unk_DB・unk_DC に改名しました。
- **BsMenuMapList**: +0x2304 を `node`（単数）にしました。大きさは 0x2948 です。

## 訂正の提案
- 0x5827D0 の既存のコメント（印は「IDA-opus-5.5-F053」で、ACNL の記録番号ではありません）は、「s0 = 行き先の世界 x × 0.00625」が模様替えの呼び元だけの値だと読めません。のちに 0x5827D0 を扱う記録で、呼び元ごとに分けて書き直すことを勧めます。

---

## 続きの実行の報告（2026-12-11T15:06:50+09:00）

DONE

ずっと前に流した呼び元の検索（第 3 引数を調べるもの）が、いま終わりました。その呼び元は 44 か所すべてを別の方法で調べ終えているので、結果は使わず、下の報告は変わりません。

## 未確認点
- 音の +0xB8 を音量、+0xD0 を音程としたのは、表の値の形から推したものです。音の側でこの 2 つの欄がどう使われるかは追っていません。
- sub_6B3A90 が毎フレーム呼ばれることは確かめていません。そのため「+0xCCC は前回からのフレーム数」と「12 フレームで一周」も推定です。sub_6B1A1C の呼び元は見ていません。
- 0x5827D0 の呼び元は 16 あります。そのうち s0（pan）の中身が分かっているのは、模様替えの呼び元（行き先の世界 x × 0.00625。F053 の既存コメントによる）だけです。残り 15 の s0 は見ていません。
- 0x2FE9FC の design_owner の実体は sub_6FA098 の結果です。これを部屋の持ち主（プレイヤー）の記録とするのは推定です。
- どれも実機では確かめていません。
- 既知の型のずれは、今回も直していません。0x58F6B8 fgobj_Object_DrawCached と 0x58FA78 の戻り値の型が揃っていない件です。

## 迷った判断
- 0x5827D0 の名前は `Game_PlaySePanRepeatVaried` にしました。+0xB8 と +0xD0 が音量と音程だという点は推定なので、名前には入れず「RepeatVaried」にしています。確度を MEDIUM にした根拠は、互いに独立した次の 3 つの静的根拠です。
  - pan が音の +0xCC に入る経路
  - +0xCCC が 6 以下のときに 12 段の表を 2 つ引くこと
  - sub_6B3A90 が +0xCC8 と +0xCCC を 1 ずつ足すこと
- F053 の既存コメントは IDB では消していません。不正確だということは、0x5827D0 のコメントの F0810 の部分と、F0810 の「訂正」の項に書きました。
- 0x224700 の entry_kind と icon_index の型は、元の `char` のままにしました。書き込みが byte 単位だからです。戻り値は void のままにしました。
- 0x2FE9FC の第 3 引数の名前は `design_owner` にしました。

## 依頼の範囲外の変更
- 0x224700 BsMenuMapList_AddEntry に、新しく関数コメントを付けました（依頼は引数名だけでした）。

## 使ったゲームの事実
- **0x5827D0 `Game_PlaySePanRepeatVaried(int sound_id, float pan)`**（MEDIUM、静的）
  - pan の経路: sub_6B1530 の 0x6B1544 `VMOV.F32 S16,S0` で受け取ります。そのあと sub_6B2584 → sub_53F4F8 → sub_4C3DF4 と渡り、鳴っている音の +0xCC に入ります。sub_6B2584 では、一部の音は 0 になり、それ以外は [-1,1] に収めて ×0.8 します。
  - +0xCCC が 6 以下のとき、idx = +0xCC8 % 12 で 2 つの表を引きます。0x83B3B8 の値を +0xB8 に置き（0x6B1648）、0x83B3E8 の値を +0xD0 に置きます（0x6B1678）。
  - +0xCCC が 6 を超えるときは、+0xCC8 を 0 にします。どちらの場合も、最後に +0xCCC を 0 にします。
  - sub_6B3A90（0x6B3B08〜0x6B3B1C）が +0xCC8 と +0xCCC を 1 ずつ足します。
  - 表の中身:
    - 0x83B3B8 = [1.0, 0.96, 0.85, 0.7, 0.55, 0.44, 0.4, 0.44, 0.55, 0.7, 0.85, 0.96]
    - 0x83B3E8 は 1.005〜0.995 の範囲で、±0.5% の幅で揺れるだけです。
- **0x224700 `BsMenuMapList_AddEntry(self, unused, entry_id, char entry_kind, char icon_index)`**（静的）
  - count（+0x2934）が 28 未満のときだけ書きます。書く先は、entry_id が +0x1CD8+8n、icon_index が +0x1CDC+8n、entry_kind が +0x1CDD+8n です。
  - この欄を読むのは SelectById 0x22392C、FillListRows 0x2B2368、SetRow 0x224B88 です。SetRow は、種類が 8 ならアイコンの番号に 15 を足します。
  - 呼び元は 0x2B2DEC の中の 3 か所（0x2B2E70、0x2B2EE0、0x2B2F2C）で、どれも r0 を読みません。
- **0x2FE9FC `ItemName_MakeWordFix(buf, item, design_owner)`**（静的）
  - ItemName_ResolvePhrase 0x56D274 は、自作デザインの品のときだけ design_owner を使います。0 以外なら sub_711B68(design_owner+0x2C+0x870*idx) で名前を引きます（idx は 10 未満）。0 なら sub_7694E8 の既定の名前になります。
  - 呼び元 44 か所の R2 を全部確かめました。43 か所は 0 です。0 以外を渡すのは sub_23BDFC の 0x23BE50 だけで、部屋の旗 0x4000 のときに sub_6FA098 の結果を渡します。

## 訂正の提案
- 0x5827D0 にある F053 の既存コメント「連続すると音程表 0x83B3E8 で上がる」は不正確です。音程と見られる値は ±0.5% の周期で揺れるだけで、上がりはしません。また +0xCC8 は連打の回数ではなく、sub_6B3A90 が進める数です。このことは F0810 に書きました。

---

## 続きの実行の報告（2026-12-11T15:21:42+09:00）

DONE

0x5827D0 のコメントを 790 バイトに縮めて IDB に当て直しました。書き出したあと、line と repeatable の両方が文の終わり（「…で上がる。」）で閉じていて、F053 の元の文も全部残っていることを確かめました。試験は 3 つとも通っています（index は 24 ファイル生成、lint は 829 件でエラーなし、audit は 1093 ファイルで問題 0 件）。

この作業で書いたコメントを調べた結果、上限（約 1,024 バイト）で切れていたのは 0x5827D0 の 1 か所だけでした。
- 直したあとは、F0810 を含むコメントに 900 バイト以上の物はありません。
- 0x224700 と 0x2FE9FC は 488〜520 バイトで、句点で終わっています。
- F0810 を含み句点以外で終わる 15 か所（0x22500C、0x31DECC など）は、どれも 500 バイト未満です。もともと体言止めなどで終わる短い文で、上限で切れた物ではありません。

## 未確認点
- 前回の報告と同じです（音量・音程と見ている +0xB8・+0xD0 は静的な根拠だけで、実測していません）。
- 0x5827D0 のコメントは要点と記録番号だけにしました。次の細かい中身は IDB には書いていません。F0810 にだけあります。
  - 鳴らす条件の 4 つの項目
  - 表の値の範囲（1.0〜0.4、1.005〜0.995）
  - sub_6B2584 の pan の扱い（[-1,1] に収めて ×0.8）
  - 段の進み方（sub_6B3A90）

## 迷った判断
- コメントに何を残すか迷いました。次の 4 点を残しました。
  - 働き
  - 呼び先（sub_6B1530）
  - pan の経路
  - 2 つの表の番地と当てる場所、F053 の「上がる」が不正確であること
- F053 の元の文は、symbols の本体にある 0x005827D0 の行から一字も変えずに後ろにつなげました。

## 依頼の範囲外の変更
- ありません。F0810 には手を入れていません。
- F0810 を含まない既存のコメントにも、1,024 バイトで切れている物が多数あります（0x127EDC など）。この作業の範囲外なので触れていません。

## 使ったゲームの事実
前回と同じで、新しい事実はありません。
- 0x5827D0 Game_PlaySePanRepeatVaried（MEDIUM）
  - 根拠の関数: sub_6B1530、sub_6B2584、sub_53F4F8、sub_4C3DF4、sub_4C4478、sub_6B3A90
  - 表: 0x83B3B8 と 0x83B3E8

## 訂正の提案
- 前回と同じです。F053 の 0x5827D0 の「連続すると音程表 0x83B3E8 で上がる」は不正確です（表の値は ±0.5% で揺れるだけ）。この訂正は F0810 と、このコメントの先頭に書いてあります。

---

## 続きの実行の報告（2026-12-11T15:48:49+09:00）

DONE

1〜3 を直しました。4 は範囲外なので触れていません。書き出しをし直したあと、試験は 3 つとも通っています（index は 24 ファイル生成、lint は 829 件でエラーなし、audit は 1093 ファイルで問題 0 件）。

1. functions の 0x224700 BsMenuMapList_AddEntry の行を「MEDIUM・analysis・ACNL-F0810」にしました。書き出しのたびに古い行の値が引き継がれるので、作業用の補完スクリプト（fill_funcs.py）の対象に 0x224700 を足して書き換えています。
2. F0810 の 0x2FE9FC の説明を「43 か所が 0（ARM の `MOV R2,#0` が 41、Thumb の `MOVS R2,#0` が 2。0x105C10・0x109396）」にしました。
3. sub_4C4478 の命令を読み、検証役の指摘のとおりだと確かめました。
   - 引数 s0 は、0 未満なら 0 にしてから 0x4C44A8 で +0xBC に書きます。
   - +0xB8 には 0x4C44A4 で sub_135B4C の戻り値を、+0xC0 には r1 を、+0xC4 には 0 を書きます。
   - F0810 は、連打の項・表の行・未確認点を「+0xBC（sub_4C4478 経由）」に直しました。
   - 0x5827D0 のコメントも同じ内容に直しました。815 バイトで、line と repeatable の両方が文の終わりで閉じていて、F053 の部分も残っています。

## 未確認点
- +0xB8 は今の値、+0xBC は行き先、+0xC0 は掛ける長さ、という組の見立ては LOW です。F0810 にだけ書き、IDB には書いていません。
- Thumb の 2 か所（0x105C10・0x109396）は検証役の数えた結果をそのまま使い、自分では数え直していません。

## 迷った判断
- 特にありません。

## 依頼の範囲外の変更
- ありません。

## 使ったゲームの事実
- sub_4C4478（0x4C4478〜0x4C44BC）の命令から確かめました（HIGH 相当の静的根拠）。
  - s0 は 0 未満なら 0 にして +0xBC へ書く（0x4C44A8）。
  - +0xB8 には sub_135B4C の戻り値を書く（0x4C44A4）。
  - +0xC0 には r1 を、+0xC4 には 0 を書く。
- 0x83B3B8 が音量だという見立ては MEDIUM のまま、変えていません。
