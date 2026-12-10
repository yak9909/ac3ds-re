# #179 作業メモ

## 事前確認
AGENTS.md、docs/naming.md と precheck / record-finding / rename-and-type / report の各 SKILL.md を読了。依頼文添付の既存知見を起点とし、kb.py addr（14対象）・日本語/英語/コード名の検索・show を実行。結果は _local/evidence/179/precheck.txt。F0505/F0527/F0619/F0516/F0461 の格付けはS、F0765はA。既存の結論を再利用し、一次証拠は指定 export の index.txt / xrefs.tsv / 全関数書き出しと codebytes の生バイトで確認。

## 完了した作業
- kb.py new で ACNL-F0791..F0803（13件、影の管理役とコマンド表は1件）を作成。すべてMEDIUM。addressesは引用符の無い16進整数に修正済み。既存記録の本文は変更していない。
- IDB作業用コピーに14対象の名前・型・根拠IDコメントを適用し保存（j709）。変更前は _local/idb/acnl_jpn_v15.before-179.i64 に保持。
- export_symbols.pyでsymbolsを書き出し済み（j710）。既存行のrefs等を引き継ぐ仕様があるため、対象14行のrefsに今回のIDを補完、confidence=MEDIUM/source=analysisを設定した。
- kb.py index / lint完了。822件、エラーなし（j711）。
- 14対象の名前・型・refs照合と、新規記録＋変更symbolsのaudit.scan_fileによる監査完了。31パス、問題0件（j712）。audit CLIはGitを呼ぶため使用せず、同じ監査モジュールを直接実行した。git/ghは一度も実行していない。
- カメラ入口のコードは変更していない。0x1A5124=E92D41F0、0x1A5128=E2805C01（ADD R5,R0,#0x100）。codebytesでROM側と一致確認し、IDB保存直前にも同じ8バイトをassertした。

## 判断と依頼文からの変更
- CameraGame_FollowPlayerには改名せず、既存のCameraGame_ApplyTargetを保持。全モードの目標値をコピー/補間する処理。S0 floatの既存プロトタイプを保持。F0798はF0516の『戻り値を使わない』という部分をsupersedesで訂正（呼び出し元が0.5との比較に使用）。入口をPOPにして早期returnしてもS0を確立しない。
- 住民の家は kNpcHouseBuildingIdTable / const u8[10]。実データは8..17、後続はpaddingとアドレス群で44要素のID表ではない。
- 花の可否は kFieldAttrCanPlantFlowerTable / const u8[255]。0だけでなく1と2もありboolそのものではない。
- 建物名は kBuildingNameMessageIndexTable / const s8[252]。LDRSB、ID<0xFC、-1が名前なし。旧254要素の末尾2要素はラベルの範囲に含めない。
- g_RoomDataTableはu32[42]（生産/破棄側でアクセスする0..41）。[0]は現在の部屋への別名であり村専用ではない。
- g_BsShadowMapCommandsはBsShadowMapCommandEntry *。entryは8 B={u32 *commands, u32 word_count}。g_BsShadowMapMgrはvoid *。countはmanager+0x64、建物一覧+0x67CCに対応。
- vc_U0DATAはポインタ変数ではなくconst u16[3]（6B、全0）。vc_RELOADFUNCのR3からLDRH3回、vc_PRELOADの4B+2Bコピーを照合。
- g_BsStrcMgrはvoid *、g_BsStrcMgrParentHeapは既存の部分型SeadExpHeapPrefix *。
- Building_GetFootprintはconst u8 *(u32 x,u32 y,u32 building_id)。未ロード時はnullになり得る。
- CameraGame_Dtorはメンバー参照解除後に実体を解放する削除デストラクタ。void __fastcall(AcnlRoomCameraPrefix *)。

## 成果物・実行補助
_local/evidence/179/manifest.json: 記録IDと対象宣言の対応。
_local/evidence/179/applied.json: 変更前後の名前・型。
_local/evidence/179/codebytes.json: tools/codebytes.pyの読み取り関数で取得した生バイトと計算。
_local/evidence/179/verification.json / checks.txt: 照合・監査結果。
collect.py、make_findings.py、apply_idb.py等は実行履歴の補助。一括で再実行すると採番やコメントを重複させるので再実行しない。
Pythonのyaml/filelock不足を、同じevidence配下のpython-depsへの導入で解決。外部venvのパッケージは変更していない。

## 最後の確認
j713完了。変更前IDBの標準書き出しとの比較で、実際の名前・型の変更は依頼対象のみ（cameraは同一のため差分なし）。追加で見えるCRO関数5件とg_TextPagePaddingは、現IDB範囲外の既存symbolsをexportが保持したもの。functions/00B00000.csvは元のハッシュと同じ。比較結果は _local/evidence/179/idb-scope-diff.json。標準exportには既存IDBの注釈の再出力差分も含まれるが、対象外へ新たな命名・型付けは行っていない。実機での新規試験はしていない。

最終状態: DONE。指定10対象と型のみ4対象の反映、正式記録、symbols書き出し、検証を完了。未完了のコマンドは無い。
