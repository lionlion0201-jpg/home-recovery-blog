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

## 再判定(2026-12-13、Amazon 確認の反映後)

対象の修正: 進行役による Soundcore Sleep A30 の Amazon リンク2か所の削除と、公開済み記事 sleep-earbuds-vs-earplugs-snoring-partner への内部リンクへの置き換え(`git diff` で確認)。共通ルール `rule of foreign affiliate.md` と `docs/agents/director.md` のチェックリストを再度読んで照合した。

### 判定: 承認

- プロモーターへ引き渡し可能。最終的な公開承認は人間が行う

### チェック結果

| 項目 | 結果 | 根拠 |
|---|---|---|
| `build_review.py` | error 0件 / warn 0件 | 2026-12-13 実行(対象11本) |
| Amazon リンク | 3件すべて適合 | MUSICOZY(L111)、CozyPhones(L135)、ヘッドバンドの一般検索(L262)。いずれも `tag=quietrecover-20` と `rel="nofollow sponsored"`。Sleep A30 の Amazon リンクは0件 |
| 内部リンク | 適合 | L157(Markdown)と L263(HTML の a タグ)とも `{{ '/posts/sleep-earbuds-vs-earplugs-snoring-partner/' \| url }}` 形式。リンク先は公開済み(date 2026-10-15、下書きの印なし)。内部リンクなので `rel="nofollow sponsored"` は不要 |
| リンク先の内容との一致 | 適合 | L157 は「Ozlo Sleepbuds と Soundcore Sleep A20 を詳しく比較」と案内しており、リンク先は実際にこの2つを H3 で扱っている(A30 は扱っていないが、そうとは書いていない) |
| FTC 開示 | 実態に合う | 冒頭の開示文は "contains affiliate links"。Amazon リンクは3件残っているため正しい |
| CTA ボックス形式 | 適合 | A30 の節のボックスは削除され、他の2商品のボックスと冒頭・まとめのボックスは形式を維持。まとめボックス(L260-264)は「ヘッドバンドは Amazon、イヤホンは比較記事へ」で、見出し文 "Start with a soft headband … or go to sleep earbuds …" と中身が合っている |
| 価格・値引き・セール名 | なし | 追加文に金額の記載なし |
| 断定 | なし | 追加文は "If the Sleep A30 isn't easy to find where you shop" の条件つきで、「Amazon で売っていない」とは断定していない |
| 新しい事実の主張 | なし | L144 の "listing" → "product details" は言い換えのみ。L157 とまとめの追加文は案内文で、新しい製品情報を足していない |
| 文章のつながり | 問題なし | A30 の節は「Who it isn't right for」→ 比較記事への案内 → H2「Headband or Earbuds?」と自然につながる |

### 軽微な気づき(差し戻し理由ではない)
- 比較表(L82)の A30 の列と L86 には "check the listing" が残る。A30 への購入リンクがなくなったため、読者がどの "listing" を見ればよいか少し分かりにくい。直すなら A30 の列だけ "check the product details" に揃える程度。
- A30 は記事の3つの候補の1つとして残るが、この記事からは買う先へ案内していない。規約上の問題はない。収益と読者の使いやすさの面で、A30 の節を A20 / Ozlo への案内に寄せるかどうかは、次回の改善案で人間が判断すればよい。

### 要対応
なし

## 再判定(2026-12-13、Ozlo への差し替え後)

対象の修正: 睡眠イヤホンの枠を Soundcore Sleep A30 → Ozlo Sleepbuds 2 に差し替え(`git diff`、`followup/ozlo_swap.md`、`04_factcheck_2.md` の「再確認」の節で確認)。共通ルール `rule of foreign affiliate.md` と `docs/agents/director.md` のチェックリストを再度読んで照合した。

### 判定: 承認

- プロモーターへ引き渡し可能。最終的な公開承認は人間が行う
- Ozlo Sleepbuds 2 が Amazon 検索の上位に出ることは人間確認済みとして扱った

### チェック結果

