# 01 アナリスト(2026-12-05)

## データの状態
- digest.md は 2026-11-28 生成のまま(再生成はしていない。ファイルを変更しない指示のため)。X 868件・61投稿 / ピン 4305件・159投稿(11/28取得)/ 投稿台帳217件。
- 検索クエリ・ページ別(gsc_queries / gsc_pages): 2026-11-04〜12-02。クエリ表の合計は表示599・クリック0(匿名化されるクエリがあり、ページ別では2クリック)。
- GA4(2026-11-05〜12-05): セッション合計202、affiliate_click 合計0。うちトップへの直接訪問30。最大の記事でも oura-vs-whoop の6セッション。
- URL検査(gsc_index.json、12/05取得): 登録済み記事は37本中30本。⚠ digest の記事表は「0」と「未取得」が混在。
- ⚠ digest の「検索結果に未掲載8本」は11/25時点。今回の URL 検査では未登録は7本(下記)。

## 比較の判定
- ピン・X投稿の型の比較: thread_reply 37/20 だがリンククリック(GA4)0のため保留 / thread_root データ不足(n=15/20)/ Pinterest はピン159・外部クリック0で比較不可。従来方針を維持。
- 記事の比較: データ不足(セッション最大 6/100、affiliate_click 全記事0)。従来方針を維持。
- 検索: 表示100以上の記事は white-noise-vs-sound(110)、oura-vs-whoop(103)のみ。前者は無関係な「○○ vs white noise machine」語が大半。優劣は結論しない。

## 今週のサマリー
データ不足のため該当なし。

## ファネル診断
- サイト全体: 表示は出ているが、検索クリックはページ別で2(couples-dual-zone 1、compression-boots-nurses 1)、サイト訪問→アフィリエイトクリックは0/202。どの段階で詰まっているかはサンプル不足で特定不可。
- 登録の停止: 7本が Google に未登録 → 人間が Search Console の URL 検査から登録リクエスト。
  - 「検出済み・未登録」: sleep-mask-for-side-sleepers、white-noise-machine-for-apartment-noise、white-noise-machine-without-light、what-to-buy-on-sale-recovery-sleep、heated-foot-massagers-nurses-standing-workers
  - 「Googleが未認識」: back-massager-for-first-responders-after-shift、quiet-space-heaters-bedroom-light-sleepers
- 11/28 以降に追加された記事(heated-mattress-pad-vs-electric-blanket ほか)は URL 検査の対象にまだ入っていない。

## 前週からの変化(期間が重なるため傾向とは呼ばない)
- 検索表示 620→599(期間が11/04〜12/02にずれたため単純比較不可)、検索クリック 2→2、GA4 セッション 41→202(期間が10/29〜11/28から11/05〜12/05に変わり、同じ土俵でない)、affiliate_click 0→0。
- 未対応のまま続いている点: couples 2記事の検索語の取り合い(best-bedding-couples と couples-dual-zone、6週目)、冷感枕 → cooling-mattress-pad の内部リンク。

## マーケター向け(すべて表示100未満=データ不足。「従来方針を維持」した上での候補)

