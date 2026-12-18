# ディレクター判定 1: cooling-sheets-pillowcases-for-night-sweats(2026-12-18)

## 照合したファイル(すべて実際に Read)
| ファイル | 照合した見出し・箇所 |
|---|---|
| `docs/agents/director.md` | ミッション / チェックリスト / 最終公開承認について / 出力フォーマット |
| `海外アフィ/rule of foreign affiliate.md`(共通ルール。読み込み成功) | サイトの声 / 絶対NG表現 / 訴求の優先順位 / セール記事・価格の書き方(守ること 1〜6) / 読者への姿勢 / 各エージェントの境界 |
| `docs/agents/reviewer.md` | 執筆ルール(一人称テスト表現禁止・効果断定禁止・CTAボックス・nofollow sponsored・quietrecover-20) |
| `docs/cycles/2026-12-18/03_architect_1.md` | 主題の切り分け / 商品候補スコアリング / 見出し構成 0〜11 / 比較表の軸 / リンク配置ポイント / 医療免責の位置 / 内部リンク候補 / 申し送り |
| `docs/cycles/2026-12-18/04_factcheck_1.md` | 照合結果 #1〜#20 / 集計 / 人間確認として残すもの(Brooklinen 商品名) / Amazon 確認リスト |
| `src/posts/cooling-sheets-pillowcases-for-night-sweats.md` | 全239行 |
| 内部リンク先4本のフロントマター / `best-cooling-pillow-for-menopause-night-sweats` と `cooling-mattress-pad-for-hot-flashes` の見出し一覧 | 公開状態・主題の重複の確認 |
| `scripts/review_lib.py` | `check_article` / `check_amazon_policy` を実行 |

## 機械チェックの結果
- `check_article(post, posts, config)`: **issues 0**
- `check_amazon_policy(body, config)`: **issues 0**
- 手作業 grep: `$`+数字・% off・coupon・free shipping・Prime・Black Friday なし / "we tested" "always" "guaranteed" "cure(s)" "everyone should" なし / `YOURTAG` なし / 素の `](/posts/` なし
- Amazon リンク 10本すべて `tag=quietrecover-20` と `rel="nofollow sponsored"` あり(条件を満たさないリンク 0本)

## チェックリスト
| 項目 | 結果 | 根拠 |
|---|---|---|
| 共通ルール(ジャンル・文体 we・NG表現・読者への姿勢)と矛盾しない | OK(1点を除く) | 一人称は we。L19 で「テストしていない」と明示。効果断定なし(L23 "won't stop a hot flash"、"Results vary")。ただし下記「指摘1」は正確性(優先順位の1位)に関わる |
| 設計図の見出し構成から逸脱していない | OK | H2/H3 が設計図 0〜11 と一致(L21・32・42・46・54・71・73・98・126・157・170・178・186〜208・212・216)。タイトルは案1、メイン/副キーワードとも見出し・メタ・FAQ に入っている |
| 絶対NG表現なし | OK | 上記 grep・目視 |
| 「向いていない人」 | OK | L178〜184。設計図の5項目すべて+各ピックに "Who it's not for"(L89・119・148)と比較表の "Not ideal if" 列 |
| rel="nofollow sponsored" | OK | 10本すべて |
| tag=quietrecover-20 | OK | 10本すべて。プレースホルダーなし |
| 内部リンクが `{{ '/posts/xxx/' \| url }}` 形式 | OK | 全箇所 |
| 未設定 ASP のプレースホルダーなし | OK | |
| 手書き価格なし | OK | Budget / Mid-range / Premium の相対表現のみ。値引き・クーポン・送料・セール名・Amazon 画像なし |
| 医療免責 | OK | 設計図の4位置すべて: L13 冒頭斜体 / L23 見出し2本文 / L184 向いていない人の最終項目 / L212〜214 終盤の節。加えて L239 末尾 |
| 受診を促す記述が断定的な医学情報になっていないか | OK | L184・L214 は「続く・発熱や原因不明の体重減少を伴うなら医療者に相談」の範囲で、病名・原因・治療の断定なし。ファクトチェック #20(Mayo Clinic / NHS)と矛盾しない |
| FTC 開示 | OK | L13 冒頭(最初のアフィリエイトリンク L60 より前) |
| タイトル・メタディスクリプションの重複 | OK | 全50記事で重複なし。メタは156字 |
| フロントマター形式 | OK | layout / title / description / date / tags あり。`published: false` / `permalink: false` / `eleventyExcludeFromCollections: true` の3点あり |
| 内部リンク先が公開済み | OK | 4本とも `published: false` なし。best-cooling-pillow は publishAt なし(初期記事で公開済み扱い)、couples 10/18、mattress-pad 10/26、sleep-mask 11/23(いずれも確認時刻 12/18 23:18 JST 時点で公開済み) |
| 既存2記事との主題の重複 | OK(許容範囲) | best-cooling-pillow は枕本体・トッパー(Coop・Elviros・Linenspa)でピローケース・シーツを扱っていない。cooling-mattress-pad はパッド・防水プロテクター(SLEEP ZONE・SafeRest・Slumber Cloud)でシーツ・ピローケースを扱っていない。本記事は両方へ誘導リンクのみ。商品の使い回しなし。ただし mattress-pad 記事と型(タイトル「3 Picks by ... and Washing」、H3「Where Do You Feel the Heat?」、チェックリスト・医療節の見出し)がほぼ同じで、重複度は「中」。取り下げ水準ではない |

