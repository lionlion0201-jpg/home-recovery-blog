# 01 アナリスト(2026-12-12)

## データの状態
- digest.md: 今回 `scripts/build_digest.py` で再生成に成功(2026-12-12 生成。前回は11/28版のまま)。
- 検索(gsc_queries / gsc_pages): 2026-11-10〜12-08。ページ別は表示1,007・クリック2。クエリ別の合計は表示708・クリック0(匿名化される語があり、ページ別と一致しない)。
- GA4(ga4_clicks.json): 2026-11-11〜12-11。セッション合計41、affiliate_click 合計0。最大の記事でも oura-vs-whoop の6セッション(流入は direct)。前回(202セッション)と期間・集計が違い、同じ土俵では比べられない。
- URL検査(gsc_index.json): 12/11取得。記事36本中32本が登録済み。
- X: 1024件・61投稿(12/11取得)。ピン: 4648件・159投稿(最終取得 12/02。⚠ 10日前で止まっている)。投稿台帳227件。
- ⚠ digest の記事別ファネル表は「0」と「未取得」が混在(例: リンククリックが 0 の記事と未取得の記事が並ぶ)。「0」は GA4 に行が無いだけで、計測済みの 0 と同じ意味とは限らない。
- ⚠ 下書き9本(published: false)は digest の対象外。URL検査にも入っていない。

## 比較の判定
- ピン・X投稿の型の比較: thread_reply 37/20 だがリンククリック(GA4)0 のため保留 / thread_root データ不足(n=15/20)/ 型不明9件は比較対象外 / Pinterest はピン159・サイト遷移0で比較不可。従来方針を維持。
- 記事の比較: データ不足(セッション最大 6/100、affiliate_click 全記事0)。従来方針を維持。
- 検索: 表示100以上の記事は oura-vs-whoop(132)、sunrise-alarm(112)、red-light-vs-massage-gun(102)のみ。うち後2つは無関係な語が中心で、優劣は結論しない。

## 今週のサマリー
データ不足のため該当なし。

## ファネル診断
- サイト全体: 検索表示1,007 → 検索クリック2 → GA4 セッション41 → affiliate_click 0。サンプルが小さく、どの段階で詰まっているかは特定不可。
- 前回との差(期間が重なる・ずれるため傾向とは呼ばない): 検索表示 599→1,007(期間 11/04〜12/02 → 11/10〜12/08)、検索クリック 2→2、affiliate_click 0→0。
- 登録状況の改善: 前回未登録7本のうち3本(sleep-mask-for-side-sleepers、what-to-buy-on-sale、heated-foot-massagers-nurses)が登録済みに(12/06〜07クロール)。未登録は4本のまま(下記(c))。
- 1ページ目なのに検索クリック0: portable-white-noise-athletes(平均5.9位・表示92)、red-light-therapy-vs-massage-gun(6.5位・表示102)、white-noise-machines-vs-sound-machines(6.8位・表示98)。クリック率の問題の可能性があるが、athletes は意味のある語(best white noise machine for athletes 39回・5.5位、best noise machine for athletes 31回・4位)で表示がたまっている一方、他2本は「○○ vs ring light」など無関係な語が中心。tiltle/説明文の見直し候補は athletes のみ。表示100未満ゆえ断定はしない。

## マーケター向け(すべてデータ不足=従来方針を維持した上での候補)
注記: 下書き(published: false)9本の既存テーマを種にしない。heated-mattress-pad-vs-electric-blanket / heated-seat-massager-for-back / light-therapy-lamp-vs-sunrise-alarm-clock / microwavable-neck-wrap-vs-electric-heating-pad / non-wearable-sleep-tracker / quiet-air-purifier-for-bedroom / quiet-massage-gun-for-apartments / red-light-therapy-vs-sauna-blanket / white-noise-machine-for-snoring-partner。

### (a) 既存記事が十分に答えていない検索語(新記事の種)
| 検索語 | 表示 | 順位 | 現在の記事 | 備考 |
|---|---:|---:|---|---|
| do i need orion intelligence if i already have an oura or whoop? | 61 | 7.0 | oura-ring-vs-whoop-sleep-tracking | 最大の検索語(前回47→61)。記事に「Orion」の言及なし。製品・機能の正体が確認できなければ記事化しない。人間の確認待ち(前回から継続) |
| hatch restore vs philips / philips smartsleep vs hatch / hatch restore alternative / hatch vs loftie ほか約8語 | 約62 | 67〜89 | sunrise-alarm-clocks-wake-up-light-comparison | 3機種比較記事が圏外。「Hatch の代わり・2者比較」切り口は別記事の余地あり。ただし下書き light-therapy-lamp-vs-sunrise-alarm-clock と同じ分野なので、それと重ならない切り口(機種名対決)に限る。サンプル小 |
| oura vs whoop 系(約10語) | 約45 | 68〜78 | oura-ring-vs-whoop-sleep-tracking | 既存記事が該当。新記事ではなく補強の対象 |
| oura ring without subscription 系 | 約27 | 46〜82 | smart-ring-no-subscription-oura-alternative | 既存記事が該当。補強の対象 |
| oura ring 4 vs apple watch / apple watch 11 vs oura ring 4 | 約12 | 25〜70 | apple-watch-vs-oura-ring-sleep-tracking | 新モデル名(Oura Ring 4、Apple Watch 11)を含む語。記事の機種名の更新で受けられるか要確認 |
| renter friendly blackout blinds / blackout blinds for renters | 約3 | 50〜95 | no-drill-blackout-for-renters | カーテン以外(ブラインド)は記事に薄い可能性。表示が少なく参考止まり |
| cooling mattress pad for night sweats / chilipad for night sweats | 約10 | 49〜65 | cooling-mattress-pad-for-hot-flashes | 既存記事が該当(Chilipad の個別言及があるか確認)。新記事不要 |
| sauna blanket vs (home) sauna / infrared sauna | 14 | 83〜89 | sauna-blanket-vs-home-sauna | 既存記事が該当。圏外 |
| 除外 | - | - | - | 「○○ vs white noise machine」「○○ vs massage gun」型(ring light、lantern、slow cooker など約200回)は語の偶然の一致で需要ではない。「back massagers for corporate/train station」型も個人向けと合わない |

