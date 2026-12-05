## ファクトチェック結果(追加確認): quiet-air-purifier-for-bedroom

実施日: 2026-12-05。前回(2026-11-23、`../04_factcheck_quiet-air-purifier-for-bedroom.md`)の「人間確認として残すもの」のうち3件を公式情報で調べ直した。WebFetch は cowaymega.com・blueair.com とも 429 だったため、内蔵ブラウザで公式ページを直接開いて本文を読んだ(Cookie は必須以外を拒否)。Blueair の取扱説明書 PDF は Blueair サポートページのリンクから取得して本文を確認した。Amazon は開いていない。

人間の確認結果(Amazon): Coway AP-1512HH は新品が売られているように見えた、との報告を受領。

| # | 行 | 主張(要約) | 判定 | 根拠URL | 対応 |
|---|---|---|---|---|---|
| 1 | L147 | Coway 米国公式ストアで AP-1512HH を販売中(確認日) | 確認済み(2026-12-05。商品ページに ADD TO CART が有効、Black・White とも available=true) | https://cowaymega.com/products/mighty-ap-1512hh | 日付を November 23 → December 5, 2026 に更新 |
| 2 | L167 | Blueair 公式ページ同士で CADR・部屋の広さ・フィルター寿命の数字が食い違う | 確認済み(食い違いあり。下の内訳) | 下の内訳 | 本文はそのまま |
| 3 | L165 | Night mode は最弱の風量+ランプ減光。どこまで暗くなるか | 確認済み(「fully dimmed」まで。完全に消えるとは書かれていない) | 取扱説明書 PDF https://cdn.shopify.com/s/files/1/0881/6030/5438/files/Blue_Pure_311i_Max_User_Manual_-_English_10.3.24.pdf ("Lowest fan speed and fully dimmed lights.")/FAQ https://www.blueair.com/blogs/blue-pure-max/what-are-the-different-airflow-speeds-available-with-the-blue-pure-max ("the LEDs on the air purifier are fully dimmed") | 「documentation ... dimmed lights」「Check the current manual for how dark it gets」を「manual ... "fully dimmed" lights」「The manual doesn't say whether the lights switch off completely」に修正 |
| 4 | L169, L95, L173 | イオン機能(HEPASilent の帯電)を利用者が切れるかは確認できない | 未確認(説明書にイオン機能・帯電の操作の記載なし。FAQ・商品ページは HEPASilent を「electrostatic and mechanical filtration」と説明するのみで、オン・オフの記載なし) | 取扱説明書 PDF(上記)/https://www.blueair.com/blogs/blue-pure-max(FAQ)/https://www.blueair.com/products/blue-pure-311i-max | 現状の弱めた書き方のまま |

### #2 の内訳(Blueair 311i Max の数字の食い違い)
- **推奨部屋サイズ**: 商品ページの仕様表・FAQ は 439 ft²(ACH 4.8)/同じ商品ページのページタイトルは「Smart Purifier for 465 ft²」/同じ商品ページのメタ説明は「room size: 387 ft²」/ブログ「How to Choose an Air Purifier by Room Size」は「rated for 387 sq ft」
  - https://www.blueair.com/products/blue-pure-311i-max
  - https://www.blueair.com/blogs/news/the-complete-guide-to-selecting-an-air-purifier-based-on-room-size
- **CADR**: 商品ページの仕様表は Pollen 365 / Dust 314 / Smoke 283 cfm/上記ブログは「250 cubic feet of air every minute」(花粉・ほこり・煙)
- **1時間あたりの処理面積(参考)**: 同じ商品ページ内で「2,207 ft² in 1 hour」と「2,107 ft² in 1 hour」が併記
- **フィルター寿命**: 商品ページ FAQ・交換フィルターのページ FAQ は「up to 9 months」/交換フィルターのページの特長欄は「6 month filter lifetime」/取扱説明書は「between 6 and 9 months」
  - https://www.blueair.com/products/f3max-replacement-pac-filter-for-311i-max-1
- 補足: 商品ページには「CADR and room size values have been updated to meet new DOE standards ... You may notice slight differences versus product packaging」との注記がある。商品ページの仕様表の数字(439 ft²・365/314/283 cfm)が最新の可能性は高いが、同じページ内でも 465・387 ft² が残っているため、指示どおり数字は載せずに据え置いた

集計: 確認済み 3(#1・#2・#3) / 一部のモデルのみ 0 / 未確認 1(#4) / 誤り 0 / 修正 2 箇所(L147・L165)

修正後の確認: `scripts/review_lib.py` の check_article・check_amazon_policy とも指摘なし(error・warn 0)。Amazon リンク 10 本すべて tag=quietrecover-20 付き。$ 表記 0。フロントマター・アフィリエイトリンク・CTA ボックス・免責・内部リンクは変更していない。

## 人間確認として残すもの
- Amazon 確認(サイクルログのリスト参照)。Coway AP-1512HH は確認済みとの報告あり。Levoit Core 300S-P・Blueair Blue Pure 311i Max は報告を受けていない
- Blueair のイオン機能(HEPASilent の帯電)を利用者が切れるか(公式の説明書・FAQ に記載なし。必要なら Blueair サポートへの問い合わせで確認)
- Levoit Core 300S-P の ENERGY STAR 認証(前回から据え置き。記事からは削除済み)
