# ファクトチェック追補(2026-12-05)

対象: 2026-11-21 サイクルの下書き2本。人間の確認結果を反映し、前回「未確認」「人間確認」で残った項目を公式情報で調べ直した。
Amazon は開いていない(人間が撮った Ekrin B37 の Amazon 商品ページ画像 `ekrin_b37_attachments_amazon.png` を Read で確認したのみ)。

情報源の状況:
- therabody.com(US)は WebFetch で 429 だったため、内蔵ブラウザで US 商品ページを直接表示して確認した。US 向けの Relief FAQ(/blogs/theragun-faq/relief)は 404
- support.withings.com・withings.com は前回 403 だったが、今回は内蔵ブラウザで本文を読めた
- store.google.com(US)・sleepal.ai は内蔵ブラウザで確認
- 価格は記事に入れていない

## ファクトチェック結果: quiet-massage-gun-for-apartments

| # | 行 | 主張(要約) | 判定 | 根拠URL | 対応 |
|---|---|---|---|---|---|
| 1 | L77, L100 | B37 のアタッチメントは4種: flat / bullet / round / fork | 確認済み(Ekrin の Amazon 商品ページ画像。人間が確認) | docs/cycles/2026-11-21/followup/ekrin_b37_attachments_amazon.png("4 Interchangeable Attachments: Flat / Bullet / Round / Fork") | 表を "4: flat, bullet, round, fork (per Ekrin's Amazon listing)" に。本文に4種と出典を戻した |
| 2 | L100, L107 | B37 の round は "low-impact silicone for sore and sensitive areas" | 確認済み(同上の画像) | 同上 | 本文に追加。L107 の「確認できなかった」を「listing は round を low-impact silicone と説明。柔らかさは書いていないので listing を確認」に修正 |
| 3 | L129 | Bantam のクッション型ヘッドは確認できない | 未確認(変更なし) | — | "As with the B37" が B37 側の修正と矛盾するため削り、"We couldn't confirm the Bantam includes one" に |
| 4 | L79, L144 | Relief 1.37 lbs | 確認済み | https://www.therabody.com/products/theragun-relief-navy(Specifications: "Weight: 1.37 lbs") | なし |
| 5 | L79, L144 | Relief 電池 around 120 minutes | 確認済み | 同上("Battery Life: 120 minutes")、取扱説明書 https://resources.fitshop.com/pdf/theragun/Relief/Theragun%20Relief%20Manual.pdf("approximately 120 minutes") | なし |
| 6 | L79, L144 | Relief USB-C 充電 | 確認済み | US 商品ページ What's Included("USB-C charging cable")、取扱説明書 | なし |
| 7 | L79, L144 | 3 speeds (low, medium, high)、1ボタン | 確認済み | US 商品ページ("simple one-button control"、"toggle between 3 massage speeds")、取扱説明書("three speeds (low, medium, and high)") | なし |
| 8 | L79, L144 | 付属 3種: Standard Ball / Dampener / Thumb | 確認済み | US 商品ページ("3 massage attachments: Standard Ball, Dampener, Thumb") | なし |
| 9 | L79, L142 | 10mm("Comfortable 10mm") | 確認済み(Therabody 公式 FAQ。US 商品ページ本文には数字なし) | https://tw.therabody.com/en/blogs/theragun-faq/relief 、補助: Best Buy US 商品ページ(検索抜粋で 10mm) | なし |
| 10 | L53, L79, L140 | "whisper-quiet for a distraction-free treatment" | 確認済み(Therabody 公式 FAQ。US 商品ページ本文にはこの文言なし) | https://tw.therabody.com/en/blogs/theragun-faq/relief | なし(記事は「FAQ が説明」と書いており正確) |
| 11 | L79 | Relief の保証 | 確認済み(US: 1年) | US 商品ページ("1-Year Limited Warranty"、Specifications "Warranty: 1-year warranty") | 表の "Check the current listing" → "1-year limited warranty" |
| 12 | L151 | アプリ対応の情報が食い違う | 確認済み(US 商品ページの比較表は Bluetooth 接続の行があるが機種ごとの有無が本文から読めず、公式 FAQ は "not Bluetooth enabled") | US 商品ページ、tw FAQ | なし(記事は断定していない) |

