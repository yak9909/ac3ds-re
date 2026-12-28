<!-- 生成物。編集しない（kb.py index が作り直す） -->

# acnl / time

| ID | 題 | summary | 確度 | 格付け | consolidated_into | 訂正 |
|---|---|---|---|---|---|---|
| ACNL-F0098 | F-60: Vapecord の時間設定チートと、ゲーム自身の時計確定経路 | confidence: **HIGH**（静的解析。Vapecord のソースと逆コンパイルが独立に一致） | HIGH | ? |  |  |
| ACNL-F0570 | 店の営業時間判定は店・用途ごとに複製、共通の入口なし（2026-09-17、MEDIUM） | 時刻はDate_GetRaw 0x2FB3A4（&0xACF6B0を返すだけ、466 caller）の[1]>>24、条例はsub_7585A0（[garden+0x621CF] bit1）/sub_7585C4。判定はShopHours_*（IDB命名済み）に複製され、多くはCRO（ModuleDowntown/Outdoor/Indoor/Shop/NpcDt/Club）から匿名インポートで直接呼ばれる。ShopsAlwaysOpenの9語は9関数の「0を返す出口」で関数 | MEDIUM | ? |  |  |
| ACNL-F0915 | 日替わりの本体と、しずえ画面の準備が呼ぶ処理の全体（しずえスキップで飛ぶ物） | 日替わりは 0x114D18 が村の前半 0x103E34・成長 0x1063FC・村の後半 0x103A18 の順に呼ぶ。名前を付けられる処理は 87 個で、呼ぶ所は 114 か所。しずえスキップは、住民の日課 0x30C9C4 を除いて全部を飛ばす。 | MEDIUM | S |  |  |
