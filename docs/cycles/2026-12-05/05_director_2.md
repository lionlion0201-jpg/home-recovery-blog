# 05 ディレクター判定 2件目(2026-12-05)

対象: `src/posts/white-noise-machine-for-snoring-partner.md`
参照: `docs/agents/director.md`(チェックリスト)、`rule of foreign affiliate.md`(共通ルール、Read 済み)、`04_factcheck_2.md`、`03_architect_2.md`

## 照合した共通ルールの見出し
- チーム全員が守ること
- サイトの声(文体・一人称・価値観)
- 絶対NG表現
- 訴求の優先順位
- セール記事・価格の書き方(2026-09-29決定)(守ること 1〜6 / 自動チェック)
- 読者への姿勢
- 各エージェントの境界
- 運用改善ルール

## 判定: 承認

最終的な公開承認は人間が行う。Amazon 確認(04_factcheck_2.md の「Amazon 確認リスト(人間用)」)は人間待ちのまま。

## チェック結果

| 項目 | 結果 | 根拠 |
|---|---|---|
| 下書き3行 | OK | L8-10 `published: false` / `permalink: false` / `eleventyExcludeFromCollections: true` |
| フロントマター形式 | OK | layout, title, description, date, tags すべてあり |
| ジャンル | OK | 睡眠ウェルネス機器(サウンドマシン) |
| 手書き価格・値引き率・クーポン・送料無料 | なし | `$数字` 0件。価格は表 L91 の budget / mid-range の相対表現のみ |
| セール名 | なし | Black Friday / Prime 等 0件 |
| Amazon 商品画像 | なし | |
| Amazon リンク | OK | 6本すべて `tag=quietrecover-20` かつ `rel="nofollow sponsored"`。プレースホルダー(YOURTAG 等)なし |
| FTC 開示 | OK | L13 冒頭 Disclosure |
| 医療免責 | OK | L13、L166、L200 の3か所 |
| 一人称 | OK | we で統一。L13・L19 で「使っていない・実機テストではない」と明記。tested / we tried 等の虚偽表現なし |
| 健康効果の断定 | なし | L17「covers up snoring. It doesn't stop it」、L154「won't treat snoring」。FAQ も「can help some people」 |
| 睡眠時無呼吸の扱い | OK | L152「can sometimes be a sign」、L156「isn't a diagnosis」。受診をすすめる形で断定なし(ファクトチェック #19・#20 確認済み) |
| 誇大表現 | なし | always は L93「always plugged in」(製品の使い方の説明)のみで誇大断定ではない。guaranteed / cures / everyone should なし |
| 向いていない人 | OK | L158-164 の H2 と、各商品の「May not suit you if」、表の May not suit 行 |
| 比較表 | OK | L84-93 |
| ファクトチェックの誤り・未確認の残り | なし | 誤り3件(#1 Micro2、#8 Classic D1、#11 常夜灯)は本文で修正済み。未確認の #14 Duet 付属品・#18 Dohm Connect は削除済み、#12 電源は "check the listing" の弱い表現、#10 D1 のブラウンノイズも "check the listing for brown noise"(L87・L126)で断定なし |
| 内部リンク形式 | OK | すべて `{{ '/posts/xxx/' | url }}` 形式。自動チェック `check_article` の結果 0 件 |
| 内部リンク先の公開状態 | OK | 6記事(sleep-earbuds-vs-earplugs-snoring-partner / white-noise-machine-for-apartment-noise / white-noise-machines-vs-sound-machines-light-sleepers / portable-white-noise-machine-athletes-hotel / white-noise-machine-without-light / white-noise-machine-for-day-sleepers)すべて存在し、下書き指定なし |
| タイトル・説明文の重複 | なし | 全記事の title / description に重複なし |
| 既存記事 sleep-earbuds-vs-earplugs-snoring-partner との重複 | 許容範囲 | 既存は耳に着ける物(イヤホン・耳栓)と側臥位・耳の健康が中心。本記事は据え置き機の音色選び・置き場所・2台運用が中心で、商品の重なりなし。「低く不規則な音」「遮る vs 隠す」の説明は重なるが、本記事は数文に抑え既存記事へリンクしている。受診の目安の節は両記事にあるが、必須の安全情報のため可 |
| 設計図からの逸脱 | 軽微(差し戻し不要) | 設計図は3商品(H2「The 3 Picks」、Yogasleep Duet を含む)。本文は2商品に減らし Duet を「Machines We Also Looked At」に移動。ファクトチェックの補足で把握済み。見出し順・必須セクションは設計図どおり |

## 人間確認として残るもの(差し戻し理由ではない)
- Amazon 確認(LectroFan Micro2 / Dreamegg Classic D1 の検索結果が記事の前提と一致するか)
- Dreamegg Classic D1 のブラウンノイズ有無・常夜灯を消せるか・電源(本文は "check the listing" で対応済み)

## 申し送り
- プロモーターへ引き渡し可能(人間の公開承認後)
- 公開時は下書き3行を外すこと
