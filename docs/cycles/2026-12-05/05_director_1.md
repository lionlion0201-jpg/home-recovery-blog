# 05 ディレクター判定 1件目(2026-12-05)

対象: `src/posts/red-light-therapy-vs-sauna-blanket.md`
参照: 設計図 `03_architect_1.md` / ファクトチェック `04_factcheck_1.md` / チェックリスト `docs/agents/director.md`

## 照合した共通ルール(`rule of foreign affiliate.md`)の見出し
- チーム全員が守ること
- サイトの声(文体・一人称・価値観)
- 絶対NG表現
- 訴求の優先順位
- セール記事・価格の書き方(2026-09-29決定)(守ること 1〜6 / 自動チェック)
- 読者への姿勢
- 各エージェントの境界
- 運用改善ルール

## 判定: 承認

(機械的なチェックリスト照合の結果。最終的な公開承認は人間が行う)

### チェックリスト照合

| 項目 | 結果 | 根拠 |
|---|---|---|
| ジャンル・文体・一人称 | OK | 自宅リカバリー機器の比較。一人称は "we" のみ、"I" なし。buyer's guide 口調 |
| 設計図の見出し構成 | OK | H2 12本・H3 とも設計図 L63-115 と一致。CTA ボックス6か所も設計図どおり(Quick answer はリンクなし) |
| 誇大表現 | OK | always / guaranteed / cures / everyone should なし("always" は "isn't always needed/required" の否定形のみ)。"Neither one is better for everyone" と両論 |
| 健康効果の断定 | OK | 赤色光は "is said to ... some research suggests possible benefits, but results vary"、サウナは "commonly associated with"。デトックス等は明示的に否定 |
| 虚偽のテスト表現 | OK | "We have not used these products ourselves"(L13)、"not the result of hands-on testing"(L122) |
| FTC 開示 | OK | 冒頭 L13 に Disclosure |
| 医療免責 | OK | L13、L258 の免責ボックス、L294 の末尾 |
| 向いていない人 | OK | 各商品の "Who it may not suit"、H2 "Who Should Skip Each One"(L226-255) |
| 比較表 | OK | 種別比較表(L28-37)と3商品比較表(L182-191) |
| 手書き価格・値引き率・クーポン・送料無料・商品画像 | OK | 金額表記なし。価格は budget / mid-range / premium の相対表現。画像なし |
| セール名 | OK | Black Friday / Prime / Cyber 等なし。campaign ブロック不要 |
| Amazon リンク | OK | 9本すべて `tag=quietrecover-20` かつ `rel="nofollow sponsored"`。プレースホルダー(YOURTAG 等)なし |
| 内部リンク形式・公開状態 | OK | 5本すべて `{{ '/posts/xxx/' \| url }}` 形式。リンク先は 2026-07-25〜09-19 公開済みで下書きではない(`is_draft` False)。whenPublished 不要 |
| 下書き3行 | OK | `published: false` / `permalink: false` / `eleventyExcludeFromCollections: true`(L8-10) |
| フロントマター | OK | layout / title / description / date / tags あり |
| タイトル・説明の重複 | OK | 同一タイトル・同一 description の既存記事なし |
| ファクトチェック指摘の反映 | OK | 誤り #6(L115 "include" に修正済み)・#10(L128/L135 "主に自社サイト" 削除済み)、未確認 #9・#12・#16・#19 はいずれも削除または弱めた表現に置換済み。断定のまま残っている箇所なし |
| 自動チェック | OK | `check_article`(公開予定日 2026-12-08)で指摘 0 件(ディレクターが再実行して確認) |

### 承認の場合
- プロモーターへ引き渡し可能

### 人間の確認待ち(差し戻し理由ではない)
- Amazon 確認リスト(`04_factcheck_1.md` 末尾): 3商品の Amazon 掲載の有無・正規販売元かどうか。特に HigherDOSE は Amazon 掲載が不明なため、見つからない場合はリンクを外すか差し替え(差し替え時は本文の書き直しとファクトチェックのやり直しが必要)
- ブランド直販の ASP 案件の有無(設計図の要対応2)

### 参考メモ(修正必須ではない)
- `scripts/review_lib.py` の `check_article` は `planned_date` に日付オブジェクトを渡すと型エラーになる(文字列 `'2026-12-08'` なら動く)。呼び出し側の使い方の注意点として記録
