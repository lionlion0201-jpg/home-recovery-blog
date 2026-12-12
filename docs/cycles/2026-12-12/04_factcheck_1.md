# 04 ファクトチェック 記事1(2026-12-12)

## ファクトチェック結果: whoop-vs-apple-watch-sleep-tracking

対象: `src/posts/whoop-vs-apple-watch-sleep-tracking.md`(行番号は修正前のもの)
注: whoop.com の公式ページは WebFetch では 403(読み込み拒否)だった。Whoop の項目は、検索で出た whoop.com / support.whoop.com のページの抜粋と、Whoop の公式プレスリリース(Business Wire)をもとに判定した。Amazon は開いていない。

**重要: Apple Watch の現行品は Series 12 / Ultra 4 / SE 3 になっている**(2026-09-09 発表)。設計図の Series 11 / Ultra 3 は1世代前。本文の世代名は外した。CTA のリンク(URL・リンク文字)は触らないルールのため、Series 11 / Ultra 3 のまま残っている(下の「人間確認」1)。

| # | 行 | 主張(要約) | 判定 | 根拠URL | 対応 |
|---|---|---|---|---|---|
| 1 | L36 | Apple Watch の設定と睡眠履歴の確認には iPhone が必要 | 確認済み | https://support.apple.com/en-us/108906 / https://www.apple.com/watch/compare/ | なし |
| 2 | L34 | 睡眠ステージ(REM・Core・Deep)を推定し、iPhone のヘルスケアアプリで見られる | 確認済み | https://support.apple.com/en-us/108906 | なし |
| 3 | L34 | 就寝時に「Sleep mode」に切り替わる | 確認済み(公式名は Sleep Focus) | https://support.apple.com/en-us/108906 | 「Sleep Focus」に言い換え |
| 4 | L34 | ソフトのバージョンにより睡眠スコアがある | 確認済み(watchOS 26 で追加) | https://support.apple.com/guide/watch/view-your-sleep-score-apded441a669/watchos / https://support.apple.com/en-us/123002 | なし |
| 5 | L34 | 睡眠時無呼吸の兆候の通知は対応モデルのみ | 一部のモデルのみ(Series 9 以降・Ultra 2 以降・SE 3。18歳以上、診断済みの人は対象外) | https://support.apple.com/en-us/120031 | 既に "on supported models" の形なので変更なし |
| 6 | L46 | 比較表の見出し「Apple Watch Series 11」 | 誤り(現行は Series 12。Series 11 は購入欄のない旧モデル扱い) | https://www.apple.com/watch/compare/ | 見出しを「Apple Watch」に(設計図の「世代名は古くなる」方針にも合う) |
| 7 | L48 | Whoop は別売りの装着方法がある | 未確認(公式ページを開けず) | - | "band and wear options vary" に弱めた |
| 8 | L50, L73 | Apple Watch は本体が厚い / Whoop は細く軽い布バンド | 未確認(厚さの比較・標準バンドの素材を公式で確認できず) | - | 「画面のあるケース」「画面なし、装着感はバンド次第」に弱めた |
| 9 | L51 | Apple Watch のバッテリーは約1日、多くの人は毎日充電 | 確認済み(Series 12 は最大24時間、SE 3 は最大18時間。Ultra 4 は最大50時間) | https://www.apple.com/watch/compare/ | Ultra は例外のため "on standard models" を追加 |
| 10 | L51, L83 | Whoop は1回の充電で数日 | 誤り(過小。公称は約14日) | https://support.whoop.com/s/article/Battery-Pack-and-Charging-Common-Questions / https://www.businesswire.com/news/home/20250508546933/en | 「約14日(Whoop の目安)」に修正 |
| 11 | L52, L83, L136 | Whoop は付け替え式のバッテリーで着けたまま充電できる | 一部のモデルのみ(Wireless PowerPack なら着けたまま。Basic Charger は外して充電。どちらが付くかは会員プラン次第) | https://support.whoop.com/s/article/Battery-Pack-and-Charging-Common-Questions / https://www.businesswire.com/news/home/20250508546933/en | 充電器によって違う旨に修正。L136 に "(with the Wireless PowerPack)" を追加 |
| 12 | L53, L102 | Apple Watch の睡眠記録に会員費は不要 | 確認済み(睡眠機能は標準の Sleep アプリ・ヘルスケアで提供) | https://support.apple.com/en-us/108906 | なし |
| 13 | L53, L104, L187 | Whoop は会員制で、会員がアプリとデータへの入口 / 本体は会員に含まれる | 確認済み(One・Peak は Whoop 5.0、Life は Whoop MG が付く) | https://whoop.com/us/en/membership/(検索抜粋)/ https://www.businesswire.com/news/home/20250508546933/en | なし |
| 14 | L55, L91 | Whoop は振動アラームで起こせる | 確認済み(Sleep Planner の Wake Alarm) | https://support.whoop.com/s/article/Sleep-Coach-with-Wake-Alarm?language=en_US | なし |
| 15 | L56, L104 | Whoop は「最初の支払いが少なく、あとは月額」 | 未確認(会員は年単位の支払いもあり、本体代が別にあるわけではない) | https://www.businesswire.com/news/home/20250508546933/en | 「本体は会員に含まれ、使う間ずっと費用が続く」に修正 |
| 16 | L104 | 会員が切れると単体では睡眠記録に使えない | 未確認 | - | 「会員が終わったときの扱いは Whoop の会員規約で確認」に弱めた |
| 17 | L40, L114 | Whoop は Sleep・Recovery(%)・Strain が軸。活動量が多い日は必要な睡眠量の提案が増える | 確認済み | https://support.whoop.com/s/article/WHOOP-Recovery?language=en_US / https://www.whoop.com/us/en/thelocker/how-much-sleep-do-i-need/ | なし |
| 18 | L81 | 最近のモデルは充電が比較的速い | 確認済み(Series 12 は約30分で80%) | https://www.apple.com/watch/compare/ | なし |
| 19 | L85, L142 | Ultra はバッテリーが長く、大きく重く、premium 帯 | 確認済み(Ultra 4: 最大50時間、49mm・約63g) | https://www.apple.com/watch/compare/ | なし |
| 20 | L140 | 見出し「Apple Watch Ultra 3」 | 誤り(現行は Ultra 4) | https://www.apple.com/watch/compare/ | 見出しを「Apple Watch Ultra」に |
| 21 | L142 | budget 帯の Apple Watch SE がある | 確認済み(SE 3 が現行) | https://www.apple.com/apple-watch-se-3/specs/ | なし |
| 22 | L89 | Sleep Focus は画面を暗くし、通知を止め、手首を上げても点かないようにする | 未確認(公式は「画面を消し、気が散るものを減らす。許可した人・アプリは通知できる」。手首を上げたときの挙動は書かれていない) | https://support.apple.com/en-us/108906 / https://support.apple.com/en-me/guide/watch/apd830528336/watchos | 公式の説明の範囲に修正 |
| 23 | L138 | Whoop は Android でも使える | 確認済み | https://support.whoop.com/s/article/WHOOP-App-Minimum-Software-Requirements | なし |
| 24 | L17, L179 | 公表された比較では、どちらが正確とも言い切れない | 未確認(根拠の資料を示せない) | - | 該当の一文・一節を削除 |
| 25 | L120, L191 | どちらも睡眠障害の診断用ではない。通知は医師に相談するきっかけ | 確認済み(Apple: 無呼吸通知は「診断・治療を目的としない」。FDA は無呼吸のリスクを知らせる市販機器として 510(k) で認可) | https://support.apple.com/en-us/120031 / https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K240929 | なし(Whoop 側の公式文言は 403 で未取得。書き方が慎重なので残した) |
| 26 | L183 | ほとんどの Apple Watch は1日1回ほど充電が要る。Ultra なら楽になる | 確認済み | https://www.apple.com/watch/compare/ | なし |
| 27 | L46 他 | Whoop 5.0 は現行品 | 確認済み(後継機の発表なし。2026年の発表はバンド等の付属品) | https://www.whoop.com/us/en/press-center/whoop-introduces-navigator-a-new-band-built-to-explore/ | なし |
| 28 | L63, L95, L199 | CTA の Amazon 検索が Series 11 / Ultra 3 | 誤り(1世代前。Amazon に在庫がある可能性はある) | https://www.apple.com/watch/compare/ | リンクは触らないルールのため未修正。人間確認へ |

