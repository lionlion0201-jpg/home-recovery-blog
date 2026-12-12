# SEO 改善案 2026-12-12

提案ファイル: `docs/seo/proposals/2026-12-12.json`(記事ファイルは未変更。反映は承認後)

## 1. 効果確認(反映から28日以上たった改善)

表示100回未満の記事は順位が日々大きく動くため、効果は断定しない。表示が100回以上あるものだけ参考にできる。

| 改善 | 反映日 | 狙う検索語 | 順位 反映時→現在 | 表示 反映時→現在 | クリック |
|---|---|---|---|---|---|
| white-noise-machines-vs-sound-machines-light-sleepers | 10/16 | noise machine for light sleepers | 15.8→6.8 | 51→98 | 0→0 |
| best-cooling-pillow-for-menopause-night-sweats | 10/16 | cooling pads for hot flashes | 22.9→69.2 | 32→65 | 0→0 |
| oura-ring-vs-whoop-sleep-tracking | 10/17 | whoop versus oura ring | 24→41.7 | 9→132 | 0→0 |
| portable-white-noise-machine-athletes-hotel | 10/17 | portable white noise machine for hotel | 圏外→5.9 | 0→92 | 0→0 |
| red-light-therapy-vs-massage-gun | 10/17 | - | 3.8→6.5 | 11→102 | 0→0 |
| sunrise-alarm-clocks-wake-up-light-comparison | 10/17 | lumie vs hatch | 38.8→54.7 | 5→112 | 0→0 |
| shiatsu-back-massager-office-chair-desk-workers | 10/17 | shiatsu back massager for office chair | 圏外→18.8 | 0→65 | 0→1 |
| apple-watch-vs-oura-ring-sleep-tracking | 10/17 | oura ring vs apple watch | 57.8→47.8 | 5→44 | 0→0 |
| best-bedding-couples-different-temperatures-hot-sleeper | 10/17 | best bedding for couples with different temperatures | 圏外→39.6 | 0→31 | 0→0 |
| no-drill-blackout-for-renters | 10/25 | blackout curtains for renters no drill | 圏外→48.8 | 0→38 | 0→0 |
| cooling-mattress-pad-for-hot-flashes | 10/25 | cooling mattress pad for hot flashes | 圏外→55.1 | 0→35 | 0→0 |
| 他の10/17分(表示50回未満) | 10/17 | - | 省略(上のコマンド出力参照) | 少数 | 0 |

読み取れること:
- 表示が100回を超えた記事は、順位は 5〜7位(white-noise 系・red-light vs massage-gun)か 40位台以下(oura vs whoop、sunrise alarm)に分かれる。表示は増えたが、クリックはサイト全体で2回のみ。
- 順位が良い記事でもクリック0。上位に出ている語が記事の本題と少しずれている(例: 'ring light' と混ざった語)可能性がある。
- 改善と順位の関係は、表示100回未満が大半のため結論しない。

## 2. 今週の改善案

今週は条件に合う記事が少なかった。平均4〜20位で表示5回以上のページ(red-light-therapy-vs-massage-gun、shiatsu-back-massager、blackout-curtains-sleep-masks、compression-boots-for-nurses、portable-white-noise-machine、white-noise-machines-vs-sound-machines)は、すべて11/19または12/05に改善済みで、28日以内のため対象外。そこで、検索語レベルで4〜20位・表示2回の語を持つ未改善の2本を選んだ。2本とも表示2回と少ないため、効果は断定できない。

### 2026-12-12-1 apple-watch-vs-oura-ring-sleep-tracking
- 狙う語: why choose an apple watch over oura ring
- 根拠: この語で平均10.0位・表示2(11/10〜12/08)。ページ全体は47.8位・表示44。前回改善は11/01で28日以上経過。
- 変更前→後:
  - description: 「Oura Ring vs Apple Watch for sleep tracking … price …」→「Why choose an Apple Watch over an Oura Ring for sleep? … membership cost …」。タイトルは変えない。
  - 本文: 「Quick Reference」の前に「Why Choose an Apple Watch Over an Oura Ring?」の短い節を追加。内容は記事内の表(購読不要・画面あり・充電頻度・横向き睡眠の快適さ)だけ。公開済みの smart-ring-no-subscription-oura-alternative へのリンクを1つ。

### 2026-12-12-2 no-drill-blackout-for-renters
- 狙う語: blackout curtains for bedroom no drilling
- 根拠: この語で平均17.0位・表示2。ページ全体は48.8位・表示38。前回改善は10/25で28日以上経過。
- 変更前→後:
  - description: 「Need blackout curtains for renters with no drill? …」→「Blackout curtains for a bedroom with no drilling? …」(bedroom と no drilling を入れる)。タイトルは変えない。
  - 本文: FAQ の先頭に「Can I hang blackout curtains in a bedroom without drilling?」を追加。つっぱり棒を枠内に付けると端から光が入りやすい点と、賃貸契約の確認という記事内の記述だけで答える。公開済みの blackout-curtains-sleep-masks-for-day-sleepers へのリンクを1つ。

## 3. 確認

- `python3 scripts/seo_improvements.py list` で2件とも変更前→変更後が表示され、old が1回だけ出現することを確認済み。
- 金額・$表記、効能の断定、「使った」風の一人称、個人の「I」は入れていない(ブランドの「we/our」のみ)。
- 今週の新記事は未決定のため、リンク先は公開済みの既存記事のみ(whenPublished は不要)。