### (a) 既存記事が十分に答えていない検索語(新記事の種)
| 検索語 | 表示 | 順位 | 現在の記事 | 備考 |
|---|---:|---:|---|---|
| do i need orion intelligence if i already have an oura or whoop? | 47 | 7.0 | oura-ring-vs-whoop-sleep-tracking | 「Orion」が何を指すか未確認(記事内に言及なし)。製品の正体を確認できなければ記事化しない |
| hatch restore vs philips / philips smartsleep vs hatch / hatch restore alternative(計3語) | 35 | 66〜71 | sunrise-alarm-clocks-wake-up-light-comparison | 3機種比較記事が圏外。Hatch 対 Philips の2者比較か「Hatch の代わり」切り口なら別記事の余地。下書き light-therapy-lamp-vs-sunrise-alarm-clock と重なるため要確認 |
| oura vs whoop 系の語(whoop vs oura、oura ring vs whoop ほか約8語) | 約45 | 65〜82 | oura-ring-vs-whoop-sleep-tracking | 既存記事が答えているが順位が低い。新記事ではなく補強(下記(b)) |
| oura ring without subscription 系(約12語) | 約27 | 43〜95 | smart-ring-no-subscription-oura-alternative | 既存記事が該当。圏外のため新記事ではなく補強 |
| how do closed-loop sleep audio devices compare to standard white noise machines? | 2 | 4.0 | white-noise-machines-vs-sound-machines-light-sleepers | closed-loop は記事に無い。表示2のため参考止まり |
| best white noise machine for runners / cyclists / fitness enthusiasts | 計約8 | 1〜6 | portable-white-noise-machine-athletes-hotel | athletes 記事が先に答えている。新記事不要 |
| renter friendly blackout curtains / blinds 系 | 約10 | 21〜95 | no-drill-blackout-for-renters | 既存が該当。blinds(カーテン以外)は記事に薄い可能性 |
| back massagers for corporate headquarters / employee wellness / train stations | 約7 | 13〜39 | shiatsu-back-massager-office-chair-desk-workers | 法人・公共施設向けの意図で個人向けと合わない。除外 |
| 除外 | - | - | - | 「○○ vs white noise machine」「○○ vs massage gun」型(約130語・約190回)は無関係な語の偶然の一致。意味のある需要として扱わない |

### (b) 「伸ばす候補」(平均8〜30位)と同じテーマの周辺
digest 11/28 版の候補(white-noise-vs-sound / best-bedding-couples / shiatsu-back)は、今回のデータでは以下のとおり。
- shiatsu-back-massager-office-chair-desk-workers(21.9位・70回): "what back massage cushion works well on an office chair?" 9.9位・16回、"seated back massager" 18.2位・4回、"shiatsu back massager for chair" 25.5位・2回。周辺テーマ: 事務椅子用クッション型マッサージャー。下書き heated-seat-massager-for-back と重なる(新記事にせず、そちらの記事内容と内部リンクで受ける)。
- best-bedding-couples-different-temperatures-hot-sleeper(37.8位・24回、10/18公開): "best mattress pad for dual heating and cooling" 14.6位・5回、"best cooling topper for couples" 10.5位・2回、"best heating pad for couples" 5位・2回。couples-dual-zone(25.7位・15回)と語が重なる。周辺テーマ: 両側別温度のマットレスパッド。どちらの記事で狙うかを先に決めること(6週連続の持ち越し)。
- 平均8〜30位で表示10回以上の他の記事: blackout-curtains-sleep-masks(15.4位・17回)、compression-boots-nurses(16.1位・7回、検索クリック1)、couples-dual-zone(25.7位・15回、検索クリック1)。いずれも周辺語は表示数が少なく、新テーマの根拠にならない。
- 1ページ目(平均10位以内): white-noise-vs-sound(9.4位)、athletes(6.1位)、red-light-therapy-vs-massage-gun(5.2位)。クリック0。athletes・massage-gun 記事は1ページ目にいるのに検索クリック0で、タイトル・説明文の見直し候補(クリック率の問題。サンプルは表示95・73で100未満=データ不足のため結論は保留)。
- 同テーマの周辺候補: oura-vs-whoop(42.2位・103回)は表示が最も多い順位圏外の記事。Oura・Whoop 系の周辺(Oura 代替・サブスクなし)に smart-ring 記事があるため、内部リンクで束ねる余地。

