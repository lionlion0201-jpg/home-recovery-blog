# 04 ファクトチェック(2): sleep-headphones-for-side-sleepers

対象: src/posts/sleep-headphones-for-side-sleepers.md / 実施日 2026-12-12
Amazon は開いていない(手順どおり)。

## ファクトチェック結果: sleep-headphones-for-side-sleepers

| # | 行 | 主張(要約) | 判定 | 根拠URL | 対応 |
|---|---|---|---|---|---|
| 1 | L144, L158 | Soundcore Sleep A30 は睡眠用イヤホンで、小さく耳の中に収まる形 | 確認済み | https://www.anker.com/uk/products/d1301-sleep-a30-smart-anc-earbuds-for-sleeping ("Ideal for Side-Sleepers ... slimmer profile") | なし |
| 2 | L144, L81 | A30 は夜間向けのノイズ低減(ANC)を備えるとメーカーが説明 | 確認済み | https://www.soundcore.com/eu-en/products/soundcore-sleep-a30 ("ANC Engineered for Sleep") | なし |
| 3 | L144 | アプリで音を選び設定を変えられる | 確認済み | 同上(サウンドライブラリ・睡眠モニタリング) | なし |
| 4 | L144 | "Sleep A30" と "Sleep A30 Special" は名前が少し違うだけ | 誤り(不正確) | https://www.soundcore.com/blogs/sleep/ces-soundcore-sleep-a30-special-overview / https://www.bestbuy.com/product/soundcore-by-anker-sleep-a30-special-sleep-earbuds-fall-asleep-faster-with-calm-soundscapes-and-smart-noise-cancelling-mist-lilac/JJ858RP36L | Special は後発の別バージョン(Calm 特典付き。電池などの違いは情報源で食い違い)。「別バージョンがあり仕様が違うことがあるので確認を」に修正 |
| 5 | L150 | イヤーチップのサイズを試せる | 確認済み | anker.com/uk 製品ページ(M サイズから試すよう案内) | なし |
| 6 | L250 | 一部の睡眠イヤホンはイヤホン内でアラームを鳴らせる | 確認済み | anker.com/uk 製品ページ(アプリでアラーム最大5件、イヤホンのダブルタップで停止) | なし |
| 7 | L152, L82 | 充電が必要・ケースで充電 | 確認済み | soundcore.com/eu-en 製品ページ | なし(駆動時間は記事に書いていない。公式ページ内でも数字が食い違うため書かないままでよい) |
| 8 | L96 | MUSICOZY は公式サイトが見つからない | 確認済み(見つからない) | 検索結果は小売とレビューのみ | なし(記事は「型の例」として扱っており妥当) |
| 9 | L96, L102 | MUSICOZY は Bluetooth ヘッドバンド型。版ごとに電池時間・接続仕様が異なる | 確認済み(小売掲載で版ごとの食い違いあり) | https://www.newegg.com/p/0TH-03GV-000J4 ほか Newegg 掲載 | なし(数字は書いていない) |
| 10 | L120 | CozyPhones は公式サイトが見つからない | 誤り | https://cozyphones.com | 公式サイトがあると修正 |
| 11 | L120, L77, L134 | CozyPhones に有線版と無線版がある | 確認済み | https://cozyphones.com (CozyPhones 3.0: 有線・無線の両方) / https://www.walmart.com/ip/161775157 (有線 3.5mm) | 根拠に合わせて文言を整理 |
| 12 | L120 | 一部は横向き寝向けの形と説明されている | 未確認 | 公式・大手小売で確認できず | 削除 |
| 13 | L129, L80 | スピーカーを外して洗えるかは版による | 確認済み | cozyphones.com (3.0 はスピーカー取り外し可) / walmart 掲載(machine washable) | なし(「版ごとに確認」の表現で妥当) |
| 14 | L209, L211 | 大きな音を長時間聞くと聴力に影響しうる。耳鳴り・聞こえの変化があれば医師へ | 確認済み | https://www.nidcd.nih.gov/health/noise-induced-hearing-loss | なし(数字は書いていない) |
| 15 | L83, L153, L26 | 価格帯: ヘッドバンド=budget、A30=premium、Ozlo/A20=mid-range〜premium | 確認済み(相対表現として妥当) | 一般的な位置づけ(ヘッドバンドは低価格帯、A30 は睡眠イヤホンでも上位価格、Ozlo は上位、A20 は中位) | なし(金額は書いていない) |

集計: 確認済み 12 / 一部のモデルのみ 0 / 未確認 1 / 誤り 2 / 修正 2 箇所(L120 の CozyPhones 段落、L144 の A30 Special の文)

補足: 一般論の記述(横向き寝で耳が押される、通常のヘッドホンは大きすぎる等)は照合対象外。根拠の要る断定は見当たらなかった。
修正後、`check_amazon_policy` / `check_article` とも指摘 0 件。

## 人間確認として残すもの
- Amazon 確認(下のリスト参照)

## Amazon 確認リスト(人間用)

### sleep-headphones-for-side-sleepers

