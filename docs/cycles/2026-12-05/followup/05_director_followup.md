# 05 ディレクター再判定(2026-12-05 追加確認後)

対象: 人間の Amazon 確認とファクトチェックのやり直し(`04_factcheck_followup.md`)で修正された下書き2本
- `src/posts/red-light-therapy-vs-sauna-blanket.md`
- `src/posts/white-noise-machine-for-snoring-partner.md`

参照: `docs/agents/director.md`(チェックリスト)/ `04_factcheck_1.md`・`04_factcheck_2.md`(前回)/ `followup/04_factcheck_followup.md`(今回)/ 前回判定 `05_director_1.md`・`05_director_2.md`

(機械的なチェックリスト照合の結果。最終的な公開承認は人間が行う)

## 照合した共通ルール(`rule of foreign affiliate.md`)の見出し
- チーム全員が守ること
- サイトの声(文体・一人称・価値観)
- 絶対NG表現
- 訴求の優先順位
- セール記事・価格の書き方(2026-09-29決定)(守ること 1〜6 / 既存記事の棚卸し / 自動チェック)
- 読者への姿勢
- 各エージェントの境界
- 運用改善ルール

## 共通で確認したこと(2本とも)
- 自動チェック: `scripts/review_lib.py` の `check_article`(公開予定日 2026-12-08 で仮実行)と `check_amazon_policy` を自分で実行し、2本とも指摘 0 件
- 手書き価格: `$`+数字・%・USD・dollar の記載なし。人間確認の画像(dreamegg_compare_amazon.webp 等)に写っていた価格は本文に入っていない。価格は budget / mid-range / premium の相対表現のみ
- セール名・値引き率・クーポン・送料無料: なし。campaign ブロックも不要(セール記述なし)
- Amazon 商品画像: 本文に画像なし
- 下書き3行: 2本とも `published: false` / `permalink: false` / `eleventyExcludeFromCollections: true`
- 内部リンク: すべて `{{ '/posts/xxx/' | url }}` 形式。リンク先(計11本)はすべて `published: false` なし、`publishAt` は過去日で公開済み

---

## 1. red-light-therapy-vs-sauna-blanket

## 判定: 差し戻し(軽微。1か所の考え方を本文全体にそろえる修正)

### チェックリスト照合

| 項目 | 結果 | 根拠 |
|---|---|---|
| ジャンル・文体・一人称 | OK | 一人称は "we" のみ("I" は FAQ 見出しの読者の問い "Do I need both?" だけ) |
| 設計図の見出し構成 | OK | 今回の修正は文の差し替えのみで、見出しの追加・削除なし |
| 誇大表現 | 一部要修正 | always / guaranteed / cures / everyone should なし。ただし L122 "one well-known sauna blanket" が残っている(下記 指摘2) |
| 健康効果の断定 | OK | 赤色光は "is said to ... some research suggests possible benefits, but results vary"、デトックス等は否定 |
| 虚偽のテスト表現 | OK | L13 "We have not used these products ourselves"、L122 "not the result of hands-on testing" |
| FTC 開示・医療免責 | OK | L13 の開示、L258 の免責ボックス、L294 末尾 |
| 向いていない人・比較表 | OK | 比較表 L28-37・L182-191、各商品の "Who it may not suit"、"Who Should Skip Each One" |
| Amazon リンク | OK | 9本すべて `tag=quietrecover-20` と `rel="nofollow sponsored"` |
| 今回の修正(L111・L128・L135・L141・L240)の正確さ | OK | L111 は説明書の語(defibrillator / implantable device / metal or other body implants / pregnant or breastfeeding)どおり、版で違う旨も明記。L128 と L135 は「Amazon にある・複数版あり・出品者を確認」で一致。L240 の子どもの記載は V3 説明書どおり |
| 今回の修正で前後が矛盾していないか | NG | L63 を「説明書が認める面(ヨガマット等)、低反発などのベッド・ソファを除外する説明書がある」に直したが、他の4か所が「ベッドの上で使う」前提のまま(下記 指摘1) |
| 未確認・誤りの箇所が断定で残っていないか | 一部NG | Amazon の2種類の正体(未確認)は「more than one version may appear」で断定なし。V4 の禁忌は「V3 の説明書では」と限定済み。ただし前回「最も知られた名前の一つ」を未確認として削除したのに、L122 の "well-known" が根拠なしで残っている |

