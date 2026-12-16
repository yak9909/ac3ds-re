<!-- 生成物。編集しない（kb.py index が作り直す） -->

# acnl / sound

| ID | 題 | summary | 確度 | 格付け | consolidated_into | 訂正 |
|---|---|---|---|---|---|---|
| ACNL-F0265 | F-242: `GardenSound.bcsar` を解読し、全 4,266 音の名前・ID・カテゴリを確定 — `HIGH`（独立 3 系統の一致） | `NCCH/romfs v1.5/Sound/GardenSound.bcsar`（33.2 MB, `CSAR`）を静的に解読した。 | HIGH | ? |  |  |
| ACNL-F0266 | F-243: CSEQ バイトコードの命令表を確定（ラベル境界一致 100.00%） — `HIGH` | `SOUND/cseq.py`。引数長は推測せず、**CSEQ が自前で持つ 33,344 個の `LABL` オフセットが | HIGH | ? |  |  |
| ACNL-F0267 | F-244: seq 型サウンド 2,839 件を WAV に合成 — `MEDIUM`（構造は HIGH、包絡の時定数は近似） | `SOUND/synth.py` + `SOUND/render.py`。CSEQ を実行してボイスを取り出し、 | MEDIUM | ? |  |  |
| ACNL-F0268 | F-245: ループ波形が音符の途中で切れていた — `HIGH`（実機録音との突き合わせで確定） | `SOUND/render.py`。**利用者が実機から録音した音との比較で発覚した。** | HIGH | ? |  |  |
| ACNL-F0269 | F-246: ポルタメントの2つの誤り — `HIGH`（実機との聴き比べで確定） | `SOUND/synth.py` / `SOUND/render.py`。**命令表の一致率 100%・検証 20/20 を通っても | HIGH | ? |  |  |
| ACNL-F0270 | F-247: 実機との聴き比べで、包絡とビブラートの定数を較正 — `HIGH`（実機一致を利用者が確認） | 実機の対応表が無い箇所は、**変種を書き出して利用者に選んでもらう**形で決めた。 | HIGH | ? |  |  |
| ACNL-F0271 | F-248: 包絡の換算 3 箇所を実機録音で確定 — `HIGH`（録音との数値照合＋利用者の耳） | 利用者が実機（エミュレータ）から録音した `close.wav` / `open.wav` / `pickup.wav` を | HIGH | ? |  |  |
| ACNL-F0272 | F-249: 音量・ベロシティは振幅の 2 乗側 — `HIGH`（実機録音との数値照合 0.3dB 以内） | `SE_ACT_FOOT_ERASE` の実機録音と自前の合成を 20ms 窓で突き合わせたところ、 | HIGH | ? |  |  |
| ACNL-F0273 | F-250: 未設定の変数に対する比較が 712 件を無音にしていた — `HIGH`（全件バッチで確認） | 全件バッチ（3,960 件）で 712 件が「ノート 0」になった。`SEQ_BGM_DJ01_HS_SANBIKA` を追うと: | HIGH | ? |  |  |
| ACNL-F0274 | F-251: 合成の 4 つの欠陥を実機との聴き比べで修正 — `HIGH`（利用者が実機一致を確認） | 全件バッチの成果物を聴いた利用者が 3 件の異常を報告し、そこから 4 つの欠陥が出た。 | HIGH | ? |  |  |
| ACNL-F0479 | 模様替えの音は屋外では鳴らない（GROUP_HOUSE）と、選択窓の決定音が音程を上げる仕組み（2026-09-27、HIGH: 静的＋利用者の実機確認） | 解析ソフト: IDA（主 IDB）＋ BCSAR 索引（reference/old_project/SOUND）/ 解析モデル: opus-5.5。 | HIGH | S |  |  |
| ACNL-F0816 | SoundMgr の単一体 0x947080 と、音を全部止めている旗 +3165 | g_SoundMgr（0x947080）は SoundMgr の単一体（3556 B）。+3165 が 0 でない間は新しい音を鳴らさない。 | MEDIUM | 未記入 |  |  |