| 項目 | 結果 | 根拠 |
|---|---|---|
| `build_review.py` | error 0件 / warn 0件 | 2026-12-13 実行(対象11本) |
| 価格・値引き・セール名・クーポン・送料無料 | なし | `$`・%・Prime・Black Friday 等の該当なし。価格は Budget / Premium / Varies by model の相対表現のみ(L83, L154) |
| 一人称の虚偽テスト表現 | なし | 冒頭開示 L13「We have not used these products ourselves」、L23「not a hands-on test」。Ozlo 節は「According to the manufacturer」「The maker also describes」で出典を明示 |
| 効能の断定 | なし | 追加文は音を「covers」するという方式の説明のみで、睡眠改善の断定なし。アラームは「not a substitute for hearing a smoke alarm」と安全側に書いている(L153) |
| CTA ボックス形式 | 適合 | `<div class="cta-box">` は冒頭まとめ・各商品H3の後3つ・最後のまとめの計5か所。Ozlo 節にも他の2商品と同じ形のボックスを追加(L158-161) |
| Amazon リンク | 5件すべて適合 | MUSICOZY(L111)、CozyPhones(L135)、Ozlo(L160)、ヘッドバンド一般検索(L268)、Ozlo(L269)。全件 `tag=quietrecover-20` と `rel="nofollow sponsored"`。プレースホルダーなし |
| FTC 開示・医療免責 | 適合 | L13 冒頭(最初のリンクより前)に両方。安全節 L218 にも免責 |
| 「向いていない人」 | 適合 | 各商品の "Who it isn't right for"(L107, L131, L156)と H2 "Who These Aren't Right For"(L220)。Ozlo には「active noise cancellation を求める人」を追加 |
| 比較表の整合 | 適合 | 3列目は Ozlo に合わせ「masking sounds (not active noise cancellation)」。4列目は A20 ほかへの案内列で価格帯「Varies by model」。本文から "noise reduction" の記述はすべて消え、ANC 前提の文は残っていない(冒頭まとめ・CozyPhones 節・Move to Earbuds・Which Should You Try First も修正済み)。「A30」の文字列も0件 |
| 下書き3行 | 残っている | `published: false` / `permalink: false` / `eleventyExcludeFromCollections: true`(L8-10) |
| 内部リンク | 適合 | すべて `{{ '/posts/xxx/' \| url }}` 形式。リンク先は公開済み: sleep-earbuds-vs-earplugs-snoring-partner(2026-10-15)/ sleep-mask-for-side-sleepers(2026-11-23)/ white-noise-machines-vs-sound-machines-light-sleepers(2026-09-27) |
| 既存記事との重複 | 許容範囲 | 既存の sleep-earbuds-vs-earplugs-snoring-partner も Ozlo を3候補の1つとして扱うが、あちらは「パートナーのいびきを防ぐ(耳栓との比較)」、本記事は「横向き寝で聞く快適さ(ヘッドバンドとの比較)」で、比較の相手と読者の悩みが違う。本記事の Ozlo 節は約1節分で、L21 と L163 で既存記事へ送り分けている。タイトル・説明文の重複なし |
| ファクトチェック | 誤り・未確認なし | 再確認の節で確認済み7 / 一部確認2(言い回しを公式に合わせて修正済み)/ 未確認0 / 誤り0。修正4か所(L144 の形・ケースの説明、L156 の「regularly」、表 L78)が記事に反映されていることを確認 |

### 軽微な気づき(差し戻し理由ではない・任意)
- L182「You're comfortable charging a device daily and using an app.」は、ファクトチェックで Ozlo 節の「毎日充電」を「regularly」に弱めたのと揃っていない。一般論の文なので誤りではないが、直すなら「charging a device regularly」。
- Ozlo 公式の製品ページ(ozlosleep.com/products/sleepbuds)はファクトチェック時に読み込み制限で検索抜粋のみの確認。記事に数字は書いていないため影響は小さいが、人間が一度目視しておくと確実。
- 既存記事の Ozlo リンクは検索語「Ozlo Sleepbuds」、本記事は「Ozlo Sleepbuds 2」。どちらも問題ないが、既存記事を次に直すときに揃えてもよい。

### 要対応
なし