### 差し戻しの指摘事項

- 指摘事項1(安全に関わる前後の食い違い): 今回 L63 で「低反発(memory foam)などのベッド・ソファは説明書で除外されていることがある。ベッドで使う前に説明書を確認」に直したが、次の4か所が「ベッドの上で使う」をそのまま勧めている。特に L186 は HigherDOSE 本体の欄で、ファクトチェックが根拠にした HigherDOSE V3 説明書(latex・memory foam のベッド・ソファで使わない)と食い違う。
  - L22(Quick answer)"you have a bed or floor to lie on"
  - L32(比較表 Where it lives)"used on a bed or floor"
  - L186(3商品の比較表 HigherDOSE 欄)"used on a bed or floor"
  - L209(Choose a sauna blanket first if...)"You can lie on a bed or floor"
  → 4か所とも L63 と同じ考え方にそろえる。例: "used on a floor or mat the manual allows" / "you have floor space to lie on (check the manual before using it on a bed)"。L186 は "Folded in a closet; used on a surface the manual allows, such as a yoga mat" とする。新しい事実は足さない
- 指摘事項2(根拠のない評価語): L122 "We chose one well-known sauna blanket" の "well-known" は、前回ファクトチェック #9 で「最も広く知られた名前の一つ」を未確認として削除した趣旨と合わない。→ "We chose one sauna blanket and two red light panels at different price tiers" のように評価語を外す

→ 差し戻し先: レビュワー(文の差し替えのみ。修正後は `check_article`・`check_amazon_policy` を再実行し、上記5か所だけをディレクターが再確認すれば足りる。ファクトチェックのやり直しは不要)

---

## 2. white-noise-machine-for-snoring-partner

## 判定: 承認

### チェックリスト照合

| 項目 | 結果 | 根拠 |
|---|---|---|
| ジャンル・文体・一人称 | OK | 一人称は "we" のみ("I" は FAQ 見出しの読者の問いだけ) |
| 設計図の見出し構成 | OK | 今回の修正は文の追加・差し替えのみで、見出しの変更なし |
| 誇大表現 | OK | 禁止語なし("always" は L93 "always plugged in"・L126 タイマーの "always on" の機能説明のみ) |
| 健康効果の断定 | OK | "masks ... rather than blocking or stopping it"、研究は限定的と明記。L74 の聴覚の注意は Dreamegg 安全情報の引用で、新しい健康主張ではない |
| 虚偽のテスト表現 | OK | L13 "We have not used these products ourselves"、L19 "not a hands-on test" |
| FTC 開示・医療免責 | OK | L13、L166、L200 |
| 向いていない人・比較表 | OK | 比較表 L84-93、各商品の "May not suit you if"、"Who ... Isn't Right For" |
| Amazon リンク | OK | 6本すべて `tag=quietrecover-20` と `rel="nofollow sponsored"` |
| 今回の修正で前後が矛盾していないか | OK | 電源(L88「コンセント式・充電池なし」)と L82 "a plug-in machine"・L130 "runs without a nearby outlet" が一致。24音(L87・L126)と D1+ / D1 Nova の音数違い(L126)が一致。常夜灯(L90・L128・L93)が一致。L74・L78 の追記は既存の注意と重複・矛盾なし |
| 未確認・誤りの箇所が断定で残っていないか | OK | ブラウンノイズ(L87・L126)と常夜灯を消せるか(L90・L128)は "check" のまま。タイマー(L126)は「Dreamegg's Amazon listing shows」と出典つきで、公式サイトとの食い違いの可能性があっても記事は掲載内容の紹介にとどまる。Micro2 のステレオは「Micro2+ のみ」と限定済み |