集計: 確認済み 11 / 一部のモデルのみ 0 / 未確認 1 / 誤り 0 / 修正 5 箇所(表2セル、本文 L100・L107・L129)

## ファクトチェック結果: non-wearable-sleep-tracker

| # | 行 | 主張(要約) | 判定 | 根拠URL | 対応 |
|---|---|---|---|---|---|
| 1 | L162, L171 | Sleep Sensing は Nest Hub (2nd gen) のみ。1st gen と Nest Hub Max は非対応 | 確認済み | https://support.google.com/googlenest/answer/10357290("Sleep Sensing is only available on Nest Hub (2nd gen)")、https://store.google.com/us/product/nest_hub_sleep_sensing?hl=en-US の FAQ「Will Sleep Sensing work with my Nest Hub (1st gen) or Nest Hub Max?」→ "No, Sleep Sensing is specifically designed to work with the second-gen Nest Hub." | L162 を「Google says Sleep Sensing is only available on the Nest Hub (2nd gen) and doesn't work with the 1st gen Nest Hub or the Nest Hub Max」に |
| 2 | L83, L160 | Google 米国ストアで全色在庫切れ | 確認済み(2026-12-05) | https://store.google.com/us/config/nest_hub_2nd_gen?hl=en-US(Chalk / Charcoal / Mist / Sand すべて "Out of stock")、Sleep Sensing ページも "Out of stock" | 「at the time of writing … every color」→「when we checked on December 5, 2026 … out of stock in all four colors」(2箇所) |
| 3 | L173 | Nest Hub の Amazon リンク | —(人間の確認で 2nd gen が出ないと判明) | — | 指示どおりリンクの文ごと削除。「すでに持っている人向け」の説明・見出しは残した |
| 4 | L81, L160, L218, L243 | Sleep Sensing は無料の preview、将来 Fitbit / Google Health の有料プランに入る可能性 | 確認済み(2026-12-05 時点でも preview) | support.google.com/googlenest/answer/10357290("Enjoy a preview of Sleep Sensing at no extra charge"、"Fitbit and Google Health Premium experiences in the future")、Google Store Sleep Sensing ページ脚注(同文) | L160 に "As of that date" を加えた。他は変更なし |
| 5 | L79, L102 | Withings 対応 OS: iOS 16+ / Android 12+ | 一部食い違い(公式ページ同士で不一致) | https://support.withings.com/hc/en-us/articles/4411183431313("iOS 16 or later / Android 12.0 or later")、https://www.withings.com/en-us/products/sleep の仕様欄は "iOS 16 and above / Android 9.0 and above" と "iOS 18 and higher / Android OS 12 and higher" が併記 | 表を "iOS or Android (check the current minimum version)" に。本文は「公式ページで最低バージョンが揃っていない(U.S. サポートは iOS 16・Android 12)ので確認を」に |
| 6 | L67, L79 | 対応マットレス(spring/latex/foam/memory foam)、厚さ 4〜15 インチで試験、ウォーターベッド・エアベッド非推奨、振動マットレス非推奨、すのこには板/段ボール | 確認済み(今回は U.S. 専用ページで確認) | https://support.withings.com/hc/en-us/articles/4411156111761-Sleep-U-S-Bed-and-Mattress-Compatibility | なし |
| 7 | L67 | 可動ベッド(adjustable base)について公式の記述は見つからない | 誤り(U.S. ページに記述あり) | 同上("Is it possible to use the Sleep with a bed that can be elevated…? Yes it is. … there is a risk for the device to slip a bit in time.") | 「使えるが、時間がたつと少しずれるおそれがあると Withings は書いている」に修正 |
| 8 | L61, L79, L102, L119, L192 | Withings は1枚で1人 | 確認済み(今回は公式で確認) | https://support.withings.com/hc/en-us/articles/13950228215569 ("Sleep can only track the sleep of one person")、https://support.withings.com/hc/en-us/articles/4411156165905 | L61 を "Withings says one pad tracks one person" に(出典を公式に戻した) |
| 9 | L114, L125, L218 | Withings+ なしでも履歴とトレンドが見られる | 確認済み | https://www.withings.com/en-us/products/sleep FAQ("No, you'll always have free, unlimited access to your sleep history and trends in the Withings app") | なし |
| 10 | L54, L79, L102 | 電源アダプタでコンセント給電 | 確認済み(公式に "Sleep has no battery") | https://support.withings.com/hc/en-us/articles/4411175538705 | なし(記事は「バッテリーなし」とは書いていないので足さない) |
| 11 | L110, L122 | U.S. 版は CPAP 使用中について未試験 | 確認済み | https://support.withings.com/hc/en-us/articles/4411156078609("Sleep has not been yet tested for use during CPAP treatment") | なし |
| 12 | L140 | 購入に含まれるサブスク期間がどのプランか | 確認済み(Sleepal 公式ストアでは AI+ の1年無料トライアル) | https://sleepal.ai/cart(カート内 "1 Year Sleepal AI+ Plan / free trial / Free") | 「Sleepal 公式ストアでの購入には AI+ の1年無料トライアルが付く。購入先で同じか確認を」に修正 |
| 13 | L80 | Sleepal の電源アダプタ | 確認済み(付属。国により仕様が異なる) | https://sleepal.ai/home What's in the Box("Power Adapter × 1 (varies by destination country)") | なし |
| 14 | L138 | Apple Health / Google Health Connect 対応 | 一部条件付き(トップは「連携できる」、プラン比較表では "Apple Health & Google Fit Integration" が AI+ 側の項目) | https://sleepal.ai/home | 「プラン比較表では健康アプリ連携が AI+ 側に置かれている」と括弧で注記 |
| 15 | L138 | Matter で Apple Home / Google Home、2.4/5 GHz、iOS 16.4+ / Android 7.0+ | 確認済み | https://sleepal.ai/home("Connect Sleepal to Apple Home or Google Home with Matter"、仕様欄) | なし |

