# アナリスト報告 2026-12-18

digest.md は 2026-12-18 に `scripts/build_digest.py` で再生成して読んだ。検索データの期間は 2026-11-17〜12-15。

## データの状態
- 投稿台帳 238件 / Xメトリクス 1,108レコード(61投稿、最終取得 12-18 03:14) / ピンメトリクス 5,356レコード(175投稿、最終取得 12-18 03:14)
- GA4 `affiliate_click`: 取得済み(2026-11-18〜12-18)。ただし**合計 0 クリック / 38 セッション**。記事別の最大セッションは 7(oura-ring-vs-whoop)。
- Search Console: 期間内の表示 1,126回 / クリック 2回。検索結果に載っている記事 33/39。
- ⚠ ピン→サイト遷移は全記事 0。ピンの配信は合計 5 インプレッション(ほぼ未配信)。
- ⚠ ピン・Xとも「記事」への紐付けが不完全(「記事不明」9投稿、`refresh_*` 系は公開日不明)。

## 比較の判定
- ピン・X投稿の型の比較: **データ不足**。thread_root は n=15/20、thread_reply は n=37 だが**リンククリック未取得(0件)のため結論保留**、ピンは配信 5 インプレッションで比較不能。従来方針を維持する。
- 記事の比較: **データ不足**。全記事でセッション 100 未満(最大 7)、リンククリックは全記事 0。検索表示も 100 回以上は 4 記事のみ(下記)で、そのクリックは 0。従来方針を維持する。
- 型・記事の優劣、好調/不調の判定は書かない(インプレッションでは結論しない)。

## 今週のサマリー
データ不足のため該当なし。

## ファネル診断
- サイト全体: 流入(セッション38)の時点で止まっており、アフィリエイトリンクのクリックまで到達する以前の段階。クリック率・成約率の議論はできない。現時点の詰まりは「表示回数」(検索の順位が低い記事が大半、ピンはほぼ未配信)。
- 申し送り先は **マーケター(キーワード・テーマ)と、インデックスと内部リンクの対応**。ピンの配信が 5 インプレッションにとどまる件は、投稿の型や画像の優劣以前に配信そのものが立ち上がっていない可能性がある。原因は記事単位では切り分けられないため、プロモーター側の確認事項として申し送る。

## 検索データを読むときの注意(重要)
- 検索語の約 2 割(約 160 / 808 表示。検索語別ファイル gsc_queries.json の合計)は、「massage gun vs ring light」「white noise machine vs chainsaw」「noise machine vs lantern」のような**実在しない比較の語**。記事タイトルの「X vs Y」形式に反応した無意味な表示とみられ、悩みや購入意図を表さない。**新記事の種にしない**。
- 上記により、「Red Light Therapy vs Massage Gun」(平均7.2位)と「Best Noise Machines for Light Sleepers」(7.1位)の表示 100 超・上位表示は**需要の証拠とは扱わない**(0クリック)。
- 検索語ごとの表示は 1〜数回が大半。以下の「種」は強い需要ではなく**弱い手がかり**。マーケターは優先度を付ける際、この点を割り引くこと。

## マーケター向け: 次の記事候補への示唆

