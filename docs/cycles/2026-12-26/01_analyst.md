# アナリスト報告 2026-12-26(QuietRecover US)

## データの状態
| データ | 期間 | 取得 |
|---|---|---|
| Search Console(gsc_pages / gsc_queries) | 11/25〜12/23 | 12/26 |
| GA4(ga4_clicks) | 11/26〜12/26 | 12/26 |
| 索引の状態(gsc_index) | - | 12/26 04:15 |
| ピン(pin_metrics) | 11/25〜12/25 | 12/26 04:14 |
| digest.md | 検索は 11/17〜12/15 | **12/18 生成で古い** |

- digest.md は再生成していない(ほかのファイルを変更しない指示のため)。以下は 12/26 取得の JSON を直接集計した。
- ⚠ 全記事でセッション100未満、アフィリエイトクリック0。記事・型の優劣は**データ不足**で結論しない。従来方針を維持する。
- ⚠ 検索語ファイルに出る表示は 869 回。ページ別の合計 1,222 回との差は検索語が非表示の分。
- 確定報酬との突き合わせは未実施(レポートを確認していない)。

## 1. 今の数字
| 指標 | 値 |
|---|---|
| 検索の表示 / クリック | 1,222回 / 2回(red-light-therapy-vs-massage-gun 1、shiatsu-back-massager 1) |
| 表示100回以上のページ | 4本(sunrise 162・65.3位、oura-vs-whoop 119・49.3位、red-light-vs-massage-gun 118・7.4位、white-noise-vs-sound 103・8.4位) |
| セッション | 40(direct 38、google 2)。最多は「/」12、oura-vs-whoop 7 |
| アフィリエイトクリック | **0** |
| Pinterest | 12/26 に確認した64ピンは表示0・外部クリック0・保存0 |

- ピンは全193件の各最新値を足しても表示5・外部クリック0(取得時期が混在する)。戦略.md には公式画面で90日の表示476とあり、APIの値とは期間も出どころも違う。
- direct 38 に自分のアクセスや自動アクセスが含まれるかは不明。
- 前回報告(11/17〜12/15: 表示1,126・クリック2)とは期間が大きく重なるため、増減の傾向は言わない。
- 推測: 表示のうち意味の薄い「X vs Y」の語(massage gun vs ring light など)が多い。該当2記事では検索語が見える表示 168回のうち約132回。この2記事の上位順位は需要の証拠にしない。

## 2. 表示はあるが既存記事が十分に答えていない検索語(新記事の種)
どれも表示が少ないかまとまりが弱く、需要の強さはデータ不足。

| 検索語 | 表示・順位 | 出ている記事(順位) | 状況と扱い |
|---|---|---|---|
| Hatch の代わり・Loftie 系(hatch restore alternative 14、similar to hatch restore 11、hatch vs loftie 10、hatch restore vs loftie 9 など) | 12語で計66、主に70〜91位 | sunrise-alarm-clocks(65位) | **記事は作成済みだが下書き**(loftie-vs-hatch-restore、published: false)。新記事は不要、公開の可否を決める |
| cooling pillowcases for night sweats ほか | pillowcase/sheets の語は計2、72位前後 | best-cooling-pillow(74位) | **同じく下書き**(cooling-sheets-pillowcases、published: false) |
| do i need orion intelligence if i already have an oura or whoop? | 39、6.1位 | oura-vs-whoop | src/posts に Orion の記述なし。製品の実在と内容を確認できなければ書かない。買う意図の強さは不明 |
| what massager would you recommend for a desk worker with tight shoulders? | 7、12.6位 | shiatsu-neck-shoulder | 記事の範囲内。新記事ではなく追記(5へ) |
| can i use a seat cushion massager safely while working at my desk? / heated seat massager の使い方 | 各1、35位・43位 | shiatsu-back-massager | 使い方・注意点の小節が候補。新記事にするには弱い |
| whoop vs oura for parents / oura vs whoop sleep accuracy | 各3、47位・73位 | oura-vs-whoop | 追記候補。重複するので新記事にしない |

- 「renter/drill」系(17語・57回)、「subscription なしのリング」系(34語・63回)、「philips」系(4語・56回)は既存記事の範囲。新記事にしない。
- intimacy pillow for menopause(23回、82.7位)は記事の意図と違うので種にしない。

## 3. 伸ばす候補(平均8〜30位・表示10回以上、最新データで再判定)
| 記事 | 表示 | 順位 | 周辺テーマ |
|---|---:|---:|---|
| white-noise-vs-sound(light sleepers) | 103 | 8.4 | アパートの騒音、いびき(1/1公開予定)、光の出ない機種。意味の薄い語が多い点に注意 |
| blackout-curtains-sleep-masks-day-sleepers | 20 | 18.2 | 夜勤・日中睡眠(white-noise-day-sleepers、sleep-mask-side-sleepers) |
| compression-boots-for-nurses | 17 | 11.6 | 立ち仕事の脚(heated-foot-massagers、massage-gun-vs-compression-boots) |
| shiatsu-neck-shoulder | 17 | 12.0 | デスクワークの首肩(microwavable-neck-wrap、shiatsu-back、heated-seat) |