### 承認の場合
- プロモーターへ引き渡し可能
- 参考(公開の妨げではない): 公式サイトのタイマーが「15〜90分」と確定した場合は、L126 を公式に合わせるか、時間の列挙を外して "a timer" にとどめる

---

## 要対応
- red-light-therapy-vs-sauna-blanket: レビュワーによる5か所の文言修正 → ディレクター再確認(人間の追加作業は不要)
- 2本とも、最終的な公開承認は人間が行う

---

## 2回目の判定

対象: `src/posts/red-light-therapy-vs-sauna-blanket.md`(レビュワー修正後)
参照: `followup/06_reviewer_fix.md`(修正内容)/ `followup/04b_factcheck_recheck.md`(確認済み6・未確認0・誤り0)/ 共通ルールと記事全文を改めて Read

### 照合した共通ルール(`rule of foreign affiliate.md`)の見出し
- チーム全員が守ること
- サイトの声(文体・一人称・価値観)
- 絶対NG表現
- 訴求の優先順位
- セール記事・価格の書き方(2026-09-29決定)(守ること 1〜6 / 既存記事の棚卸し / 自動チェック)
- 読者への姿勢
- 各エージェントの境界
- 運用改善ルール

## 判定: 承認

(機械的なチェックリスト照合の結果。最終的な公開承認は人間が行う)

### 前回の指摘への対応

| 指摘 | 結果 | 確認内容 |
|---|---|---|
| 指摘1: ベッドで使う前提の4か所 | 解消 | L22 "floor space to lie on (check the manual before using it on a bed)"、L32 "used on a floor or mat the manual allows"、L186 "used on a surface the manual allows, such as a yoga mat"、L209 "lie on a floor or mat the manual allows"。L63 と同じ考え方にそろい、"bed or floor" は本文に0件。HigherDOSE V3 説明書(any heat-resistant surface / HD TIP: yoga mat / 低反発等のベッド・ソファ不可)とも矛盾しない |
| 指摘2: L122 "well-known" | 解消 | "We chose one sauna blanket and two red light panels ..." に変更。"well-known" は本文に0件 |

残った "bed" の記載(L70 寝室での保管、L87・L277 横になる場所の近くのコンセント、L95・L279 就寝前の使用、L211 ベッド下の収納)は、ベッドの上で使うことを勧める文ではないため問題なし。

### チェックリスト再照合

| 項目 | 結果 | 根拠 |
|---|---|---|
| 下書き3行 | OK | `published: false` / `permalink: false` / `eleventyExcludeFromCollections: true` |
| 手書き価格・値引き率・クーポン・送料無料・セール名 | OK | 該当なし。価格は premium / mid-range / budget の相対表現のみ。Amazon 商品画像なし |
| Amazon リンク | OK | 9本すべて `tag=quietrecover-20` と `rel="nofollow sponsored"` |
| FTC 開示・医療免責 | OK | L13、L258、L294 |
| 一人称・虚偽のテスト表現 | OK | "we" のみ。L13 "We have not used these products ourselves"、L122 "not the result of hands-on testing" |
| 健康効果の断定・誇大表現 | OK | 禁止語なし。根拠のない評価語(well-known)も削除済み |
| 向いていない人・比較表 | OK | 比較表2つ、各商品の "Who it may not suit"、"Who Should Skip Each One" |
| 修正による前後の矛盾 | OK | 修正5行と L63・L111・L128・L135・L240 の間に食い違いなし。見出しの変更なし |
| 未確認・誤りの断定残り | OK | Amazon の2種類は "more than one version may appear"、禁忌は "V3 manual, for example" と限定のまま |
| 内部リンク | OK | 5本とも `{{ '/posts/xxx/' | url }}` 形式で、リンク先は公開済み(1回目の確認から変更なし) |
| 自動チェック | OK | `check_article`(公開予定日 2026-12-08 で仮実行)・`check_amazon_policy` を実行し、指摘 0 件 |

### 承認の場合
- プロモーターへ引き渡し可能
- これで2本(red-light-therapy-vs-sauna-blanket / white-noise-machine-for-snoring-partner)とも承認。最終的な公開承認は人間が行う
