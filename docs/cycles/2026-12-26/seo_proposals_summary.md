# 検索向け改善案 2026-12-26(QuietRecover US)

改善案2本と事実の訂正1件。保存先は `docs/seo/proposals/2026-12-26.json`。記事は書き換えていない(apply 未実行)。
データは Search Console 11/25〜12/23。どれも表示が少なく、効果は断定できない。

## 1. shiatsu-neck-shoulder-massager-desk-tension(2026-12-26-1)
根拠: 「what massager would you recommend for a desk worker with tight shoulders?」が12.6位・表示7。ページ全体は12.0位・表示17。前回の改善は10/17。

| 箇所 | 変更前 | 変更後 |
|---|---|---|
| タイトル | Best Neck Massagers for Desk Workers: Shiatsu Buyer's Guide | Best Neck and Shoulder Massagers for Desk Workers: Shiatsu Guide |
| 説明文 | Tight neck from a desk job? ... | Tight shoulders from a desk job? ...(neck and shoulder massagers) |
| 本文 | 「Which One Should You Buy?」は箇条書きのみ | 冒頭に短い答えを追加(手を使わないタイプ、RENPHO か Naipo の選び分け、医師に相談する項目の確認) |
| リンク | なし | 電子レンジ式ネックラップと電気ヒーティングパッドの比較記事(公開済み)へ1文 |

## 2. heated-foot-massagers-nurses-standing-workers(2026-12-26-2)
根拠: ページ全体が10.4位・表示7。検索語は非表示のため推定(heated foot massagers for nurses)。前回の改善は10/17。

| 箇所 | 変更前 | 変更後 |
|---|---|---|
| タイトル・説明文 | 主要語を含み内容も合う | 変えない |
| 本文 | FAQ なし | FAQ を1項目追加(3機種の形の違いと選び方) |
| リンク | 看護師向けコンプレッションブーツ記事へのリンクなし | FAQ 内に1文追加 |

## 3. 事実の訂正: white-noise-machine-without-light(2026-12-26-3)
根拠: `docs/cycles/2026-12-18/04_factcheck_2.md` の #10・#12。

| 内容 | 変更前 | 変更後 |
|---|---|---|
| Blackout Mode | 画面が消える。ナイトライトも消えるかは不明 | 画面とナイトライトの両方が消える |
| Red Mode | 設定方法の記載なし | アプリで設定 |
| バッテリー時間 | 公式ページ同士で食い違う | 時間は書かず、公式サポートページで確認を案内 |
| 充電・状態ランプ | 不明 | 不明のまま |

表、本文の3段落、向かない人、消し方の説明の計6か所。

## 選ばなかった候補
| 記事 | 理由 |
|---|---|
| oura-ring-vs-whoop | 「orion intelligence」の語は6.1位・表示39だが、記事に Orion の記述がなく、内容を確認できないので足さない。ページ全体は49.3位 |
| white-noise-vs-sound / portable-white-noise-athletes | 12/18 の案が未反映 |
| red-light-vs-massage-gun、shiatsu-back、no-drill-blackout、blackout-day-sleepers、compression-boots | 28日以内に改善済み |
| gift-guide-by-recipient、magnesium、humidifiers など | 表示5回未満で、根拠になる検索語もない |

## 確認してほしいこと
- 承認する案の番号を選んで反映する(`python3 scripts/seo_improvements.py apply ID`)。
- 12/18 の案2件が未反映のまま。反映するか見送るかの判断が必要。
- 訂正(-3)の元の公式確認は 12/18 時点のもの。今回は公式ページを取り直していない。
- 訂正を反映すると、この記事は28日間、次の改善の対象外になる。
