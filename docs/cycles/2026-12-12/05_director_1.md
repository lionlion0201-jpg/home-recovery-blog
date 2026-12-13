# 05 ディレクター 記事1の判定(2026-12-12)

対象: `src/posts/whoop-vs-apple-watch-sleep-tracking.md`

## 照合した共通ルールの見出し
(`rule of foreign affiliate.md` を Read で読み込み済み)
- チーム全員が守ること
- サイトの声(文体・一人称・価値観)
- 絶対NG表現
- 訴求の優先順位
- セール記事・価格の書き方(2026-09-29決定) / 守ること / 自動チェック
- 読者への姿勢
- 各エージェントの境界
- 運用改善ルール

あわせて `docs/agents/director.md` のチェックリスト、設計図 `03_architect_1.md`、ファクトチェック `04_factcheck_1.md`(末尾の進行役の追記を含む)と照合した。共通ルールと docs/agents の間に矛盾はなかった。

## 判定: 承認

- プロモーターへ引き渡し可能
- 最終的な公開承認は人間が行う(共通ルール「各エージェントの境界」)

## チェック結果

| 項目 | 結果 | 根拠 |
|---|---|---|
| 機械チェック `check_article` | 0件 | 公開予定日なし・あり(2026-12-13)の両方で実行 |
| 機械チェック `check_amazon_policy` | 0件 | |
| 手書きの価格・価格帯 | なし | `$` + 数字の記載なし。費用は「Budget to premium」「premium tier」「budget-tier」の相対表現のみ(L56, L85, L142) |
| 値引き率・クーポン・送料無料・Amazon画像 | なし | |
| セール名・日程 | なし | Black Friday / Prime 等の記載なし(「deal」の一致は L120 "dealing with"、L142 "deal-breaker" で無関係) |
| 一人称の虚偽テスト表現 | なし | 一人称は "we" で統一。冒頭と L17 で「実際には使っていない・調べた情報の比較」と明記 |
| 誇大な断定 | なし | "always" "guaranteed" "cures" "everyone should" なし。結論は "likely the better fit" の条件つき |
| 健康効果の断定 | なし | 睡眠時無呼吸の通知は "on supported models" とし(L34)、L120 で「通知は医師に相談するきっかけで、診断ではない」と明記。スコアは推定値と説明(L116, L191) |
| CTA ボックス形式 | 適合 | `<div class="cta-box">` 5箇所(うち1つはリンクなしの結論ボックス)。リンクは表の中に入れていない |
| Amazon リンク | 6件すべて適合 | 6件とも `tag=quietrecover-20` と `rel="nofollow sponsored"`。プレースホルダー(YOURTAG 等)なし |
| FTC 開示 | 適合 | 冒頭(最初のリンクより前)に開示文 |
| 医療免責 | 適合 | 冒頭・H3「Neither Is a Medical Device」・末尾の3箇所 |
| 向いていない人 | 適合 | H2「Who Should Skip Both」(5項目) |
| 比較表 | 適合 | 比較表(L46-57)と決定チェックリスト表(L163-171) |
| 下書き3行 | 適合 | `published: false` / `permalink: false` / `eleventyExcludeFromCollections: true` |
| フロントマター | 適合 | layout, title, description, date, tags, category(Wearables、設計図どおり) |
| 内部リンク | 適合 | 5本とも `{{ '/posts/xxx/' | url }}` 形式で `whenPublished` に囲まれている。リンク先 oura-ring-vs-whoop(7/27)、apple-watch-vs-oura-ring(9/19)、smart-ring-no-subscription(11/4)、weighted-blankets(7/25)、sleep-mask-for-side-sleepers(11/23)はすべて公開済み(下書きの印なし) |
| タイトル・説明文の重複 | なし | 既存記事と別の文 |
| 設計図との整合 | 適合 | 見出し構成は設計図どおり。Ultra の H3 から世代名を外したのはファクトチェック #20 の対応で妥当 |
| ファクトチェックの誤り・未確認 | 残っていない | 誤り #6・#10・#20・#28 は修正済み(Series 11 / Ultra 3 の記載は本文・リンクとも無し)。未確認 #7・#8・#15・#16・#22 は弱めた表現に、#24 は削除済み。#11 は充電器による違いが L52・L83・L136 に反映済み |
| 既存2記事との重複 | 問題なし | 8語連続の一致率は oura-vs-whoop と 1.2%、apple-watch-vs-oura と 1.8%。共通する文は開示文の1文のみ。軸も「画面の有無・充電の時間帯・会員費の有無・朝の見え方」で、既存記事の損益分岐・シフト勤務・指か手首かの精度論とは分かれている |