## ファクトチェッカー保留事項の判断: Brooklinen の商品名を現行の「Classic Percale Sheet Set」にそろえるか
**そろえるべき。差し戻し理由に含める。**
- 理由1(正確性): ファクトチェック #11 で、公式の現行ページ名は「Classic Percale Sheet Set」、記事の「Classic Percale Core Sheet Set」は在庫処分ページ(last call)に残る旧名と確認済み。共通ルールの優先順位は正確性が1位で、旧名のままだと読者が在庫処分品を正規の現行品と取り違えるおそれがある。
- 理由2(実用性): 記事自身が L117・L122 で「"Classic Percale" の名前で出品を確認して」と読者に求めている。見出し・CTA の商品名が現行名とずれていると、この確認手順と食い違う。
- 理由3(リンク): Amazon 検索語に旧名の「Core」が入っていると、現行品の出品に当たりにくくなる可能性がある。リンク先の確定(Amazon 取扱いの有無)は週末の人間確認で行うため、ここでは検索語を現行名にそろえるだけでよい。

## 判定: 差し戻し

### 差し戻し指示
- 指摘事項1: Brooklinen の商品名が旧名「Classic Percale Core Sheet Set」 → 現行名「Classic Percale Sheet Set」に統一する。対象は次の7箇所(行番号は現行の記事):
  - L61 比較表の商品名(リンク文言)とリンクの検索語
  - L68 CTA 内のリンクの検索語(文言 "Check Brooklinen on Amazon" はそのまま)
  - L98 H3 見出し → `### 2. Brooklinen Classic Percale Sheet Set — Mid-Range Crisp Cotton`
  - L122 CTA の太字の商品名
  - L123 CTA ボタンのリンクの検索語
  - L173 チェックリストの商品名
  - L227 まとめ CTA のリンクの検索語
  - 検索語は `https://www.amazon.com/s?k=Brooklinen+Classic+Percale+Sheet+Set&tag=quietrecover-20` とする。`tag=quietrecover-20` と `rel="nofollow sponsored" target="_blank"` はそのまま残す。リンク本数(10本)は変えない
  - L102・L117・L219 の「Classic Percale」表記は現行名と矛盾しないので変更不要
  - 修正後に `check_article` / `check_amazon_policy` を再実行し、0件を確認する。ファクトチェック結果 04_factcheck_1.md の Amazon 確認リストの Brooklinen 行の検索リンクも新しい検索語に合わせて更新する
→ 差し戻し先: レビュワー(名称と検索語の置き換えのみ。設計図の変更は不要)

### 差し戻し理由にしない所見(参考)
- Amazon での取扱い確認(Brooklinen・Cariloha は Amazon 未確認)は週末の人間確認に回す。未確認であることは判定に含めていない。
- L206「Keep the sheet thin so it doesn't cancel out the pad」は裏付けのない言い切りに近い。修正のついでに「a thin, breathable sheet is usually a better match for a cooling pad」程度に和らげると、FAQ の L210 と表現がそろう(任意)。
- mattress-pad 記事と見出しの型が似ている点は、次回以降の設計で型を変える余地あり(本記事では対応不要)。

## 最終公開承認について
この判定はチェックリストに基づく機械的な照合であり、公開の最終承認は人間が行う。