集計: 確認済み 16 / 一部のモデルのみ 2 / 未確認 6 / 誤り 4 / 修正 16 箇所

機械チェック(修正後): `check_amazon_policy` 0件、`check_article` 0件(公開予定日あり・なしの両方で確認)

## 人間確認として残すもの
1. **CTA の世代名が古い**: リンク(L63・L199 の Series 11、L95 の Ultra 3)は1世代前のモデル。差し替え案は検索語を `Apple+Watch+Series+12` / `Apple+Watch+Ultra+4` に変え、リンク文字も合わせること。リンクの変更はファクトチェッカーの範囲外なので、ディレクター判断で人間かレビュワーが直す
2. Amazon 確認(下のリスト参照)。特に Whoop が Amazon で買えるか
3. Whoop の紹介プログラム(アフィリエイト)の有無と規約(設計図の要対応1。未調査)
4. Whoop の公式ページ(whoop.com)は読み込みを拒否されたため、Whoop の項目は検索結果の抜粋と公式プレスリリースで判定した。気になる場合は whoop.com/membership を自分のブラウザで一度見ておく

## Amazon 確認リスト(人間用)

`python3 scripts/list_amazon_links.py` の結果より。配送先を米国の郵便番号(例: 10001)にしてから開く。

| 商品 | 検索リンク | 記事で前提にしていること(形・方式・機能) | 見つからない・ずれのときの対応 |
|---|---|---|---|
| Apple Watch Series 11(L63・L199) | https://www.amazon.com/s?k=Apple+Watch+Series+11&tag=quietrecover-20 | 画面つきの標準サイズのスマートウォッチ。睡眠記録に会員費不要。iPhone が必要 | 現行は Series 12。Series 11 が出ない・旧在庫だけなら、検索語を `Apple+Watch+Series+12` にしてリンク文字も「See Apple Watch Series 12 on Amazon」に差し替え |
| Apple Watch Ultra 3(L95) | https://www.amazon.com/s?k=Apple+Watch+Ultra+3&tag=quietrecover-20 | 標準モデルよりバッテリーが長い大きめのモデル(premium 帯) | 現行は Ultra 4。検索語を `Apple+Watch+Ultra+4` にしてリンク文字も合わせる。どちらも出なければ CTA2 を削除(本文は "Ultra line" の表現なのでそのまま使える) |
| Whoop 5.0(L64・L200) | https://www.amazon.com/s?k=whoop+5.0&tag=quietrecover-20 | 画面のないバンド。会員(12か月など)とセットの販売。Android でも使える | 報道では Amazon で「Whoop 5.0 + 12か月会員」のセットが売られていたが、Whoop 自身の出品かは未確認。上位に Whoop 公式(または正規)の出品が無い・第三者の転売だけなら、CTA の Whoop 側の行を削除し、本文の "check Whoop's official site" の案内に任せる(公式サイトへのリンクを入れる場合は非アフィリエイトの通常リンクにし、"listings on Amazon" の文言は使わない) |
| Whoop band(L146) | https://www.amazon.com/s?k=whoop+band&tag=quietrecover-20 | Whoop 本体(会員セット)の掲載 | 付け替え用バンドやほかの商品だけが出る場合は「ずれ」。検索語を `whoop+5.0` にそろえるか、上と同じく CTA3 を削除して公式サイトでの確認の案内にする |

## 追記(進行役、2026-12-12)
- 人間確認1の対応として、Apple Watch の購入リンク3か所を世代名なしにした(検索語 `Apple+Watch` / `Apple+Watch+Ultra`、リンク文字 "See Apple Watch listings on Amazon" / "See Apple Watch Ultra listings on Amazon")。tag=quietrecover-20 と rel は維持。本文は世代名を外し済みのため、記事内に Series 11 / Ultra 3 は残っていない。週末の Amazon 確認では、検索結果の先頭に現行品(Series 12 / Ultra 4)が出るかだけを見る。