## 指摘(差し戻し理由にはしない軽微なもの)
- 本文はマークアップ込みで約3,250語、設計図の想定(2,200〜2,600語)より長め。読みやすさに問題はなく、修正は不要。

## 人間の確認(週末、差し戻し理由ではない)
1. Amazon 確認: 検索結果の先頭に現行の Apple Watch(Series 12 / Ultra 4)が出るか。Whoop が公式・正規の出品で買えるか(無い場合の対応は 04_factcheck_1.md の Amazon 確認リストのとおり)
2. Whoop の紹介プログラムの有無と規約
3. 公開後、既存2記事から本記事への逆方向リンクの追加(設計図の提案)

## 再判定(2026-12-13、Amazon 確認の反映後)

対象の修正: 進行役による Whoop の Amazon リンク3か所の削除と Whoop 公式サイトへの案内への置き換え、CTA 見出し文の調整(`git diff` で確認)。共通ルール `rule of foreign affiliate.md` と `docs/agents/director.md` のチェックリストを再度読んで照合した。

### 判定: 承認

- プロモーターへ引き渡し可能。最終的な公開承認は人間が行う

### チェック結果

| 項目 | 結果 | 根拠 |
|---|---|---|
| `build_review.py` | error 0件 / warn 0件 | 2026-12-13 実行(対象11本) |
| Amazon リンク | 3件すべて適合 | 残りは Apple Watch ×2(L63, L196)と Apple Watch Ultra ×1(L95)。いずれも `tag=quietrecover-20` と `rel="nofollow sponsored"`。Whoop の Amazon リンクは0件 |
| Whoop 公式サイトへのリンク | 適合 | `https://www.whoop.com/` の通常リンク(L64, L144, L197)。アフィリエイトではないため `rel="nofollow sponsored"` 不要。紹介プログラム等のタグも付いていない |
| FTC 開示 | 実態に合う | 冒頭の開示文は "contains affiliate links" で、Amazon のアフィリエイトリンクは残っているため正しい。Whoop リンクを報酬つきと読める記述はない |
| CTA ボックス形式 | 適合 | `<div class="cta-box">` の形は維持。L62 と L195 の見出し文は Apple Watch 側+Whoop は公式で確認、の中身と一致。旧「Leaning toward Whoop?」ボックスは斜体の1文(L144)に変わったが、ボックス内に売り込みリンクがないので形式上の問題はない |
| 価格・値引き・セール名 | なし | 追加文に金額・プラン名・料金の記載なし |
| 断定 | なし | 追加文は "Plans and availability change, so check …" の案内のみ |
| 新しい事実の主張 | 実質なし | 追加した事実は「Whoop は会員制で販売」だけで、本文(比較表・会員費の節)ですでに述べている内容。Amazon で買えない等の新しい主張は書いていない |
| Ultra リンクを残す判断 | 妥当 | 本文の Ultra の記述は L85・L142・L180 の3か所で、すべて "Ultra line" の総称(電池が長い・大きい・premium tier)。Ultra 4 や世代固有の仕様・数値は書かれていない。検索で Ultra 2・3 が出ても記述と食い違わない |
| 文章のつながり | 問題なし | L59 "confirm current details and pricing on the product page" → L61 のボックス、L142 の Ultra の段落 → L144 の Whoop 案内 → H2「Who Should Skip Both」と自然につながる。まとめ L192 の結論も両方の選択肢を残したまま CTA と合っている |

### 軽微な気づき(差し戻し理由ではない)
- L64 と L197 に同じ文("Whoop is sold with a membership. Plans and availability change, …")が2回ある。L144 も近い文。読者には少しくどいが、規約上の問題はない。直すなら L197 を "check Whoop's plans on its official site" 程度に短くする。
- 前回の判定の「人間の確認 1」(Series 12 / Ultra 4 が先頭に出るか)は、Ultra 4 が出ない結果だったが、本文が世代名を書いていないため対応不要。

### 要対応
なし