| 商品 | 検索リンク | 記事で前提にしていること(形・方式・機能) | 見つからない・ずれのときの対応 |
|---|---|---|---|
| MUSICOZY(Bluetooth ヘッドバンド) | https://www.amazon.com/s?k=MUSICOZY+sleep+headphones+bluetooth+headband&tag=quietrecover-20 | 布のヘッドバンドに薄型スピーカー、Bluetooth 無線、小さな操作ユニット付き。「型の例」として紹介 | 見つからなければ検索語を一般名(sleep headphones bluetooth headband)に寄せるか、同型の別ブランドを例に。ずれ(アイマスク型だけ等)は説明を直す |
| CozyPhones(薄型スピーカーのヘッドバンド) | https://www.amazon.com/s?k=CozyPhones+sleep+headphones&tag=quietrecover-20 | 薄く平らなスピーカー入りの布ヘッドバンド。有線版と無線版がある | 見つからなければ設計図どおり紹介数を2商品(MUSICOZY と A30)に減らす。有線版しか出なければ「無線版もある」の記述を外す |
| Soundcore Sleep A30(睡眠用イヤホン) | https://www.amazon.com/s?k=Soundcore+Sleep+A30&tag=quietrecover-20 | 横向き寝向けの小型イヤホン、ノイズ低減(ANC)、アプリ連携。Special 版もある | Special 版しか出なければそのままでよい(記事は両方に触れている)。A30 自体が出なければリンクを外し、earbuds 記事への内部リンクで代える |
| 一般検索(sleep headband headphones) | https://www.amazon.com/s?k=sleep+headphones+bluetooth+headband&tag=quietrecover-20 | ヘッドバンド型の一覧が出る | ずれがあれば検索語を調整 |

## 再確認(2026-12-13、Ozlo への差し替え後)

対象: src/posts/sleep-headphones-for-side-sleepers.md(Sleep A30 → Ozlo Sleepbuds 2 の差し替え分)。価格は書いていない。Amazon は開いていない。
情報源: ozlosleep.com(トップ、製品ページ、サポート・ブログの検索結果)、soundcore.com の Sleep A20 ページ。ozlosleep.com の製品ページは 429、Best Buy は応答なしで直接は読めず、検索結果の抜粋で確認。

| # | 主張(ozlo_swap.md の番号) | 判定 | 根拠 | 対応 |
|---|---|---|---|---|
| 1 | 睡眠用に設計された小型イヤホン(1) | 確認済み | ozlosleep.com「Designed for sleep first」「Ultra-small」。ブログに「earbuds designed for sleep」 | なし(「sleep-only」とは書いていない) |
| 2 | 耳から突き出さず低く収まる形(2) | 一部確認(言い回しが違う) | 公式は「Ultra-small. Soft. Low-profile... comfortable in your ear, even on your side」。「突き出さない」は公式にない | 公式の言い回しに合わせて修正 |
| 3 | ANC ではなくノイズマスキング、一部は物理的に遮る(3, 8) | 確認済み | ozlosleep.com「Soft, consistent sound and a passive seal cover unwanted noise」。Best Buy の商品名に noise masking | なし |
| 4 | イヤホン内で鳴るアラーム(4) | 確認済み | ozlosleep.com「Private alarm will only wake you up」。Best Buy 商品名「in-ear alarm」 | なし |
| 5 | 充電ケースで充電(5) | 確認済み | ozlosleep.com サポート「Smart Charging Case」(各イヤホンがケースに磁石で収まり充電) | 「昼間はケースに入れる」は根拠なしのため削り、「a charging case for the earbuds」に。「毎日充電」も「regularly」に弱めた |
| 6 | 価格帯 premium(6) | 確認済み(相対表現) | レビュー・販売ページで上位価格帯。金額は書いていない | なし |
| 7 | 機能はアップデートで変わり得る(7) | 対象外(断定回避の注意書き) | - | なし |
| 8 | 外の音を一部物理的に遮る(8) | 確認済み | 上記 3 の「passive seal」 | なし |
| 9 | Soundcore Sleep A20 は睡眠用イヤホン、ANC なし | 確認済み | https://www.soundcore.com/products/sleep-a20-sleeping-earbuds(passive、ANC なし、横向き寝向け) | なし |
| 10 | 比較表 4列目「小型で低く収まる」(A20 を含む列) | 一部確認 | A20 は横向き寝向けと公式にあるが「低く収まる」の表現はない | 「made for side sleepers」に修正 |

集計: 確認済み 7 / 一部確認(言い回し修正)2 / 対象外 1 / 未確認 0 / 誤り 0 / 修正 4 箇所(L144 形の説明、L144 ケースの説明、L156 毎日充電、比較表 L78)
修正後 `python3 scripts/build_review.py`: error 0 / warn 0(11本)。

人間確認として残すもの
- Amazon 確認(Ozlo Sleepbuds 2 の検索結果。確認済みと聞いている)
- Ozlo 公式の製品ページ(ozlosleep.com/products/sleepbuds)を目視で一度確認(今回は読み込み制限で検索抜粋のみ。ケースの電池容量など数字は記事に書いていないので影響は小さい)