### A. 新記事の種(既存記事が十分に答えていない、具体的な語)
| 優先 | 検索語(表示・順位) | 既存記事の状況 | 方向性 |
|---|---|---|---|
| 1 | hatch vs loftie(5)/loftie alarm clock vs hatch(4)/hatch restore vs loftie(3)/loftie vs hatch(3)。順位は85〜89位 | Loftie に触れる記事は white-noise-machine-without-light の1本のみ。比較としては未回答 | Loftie と Hatch の比較(画面・スマホなしの寝室、音と光の使い分け)。合計約15回。注意: sunrise-alarm-clocks-wake-up-light-comparison(57位)と light-therapy-lamp-vs-sunrise-alarm-clock(12-18公開予定)に近いので、差別化できなければ新記事ではなく既存記事への Loftie 追記を優先 |
| 2 | 「Hatch の代わり」系: hatch restore alternative(12)/similar to hatch restore(3)/alarm clocks similar to hatch(2)/hatch clock alternatives(2)/hatch restore alternatives(2)ほか計約24回、順位68〜80位 | 比較記事に Hatch Restore の記述はあるが、「代替を探す人」向けの切り口は無い | 1 と同じ記事にまとめられる。「Hatch Restore の代わりを探す人向け: 価格・アプリ・サブスクの有無で選ぶ」。冬の暗い朝は 3月ごろまで続くため旬は長い |
| 3 | cooling pillowcases for night sweats(4)/cooling mat for menopause(3)/chilipad for night sweats(2)/mattress cover for night sweats(1)/cooling pad for hot flashes(1@18位) | 枕・マットレスパッドは3本で扱い済み。**冷感ピローケース・シーツ**は sleep-mask と couples の2本で言及程度 | 「寝汗向けの冷感シーツ・ピローケース: 素材と洗い方で選ぶ」。既存の menopause 枕記事(70位)と cooling mattress pad 記事(55位)の間を埋める低価格の入口。更年期・寝汗は季節を問わない |
| 4 | can i use a seat cushion massager safely while working at my desk?(1@35)/how can i use a heated seat massager to relieve back tension effectively?(1@43)/lower back massager for office chair(1@22)/shiatsu for back pain(2) | back massage cushion 記事は「minutes」等の記述があるが、安全な使用時間の独立した答えは無い | 「デスクでマッサージクッションは何分まで使うか・向かない人」。医療アドバイスにならない書き方に注意(共通ルール)。heated-seat-massager-for-back(12-16公開)とテーマが近いため、そちらとの差別化が必要 |
| 5 | do i need orion intelligence if i already have an oura or whoop?(56回、6.8位) | 「Orion」を含む記事は0本 | **表示は最大だが製品が何か未確認**。マーケターは先に製品の実在と内容を調べ、確認できない場合は書かない(推測で書かない)。確認できれば Oura/Whoop 併用者向けの短い記事または既存記事の追記候補。需要か一時的な表示かは判断不可 |

### B. 新記事ではなく既存記事の追記・見直しが向く語(重複を避ける)
- Oura vs Whoop の言い換え約45種(whoop vs oura 11、oura vs whoop 15、oura ring vs whoop 12 ほか)は、すべて oura-ring-vs-whoop-sleep-tracking(47位)に集まっている。新記事にせず、既存記事のタイトル・見出し・冒頭の言い回しの見直しで対応。「whoop vs oura for parents(3)」「oura vs whoop sleep accuracy(4)」は小節の追加候補。
- 「smart ring without subscription」系約40種(63.8位)は smart-ring-no-subscription-oura-alternative が受け皿。重複するので新記事にしない。
- 「renter friendly blackout curtains/blinds/shades」系(blinds 2、shades 1、curtains 多数、38〜95位)は no-drill-blackout-for-renters の範囲。ブラインド・シェード節の追加で足りる。
- 「hatch restore vs philips(27)」「philips smartsleep vs hatch(25)」(67〜68位)は比較記事の範囲。新記事は不要で、見出しに型番を入れる等の見直し候補。

### C. 「伸ばす候補」(平均8〜30位・表示10回以上)と同じテーマの周辺
digest の候補 4 本。いずれも表示 14〜73 回で、順位は日々大きく動く範囲。**クリック・セッションは0に近く優劣は判断不可**。周辺の厚みを足す方向だけを示す。
1. compression-boots-for-nurses-full-leg-vs-calf(13.6位、表示14、クリック1)。周辺: 看護師・立ち仕事の脚のむくみ・疲れ。既存の heated-foot-massagers-nurses(20位、表示1)と massage-gun-vs-compression-boots(41位)が近い。新記事より先に、この3本の相互内部リンクを推奨。検索語の傍証: normatec vs theragun(2@29.5)、compression boots vs massage gun(1@35)。
2. blackout-curtains-sleep-masks-for-day-sleepers(17.4位、表示21、語の記録なし)。周辺: white-noise-machine-for-day-sleepers(11-25公開、45.6位)、sleep-mask-for-side-sleepers。夜勤・日中睡眠のテーマで内部リンクを張る。
3. shiatsu-back-massager-office-chair-desk-workers(25.0位、表示73、クリック1)。周辺: 上記 A の 4(安全な使用時間)、heated-seat-massager-for-back(12-16公開、未掲載)。
4. couples-different-sleep-temperatures-dual-zone-bed(29.6位、表示21)。周辺: best-bedding-couples-different-temperatures-hot-sleeper(44位。「best mattress pad for dual heating and cooling(5@14.6位)」はこちらの記事に出ている)、heated-mattress-pad-vs-electric-blanket(12-14公開、未掲載)。冬は「温かい側」の語も増える。両記事の相互リンクと、heated-mattress-pad 記事を加えた3本の連携が先。

