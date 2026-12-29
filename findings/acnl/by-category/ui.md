<!-- 生成物。編集しない（kb.py index が作り直す） -->

# acnl / ui

| ID | 題 | summary | 確度 | 格付け | consolidated_into | 訂正 |
|---|---|---|---|---|---|---|
| ACNL-F0035 | F-149: 会話本文フレームを構成する6 PictureとTextBoxを、相対配置のまま複製できた — `HIGH`（静的＋実機） | F-148のcommit点を使い、list 32の末尾へ `P_bg_L_00` / `P_bg_R_00` / `P_soft_L` / | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0036 | F-148: 既存Pictureを非所有cloneして、任意座標の2D背景として追加できた — `HIGH`（静的＋実機） | F-147で確定したPane-treeのcommit直前、`nwlyt_DrawPaneTreeToCurrentList` (`0x4D7174`) の | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0087 | F-49 メッセージ表示の仕組みと「メニューアニメーションをカット」の副作用 — `HIGH` | `REFERENCES/CHEATS/ui.txt` の「メニューアニメーションをカット」で | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0088 | F-50 UI アニメと画面遷移（Wipe）— 調整点は `0x568BF8` 一箇所 — `HIGH` | 「持ち物・マイデザを開くときの画面遷移を一瞬にしたい」の解析。**静的 IDB のみで実施。** | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0089 | F-51 フェードの正体は `FaderColor`、`FaderMoment` に差し替えれば消える — `HIGH` | F-50 で「`0x568BF8` が唯一の調整点」と書いたが、**フェードには効かない。** | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0095 | F-57 ゲーム内メニューを ID で開く仕組み — 日付変更ウィンドウは `MenuID 0x2E` — `HIGH` | 「ゲーム内の時間変更ウィンドウを呼び出すチートがあったはず」という問いの答え。 | HIGH | ? | topics/acnl/ui.md | 訂正あり |
| ACNL-F0109 | F-71: 通常Xの実入口は `sub_6D62AC` の動的menuId呼出し `0x6D6338` | confidence: **HIGH**（`code.bin.i64` の制御フローと実機breakpoint・引数・LRを照合） | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0116 | F-78: タブ退場開始条件は要求成功ではなく実画面のmenu flag `0x08` | confidence: **HIGH**（`sub_6D6060` / `Menu_PollOpen` を `code.bin.i64` で確認、 | HIGH | ? | topics/acnl/ui.md | 訂正あり |
| ACNL-F0117 | F-79: 実画面生成成功の同期点は `Menu_PollOpen -> UiScreen_OpenById` の戻り | confidence: **HIGH**（`Menu_PollOpen` disassemblyと実機pending残留を照合）、 | HIGH | ? | topics/acnl/ui.md | 訂正あり |
| ACNL-F0118 | F-80: `BsMenuCatalog` は通常下画面メニューの `0x08/0x10` handshakeを実装しない | confidence: **HIGH**（`code.bin.i64` の全直接xref、`BsMenuItem` と | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0121 | F-83: `BsFtrMgr` のglobal公開は生成完了より早く、完全readyはobject `+19` の下位2bit | confidence: **MEDIUM**（`code.bin.i64` のvtable、create wrapper、3 phaseを静的照合） | MEDIUM | ? | topics/acnl/ui.md |  |
| ACNL-F0124 | F-86: parent拒否説を撤回。`ScStage` と`BsMenuTab`はいずれもchild gateを通る | confidence: **HIGH**（`UiScreen_OpenChild` の静的条件と停止中実機byteの精密再読を照合） | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0161 | F-123: ★★TODO-87 — 影のテクスチャの実体を特定し、書き換えて画面に反映させた | confidence: **HIGH**（実機。A/B を 3 回切り替えて目視確認） | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0162 | F-124: ★★★TODO-90 達成 — 自前の画像を任意のフォーマットで画面に表示した | confidence: **HIGH**（実機。ユーザーの目視で「はっきりした市松模様の影が一つだけ」を確認） | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0201 | F-175: ★★★Picture は毎フレーム必ず描かれる。TextBox ではなく Picture に相乗りすべきだった — `HIGH`（実機で計測） | 適用: `PATCHES/measure_picture_draws.py` | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0203 | F-177: ★★★`nwlyt_Pane_DrawRecursive` は 1 フレームも欠けない。TODO-115 の答え — `HIGH`（実機で計測） | 適用: `PATCHES/measure_pane_draws.py` | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0207 | F-181: ★★★自前の UI 画像を毎フレーム 1 枚、画面に出せた。アルファブレンドも効く — `HIGH`（実機で視認） | 適用: `PATCHES/cave_add_sprite.py` | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0224 | F-199: ★★★★★UI の座標系を確定。**縦横で縮尺が違う（非等方）** — `HIGH`（実機で段階的に測定） | \| 項目 \| 値 \| | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0228 | F-203: ★★★★★最後に再生されるレイアウトは固定。注入点が確定 — `HIGH`（実機 301 フレーム） | `PATCHES/probe_layout_order.py`。 | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0229 | F-204: ★★★レイアウトの記録は「記録要求フラグ」が立っているときだけ走る — `HIGH`（静的＋実機） | `0x568770` の NOP に相乗りしたのに **発火 0 回**だった。原因は入口の門番。 | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0230 | F-205: ★★★★「最後に再生される」は画面（描画パス）ごとに違う — `HIGH`（実機 120 フレーム） | > **★F-253 で一部訂正した。単体で読まないこと。** 描画パスは 2 本ではなく **3 本**あり、 | HIGH | ? | topics/acnl/ui.md | 訂正あり |
| ACNL-F0233 | F-208: ★★★★★レイアウトごとに投影が違う。相乗り先を変えたら縮尺を測り直す — `HIGH`（実機） | リスト id 15 のレイアウトの座標系は **等方で 1 単位 = 1px、原点は画面中央、320x240**。 | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0249 | F-224: ★★★★★確定した対象を「0 以外のときだけ更新」してはいけない — `HIGH`（実機） | F-223 の対策を入れてもまだ落ちた。ただし条件がはっきりした。 | HIGH | ? | topics/acnl/ui.md | 訂正あり |
| ACNL-F0251 | F-226: ★★★★★相乗り先は「素で記録し直される」ものから選ぶ。強制は廃止 — `HIGH`（実機） | F-223 / F-224 の対策を入れても、しばらく遊ぶとまだ落ちた。 | HIGH | ? | topics/acnl/ui.md | 訂正あり |
| ACNL-F0253 | F-228: ★★★★フェードは id 8（上）/ id 9（下）が最後に描く。両方に積めば判別が要らない — `HIGH`（実機） | ロード時のフェードで自前 GUI も一緒に暗くなる、という報告から。 | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0256 | F-231: ★★★★★リスト id 0 を「未設定」として弾かないと、id 0 のレイアウトと誤って一致する — `HIGH`（実機） | デバッガから入れたケーブでは正しく動くのに、**プラグインでは** | HIGH | ? | topics/acnl/ui.md | 訂正あり |
| ACNL-F0257 | F-232: ★★★★★レイアウトの記録リストには容量がある。積みすぎると落ちる — `HIGH`（実機） | 自前メニューを描かせたら、ロード画面へ入るところで落ちた。 | HIGH | ? | topics/acnl/ui.md | 訂正あり |
| ACNL-F0259 | F-234: ロード画像は上画面で id 8 の後に replay される Layout id 10 — `HIGH`（静的＋実機＋リソース同定） | ユーザーがロード画像を目視した状態で Suspend し、再開すればロードが終わる条件だったため、 | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0261 | F-238: ロード表示中でも top LayoutList の構成はフェーズで変わる — `MEDIUM`（独立した stopped snapshot＋no-draw 実行標本） | F-234 の replay ring は、ロード中の一つの上画面 pass で id `0x08 -> 0x0A` を記録した。 | MEDIUM | ? | topics/acnl/ui.md |  |
| ACNL-F0262 | F-241: lifecycle trace の block-copy emitter は loader Layout を破損する — `HIGH`（生成命令＋実機レジスタ＋破損メモリ） | `probe_loader_submit_lifecycle.py` の F-240 emitter は安全ではなかった。`LOG=0x009B3000` 自体は | HIGH | ? |  |  |
| ACNL-F0264 | F-236: Layout record-list のバッファ本体は安全に差し替える必要がある — `MEDIUM`（静的＋ゼロ長実機経路） | 外部会話ログ `REFERENCES/TEXTS/render.txt` は「描画コマンド追加・順番変更・コマンド | MEDIUM | ? | topics/acnl/ui.md |  |
| ACNL-F0275 | F-252: 2D レイアウトの描画は「1 本のリストを画面ごとに 2 回再生」する — `HIGH`（静的。動的照合は未実施） | > **★F-253 で大幅に訂正した。単体で読まないこと。** リストは 1 本ではなく 2 本（`mgr+0x04`=上画面 / `mgr+0x10`=下画面）、 | HIGH | ? | topics/acnl/ui.md | 訂正あり |
| ACNL-F0277 | F-254: ★★★★★自前の Layout ノードを登録すれば、上下とも「最前面」に必ず入れる — `HIGH`（実機） | F-253 で分かった `LayoutMgr_AddLayout` を使い、**自前の偽 Layout ノード**を毎フレーム | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0278 | F-255: 自前 Layout ノードから実際に描けた。ロード画像より前面 — `HIGH`（実機・目視） | F-254 の空ノードに描画を載せた。`PATCHES/cave_node_draw.py` | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0287 | F-264: 自前ノードの幅・高さは雛形任せにせず画面実寸を明示する — `HIGH`（静的のみ） | `Layout_ReplayRecordedList`（`0x5682DC`）は scissor コマンドの値を | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0288 | F-265: ★★★★★UI の投影行列の出所を確定した。**Layout+0x34 の 16 語**であり、記録時ではなく**再生時**に GPU へ流れる — `HIGH`（静的のみ） | 長年「投影は直前の有効 Layout が Drawer に残した状態へ依存する」（F-233/F-234） | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0303 | F-278: 座標系を上下とも静的に確定した。**1 単位 = 1px、原点は画面中央**。`c4` は恒久的にゼロ — `HIGH`（静的、実機実測と一致） | `nwlyt_Drawer_EmitProjectionUniform` が吐く 24 語を機械的に展開した。 | HIGH | ? | topics/acnl/ui.md | 訂正あり |
| ACNL-F0312 | F-288 — Chokistream の画面を AI が直接見られる（動的解析の目視確認を自動化） | **結論: 見られる。** `PATCHES/grab_screen.ps1` で PNG にすれば、そのまま読める。 |  | ? |  |  |
| ACNL-F0313 | F-289 (HIGH・実機) — ★`nwlyt_Picture_DrawToCommandList` に**自前 Picture** を渡して 1 枚描けた | `0x73CB58 nwlyt_Picture_DrawToCommandList(picture, cursor, a3, drawctx)` は | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0315 | F-291 (HIGH・静的のみ) — ★正体は **nw::lyt（NintendoWare Layout）**。Picture / Material の構造を静的に確定し、**既存文書の誤り 6 件を訂正** | `code.bin.i64` だけで詰めた（動的解析なし）。全文は `scratchpad/MEMO_f291_nwlyt_static.md`。 | HIGH | ? | topics/acnl/ui.md | 訂正あり |
| ACNL-F0317 | F-293 (HIGH・実機) — ★★★正規の手順で描けた。**自前の記録ケーブ 205 語を撤去** | F-292 の設計を実装し実機で成功した。道具は `PATCHES/build_pane_tree.py`。 | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0319 | F-295 (HIGH・実機) — ★方式 (a) 完成。ヒープから借りて**メニュー全体を正規経路で描いた** | 道具は `PATCHES/alloc_lyt_heap.py`（確保）と `PATCHES/build_pane_tree.py`（組み立て）。 | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0321 | F-297 (HIGH・実機) — ★下画面のペインツリーを組んだ。**上下 2 画面が独立した輪で同時に描かれる** | F-295 の時点では下画面のノード（`0x9B5400`）は用意だけされていて | HIGH | ? | topics/acnl/ui.md | 訂正あり |
| ACNL-F0326 | F-302 (HIGH・実機) — ★★TextBox が実機で描けた。**作業オブジェクト = `LayoutMgr + 0x1C`**。コードケーブ 0 語 | F-301 の結論を実機で検証し、残っていた「作業オブジェクト」を解明した。 | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0446 | アニメの適用段は sub_48A844。画面で動いた（2026-09-21、HIGH、実機） | 解析ソフト: IDA / 解析モデル: opus-5。**F012 で欠けていた「適用」段を特定し、実機で絵が変わった。** | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0460 | ゲーム共通の 8 行リスト InstSelect<8> を下画面だけ借りる部品の作り（2026-09-25、MEDIUM: 静的＋実機の欄の読み取り。描画は未試験） | 公共事業のリストは `PWorkList : InstSelect<8> : SelectBase : CatalogBase`（RTTI）。`InstSelect<8>`（vtbl `0x8E54B4`、ctor `sub_7C6EB0`、4,812 B）は派生 10 種が共有する**ゲーム共通の 8 行リスト**で、純粋仮想は vt[13]（一覧を作る・件数 +2500）と vt[25]（i 行目の語）だけ。 | MEDIUM | S | topics/acnl/ui.md |  |
| ACNL-F0471 | 村の下画面の建物一覧（BsMenuMapList）の作りと、マップエディターのモード一覧への流用（2026-09-28、MEDIUM: 静的＋描画器での照合。gohan 実機未確認） | 解析ソフト: IDA（主 IDB を idalib-mcp で静的）＋ acnl-ui-designer の描画器 / 解析モデル: opus-5.5。利用者指示: 地図の右の建物一覧をマップエディターの下画面左端に出し、 | MEDIUM | S | topics/acnl/ui.md |  |
| ACNL-F0491 | 共通ボタン（cmn_btn / btn_pos）・時計とベルの箱（time_bel_win）の組み立てと状態の規則（2026-09-25、HIGH: 静的＋実機画像 2 枚） | 設計ツール `src/acnl-ui-designer`（ef9b19c）の `cmnbutton.mjs` / `timebel.mjs` の根拠。表は同リポジトリ `docs/verification.md`。 | HIGH | S | topics/acnl/ui.md |  |
| ACNL-F0492 | 一覧の選択中の行とスクロールバー（CommonScrollBar）の見た目の規則（2026-09-25、HIGH: 静的＋実機画像 1 枚との照合） | 設計ツール `src/acnl-ui-designer`（3af30a5）の `instselect.mjs` / `scrollbar.mjs` の根拠。表は同リポジトリ `docs/verification.md`。 | HIGH | S | topics/acnl/ui.md |  |
| ACNL-F0494 | 一覧の切り抜きは N_frame_00 から作るシザー。一覧の Layout は自前のデータで先に組み立てられる（2026-09-25、MEDIUM: 静的＋利用者の見た目の報告。組み立ては実機未確認） | `sub_1C55F8`（組み立て段 2 から呼ばれる）: N_frame_00（一覧+536）の大域行列の位置と大きさから、一覧+356 = 1、+360/+364 = 画面の x/y（回した座標）、+368/+372 = 幅/高さを置く。一覧+356 は ssys Layout（一覧+44）の +312 にあたる切り抜き。行の 7 行目が半分隠れるのも、名前の左の空き（N_frame_00 の左端 62.5 より左）に置いた文字が見えないのもこの切り抜き（利用者は「リスト | MEDIUM | S | topics/acnl/ui.md |  |
| ACNL-F0526 | 足元のアイテムは Field_MarkDirty で、下画面の地図は作成段 9 の呼び直しで更新できる（2026-09-23、**HIGH（静的＋実機）**） | 解析ソフト: IDA / 解析モデル: opus-5.5。F004 の実機確認のあとの利用者の依頼 | HIGH | S | topics/acnl/ui.md |  |
| ACNL-F0551 | 専用view/projectionで画面固定、pixel配置・倍率・alpha併用（2026-09-20、HIGH） | 解析ソフト: IDA / 解析モデル: gpt-6-astra。replay直後NOP0x4EF1B0へ最小late passを設置。CameraBind0x494D3C(lowCtx,privateSource,1)→DrawMesh0x48D26C(**[0x94CA48]**,mesh,node)→CameraBind(lowCtx,元camera,1)。world登録OFF、global cameraへの書込みなし。sourceのview+328/projection | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0569 | しずえ画面「準備中」の仕事はSvProc種別4、中で日替わり処理と寝癖（2026-09-17、HIGH） | ModulePlSelect case0の記述子this+632（flags 0x24000942、+32 sub_5254C0）はsub_2388BCがthis+0x16Cへ入れ、talk driverはthis+0x168（vtbl 0x8F46D8→TalkSaveTask_Step 0x237868）を毎フレーム叩く（旧「this+632を叩く」を訂正）。StepがSvProc_StartThread 0x3046C0で「SvProc Thread」を作り、ProcT | HIGH | ? | topics/acnl/ui.md |  |
| ACNL-F0588 | nw::lyt の Window は 1 枠でも描ける（2026-10-05、MEDIUM: 静的 + designer の再現がスクショと一致） | 解析ソフト IDA（idalib-mcp）、解析モデル opus-5.5。HHD の画面を ACNL で再現する作業（D005 / T011）の周辺で確認。 | MEDIUM | S | topics/acnl/ui.md |  |
| ACNL-F0589 | 自前の DARC をメモリから渡して下画面にレイアウトを出せる（2026-10-05、HIGH: 静的 + 実機） | 解析ソフト IDA（idalib-mcp / ida-pro-mcp）、解析モデル opus-5.5。D005 / T012 の最小の実機確認。 | HIGH | S | topics/acnl/ui.md |  |
| ACNL-F0593 | カタログを開くときの遷移は BsMenuBg の切り替え（クロスフェード）と画面自身の in アニメ。Fade / Wipe / Fader は使わない（2026-10-05、HIGH: 静的 + 実機の否定観測） | 解析ソフト IDA（idalib-mcp / ida-pro-mcp）、解析モデル opus-5.5。段階 2（上画面と遷移）の下調べ。**既存資料**: 旧 RE/FINDINGS.md F-50（Wipe、UiAnim のレート）/ F-51（Fade・Fader 9 個と Fader_SetKind の種類）、 | HIGH | S | topics/acnl/ui.md |  |
| ACNL-F0594 | HHD の「ペインに投影」の座標生成を ACNL の UV で再現する規則（HHD-T006 の水玉の謎の答え）（2026-10-05、MEDIUM: レイアウトのデータ 2 種と HHD のスクショの照合。HHD のコードは未読） | 解析ソフト: なし（3DSkit の BFLYT の読み + acnl-ui-designer の描画）。解析モデル opus-5.5。段階 2（上画面）の変換で判明。 | MEDIUM | S | topics/acnl/ui.md |  |
| ACNL-F0611 | Layout ノード 1 つにつき 1 枚のシザー（自前の候補欄の切り抜きに使う）（2026-10-06、HIGH: 静的 + 実機。縦の向きは実機で訂正） | 解析ソフト: IDA / 解析モデル: opus-5.5。 | HIGH | S | topics/acnl/ui.md |  |
| ACNL-F0628 | HHD と ACNL でアニメのコマ数の数え方が 1 つ違う（2026-10-07、HIGH: 静的＋実機の症状） | ACNL の UiAnim_Step 0x568964: +0x14 bit0（ループしない）なら frame は frameSize(+4) − 1 で頭打ち、bit0 が無ければ frameSize で巻き戻す。UiAnim_IsFinished 0x74F58C も frame >= frameSize − 1。ACNL の BCLAN（ループしない）は最後のキーが frameSize − 1 に 527 件（frameSize ちょうどは 7 件）。 | HIGH | S | topics/acnl/ui.md |  |
| ACNL-F0693 | Layout 描画は上左右目と下の三パスで、上下の二リストを使う（再解析） | LayoutMgr は上の左右目に同じリスト、下に別リストを用いる。上左は記録巡回と再生、上右は再生後に上リスト解除、下は記録巡回と再生後に下リスト解除を行う。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0694 | Layout の優先度は安定な昇順挿入であり、末尾は登録時点に依存する（再解析） | LayoutMgr_AddLayout は Layout+0x0C の符号なしバイトで安定な昇順挿入を行う。最大優先度も後続の同値登録に先行するため、最後の再生や最前面の画素を無条件には保証しない。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0696 | Layout の正射影とペインから画素への換算は Layout 寸法と viewport の比で決まる（再解析） | 基底 Layout の正射影は自身の幅・高さから作る。無追加変換時の画素倍率は viewport 幅/Layout 幅、viewport 高/Layout 高であり、1 単位＝1 画素は寸法一致時の条件付きの結論である。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0697 | Layout 再生の通常シザーは mode 0 であり寸法不一致だけでは切り抜きを有効にしない（再解析） | Layout 再生は自身の寸法からシザー語を組むが、+0x138 が1でない通常分岐はmode 0を送る。寸法不一致だけを理由に切り抜きが有効になるとは言えない。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0698 | Layout 投影 uniform の c4 は毎再生前に設定され初期化後のゼロ固定ではない（再解析） | 投影uniformのc4はDrawer+0x74..+0x80。再生直前のsetterが立体視変位・LayoutMgrの値・0・0を書き、初期化以降ずっとゼロという説は成立しない。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0699 | Layout の記録要求と保存範囲の再利用（再解析） | 記録要求があるときだけ専用リストを消去して再記録する。再生は要求フラグと独立し、保存範囲を利用する。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0700 | Layout と記録 ID の生成・解放・再利用および ID 0（再解析） | Layout の ID は構築前に0で、Build時に生成し破棄時に非ゼロIDを解放する。解放IDは再利用でき、IDだけでは寿命を特定できない。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0701 | 記録 manager の容量・保存 offset と live cursor は異なる（再解析） | manager のbase・容量・保存offsetとglobal cursorは別である。記録/主リストに有限の領域があるが、旧クラッシュ原因と安全量は未確定。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0702 | Fade とロード画像の登録順・状態別の描画元（再解析） | Fade と BlackWait の loader は優先度0xFFを共有し、確認した更新経路ではFadeが先に登録される。loaderの登録有無は状態、画像資源は種類欄で変わる。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0703 | loader ID の十進10と0x10は異なり、旧bucket照合は0x0Aを指す（再解析） | 0xAD9904はID 10（0x0A）のbucketであり、ID 0x10は0xAD991Cを使う。F0261の同ID・同managerという照合は成立しない。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0704 | Fade の記録保持とゼロ長Layoutから画像源を判定する限界（再解析） | 保存長は記録要求やFade状態とは独立するが、Fade終了処理も再計算を要求する。ゼロ長guardが止めるのは記録範囲の再生であり、過去に表示された画像の出どころまでは決めない。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0705 | Picture・Material の別確保と可変長ブロックの実配置（再解析） | Picture は 0x158 バイトで、Material 0x50 バイトと座標配列を別に確保する。Material の可変長領域は容量欄で区切られ、TEV は AlphaCompare・BlendMode より後ろにある。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0706 | TexMap のレジスタ派生値と Picture の UV キャッシュ（再解析） | TexMap の +0x14/+0x18/+0x1C は再生成される値で、Picture の UV 結果は別の二つの有効フラグにより再計算する。CPU キャッシュ更新と GPU 状態送出は別処理である。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0707 | Pane 木の可視走査と Layout 記録・Picture 描画（再解析） | 基底 Layout は可視 root の Pane 木を子リンク順に記録し、Picture は材質状態と幾何・色・UVをバッチへ追加する。頂点色の入力と TEV 構成、バッチ残量の検査とコマンド領域容量は別である。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0708 | Picture の材質共有は無効化・所有と資源寿命の条件を持つ（再解析） | Picture は共有 Material を直接読む一方、UV 有効フラグを書き換える。標準破棄はフラグ次第で Material と別配列を解放するため、共有描画から安全な寿命や再確保は保証できない。 | MEDIUM | A | topics/acnl/ui.md |  |
| ACNL-F0709 | GPU コマンドリストの生成・領域確保・削除と引数型 | GPU コマンドリストの生成は件数と出力ID配列、領域確保は選択中リストのコマンドバイト数とGX容量、削除は件数とID配列を受け取る。SelectList の入力はID一つで、Propertyの結果は出力配列に書かれる。 | MEDIUM | A |  |  |
| ACNL-F0710 | Pane・Picture・Material の描画用構造と vtable 型 | Pane 0xD4、Picture 0x158、Material 0x50 の既知メンバーとvtableを型にした。描画はcursor・DrawInfo・描画contextを4引数で受け渡し、Pictureの座標セットは別確保である。 | MEDIUM | A |  |  |
| ACNL-F0711 | TextBox と ResFont の文字描画用構造および既定 TagProcessor | TextBoxと文字バッチ、ResFontと正規化されたFINF/TGLP/CWDH/CMAP、既定wide TagProcessorを型にした。ResFontは通常確保0x18と独立した埋込み境界が整合し、0x20にはしない。 | MEDIUM | A |  |  |
| ACNL-F0712 | DrawInfo・Layout ノード・LayoutMgr の描画用構造 | DrawInfoはLayout+0x30に内包され、+0x80はLayoutMgr+0x1Cの文字作業体を指す。Layoutノードのroot・記録範囲・画面と上下リスト、管理者holderへ型を付けた。 | MEDIUM | A |  |  |
| ACNL-F0714 | Layoutの仮想関数型と視点・アニメーション・再生状態欄 | Layoutのvptrと7slotの仮想表型を付けた。+0xF8は視点Z、+0xFCはアニメーションflags、+0x114は再生状態マスク、+0x118はコマンドのバイト容量である。 | MEDIUM | A |  |  |
| ACNL-F0715 | Material可変領域の要素型と容量・件数の区別 | Materialの可変領域先頭をTexMap*、各後続部分を要素型とgetterで表した。容量bitsによる配置と件数bitsによる巡回を区別する。 | MEDIUM | A |  |  |
| ACNL-F0716 | PaneとMaterialのアニメーションリンク番兵 | Pane+0x20/+0x24とMaterial+0x08/+0x0Cはアニメーションリンクリストの循環番兵であり、その直前のwordは件数である。 | MEDIUM | A |  |  |
| ACNL-F0717 | ResFontシート記述子とCWDH・CMAP可変長要素 | ResFontのシート記述子は0x14バイトで、変換後GPUアドレス>>3と高さ/幅を持つ。CWDH幅列は+8から3バイト刻み、CMAP方式2は+0xCのu16件数に続き+0xEから4バイトの文字/glyph対を置く。 | MEDIUM | A |  |  |
| ACNL-F0718 | 文字バッチのヘッダー・字形レコードと必要量 | 文字バッチは0x28バイトの固定ヘッダー、44バイトの字形列、処理済みビット列、16バイト境界のコマンド列を持つ。+4の件数と+6の描画制限は、+0の確保上限とは別である。 | MEDIUM | A |  |  |
| ACNL-F0719 | 既定TagProcessorは起動時の相対初期化表から構築される | 既定のchar/wide TagProcessorはstartから起動時の相対オフセット表を巡回して初期化される。TextWriterのコンストラクタはwide既定オブジェクトを参照するだけである。 | MEDIUM | A |  |  |
| ACNL-F0720 | GPUリスト領域確保は失敗を戻り値で通知しない | GpuCmd_AllocateListStorageは成功/失敗を返すAPIではなく、確保結果nullも検査せずGX領域を初期化する。void型を維持し、選択中managerの既知先頭へ型を付けた。 | MEDIUM | A |  |  |
| ACNL-F0728 | 画像キャッシュは ArcResourceAccessor 単位で、破棄時に参照が無効になる | ArcResourceAccessor は名前でTextureInfoをキャッシュし、hitなら画素もentryも追加確保しない。missはロードと156 B entry確保を伴い、accessor/arc破棄に伴って借用画像の参照が失効する。 | MEDIUM | A |  |  |
| ACNL-F0731 | タイトルの地は16角の2画像を6枚のPictureで重ね、150フレームで動かす | opng_titl_bgの実資源はA4/L4の16×16各128 Bを6枚のPictureで共有する。明示TEV段は0、各材質の画像は1枚、4層のUVと親の位置を150フレームで動かす。 | MEDIUM | A |  |  |
| ACNL-F0733 | 通常フォントの未収録文字と追加 JIS 書体の補完範囲 | 更新側の通常フォントCMAPには汎・符・濁など18漢字とU+301Cが無く、18漢字は追加GardenPlus_JisLevel1にはある。通常フォントだけで任意の日本語UI文字が揃うとはいえない。 | MEDIUM | A |  |  |
| ACNL-F0750 | 地図メニュー準備旗 vc_MAPBOOL(0x949C30)の型と NetGameMgr 本体ポインタ g_NetGameMgrPtr(0x94D644)の型 | 0x949C30 vc_MAPBOOL は 1 バイトの旗（unsigned __int8）で、村の地図メニュー BsMenuMapVillage の作成完了で 1、破棄または別種の地図画面を開くときに 0 になる。0x94D644 g_NetGameMgrPtr は NetGameMgr 本体へのポインタ（構造体の型が無いので void *）。 | MEDIUM | A |  |  |
| ACNL-F0751 | SsysMaLayoutNode_FindPicture 0x567E44: レイアウトからペイン名で Picture を探す | 0x567E44 は (layout ノード, ペイン名) を取り、ルート pane（+0x20）の vt+0x2C で再帰検索したあと、型情報の親鎖が nw::lyt::Picture の実行時型 0x96F160 と一致する時だけ pane を返す（違えば NULL）。lyt_Object_FindPane 0x7461D0 は型を絞らない別の関数。 | MEDIUM | A |  |  |
| ACNL-F0753 | 時計の大域変数は BsTimeBelWindow 本体を指し、時計ペインはその +1760 にある | 0x94A720 は BsTimeBelWindow 本体へのポインタであり、時計ペインを直接指す変数ではない。 | MEDIUM | A |  |  |
| ACNL-F0754 | CLYT の組み立てとペイン・TextBox・Bounding・Group の名前検索の ABI | Layoutの名前検索は、無条件Pane検索と実行時型で絞る検索に分かれる。Group検索は第3引数を使わず、CLYT Buildはリソースアクセサを第3引数で受け取る。 | MEDIUM | A |  |  |
| ACNL-F0755 | PWorkList の slot13 は WordFix38 の行を使って候補一覧を構築する | PWorkListのslot13は候補を走査して一覧を構築し、行の語に100バイトのWordFix38を使う。カタログの枠種別フレームは別のfloat表で選ぶ。 | MEDIUM | A |  |  |
| ACNL-F0756 | 下画面のタブ・地図・補助画面は別々の命令と状態遷移で制御される | BsMenuTab、地図、manager+488の画面は別のu8命令を使う。タブ状態の切替はcalcのPMFペアを検索し、一致したenterをその場で呼ぶ。 | MEDIUM | A |  | 訂正あり |
| ACNL-F0757 | メニュー要求状態と登録画面リストの先頭は別で、状態3は作成中を表す | 0x949D1Eは要求処理のu8状態、0x986500は登録画面ノードの先頭ポインタ。画面登録時に状態3から1へ戻るため、1だけでは画面が無いとは判定できない。 | MEDIUM | A |  |  |
| ACNL-F0758 | タブ復帰で呼ぶ3関数は音の再開ではなくメニューフローの完了確認と通知 | 0x316E7Cは現在のメニューフロー要求の種別を検査する。0x52B678と0x52B644は種別7/13の要求の状態バイトへ1を書き、対応する処理の完了を通知する。 | MEDIUM | A |  |  |
| ACNL-F0766 | 共通UIの49関数の引数とVFP呼出規約 | 共通UIの49関数に引数・戻り型を設定した。floatの入力はVFP S0/S1、Paneの基準位置は2成分をS0/S1で返す。未定義のオブジェクト型は理由付きvoid *とする。 | MEDIUM | A |  |  |
| ACNL-F0767 | UiAnimの40バイト全体と結合状態欄 | UiAnim は40バイト。先頭はvptr、+0x18はAnimTransform、+0x1Cは結合状態、+0x1E/+0x20はcontent作業器の件数とポインタである。 | MEDIUM | A |  |  |
| ACNL-F0768 | ArcResAccReaderの584バイトと埋込みアクセサ | ArcResAccReader は584バイト。+4は埋込みaccessor(+0xC)を指し、+8はDARC、+0x158は読み込み完了側のDARC pointer。 | MEDIUM | A |  |  |
| ACNL-F0769 | InstSelect8のコンストラクタと4812バイトの境界 | InstSelect8_Ctor はthisのみを受け取りthisを返す。基底の後に8個ずつの28B/224B要素を構築し、全体境界は4812Bである。 | MEDIUM | A |  |  |
| ACNL-F0770 | vc_MENU_FLAGS の 0x08/0x10/0x20 の意味と ButtonActionControl_GetDecidedIndex の戻り値 | vc_MENU_FLAGS(0x949D68) の 0x08=入場を始めた、0x10=入場し終えた（互いに排他の段階値）、0x20=終了要求。ButtonActionControl_GetDecidedIndex(0x72294C) は int を返し、決定なし=-1、this+0xB4 が NULL なら -2。 | MEDIUM | A |  | 訂正あり |
| ACNL-F0771 | MenuFlags 下位三ビットは地図側の入場開始・完了・退場完了を通知し、状態7は0x02を待つ | 0x01=地図側入場開始、0x02=入場完了、0x04=退場完了または対象なし。状態18は0x01、状態7は0x02を待つ。F0756のbit2という記述はマスク0x02へ訂正する。 | MEDIUM | A |  |  |
| ACNL-F0772 | 地図復帰を省いた終了経路のフラグ残留と、タブ状態6・18・7の待機条件 | 地図側を退場済みとするには0x04と旧0x01/0x02の解除、終了要求解除には0x20の解除が別々に必要。フラグ更新だけ省いても必ず状態18で止まるとは限らず、実体と通る状態に依存する。 | MEDIUM | A |  |  |
| ACNL-F0773 | InstSelect8の一覧操作欄と埋込み部品 | InstSelect8の4812B境界を保ち、Layout・UiAnim・CommonScrollBarと一覧操作用の欄を型付けした。先頭行は埋込みscroll_bar.top_rowであり、行の語はvt[25]から取得する。 | MEDIUM | A |  |  |
| ACNL-F0774 | CommonScrollBarの実体境界とドラッグ用の欄 | CommonScrollBarは1944B（0x798）。埋込みLayoutは+0x24C、ドラッグ中の旗は+0x6FA、入力モードは+0x744。先頭行と最大値は+0x71C/+0x720である。 | MEDIUM | A |  |  |
| ACNL-F0775 | TextWriterの100バイト実体と書体倍率設定 | nw::font::TextWriterは100B（0x64）。書体は+0x3C、倍率floatは+0x24/+0x28。RecomputeScaleは要求する幅・高さをS0/S1で受け、書体の固有寸法で割る。 | MEDIUM | A |  |  |
| ACNL-F0776 | CommonScrollBarの開始フレームのドラッグ抑止フラグ | CommonScrollBar+0x6FBは1の間、そのUpdate内の通常ドラッグ更新を抑止し、次のUpdate冒頭で消される。drag_blocked_this_frameとして1バイト整数で定義する。 | MEDIUM | A |  |  |
| ACNL-F0778 | 共通UIの呼出契約と生成時の未設定prototype | 共通UIの呼出側とARM命令から、未設定だった23関数のprototypeを部分型とVFPレジスタ指定で表す。全体不明のクラスはvoid *のまま公開する。 | MEDIUM | A |  |  |
| ACNL-F0779 | 下画面managerの所有欄とメニュー登録リストは別の寿命を表す | manager+472〜504は常設/動的画面の参照欄で、画面factory・actor親子・メニューリスト・描画リストは別契約。全タブ退場でmanagerの全画面が破棄されるわけではない。 | MEDIUM | A |  |  |
| ACNL-F0780 | 通常フィールドの全タブ退場7と地図同期復帰2は別命令の組合せで成立する | 命令7は有効タブmaskの退場だけ。通常フィールドでは地図0/部屋0を併用し、復帰2は状態18の0x01待ちから状態7の0x02待ちへ進む。 | MEDIUM | A |  |  |
| ACNL-F0781 | 通常チャットはkeyboardと親actorの退場完了を別々に通知する | チャット0x193764は終了要求0x20を処理し、keyboard Releaseでliveポインタが0、その後親Releaseでmanager+492が0になる。タブ命令7だけではチャットは退場しない。 | MEDIUM | A |  |  |
| ACNL-F0782 | 通常メニューの0x08と0x10は入場完了時に併存する | BsMenuItem BsMenuItem_OpenUpdateのmask0xFFFFF7EFは0x08を保存する。F0770の排他的段階値という説明を訂正し、開始8→完了0x18→終了で両方解除という通常経路を採用する。 | MEDIUM | A |  |  |
| ACNL-F0783 | 単一タブ退場の更新0x6D5110はアニメ進行と後片付けを行い地図復帰を開始しない | 0x6D5110(tabs,index) は対象なしまたは退場後の後片付け完了で1、アニメ進行中は更新して0を返す。単独呼出しではなくenter 0x6D4EE8相当の準備後に毎フレーム呼ぶ。stock の唯一の直接呼出元は index10 の back であり、地図同期状態への遷移は呼出元0x6D4E5Cが行う。 | MEDIUM | A |  |  |
| ACNL-F0784 | 部屋命令の入口0x565794は上下activeフェーダーの状態1またはnullを要求する | 0x565794 は引数なしの32bit 0/1判定で、上下activeフェーダーの各参照がnullかvirtual GetState()==1の時だけ1。状態1は初期化や直接設定でも生じ、実際のfade-out履歴を保証しない。部屋命令処理0x6D1E14はこれに加えmanager+57と部屋別条件を使い、命令0の退場には+488とready byteを要求する。 | MEDIUM | A |  |  |
| ACNL-F0785 | 下画面の静止とタブcalcの後処理責任は別である | 出入りのアニメが終わっていても、静止した画面の終了監視と復帰責任がcalcに残る。共有フラグや+6580だけではcalc差し替え時に失われる後処理を判定できない。 | MEDIUM | A |  | 訂正あり |
| ACNL-F0786 | キーボードのMenuFlags0x40と0x80は全体の切り替え中を示さない | 0x40はキーボードの表示を伴う退場段の要否に使われ、0x80は親が準備完了を待つ通知である。0x80はReleaseでも保存され、地図退場後の0x84残留と両立する。 | MEDIUM | A |  |  |
| ACNL-F0787 | 下画面の退場入口は型別であり共通の破棄要求は入退場を代行しない | 下画面はactorの生成・破棄や状態切替を共有するが、表示退場と完了通知は型別である。共通の破棄要求はチャット・メニュー終了後の地図とタブの復帰を代行しない。 | MEDIUM | A |  |  |
| ACNL-F0788 | 通常チャット取消と持ち物の戻る要求は異なる受付段から地図同期復帰へ進む | 通常チャット静止中の終了はタブ通知949D3B=0と親への20要求、通常持ち物のback静止中はタブ命令3からゲームの退場経路へ進む。入場途中・退場途中へ一律に適用できず、画面消滅後も地図同期復帰を待つ。 | MEDIUM | A |  |  |
| ACNL-F0789 | メニュー共有入力結果はチャット・カタログ・時計設定に使われる | 0x949D3Bは複数画面の共有入力結果・通知byteである。カタログ要求2・終了0/1、時計の結果46との組合せ、キーボードからタブへの通知に使われる。 | MEDIUM | A |  |  |
| ACNL-F0790 | BsSkbの公開ポインタは初期化完了時に自身を指しReleaseで消える | 0x94A654はBsSkbの初期化完了時に自身が公開されReleaseで0になるポインタである。親ChatWindowはこの参照の0化を待って破棄へ進む。 | MEDIUM | A |  |  |
| ACNL-F0804 | BsMenuTabの状態表は27件の名前と入口・更新PMFを持つ | タブ+20の状態機械は27件の状態表をcalc PMFで引き、入口を即時実行する。同族の切替関数も表検索を使うがthis補正値が異なる。 | MEDIUM | A |  |  |
| ACNL-F0805 | 通常の下画面復帰はタブ状態18へ合流し、待機への置換で地図生成も止まる | 通常の命令2・メニューアウト・チャット終了・メニュー終了監視は状態18へ合流する。チャット終了の遷移を待機へ置換した実機では退場済みの下画面が静止した。 | MEDIUM | A |  |  |
| ACNL-F0806 | タブ状態7の終了処理は入力欄・MenuFlow・終了要求を整えてタブ選択へ進む | 状態7はタブ入場完了と0x02を待ち、入力欄・MenuFlow完了・0x20解除・選択欄を更新する。同じ後始末を伴う外部遷移は持ち物終了時の実機でも成立した。 | MEDIUM | A |  |  |
| ACNL-F0807 | カタログは終了要求0x20で破棄され、取消相当の結果を親へ返す | カタログの更新は0x20で破棄を要求する。カタログ機から開いた実機では取消と同じ会話へ進み、0x20は残った。 | MEDIUM | A |  |  |
| ACNL-F0808 | パスポートはNeutralで0x20を受けてOutへ移り、入口で要求を消す | パスポートはNeutralの更新で0x20を読み、Out入口で0x20を解除し、退場完了で0x08/0x10を解除して終了を通知する。 | MEDIUM | A |  |  |
| ACNL-F0809 | コメント入力の親は結果通知からキーボードを閉じ、子消滅後に終了する | BsMenuInputCommentは入力結果1/2を受け、自分で子キーボードを閉じて消滅を待つ。キーボードだけの閉鎖では親とパスポートのComment待ちが残る。 | MEDIUM | A |  |  |
| ACNL-F0810 | P5 マップエディターが呼ぶ番地の名前と型（ItemSelectWindow の状態表、ItemSelectNameWindow の組み立て、fgobj の描画の変数、音程つきの効果音） | gohan P5（マップエディター）が symbols の名前で呼べるよう、名前の無かった関数・表・変数に一次証拠で名前を付けた。0x31DECC の vc_FACE_EXPRESSION は ItemSelectNameWindow_Build へ直した。 | MEDIUM | S |  |  |
| ACNL-F0812 | P6 の持ち物メニューと文字入力が呼ぶ番地の名前と型（BsMenuItem の状態機械・TextManager・画面の大域） | 持ち物メニュー（BsMenuItem 41784 B）の状態機械の切り替え 0x815E8C・入力待ち 0x19CB74・選択窓の決定 0x19ED80 などに名前と型を付け、BsMenuItem と TextManager（160 B）の型を作った。BsMenuItem の中の物は、script::ChoiceStandardItem（3172 B）×2・ItemSelectNameWindow（1262 B）・ItemDragWindow（33896 B。中に DragIconControl）で、それぞれの構築関数に名前を付けた。TextManager +0x84 は携帯電話式のキー入力の物（CellPhoneKeyCycle）へのポインタ。画面の大域 0x948486・0x9864FC・0x9863E4 とキーボードの大域 0x9580E0 にも名前を付けた。型にできない欄（セーブ・NetGameMgr・BsMenuMgr）は本文の表にまとめた。 | MEDIUM | S |  |  |
| ACNL-F0814 | タンスの収納の画面: 確保の 0x139FF4、ItemDragWindow と DragIconControl の配置、棚の状態の欄 | 0x139FF4 は今のヒープから size バイトを 4 揃えで確保する Heap_AllocDefault。タンスの +80 は 33896 B の ItemDragWindow、+33976 は 280 B の DragIconControl（AcnlDragControlPrefixF010＋16 B）。棚 AcnlChangeStockItemPrefixF006 の +4..+32 は状態機械の欄。 | MEDIUM | S |  |  |
| ACNL-F0817 | 0x1CBBA8 は InOutWindow の Layout を描画に登録する関数 | 0x1CBBA8 は InOutWindow の Layout（+4）を描画に登録する。画面は +429 で選ぶ。 | MEDIUM | S |  |  |
| ACNL-F0818 | 持ち物の画面の手紙の窓 LetterDragItemWindow と、BsMenuItem・ドラッグの部品の欄 | 持ち物の画面の手紙の窓は LetterDragItemWindow で、BsMenuItem の +41768 が指す。+9288 は「開いている」旗（1=開）。 | MEDIUM | S |  |  |
| ACNL-F0838 | 掴んだ枠が元の位置へ戻る動きは、枠の +268 のずれを毎フレーム縮める段 0x2F5EE8 で行う | DragIconControl_FinishDrag の後の「元へ戻る動き」は、制御 +184 = 0x2F5EE8（仮想表 +56 = 0x29B65C）の段で、掴んだ枠（制御 +180）の +268・+272・+276 のずれを毎フレーム 0x94D410 の長さずつ縮め、0 になったら後片付けをして待機へ戻す。ずれを 0 にすれば、その回で終わる。 | MEDIUM | S |  |  |
| ACNL-F0849 | カタログの画面は、分類の本を飛ばして一覧へ直に開ける（種類 1〜5）。一覧を作る関数の表と、決めた結果の返し方 | BsMenuCatalog は、0x6D1BBC(種類) の種類が 0 以外なら分類の本（ctlg_book）を飛ばし、関数の表 0x848990 の [種類 + 5] で一覧を作って直に出す。入り終わるとメニューの 3D の場面へ切り替わり、「けってい」なら 0x949D3B = 1 と 0x949D48 = 一覧の仮想関数 8 の値を残して閉じる。 | MEDIUM | S |  |  |
| ACNL-F0863 | メニューの 3D より手前に 2D を出すには、Render_DrawScene1 の後で自前の Layout の一覧を再生する（実機で確認） | 上画面は「世界の 3D → 2D → メニューの 3D」の順に描かれ、メニューの 3D は優先度 0xFF の Layout よりも手前に出る。0x4EA01C の本来の処理の後に、LayoutMgr とは別の一覧を記録・再生すると、その 2D がいちばん手前に出る。F0599 で未確認だった順を実機で確かめた。 | HIGH | S |  |  |
| ACNL-F0869 | UI アニメの登場・退場の待ちを 1 か所で無くす UiAnim_Step の書き換えと、効かない待ち・壊れる物 | UiAnim_Step の 0x5689C4 の 1 語を 0x3EB00A60 から 0xEEB00A60 に変えると、ループしない順再生の UI アニメは最初の 1 回の Step で最後のコマに着く。終了の判定と後始末の順番は変わらない。読み込み、自前のカウンタで計るフェード、BlackWait の最低時間、逆再生、別の再生器を使うキーボードは縮まない。「終わったら頭に戻す」形のアニメは高速の点滅になる。実機では、この語と 0x568984 を書き替えた版が普段の遊び方で問題なく動いた。 | MEDIUM | S |  | 訂正あり |
| ACNL-F0870 | 持ち物のタブに触れてから操作できるまでの待ちの列とコマ数、画面ごとに省く場所 | 持ち物のタブは指を離した時に決定され、決定 2 コマ、タブの退場 7 コマ（または前の画面の退場）、画面の読み込み、登場 11 コマの順に待つ。アニメの分は、各 UiAnim の速さ（+0x10、float）を長さ以上にすると Step 1 回に縮み、後始末も元の順で走る。読み込みは縮まない。離すまで決定しないことは、タブのボタンごとの旗（持ち物は BsMenuTab +0x879）で変えられる見込み。実機では未確認。 | MEDIUM | S |  | 訂正あり |
| ACNL-F0879 | 複数アイテム選択の画面 BsMenuItemSelect の欄と段と、選択の状態を持つ大域 | 複数選択の画面は普段の持ち物欄ではなく BsMenuItemSelect（画面555）。複数かどうかは大域 0x949D36、選んだ枠は画面+90、決定後は 0x949D44 の16ビットのマスク。個数の上限は画面に無い。 | MEDIUM | S |  |  |
| ACNL-F0880 | 持ち物の選択画面を開く関数・menuId の表・呼び出し元と、選べる物の判定 | 複数選択は 0x6D2EF0(選べない枠のマスク, menuId, 決定に渡す値)、単数選択は 0x6D2574 で開く。売却は menuId 10 と 44、寄贈は 15、鑑定は 16。選べない枠のマスクは 0x6D12AC(判定関数) が作る。 | MEDIUM | S |  |  |
| ACNL-F0881 | 複数アイテム選択の画面を会話なしで開く前提と、副作用の少ない開き方・閉じ方 | 下メニューを出していない所から複数選択を開くには 0x6D2EF0 を使う（持ち物欄を開いている時の流れは F0891〜F0893）。下画面の地図が下がっている必要があり、g_BsMenuMgr+0x41 を 1 にすると BsMenuMain が会話の時と同じ段で地図とタブを下げ、0 で戻す。手順全体は実機未確認の推測。 | MEDIUM | S |  |  |
| ACNL-F0891 | 持ち物欄から選択画面へ移って戻る命令（包装紙の流れ）と、包む処理の本体 | 包装紙を選ぶと持ち物欄は g_BsMenuTabCommand=7 と 0x949D27=2 を書いて閉じ、BsMenuMain が選択画面（単数・menuId 43）を開く。持ち物欄へ戻す命令 0x949D27=5 は menuId 43 の時だけ、決定・取消の両方で書かれる。包む本体 0x2B0288 は 0x949D35 の枠を包み、0x949D48 の枠を空にする。 | MEDIUM | S |  |  |
| ACNL-F0892 | 持ち物の枠の選択の印（im_slctCircle）と、普段の欄・複数選択の欄で違う枠のクラス | ItemDragWindow は枠を 2 種類（普段用 876 バイト、複数選択用 916 バイト）とも作り、BuildStep の第 3 引数（win+33841）で使う方を選ぶ。丸の印 im_slctCircle_00 はどちらの枠の Layout にもある（slot+668、初めは非表示）。点け消しする関数 0x327974 は複数選択用だけが持つ。 | MEDIUM | S |  |  |
| ACNL-F0893 | 持ち物欄の入力が選択窓に合流する所と、決定状態の後始末・掴みの旗 | 普段の持ち物欄では、タッチも A も入力待ち 0x19CB74 の 0x19D154 に合流し、this+204 の枠の選択窓を作る。決定状態は段の入口 0x19D200 が片づける（control+212 の bit0 か bit1 が立つ時だけ効く）。掴めるかは DragIconControl+268 で決まり、選択画面だけが 0 にする。 | MEDIUM | S |  |  |
| ACNL-F0901 | メニューの画面の作成は 1 フレームに 1 段ずつ進む。同じフレームで繰り返せば、段の分の待ちが無くなる | 作りかけの物は、0x51F618 が 1 フレームに 1 回だけ作成の関数を呼んで進める。持ち物などの画面は読み込みと組み立てを何段にも分けて 3（まだ）を返すので、段の数だけ待つ。0x51F66C の呼び出しを、できるまで繰り返す物に替えると、開くまでが短くなる。 | HIGH | S |  |  |
| ACNL-F0902 | 持ち物から「どれを捨てる？」の複数選択へ移って戻るには、包装紙の流れの 2 語を開く間だけ替える | 包装紙の流れ（命令 2 → 0x1A1340 → 命令 5）は、開く所が「番号 43・1 つだけ」で決め打ち。0x1A1358 を #42、0x1A1370 の呼び先を 0x6D2EF0 に替えると、ゲームの複数選択の画面が開き、命令 5 で持ち物へ戻る。実機で動いた。 | HIGH | S |  |  |
| ACNL-F0910 | 会話の選択肢の一覧は SelectWindow。持ち主 ChoiceStandardWin の行に文を入れて開き、決めた行を読む | 会話中に下画面へ出る選択肢の一覧は `SelectWindow`（資源 `slct_win`、最大 6 行）で、会話の管理が持つ `script::ChoiceStandardWin` の中にある。行を会話の管理から入れておくと文の終わりに開き、選択が終わると管理 +33 が 0 になり、決めた行は `ItemSelectSystem_GetSelectedRow` で読む。B は取消の行がある時だけ、その行を選ぶ。窓の外のタッチでは閉じない。 | MEDIUM | S |  |  |
| ACNL-F0911 | はい・いいえの確認の窓は BsCommonDialog（画面 611）。引数の大域を書いてメニュー 138 を頼み、結果は g_MenuInputResult で返る | 下画面を暗くして文と 1〜2 個のボタンを出す確認の窓は、独立した画面 `BsCommonDialog`（画面 611＝0x263、メニュー 138）と部品 `ComDialogA`（資源 `cmn_dialog_A`）。0x98656C からの大域に文の番号とボタンの文を書き、0x6D2838(1) で開く。`g_MenuInputResult` は開いた時 2、右のボタン（A）で 1、左のボタン（B）で 0。閉じたことは 0x948E50 が 0 に戻ることで分かる。 | MEDIUM | S |  |  |
| ACNL-F0912 | 訂正: 会話の選択肢の登場・退場は SelectBase ではなく SelectWindow の +952・+992 | ACNL-F0870 の表の「会話の選択肢 SelectBase」と、ACNL-F0869 の「会話の選択肢 0x1C59C8・0x1C5A58」は、カタログなどの一覧の基底 `SelectBase` を会話の選択肢と取り違えた物。会話の選択肢は `SelectWindow` で、登場は +952、退場は +992。コマ数（slct_win 10・8、cmn_slct_win 9・14）は `SelectWindow` の物として正しい。 | MEDIUM | S |  |  |
| ACNL-F0913 | 窓の文の色は印 0/3 の番号で選び、値は CTR_GARDEN.msbp の色の表。2 が大事な言葉 | 文の中の `000E 0000 0003 0002 番号` が色の始まり、番号 FFFF が終わり。値は `Script/CTR_GARDEN.msbp` の色の表から読む。確認の窓では 2（Important、青）を大事な言葉と数に、1（桃）を注意書きに使う。ふりがなは `000E 0000 0000` で付く。 | MEDIUM | S |  |  |
| ACNL-F0914 | 確認の窓のボタンは初め 2 つとも水色で、A と B は BsMenuMgr +508 が 0 の時だけ効く | `ComDialogA` の 2 つのボタンは、出た時はどちらも選ばれていない色（水色）で、触れるか A・B で決めた時だけ橙になる。A と B の割り当ては、BsMenuMgr +508 がボタンの制御の +204（この窓では 0）と同じ時だけ働く。会話や持ち物の選択の一覧は +508 を 11 にするので、その後に窓の部品だけを動かすと A・B が効かない。 | MEDIUM | S |  |  |
| ACNL-F0929 | 村訪問リストの生成と駅モジュールのリンク | 村訪問リストはメニュー 0x77 と 0x78 でプロファイル 595 を共有し、駅モジュールのコンストラクタを呼ぶ。駅モジュールと MatchingList を準備すれば村の屋外でも一覧を表示できる。 | HIGH | ? |  |  |
| ACNL-F0936 | 駅の村訪問チケットは通知名簿の有効件数を人数アイコンに使い、詳細は3枠を描画する | 村訪問行は188バイトで4件の住人記録を持つ。一覧は先頭の名称と有効件数の人数アイコン、詳細の通常描画ループは3枠。通知に含まれる人数は現在の通信参加人数の独立計測ではない。 | MEDIUM | A |  |  |
| ACNL-F0948 | 島到着通知の要求受付と画面への表示は独立した更新段階である | 同期側は通知要求を呼ぶが、通知管理側は受付・優先順位・表示条件を別に判定し、その後の画面更新で文字を描画する。プロトコル成功は画面表示の成立を保証しない。 | MEDIUM | A |  |  |
| ACNL-F0954 | 匿名到着テロップの通常表示開始時は親paneが透明で後続アニメ更新で初めて非零になる | 通常の通知採用で文字を準備しても、BsTelopの入場アニメーションは時刻0で局所alpha 0を評価する。後続の通常stepで非零になるが、実際の描画や画面初出とは別である。 | MEDIUM | A |  |  |
| ACNL-F0955 | テロップのレイアウト評価・描画登録・復帰時の再評価は別経路である | BsTelopは状態更新と上画面レイアウト登録を別の仮想関数で行う。再作成時は条件を満たす表示中通知を入場終端へ評価して復帰する経路があり、通常の初回入場と区別される。 | MEDIUM | A |  |  |
