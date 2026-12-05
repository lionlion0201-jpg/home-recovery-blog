# 04 ファクトチェック 1件目(2026-12-05)

## ファクトチェック結果: red-light-therapy-vs-sauna-blanket

対象: `src/posts/red-light-therapy-vs-sauna-blanket.md`(設計図 `03_architect_1.md`)
注: メーカー公式ページは WebFetch が 429(アクセス過多)で開けなかったため、公式ドメインに絞った WebSearch の抜粋で照合した。Amazon は開いていない。

| # | 行 | 主張(要約) | 判定 | 根拠URL | 対応 |
|---|---|---|---|---|---|
| 1 | L30, L51 | 赤色光パネルは熱をほとんど出さない | 確認済み | https://www.fda.gov/media/164417/download (FDA 光線療法機器の指針案: non-heating dose) | なし |
| 2 | L65 | ブランケットは長袖・長ズボンを勧めるメーカーが多い | 確認済み | https://higherdose.com/products/infrared-sauna-blanket (long-sleeved shirt, pants, socks を推奨) | なし |
| 3 | L88, L277 | ドアに掛けられるパネルがある/スタンドで立てるパネルがある | 確認済み | https://platinumtherapylights.com/pages/faq (over the door hanging kit) / https://hoogahealth.com/products/hooga-300w-red-and-near-infrared-light-therapy-panel (kickstand) | なし |
| 4 | L107 | 自動オフ機能を確認する | 確認済み | https://higherdose.com/blogs/news/introducing-the-hd-infrared-sauna-blanket (1時間で自動オフ) | なし(本文は一般的な確認項目のまま) |
| 5 | L111, L236 | ペースメーカー等の植込み機器に警告がある説明書がある | 確認済み | https://www.sunlighten.com/contraindications/ (他社の禁忌) ※HigherDOSE の説明書にペースメーカーの記載は見つからず | なし(「Some manuals」の表現で正確) |
| 6 | L115 | 多くのメーカーがゴーグルを「推奨」 | 誤り(一部) | https://platinumtherapylights.com/pages/faq / https://hoogahealth.com/pages/faq (どちらもゴーグル同梱だが「必須ではない」) | "recommend" → "include" に修正 |
| 7 | L117, L246 | 光に敏感になる薬・塗り薬は医師・薬剤師に確認 | 確認済み | https://www.skincancer.org/risk-factors/photosensitivity/medications/ / 各メーカーの禁忌(Philips 等) | なし |
| 8 | L124, L140 | HigherDOSE Infrared Sauna Blanket は現行品・premium・折りたたみ収納 | 確認済み | https://higherdose.com/products/infrared-sauna-blanket | なし(V4 表記は記事に無い) |
| 9 | L128 | HigherDOSE は「最も広く知られた名前の一つ」「まとめ記事によく出る」 | 未確認 | 公式の情報源なし(公式の Best-Selling は自社の宣伝文句) | 削除し「自社サイトと他の小売店で販売」に置換 |
| 10 | L135 | HigherDOSE は主に自社サイトで販売 | 誤り | https://www.sephora.com/product/P508197 / https://www.ulta.com/p/infrared-sauna-blanket-pimprod2060400 ほか Dermstore・Bluemercury でも販売 | 「主に自社サイト」を削除。Amazon 掲載の有無は不明のまま |
| 11 | L133 | 汗の拭き取りが必要・メーカーの手入れ方法に従う | 確認済み | https://higherdose.com/products/infrared-sauna-blanket (冷めてから拭く) | なし |
| 12 | L148 | Hooga HG300 は小型で、エントリー機として「よく挙がる」 | 一部未確認 | https://hoogahealth.com/products/hooga-300w-red-and-near-infrared-light-therapy-panel | 小型・現行品は確認。「よく挙がる」を削除 |
| 13 | L148 | Hooga は赤色光と近赤外線(660/850nm) | 確認済み | 同上 | なし |
| 14 | L148, L186 | HG300 は机・棚・スタンドに置ける | 確認済み | 同上(卓上型・キックスタンド内蔵。ドア掛けキットは HG500 以上のみ) | なし(記事はドア掛けと書いていない) |
| 15 | L153 | タイマー・ゴーグルの有無は商品ページで確認 | 確認済み | 同上(5/10/15分タイマー、ゴーグル同梱) | なし(確認を促す表現のままで誤りではない) |
| 16 | L166 | PlatinumLED は「この分野でよく知られたブランド」「入門機からの上位という位置づけ」 | 未確認 | https://platinumtherapylights.com/products/biomax-rlt | 「BIOMAX シリーズの mid-range」「HG300 より大きい」(19×9インチ vs 12.2×8.2インチ)に置換 |
| 17 | L168, L186 | BioMax 300 のスタンド・取付金具は同梱か別売か確認/壁・ドア・スタンド | 確認済み | https://platinumtherapylights.com/products/biomax-mounting-systems (ドアフック同梱、スタンド・壁ブラケットは別売) | なし |
| 18 | L232-238 | 心臓・血圧・妊娠・飲酒後は医師に相談/使わない | 確認済み | https://www.health.harvard.edu/heart-health/saunas-and-your-health / https://pubmed.ncbi.nlm.nih.gov/11165553/ / HigherDOSE 説明書(妊娠・授乳中は不可) | なし |
| 19 | L240 | sauna blanket は「一般に子ども向けではない」 | 未確認 | 公式の情報源で見つからず | 「子ども・高齢の方は説明書の案内を確認し医師に相談」に弱めた |
| 20 | L250-251 | 皮膚がん歴・がん治療中は医師に相談 | 確認済み | 光線療法機器メーカーの禁忌(例: https://cdn.shopify.com/s/files/1/0622/2050/1160/files/Kandyway_Light_Therapy_Mask_Contraindication.pdf ) | なし |
| 21 | 内部リンク | 5本のリンク先が存在し公開済み | 確認済み | src/posts/ 内に5本とも存在、check_article で error なし | なし |

集計: 確認済み 15 / 一部のモデルのみ 0 / 未確認 4(#9, #12, #16, #19) / 誤り 2(#6, #10) / 修正 6 箇所(L115, L128, L135, L148, L166, L240)

修正後チェック: `scripts/review_lib.py` の `check_article`(公開予定日 2026-12-08 で仮実行)で error・warn ともに 0 件。

## 人間確認として残すもの
- Amazon 確認(下の「Amazon 確認リスト(人間用)」参照)
- HigherDOSE の説明書の禁忌(ペースメーカー・金属インプラントの記載の有無)は全文を確認できなかった。記事は「Some manuals」「ask your doctor」の書き方なので公開の妨げにはならない
- ブランド直販の ASP 案件(HigherDOSE / Hooga / PlatinumLED)の有無は未確認(設計図の要対応2のまま)

## Amazon 確認リスト(人間用)

amazon.com の配送先を米国の郵便番号(例: 10001)にしてから開くこと。広告(Sponsored)を除いた上位で判定する。

| 商品 | 検索リンク | 記事で前提にしていること(形・方式・機能) | 見つからない・ずれのときの対応 |
|---|---|---|---|
| HigherDOSE Infrared Sauna Blanket | https://www.amazon.com/s?k=HigherDOSE+Infrared+Sauna+Blanket&tag=quietrecover-20 (記事 L141, L197, L289) | 寝袋型の赤外線サウナブランケット、premium、折りたたみ収納、HigherDOSE 本体(類似品・他社品ではない) | **Amazon に無い・正規販売元でない場合**: 記事はもともと「Amazon listing may or may not be available」と書いているため、3か所のリンクを外す案と、Sun Home Saunas または HEALiX のサウナブランケットに差し替える案(設計図の次点)のどちらかを選ぶ。差し替える場合は商品紹介文を書き直しファクトチェックをやり直す |
| Hooga HG300 | https://www.amazon.com/s?k=Hooga+HG300+Red+Light+Therapy&tag=quietrecover-20 (記事 L159, L198, L290) | 小型の卓上パネル、赤色光+近赤外線、budget〜mid-range | 見つからない場合: Hooga の別の小型パネル(HG200 など)ではなく、設計図に沿って記事内の budget 枠を見直す(差し替え先は設計図に未指定のため進行役が決める)。ずれ(大型パネルばかり出る)の場合は検索語を「Hooga HG300」に絞る |
| PlatinumLED BioMax 300 | https://www.amazon.com/s?k=PlatinumLED+BioMax+300&tag=quietrecover-20 (記事 L177, L199, L291) | BIOMAX シリーズの中型パネル、mid-range、壁・ドア・スタンドに設置 | 見つからない場合: Mito Red MitoPRO+ シリーズ(設計図の次点)に差し替え。旧型「BIO 300」(BIOMAX ではない)が出る場合は「ずれ」として報告 |