### D. 検索結果に未掲載の記事(内部リンクで支える対象)
digest の6本。インデックス登録のリクエストと、既に掲載されている記事からの内部リンクを推奨。
- back-massager-for-first-responders-after-shift(11-02公開) ← compression-boots-for-nurses(13.6位)、shiatsu-back-massager から
- white-noise-machine-for-apartment-noise(11-19) / white-noise-machine-without-light(11-06) ← 掲載済みの portable-white-noise-machine-athletes-hotel(5.9位)、white-noise-machines-vs-sound-machines-light-sleepers(7.1位)から。この2本は検索の入口が既にあるため、リンク元として使いやすい
- quiet-space-heaters-bedroom-light-sleepers(10-13) ← foot-warmer-for-bed、heated-mattress-pad-vs-electric-blanket から(冬の寝室の暖房という同じ文脈)
- heated-mattress-pad-vs-electric-blanket(12-14)、heated-seat-massager-for-back(12-16)は公開直後でインデックス未確認。2〜3週間後に再確認し、それまで評価しない。

### E. テーマ重複と季節性の指針
- 既存49本(公開済み+12-18〜2027-01-03の予約11本を含む)は、睡眠環境・睡眠計測・回復機器・ギフト・暖房/冷却を一通り扱っている。新テーマより**「悩み×具体的な条件」の切り口**(例: 素材、住環境、勤務形態、同居人)でずらすことを推奨。
- 予約済みテーマ(light-therapy-lamp-vs-sunrise-alarm-clock、non-wearable-sleep-tracker、microwavable-neck-wrap-vs-electric-heating-pad、quiet-air-purifier-for-bedroom、quiet-massage-gun-for-apartments、red-light-therapy-vs-sauna-blanket、sleep-headphones-for-side-sleepers、white-noise-machine-for-snoring-partner、whoop-vs-apple-watch-sleep-tracking)と重ならないこと。特に A の 1・2 は light-therapy-lamp-vs-sunrise-alarm-clock と近い。
- 季節性: 冬の暗い朝(sunrise alarm 系)は3月ごろまで続くため旬が長い。寝汗・更年期、デスクの背中の凝りは季節を問わない。年末年始の特別な習慣づくり(新年の目標、年末ギフト)は数週間で旬が終わるため避ける。ギフト系は既存の2本が既に届いていないため新規は不要。
- **効果が測れない点**: 記事を足しても、サイトのセッションが38、リンククリックが0の段階では成果を評価できない。「新記事を足すより、表示されている記事の入口(順位・内部リンク・インデックス)を整える」を先にする案を推奨する(採用可否はディレクター・人間の判断)。

## アーキテクト向け: 構成改善の示唆
- データ不足のため、記事の構成(比較表・CTAの位置)に関する示唆は書かない。
- ただし観測事実として、「X vs Y」形式のタイトルが無意味な比較語(massage gun vs ring light 等)で約2割の表示を占めている。構成の優劣ではなく、見出しの語の選び方の確認事項として申し送る(判断はアーキテクト)。

## 要対応(人間・ディレクター向け)
1. ピンの配信が 5 インプレッションにとどまる件の確認(プロモーター・ピン取得の状態)。
2. GA4 のセッションが 38 しかないため、記事比較ができる状態(各記事 100 セッション)は当面来ない。この前提で次のサイクルも「データ不足」が正しい出力。
3. A の 5(Orion Intelligence)は製品の実在確認が先。