### (c) 検索結果に未掲載の記事(内部リンクで支える対象)
- Google 未登録7本: first-responders、space-heaters、sleep-mask-for-side-sleepers、apartment-noise、without-light、what-to-buy-on-sale、heated-foot-massagers-nurses。登録済み記事からの内部リンクを追加(例: first-responders ← shiatsu-back、sleep-mask ← blackout-curtains-sleep-masks、apartment-noise・without-light ← white-noise-vs-sound、heated-foot-massagers ← compression-boots-nurses)。
- 登録済みだが検索表示ゼロ(または0に近い): cold-plunge-vs-red-light-therapy、magnesium-glycinate、red-light-therapy-devices-for-home(表示3)、2026-recovery-sleep-gift-guide、best-quiet-bedroom-humidifiers、cold-plunge-vs-sauna-blanket、shiatsu-neck-shoulder(76位・1回)。

### 既存スラッグ(重複回避用、42本)
2026-recovery-sleep-gift-guide-by-recipient / apple-watch-vs-oura-ring-sleep-tracking / back-massager-for-first-responders-after-shift / best-bedding-couples-different-temperatures-hot-sleeper / best-cooling-pillow-for-menopause-night-sweats / best-quiet-bedroom-humidifiers-for-fall / best-recovery-and-sleep-gifts-2026 / blackout-curtains-sleep-masks-for-day-sleepers / cold-plunge-vs-red-light-therapy / cold-plunge-vs-sauna-blanket / compression-boots-for-nurses-full-leg-vs-calf / cooling-mattress-pad-for-hot-flashes / couples-different-sleep-temperatures-dual-zone-bed / foot-warmer-for-bed / heated-foot-massagers-nurses-standing-workers / heated-mattress-pad-vs-electric-blanket / heated-seat-massager-for-back / light-therapy-lamp-vs-sunrise-alarm-clock / magnesium-glycinate-sleep-shift-workers / massage-gun-vs-compression-boots-recovery / microwavable-neck-wrap-vs-electric-heating-pad / no-drill-blackout-for-renters / non-wearable-sleep-tracker / oura-ring-vs-whoop-sleep-tracking / portable-white-noise-machine-athletes-hotel / quiet-air-purifier-for-bedroom / quiet-massage-gun-for-apartments / quiet-space-heaters-bedroom-light-sleepers / red-eye-flight-recovery-kit-carry-on / red-light-therapy-devices-for-home / red-light-therapy-vs-massage-gun / sauna-blanket-vs-home-sauna / shiatsu-back-massager-office-chair-desk-workers / shiatsu-neck-shoulder-massager-desk-tension / sleep-earbuds-vs-earplugs-snoring-partner / sleep-mask-for-side-sleepers / smart-ring-no-subscription-oura-alternative / sunrise-alarm-clocks-wake-up-light-comparison / weighted-blankets-sleep-anxiety / what-to-buy-on-sale-recovery-sleep / white-noise-machine-for-apartment-noise / white-noise-machine-for-day-sleepers / white-noise-machine-without-light / white-noise-machines-vs-sound-machines-light-sleepers
- 公開日が未来でない下書き(publishAt なし・日付 11/14〜11/28)7本: heated-seat-massager-for-back、non-wearable-sleep-tracker、quiet-air-purifier-for-bedroom、quiet-massage-gun-for-apartments、heated-mattress-pad-vs-electric-blanket、light-therapy-lamp-vs-sunrise-alarm-clock、microwavable-neck-wrap-vs-electric-heating-pad(docs/cycles/pending にマニフェストあり=承認待ち)。公開・下書きの区別はフロントマターに draft 項目が無く、pending の有無で判断した。

## アーキテクト向け
- データ不足のため該当なし。ただし観測事実として、1ページ目に載っているのに検索クリック0の記事(athletes・massage-gun・white-noise-vs-sound)がある。タイトル・説明文の見直しを検討できるが、表示100未満のため断定はしない。

## 人間への要対応
1. Search Console の URL 検査から未登録7本のインデックス登録をリクエスト。
2. couples 2記事のどちらで「dual heating and cooling」を狙うかの決定(6週連続の持ち越し)。
3. oura-vs-whoop の「orion intelligence」が何の製品・機能かの確認(未確認のまま記事化しない)。