### (b) 「伸ばす候補」(平均8〜30位・表示10回以上)と同じテーマの周辺
digest の候補は4本。
- compression-boots-for-nurses-full-leg-vs-calf(14.6位・表示11・検索クリック1): 周辺語は表示が少なく、新テーマの根拠なし。
- blackout-curtains-sleep-masks-for-day-sleepers(18.5位・表示19): 周辺語が出ておらず、新テーマの根拠なし。
- shiatsu-back-massager-office-chair-desk-workers(18.8位・表示65・検索クリック1): "what back massage cushion works well on an office chair?" 9.9位・18回、"seated back massager" 18.2位・4回、"lower back massager for office chair" 22位。周辺テーマ「事務椅子用クッション型マッサージャー」。下書き heated-seat-massager-for-back と重なるため、新記事ではなくそちらの内容と内部リンクで受ける。
- couples-different-sleep-temperatures-dual-zone-bed(25.6位・表示18)と best-bedding-couples-different-temperatures-hot-sleeper(39.6位・表示31): 「dual heating and cooling mattress pad」系(14.6位・5回、"best heating pad for couples" 5位・2回)。2記事で語を取り合う状態が7週目。どちらで狙うかの決定が未了。下書き heated-mattress-pad-vs-electric-blanket とも近いので、その記事の方向性とあわせて決めること。
- 参考(平均30位より下): apple-watch-vs-oura-ring(25.3位の語あり、全体47.8位)、oura-vs-whoop(全体41.7位・表示132で最多)、cooling-pillow-menopause(69位)。Oura・Whoop・Apple Watch の3記事は同じ読者層なので、相互の内部リンクで束ねる余地。

### (c) 検索結果に未掲載(未登録)の記事
- 未登録4本(Discovered - currently not indexed): back-massager-for-first-responders-after-shift、quiet-space-heaters-bedroom-light-sleepers、white-noise-machine-for-apartment-noise、white-noise-machine-without-light。Search Console の URL 検査から登録リクエストが必要(人間作業)。あわせて登録済み記事からの内部リンクを足す(例: first-responders ← shiatsu-back、apartment-noise・without-light ← white-noise-machines-vs-sound-machines、space-heaters ← cooling-mattress-pad か foot-warmer-for-bed)。
- 登録済みだが検索表示が0〜3回: cold-plunge-vs-red-light-therapy、red-eye-flight-recovery-kit、shiatsu-neck-shoulder(digest で表示0)、2026-recovery-sleep-gift-guide(3)、best-quiet-bedroom-humidifiers(2)、cold-plunge-vs-sauna-blanket(1)、heated-foot-massagers-nurses(1)、what-to-buy-on-sale(0)。公開から日が浅いか、需要が小さい可能性。サンプル不足で結論しない。
- magnesium-glycinate は digest で「掲載 -」(URL検査の対象外・表示3回・平均9.3位)。登録状態を要確認。
- 下書き9本は未公開のため対象外(公開後に URL 検査へ入れる)。

### 既存スラッグ(重複回避、公開中36本+下書き9本のうち下書き以外は src/posts の published 項目なしの記事)
公開中の36本は src/posts/*.md のうち上記下書き9本を除いたもの。

## アーキテクト向け
- データ不足のため該当なし。観測事実として、athletes 記事(平均5.9位)は意味のある語で1ページ目にいるが検索クリック0。タイトル・説明文の見直しを検討できる(断定はしない)。

## 人間への要対応
1. Search Console の URL 検査から未登録4本のインデックス登録をリクエスト。
2. couples 2記事のどちらで「dual heating and cooling」を狙うかの決定(7週目の持ち越し)。
3. oura-vs-whoop の「orion intelligence」が何の製品・機能かの確認(未確認のまま記事化しない)。
4. ピン取得が12/02で止まっている(X は12/11)。取得ワークフローの確認。