集計: 確認済み 12 / 一部のモデルのみ 0(公式ページ同士の食い違い・条件付き 2) / 未確認 0 / 誤り 1 / 修正 9 箇所(表1セル、表下の注1、本文 L61・L67・L102・L138・L140・L160・L162、Amazon リンク1本削除)

参考(記事は変えていない): Sleepal 公式 FAQ に "Sleepal tracks the person closest to the device, even if another person or a pet is on the bed" とある。表の Sleepal「People per device: Check with the maker」は、ディレクターが望めば「One (closest person), per Sleepal」に直せる(新しい主張を足さない方針のため今回は据え置き)。

## 全体の集計
確認済み 23 / 一部のモデルのみ 0(条件付き・食い違い 2) / 未確認 1 / 誤り 1 / 修正 14 箇所

## 機械チェック
- `scripts/review_lib.py` の `check_article`: 2本とも指摘なし(error 0 / warn 0)
- Amazon リンクはすべて `tag=quietrecover-20` 付き(massage gun 12本、sleep tracker 6本)。Nest Hub のリンクは削除済み
- フロントマター・CTA の構造・冒頭と末尾の免責・内部リンクは変更なし(diff で確認)

## 人間確認として残すもの
- Amazon 確認(サイクルログのリスト参照)。sleep tracker の Nest Hub 行はリンク削除済みなので、サイクルログの Amazon 確認リストからも外してよい
- Ekrin B37: 確認画像の商品ページが USB-C の現行版(v2)か(前回からの持ち越し)
