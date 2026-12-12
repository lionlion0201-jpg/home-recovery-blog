# 05 ディレクター判定(2): sleep-headphones-for-side-sleepers

対象: src/posts/sleep-headphones-for-side-sleepers.md / 実施日 2026-12-12

## 照合した共通ルールの見出し
(`rule of foreign affiliate.md` を Read して照合)
- チーム全員が守ること
- サイトの声(文体・一人称・価値観)
- 絶対NG表現
- 訴求の優先順位
- セール記事・価格の書き方(2026-09-29決定) / 守ること / 自動チェック
- 読者への姿勢
- 各エージェントの境界
- 運用改善ルール

あわせて照合: docs/agents/director.md のチェックリスト、03_architect_2.md(設計図)、04_factcheck_2.md(ファクトチェック)

## 判定: 承認

最終的な公開承認は人間が行う。Amazon 確認(04_factcheck_2.md の「Amazon 確認リスト」)は人間が週末に実施する前提で、本判定の差し戻し理由にはしていない。

## チェック結果

| 項目 | 結果 | 根拠 |
|---|---|---|
| ジャンル | OK | 睡眠ウェルネス機器(睡眠用ヘッドホン) |
| 一人称 "we" | OK | "I" は FAQ 見出しの読者側の問い(L232/L240/L248)のみ |
| 手書き価格・価格帯 | なし | `$`・金額・「Under $◯」なし。価格は budget / mid-range / premium の相対表現のみ(L26, L83, L153) |
| 値引き率・クーポン・送料無料・セール名 | なし | Prime / Black Friday / deal / coupon / free shipping / % いずれも該当なし |
| Amazon 商品画像 | なし | 画像タグなし |
| 一人称の虚偽テスト表現 | なし | 冒頭開示と L23 で「使っていない」「hands-on test ではない」と明記 |
| 誇大な断定 | なし | always / guaranteed / cures / everyone should 等なし |
| 健康効果の断定 | なし | 聴力・耳の症状は "may" で記述し医師への相談を促す(L209–217, L238) |
| CTA ボックス形式 | OK | `<div class="cta-box">` 5か所(冒頭まとめ1、各商品H3直後3、まとめ1)。設計図どおり |
| Amazon リンク | OK | 全5件 `tag=quietrecover-20` かつ `rel="nofollow sponsored"`。プレースホルダー・YOURTAG-IMPACT 等なし |
| FTC 開示 | OK | L13 冒頭(リンクより前)に開示 |
| 医療免責 | OK | L13 冒頭 + L217 安全節 |
| 「向いていない人」 | OK | 各商品に "Who it isn't right for"(L107, L131, L155)+ H2 "Who These Aren't Right For"(L219) |
| 比較表 | OK | L75–84。設計図の列(型・当たり方・外れにくさ・手入れ・音の遮り方・充電・価格帯)を満たし、Ozlo / A20 は別記事扱いの列 |
| 下書き3行 | OK | `published: false` / `permalink: false` / `eleventyExcludeFromCollections: true`(L8–10) |
| フロントマター | OK | layout / title / description / date / tags あり。category: Sleep(既存の分類名と一致) |
| タイトル・説明文の重複 | なし | 既存記事に同一タイトル・同一説明文なし |
| 内部リンク | OK | 3本とも `{{ '/posts/xxx/' \| url }}` 形式。リンク先はすべて公開済み: sleep-earbuds-vs-earplugs-snoring-partner(2026-10-15)/ sleep-mask-for-side-sleepers(2026-11-23)/ white-noise-machines-vs-sound-machines-light-sleepers(2026-09-27) |
| 設計図との一致 | OK | H2/H3 構成・タイトル案A・メタ説明・商品3件・リンク配置すべて設計図どおり。語数は約4,350語(目安3,500〜4,000語をやや超えるが問題なし) |
| `check_article` | 指摘 0 件 | scripts/review_lib.py を実行 |
| `check_amazon_policy` | 指摘 0 件 | 同上 |

## ファクトチェック指摘の反映確認

| FC# | 指摘 | 記事の現状 | 結果 |
|---|---|---|---|
| 4 | A30 と A30 Special は「名前違いだけ」は誤り | L144「Soundcore also sells a "Sleep A30 Special" version, and details can differ between versions」 | 修正済み |
| 10 | CozyPhones は公式サイトがない、は誤り | L120「The brand's official site lists a version with both a wired and a wireless option」 | 修正済み |
| 12 | CozyPhones の横向き寝向け形状(未確認) | CozyPhones 節に該当記述なし | 削除済み |

誤り・未確認の記述は記事に残っていない。

## 軽微な気づき(差し戻し理由ではない・任意)
- L246「A headband may still slide less for back sleepers」は "still" の意味がやや取りにくい。直すなら「A headband may also slide less for back sleepers」程度。
- FC#15 の価格帯の根拠は「一般的な位置づけ」にとどまる。週末の Amazon 確認時に、表の budget / premium の分類がずれていないか人間が併せて見ると確実。

## 承認の場合
- プロモーターへ引き渡し可能(公開の最終承認と Amazon 確認は人間)