## 修正(レビュワー)
- 指摘事項1に対応。Brooklinen の商品名を旧名「Classic Percale Core Sheet Set」から現行名「Classic Percale Sheet Set」に統一した。対象は指示の7箇所すべて: L61 比較表(リンク文言+検索語) / L68 CTA の検索語(文言 "Check Brooklinen on Amazon" は据え置き) / L98 H3 見出し / L122 CTA の太字 / L123 CTA ボタンの検索語 / L173 チェックリスト / L227 まとめ CTA の検索語
- Brooklinen の検索リンクは4本とも `https://www.amazon.com/s?k=Brooklinen+Classic+Percale+Sheet+Set&tag=quietrecover-20` に変更。`rel="nofollow sponsored" target="_blank"` はそのまま。Amazon リンクは10本のまま(10本すべて tag=quietrecover-20 と rel="nofollow sponsored" あり)
- L102・L117・L219 の「Classic Percale」表記は指示どおり変更なし。任意の所見(L206 の言い回し)は指示外のため変更していない
- `04_factcheck_1.md` の Amazon 確認リスト Brooklinen 行の検索リンクを同じ検索語に更新(行ラベルと照合結果 #11 の旧名記載は経緯の記録のため据え置き)
- 確認: `check_article` 0件 / `check_amazon_policy` 0件 / 記事内の `grep -c "Percale Core"` = 0

## 再判定(2回目の提出)

### 照合したファイル(すべて実際に読み込み)
| ファイル | 照合した箇所 |
|---|---|
| `docs/agents/director.md` | チェックリスト / 最終公開承認について / 出力フォーマット |
| `海外アフィ/rule of foreign affiliate.md`(共通ルール。読み込み成功) | サイトの声 / 絶対NG表現 / セール記事・価格の書き方 / 読者への姿勢 / 各エージェントの境界 |
| `docs/cycles/2026-12-18/05_director_1.md` | 前回判定の指摘事項1 / 「修正(レビュワー)」 |
| `docs/cycles/2026-12-18/04_factcheck_1.md` | 照合結果 #1〜#20 / 人間確認として残すもの / Amazon 確認リスト / 「再確認(差し戻し後)」 |
| `src/posts/cooling-sheets-pillowcases-for-night-sweats.md` | 全239行 |
| 内部リンク先4本(`load_posts()` で下書き状態・公開日を確認) | best-cooling-pillow / cooling-mattress-pad / best-bedding-couples / sleep-mask |
| `scripts/review_lib.py` | `check_article` / `check_amazon_policy` を実行 |

### 前回指摘の解消確認
- 指摘事項1(Brooklinen の商品名を現行名「Classic Percale Sheet Set」に統一): **解消**。L61 比較表・L68 CTA・L98 H3・L122 CTA 太字・L123 ボタン・L173 チェックリスト・L227 まとめ CTA の7箇所すべて現行名/新検索語(`k=Brooklinen+Classic+Percale+Sheet+Set`)。記事内の「Percale Core」は0件。L102・L117・L219 の「Classic Percale」は矛盾なし。
- 変更範囲は商品名と検索語のみで、新しい主張・数字・金額の追加なし(ファクトチェッカーの再確認と一致)。

### 新たな問題の有無(再確認した項目)
| 項目 | 結果 | 根拠 |
|---|---|---|
| tag=quietrecover-20 | OK | Amazon リンク12個すべて(10行。前回「10本」は行数の数え方) |
| rel="nofollow sponsored" | OK | 同12個すべて |
| 手書き価格・値引き・クーポン・送料・セール名なし | OK | `$`+数字・% off・coupon・free shipping・Prime・Black Friday の該当0件。価格は Budget / Mid-range / Premium の相対表現のみ |
| 医療免責 | OK | L13 冒頭・L23・L184・L212〜214・L239 |
| FTC 開示 | OK | L13(最初のアフィリエイトリンク L60 より前) |
| 下書き3行 | OK | L8 `published: false` / L9 `permalink: false` / L10 `eleventyExcludeFromCollections: true` |
| 内部リンク先が公開済み | OK | 4本とも下書きではない。best-cooling-pillow(公開日指定なし=公開済み扱い)/ couples 10/18 / mattress-pad 10/26 / sleep-mask 11/23。いずれも 12/18 23:22 JST 時点で公開済み。形式はすべて `{{ '/posts/xxx/' \| url }}`、素の `](/posts/` は0件 |
| 絶対NG表現 | OK | "we tested" "always" "guaranteed" "cure(s)" "everyone should" 0件。L19 で未テストを明示 |
| 未設定 ASP のプレースホルダー | OK | `YOURTAG` 0件 |
| 機械チェック | OK | `check_article` = 0件 / `check_amazon_policy` = 0件 |

## 判定: 承認
- 前回指摘は解消し、新たな問題なし。プロモーターへ引き渡し可能。
- 任意の所見(L206「Keep the sheet thin so it doesn't cancel out the pad」の言い切り)は前回どおり差し戻し理由にしない。公開前に人間が和らげたい場合のみ手を入れる。

### 人間確認として残る項目(公開前に人間が行う)
1. 公開の最終承認(ディレクター判定は機械的照合まで)。
2. Amazon 確認(04_factcheck_1.md の Amazon 確認リスト): Elegear 枕カバーが出るか / Brooklinen と Cariloha が Amazon で正規販売されているか(未確認)。出ない・ずれる場合はリストの差し替え案(A/B)に沿って Claude に伝える。Amazon 未確認は今回の判定理由に含めていない。
3. Elegear Arc-Chill 3.0 の「両面とも冷感生地」を出品ページの素材表示で確認(メーカー公式は 429 で抜粋照合のため)。
4. 公開時は下書き3行(L8〜L10)を外し、公開日を設定する。
5. 参考: 04_factcheck_1.md の Amazon 確認リストの Brooklinen 行ラベルは旧名「Classic Percale Core Sheet Set」のまま(リンクは新検索語に更新済み。経緯の記録として据え置き。記事には影響なし)。

### 最終公開承認について
この判定はチェックリストに基づく機械的な照合であり、公開の最終承認は人間が行う。