- heated-foot-massagers(10.4位)は表示7で基準未満。
- 12/18 に候補だった shiatsu-back(31.4位)と couples-dual-zone(33.4位)は今回は範囲外。

## 4. 検索結果に未掲載の公開記事と内部リンク
| 記事 | 公開日 | 状態 | リンク元の案 |
|---|---|---|---|
| red-eye-flight-recovery-kit | 10/06 | クロール済み・未登録 | 既に3本から被リンクあり。追加より中身の見直し候補(表示が1回記録されている) |
| heated-mattress-pad-vs-electric-blanket | 12/14 | Google未認識 | foot-warmer-for-bed、couples-dual-zone、best-bedding-couples |
| heated-seat-massager-for-back | 12/16 | 検出・未登録 | shiatsu-back-massager、shiatsu-neck-shoulder |
| light-therapy-lamp-vs-sunrise | 12/18 | Google未認識 | sunrise-alarm-clocks(表示162で最多)。現在の被リンクは下書きの loftie 記事のみで、実質0 |
| microwavable-neck-wrap-vs-heating-pad | 12/20 | 検出・未登録 | shiatsu-neck-shoulder |
| non-wearable-sleep-tracker | 12/22 | 検出・未登録 | oura-vs-whoop、apple-watch-vs-oura、smart-ring-no-subscription |
| quiet-air-purifier-for-bedroom | 12/24 | Google未認識 | white-noise-machine-for-apartment-noise、quiet-space-heaters |
| quiet-massage-gun-for-apartments | 12/26 | 未確認(今日公開) | red-light-vs-massage-gun、white-noise-apartment-noise |

- heated-mattress、heated-seat、microwavable、non-wearable、quiet-air-purifier、quiet-massage-gun は、ほかの記事からの本文リンクが0本。
- リンク元に直近改善した記事が含まれる。順位の変化を見ている最中なので、追加は28日経過後にするか、影響を承知で1文だけにするかを決める。
- 予約公開待ち(対象外): red-light-vs-sauna-blanket 12/28、sleep-headphones 12/30、white-noise-snoring 1/1、whoop-vs-apple-watch 1/3。

## 5. 既存記事の改善候補
条件: 平均4〜20位で表示2回以上の検索語を持つ記事。

**最優先(買う気のある語で4〜10位): 該当なし。** 当てはまる語を持つ2本はどちらも除外対象。

| 優先 | 記事 | 表示(ページ) | 根拠 | 方向性 |
|---|---|---:|---|---|
| 1 | shiatsu-neck-shoulder | 17(12.0位) | desk worker + tight shoulders の推薦を聞く語 7回・12.6位。買う気あり | 冒頭か「Which One Should You Buy?」に、記事内の内容だけで短く答える。前回の改善は10/17 |
| 2 | oura-vs-whoop | 119(49.3位) | orion の語 39回・6.1位(ページ全体は範囲外) | Orion の確認ができた場合のみ。できなければ見送り |
| 3 | heated-foot-massagers-nurses | 7(10.4位) | **検索語は非表示のため推定** | タイトル・説明文と、compression-boots との相互リンク。前回の改善は10/17 |

除外:
- 28日以内に改善(11/28以降): red-light-vs-massage-gun(12/05。massage gun 系の語 5〜6位)、shiatsu-back(12/05。10.7位の語)、no-drill-blackout(12/13。14位の語)、blackout-day-sleepers(12/05)、compression-boots(12/05)、apple-watch-vs-oura(12/13)、couples-dual-zone / best-bedding-couples / weighted-blankets / quiet-space-heaters / sleep-earbuds / white-noise-without-light(12/05。一部はリンク追加が主)
- 12/18 の案が未反映: white-noise-vs-sound(best white noise machine for light sleepers 10.0位・5回)、portable-white-noise-athletes(best noise machine for athletes 2.9位・34回、best white noise machine for athletes 4.9位・26回)
- 表示5回未満でページ全体のみ該当(gift-guide-by-recipient 3、magnesium 3 など)は対象外

## 6. マーケターへの示唆
1. **新記事より先に下書き2本の扱いを決める。** Loftie/Hatch代替(関連語 計66回)と冷感ピローケースは作成済みで未公開(docs/cycles/pending に配信用ファイルあり)。
2. **12/18 の改善案2件が未反映。** 対象は買う気のある語で上位の記事なので、反映か見送りかを決めると、戦略の「週2本の補強」に直接つながる。
3. **今週の補強対象は実質1〜3本しかない。** 無理に2本を埋めず、条件を満たすのは shiatsu-neck(と推定枠の heated-foot)と扱う。
4. **新しめの記事の未掲載が目立つ(公開済み8本)。** 掲載済みで表示のある記事(sunrise、shiatsu-neck、oura-vs-whoop)からの内部リンクと、Search Console の登録リクエストを優先する。効果は保証できない。
5. **アフィリエイトクリック0の段階は流入不足。** 月1件の目標に対し検索経由のセッションは2。CTAや型の良し悪しは判断できない。Pinterest は決定どおり手を加えず、2027年1月の28日間で判定する。
