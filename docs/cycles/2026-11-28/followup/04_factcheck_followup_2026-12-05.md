# 04. ファクトチェック追加確認(2026-12-05): 11/28 下書き3本の「公開前の人間確認」項目

インプット: docs/agents/fact_checker.md、04_factcheck_1〜3.md、05_director_2.md、サイクルログ 2026-11-28.md「公開前の人間確認」
Amazon は開いていない(内蔵ブラウザ・WebFetch・別ブラウザのどれも)。価格は書いていない。行番号は修正前後で同じ(すべて1行内の書き換え)。

アクセスの状況(回避はしていない。代わりの公式情報源を使った):
- sunbeam.com: WebFetch 403。Wayback Machine(web.archive.org)のコピーを curl で取得。製品ページは本文がスクリプトで描画されるため、保存コピーに本文が入っていたのは Neck Renue だけ。寝具(Premium Quilted・Quilted Fleece・比較ページ)は2024年以降の保存コピーが無いか、本文が空
- mayoclinic.org: WebFetch 403。**Wayback の 2026-12-02 保存コピー(gzip を展開して本文を全文テキスト化)で本文を照合した**
- comfytemp.com・carex.com・verilux.com: WebFetch 429(時間を空けて再試行しても 429)。Wayback の保存コピーと、メーカーの公式 CDN(cdn.shopify.com の各社ストア)にある説明書 PDF を使った

## 主な情報源(本文を確認したもの)
- Mayo Clinic「Seasonal affective disorder treatment: Choosing a light box」(By Mayo Clinic Staff、March 30, 2022。Wayback 2026-12-02): https://www.mayoclinic.org/diseases-conditions/seasonal-affective-disorder/in-depth/seasonal-affective-disorder-treatment/art-20048298 (コピー: http://web.archive.org/web/20261202151435/https://www.mayoclinic.org/diseases-conditions/seasonal-affective-disorder/in-depth/seasonal-affective-disorder-treatment/art-20048298 )
- Carex Day-Light Classic Plus 製品ページ(Wayback 2026-09-18): https://carex.com/products/carex-day-light-classic-plus-light-therapy-sun-lamp (コピー: http://web.archive.org/web/20260918154822/https://carex.com/products/carex-day-light-classic-plus-light-therapy-sun-lamp?variant=30226595151977 )
- Carex Day-Light Classic Plus 取扱説明書(Model CCFDL93011、42-CCFDL93011_04 © 2025。製品ページからリンク): https://cdn.shopify.com/s/files/1/0240/6504/8681/files/2025.02.10_CCFDL93011_UserGuide_04_02102025.pdf
- 参考(旧版): LED 版 https://cdn.shopify.com/s/files/1/0240/6504/8681/files/userguide-Daylight-Plus-LED.pdf / 蛍光管版(© 2014、10,000 と 7,000 lux) https://cdn.shopify.com/s/files/1/0240/6504/8681/files/dl93011-userguide.pdf
- Verilux 公式の説明書一覧ページ(Wayback 2025-11-17): https://verilux.com/pages/product-manuals → Luxe のリンク先 https://cdn.shopify.com/s/files/1/1452/7936/files/VT43_MAN_Rev3_web.pdf?8060 (2026-12-05 に取得、VT43_MAN_Rev3・© 2019、24ページ)
- Sunbeam Neck Renue 製品ページ(Wayback 2025-06-23・2025-07-12): https://www.sunbeam.com/pain-relief/neck-and-shoulder-pain/neck-renue-heat-wrap/SAP_2137638.html (コピー: http://web.archive.org/web/20250623152049/https://www.sunbeam.com/pain-relief/neck-and-shoulder-pain/neck-renue-heat-wrap/SAP_2137638.html )
- Bed Buddy Hot & Cold Wrap 注意タグ(Item BBF1998-12 = carex.com の1個売り「bed-buddy-microwaveable-neck-wrap」の品番。BBF1998-12_CautionTag_03): https://cdn.shopify.com/s/files/1/0240/6504/8681/files/BBF1998-12_CautionTag-03_6c0e55a5-33f1-4cf6-927e-5a37f7209e47.pdf?v=1716269516 (品番の対応は 1個売りページの Wayback 2019-12-13 コピーで確認: http://web.archive.org/web/20191213102157/https://carex.com/products/bed-buddy-microwaveable-neck-wrap )
- Comfytemp 首肩用の電子レンジ式パッド(2.82LB と書かれた別掲載。Wayback 2025-09-07): http://web.archive.org/web/20250907144259/https://comfytemp.com/products/comfytemp-microwave-heating-pad-for-neck-shoulder-neck-warmer-for-neck-pain-relief-cervical-fsa-hsa-eligible-2-82lb-wearables-adjustable-heated-neck-wrap-with-moist-heat-therapy-recovery-gifts
- UL「Electric blankets are cozy — are they safe?」(本文。日付表示なし): https://ul.com/insights/electric-blankets-are-cozy-are-they-safe

---

## 記事1: heated-mattress-pad-vs-electric-blanket

| # | 行 | 主張(要約) | 判定 | 根拠URL | 対応 |
|---|---|---|---|---|---|
| 1 | L73, L113 | Premium Quilted の Twin はコントローラー1つ(説明書の図)。記事は「confirm on the listing」付き | 未確認 | sunbeam.com 製品ページ(403。Wayback に本文なし)/ sunbeam.com 限定検索の要約は「MRU5S はデュアルコントローラー」とも読め、Twin 単体の記載は見つからず | 変更なし(すでに「説明書の図ではシングル、出品で確認」と弱めてある)。人間確認に残す |
| 2 | L74, L133 | Quilted Fleece の予熱は確認できない | 未確認(記事も「Not confirmed」と書いている) | sunbeam.com(403)/ sunbeam.ca の説明書一覧はカナダの型番(BSF9)のみ / 共通説明書は「selected models only」 | 変更なし |
| 3 | L32 | Sunbeam の比較ページが「熱の方向」で違いを説明、パッドは一か所で夜通し下から温める | 未確認(本文はスクリプト描画で、2022年の保存コピーにも本文なし。根拠は検索の要約のみ) | https://www.sunbeam.com/Heated-Mattress-Pad-vs-Heated-Blanket.html | Sunbeam の名前と「through the night」を外し、カテゴリ一般の説明(パッドは下から、毛布は上から)に書き換え |
| 4 | L95 | 比較ページがパッドを夜通し温めるものと説明しているので、メーカーは夜通しの使用を想定している | 未確認(#3 と同じ。夜間使用という安全に関わる推論を未読ページから導いている) | 同上 | 文を削除(「Your own manual comes first.」は残した) |
| 5 | L93, L97, L159, L163 | Serta Plush の説明書は入手できなかった(睡眠中の使用・使ってはいけない人は不明) | 未確認(Serta・JLA Home・Olliix の公式サイトに説明書 PDF なし。見つかるのは manuals.plus の Amazon 由来ページだけで、根拠にしない) | https://www.olliix.com/product/data/13954/st54-0091 | 変更なし(すでに「入手できなかった」と書いている) |
| 6 | L202 | UL は乳児・幼い子ども・麻痺のある人・安全な操作を理解できない人に勧めない | 一部ずれ(内容は一致。ただし UL の記事内で医師 Dr. Bell の発言として書かれている) | UL 記事 | 「A UL article likewise says electric blankets aren't recommended for …」に修正 |
| 7 | L99, L103, L217 | UL: 先に温め、寝る前に切る | 確認済み(見出し「turn it off before you go to sleep」。本文は「switch it off before you climb into bed」とも) | UL 記事 | なし |
| 8 | L181 | UL は国が認める試験機関の認証品を勧める | 確認済み | UL 記事 | なし |

集計: 確認済み 2 / 一部のモデルのみ 0 / 未確認 5 / 誤り 1(#6、出典の表現ずれ)/ 修正 3 箇所(L32・L95・L202)

## 記事2: light-therapy-lamp-vs-sunrise-alarm-clock

### Mayo Clinic(公開条件だった項目)
**結論: 6か所(+L92)すべて mayoclinic.org の該当ページ本文で確認できた。** 直接取得は 403 のため、Wayback Machine の 2026-12-02 保存コピー(ページ記載: By Mayo Clinic Staff、March 30, 2022)の本文を全文テキスト化して照合した。検索の抜粋には頼っていない。05_director_2.md の「確認できなかった場合の書き換え」は不要。

| # | 行 | 記事の主張 | Mayo 本文(要旨) | 判定 | 対応 |
|---|---|---|---|---|---|
| M1 | L196 | 光療法ランプは医療者の指導のもとで使うのがよい | 処方なしで買えるが、医療者の指導のもとで使いメーカーの指示に従うのが best | 確認済み | 「health sources such as Mayo Clinic suggest」→「Mayo Clinic suggests using a light box under a provider's guidance」(出典を確認できたので名指しに戻した) |
| M2 | L197 | 眼の病気の例(緑内障・白内障・糖尿病による眼の障害)。眼科医に相談 | 過去・現在に緑内障・白内障・糖尿病による眼の障害など眼の問題があれば、始める前に眼の専門医に相談 | 確認済み | なし |
| M3 | L199 | 双極性障害: Mayo は注意を促す | SAD と双極性障害の両方がある場合、使うかどうかと時間帯を医療者と慎重に検討。増やし方が速すぎる・長すぎると躁症状を誘発しうる | 確認済み | なし |
| M4 | L213 | 距離はメーカーの指示に従う | 顔から約16〜24インチ、ただし距離はメーカーの指示に従う | 確認済み | なし |
| M5 | L221 | NIMH と Mayo は朝の習慣として説明 | 起床後1時間以内に使うのが一般的な推奨 | 確認済み | なし |
| M6 | L225 | 処方なしで買える/医療者の指導のもとで | 処方なしで買えるが、医療者の指導のもとで使うのが best | 確認済み | 「Health sources such as Mayo Clinic still suggest…」→「Mayo Clinic notes you can buy one without a prescription but suggests using it under a provider's guidance.」 |
| M7 | L92 | 皮膚の病気用のランプは別の機器(記事は Mayo の名前を出していない) | 皮膚の病気用のランプは主に UV を出し、誤って使うと眼を傷めうる | 確認済み | なし |

### Carex・Verilux
| # | 行 | 主張(要約) | 判定 | 根拠URL | 対応 |
|---|---|---|---|---|---|
| 1 | L71, L105, L109 | Carex のタイマーは確認できない | 確認済み(現行の説明書 CCFDL93011_04 の仕様・操作説明に内蔵タイマーなし。「別の照明用タイマーで目覚めに使える」とある) | Carex 説明書 2025 | 表を「None listed (the guide mentions a separate lighting timer)」、L105・L109 を説明書どおりに修正 |
| 2 | L105 | 光源が LED か蛍光管か確認できない | 確認済み(現行説明書・製品ページとも「192 LED bulbs」。2014年版の説明書は蛍光管で 2段目が 7,000 lux=旧型) | Carex 説明書 2025 / 製品ページ | L105 を「192 LEDs」に修正 |
| 3 | L105 | Carex の公式説明書は入手できなかった | 誤り(今回入手できた) | Carex 説明書 2025 | 注意事項を説明書どおりに記載: 眼の問題・眼の手術歴は医師か眼科医に相談/黄斑変性の人は使わない/治療モードで60分を超えて点けない/まぶしい光で片頭痛が起きる人がいる |
| 4 | L22, L71, L103 | 10,000 lux at 12–14"、5,000 lux の task 設定、16"×13"、4000K、UV-filtered、9.35 lbs | 確認済み(説明書の仕様: 10,000/5,000 LUX at 12"、本文 12"–14"、4,000K、UV Free、9.35 lbs。製品ページ: Screen 16"×13"、UV 100%) | Carex 説明書 2025 / 製品ページ | なし |
| 5 | L103 | 高さは約22〜31インチ | 公式内で食い違い(製品ページ 22"〜31"、説明書 最大28.75"・最小25") | 同上 | 数字を削り「adjusts in height and tilts」に |
| 6 | L42, L72, L93, L122–126 | Verilux Luxe の説明書(VT43_MAN_Rev3、2019年)の内容 | 確認済み(**現行版**: Verilux 公式の説明書一覧ページ(2025-11-17 保存)が Luxe 用に VT43_MAN_Rev3 をリンク。リンク先を 2026-12-05 に取得し Rev3・© 2019・4段階 2,500〜10,000 lux・6"・off-center・hyperactivity/hypomania・黄斑変性・調光器/タイマー不可・18インチで10分の試用を再確認) | verilux.com/pages/product-manuals / VT43_MAN_Rev3_web.pdf | なし |

集計(記事2): 確認済み 11(Mayo 7・Carex 3・Verilux 1)/ 一部のモデルのみ 0 / 未確認 0 / 誤り 2(#3 説明書入手不可の記述、#5 高さの数字の食い違い)/ 修正 6 箇所(L71・L103・L105・L109・L196・L225)

## 記事3: microwavable-neck-wrap-vs-electric-heating-pad

| # | 行 | 主張(要約) | 判定 | 根拠URL | 対応 |
|---|---|---|---|---|---|
| 1 | L42, L123, L156 | Comfytemp は約15〜20分温かいと説明 | 確認済み(条件付き: Comfytemp 公式の首肩用電子レンジ式の別掲載の本文に「15–20 minutes」。K9306 のページそのものは 429 で本文未読、検索要約は同じ値) | Comfytemp 2.82LB 掲載(Wayback 2025-09-07) | なし(加熱時間ではなく温かさの持続で、05 で残してよいとされた数字) |
| 2 | L54, L154 | 2.8 ポンド | 確認済み(同上の本文に「weighing 2.82 lbs」) | 同上 | なし |
| 3 | L75, L154, L168 | 中身は亜麻仁とクレイビーズ(小豆入りもある) | 一部のモデルのみ(別掲載の本文は「90% flaxseed and 10% clay beads」。小豆は K9306 ページの検索要約のみ) | 同上 | なし(本文はすでに「some versions add red beans; check the listing」) |
| 4 | L75, L158, L248 | Comfytemp は冷蔵庫で冷やせる(FAQ) | 未確認(本文を読めた Comfytemp のページに冷蔵・冷凍の記載なし。FAQ・コレクションページは保存コピーなし) | — | 表を「Not confirmed; check the label」、L158 を「確認できなかったのでラベルに従う」、FAQ L248 から Comfytemp の冷蔵の記述を削除 |
| 5 | L67, L75, L158, L162, L252 | Comfytemp は洗えない(拭くだけ) | 未確認(本文を読めたページにお手入れの記載なし) | — | 表2の洗濯欄を「Not confirmed; check the label」、表1を「Often wipe clean only (the Bed Buddy's tag says so); check the label」、L158・L162・L252 を「確認できなかった、ラベルを見る」に |
| 6 | L132 | Neck Renue: 4段階・LED 表示 | 一部ずれ(公式は「push-button controller with LED heat-setting lights」) | sunbeam.com Neck Renue(Wayback 2025-06-23/07-12) | 「4 heat settings on a push-button controller with LED heat-setting lights」に |
| 7 | L132 | 22×19インチ、高い襟、Micromink、重りつきの端・磁石の留め具、9フィート、2時間自動オフ | 確認済み(「The 22 x 19-inch luxurious Micromink wrap has an extra-tall collar」、Model #: 700-825-001) | 同上 | なし |
| 8 | L134 | 洗濯: コントローラーを外す・cool water・gentle cycle・漂白剤とドライクリーニング不可・乾くまでつながない | 確認済み(製品ページの WASHING INSTRUCTIONS と一致。公式にはさらに「手洗いも可」「吊るして乾かすか、乾燥機の gentle・cool」「wringer 不可」) | 同上 | 公式の手順どおりに補った(手洗い可・乾かし方・wringer 不可) |
| 9 | L176, L76 | Bed Buddy の中身は天然の穀物・ハーブ・花(2個組ページ) | 確認済み(1個売り BBF1998-12 の 2019 年のページも「100% natural grains, herbs and flowers」。注意タグには「contains wheat」) | 1個売りページ(Wayback 2019)/ BBF1998-12 注意タグ | なし(記事は「two-pack page; check the label」のまま。小麦を含む旨は新しい主張になるため書き足していない) |
| 10 | L178 | 冷凍庫で数時間 | 誤り(1個売り BBF1998-12 の注意タグは「密閉したビニール袋に入れて冷凍庫で8時間以上」) | BBF1998-12 注意タグ | 「Bed Buddy's caution tag for the Hot & Cold Wrap says to put it in a sealed plastic bag in the freezer for at least 8 hours」に修正。FAQ L248 も「sealed plastic bag」に |
| 11 | L180, L252 | 拭くだけで洗わない | 確認済み(「NEVER submerge this wrap in water. Spot clean by wiping with a damp cloth」) | BBF1998-12 注意タグ | L252 を注意タグの表現に合わせた |
| 12 | L124 | Bed Buddy の使用時間は確認できない | 誤り(注意タグに「Apply for a maximum of 15-20 minutes」) | BBF1998-12 注意タグ | 表を「Apply for 15–20 minutes at most (caution tag)」に |
| 13 | (記事に数字なし) | 加熱時間: 1個売りと2個組で同じか | 確認済み(1個売りの注意タグも 600W 1:15/900W 0:50/1200W 0:37・1分置く で、2個組ページの値と同じ) | BBF1998-12 注意タグ | なし(記事は数字を削ったまま) |

集計(記事3): 確認済み 7 / 一部のモデルのみ 1 / 未確認 2 / 誤り 3(#6 表現ずれ・#10・#12)/ 修正 10 箇所(L67・L75・L124・L132・L134・L158・L162・L178・L248・L252)

---

## 全体の集計

| 記事 | 確認済み | 一部のモデルのみ | 未確認 | 誤り | 修正箇所 |
|---|---|---|---|---|---|
| 1 heated-mattress-pad | 2 | 0 | 5 | 1 | 3 |
| 2 light-therapy-lamp | 11 | 0 | 0 | 2 | 6 |
| 3 microwavable-neck-wrap | 7 | 1 | 2 | 3 | 10 |

## 修正後の確認
- `scripts/review_lib.py` の check_article: 3本とも error 0・warn 0。check_amazon_policy: 3本とも指摘なし
- Amazon リンク: 記事1 10本・記事2 13本・記事3 10本、すべて `tag=quietrecover-20` 付き(`list_amazon_links.py` でも全件 tag_ok: true)。リンク・rel・CTA の構造・フロントマター・冒頭と末尾の免責・内部リンクは変更なし
- 価格・値引き・効能の断定・体験談は持ち込んでいない。一人称は we のまま
- 修正前の3本は scratchpad に退避して差分を確認済み(行数は変わらず)

## まだ人間確認として残るもの
1. **sunbeam.com の Premium Quilted Heated Mattress Pad(Twin)**: https://www.sunbeam.com/on/demandware.store/Sites-sunbeam-Site/default/Product-Variation?pid=MRU5S-MASTER+PMP&dwvar_MRU5S-MASTER+PMP_size=Twin を普通のブラウザで開き、Twin のコントローラーが1つか(Features / Specifications 欄の「controller」の数)。2つと書かれていれば、記事 L73・L113 の「Single in the manual's Twin diagram」を「check the listing」だけにする
2. **sunbeam.com の Quilted Fleece Heated Blanket(Twin)**: https://sunbeam.com/heated-bedding/blankets/sunbeam-twin-quilted-fleece-heated-blanket-newport-blue/BRF9GTS-R595-13A44.html で「Preheat」の記載があるか。あれば記事 L74・L133 の「Not confirmed」を直せる(無ければ今のまま)
3. **sunbeam.com の比較ページ**は確認不要になった(記事から Sunbeam の名前と夜通しの推論を外したため)
4. **Comfytemp K9306**: https://comfytemp.com/products/comfytemp-neck-shoulder-microwavable-heating-pad を普通のブラウザで開き、(a)「15–20 minutes」「2.8 lbs」の記載、(b) 冷蔵庫・冷凍庫で使えるか、(c) お手入れ(拭くだけ/手洗い可)。(b)(c) が書かれていれば記事 L75・L158・L248・L252 を公式どおりに戻せる(今は「確認できない、ラベルを見る」で公開して問題ない)

### Amazon でしか確かめられない項目
- **Serta Plush Heated Blanket の説明書(睡眠中の使用・使ってはいけない人)**: Serta・JLA Home・Olliix の公式サイトに説明書が無く、Amazon の商品ページ以外に公式の写しが見当たらない。記事は「説明書を入手できなかった」と書いてあるので公開の妨げではない。見る場合:
  - 商品・リンク: Serta Plush Heated Blanket(Twin)/ https://www.amazon.com/s?k=Serta+Plush+Heated+Blanket+Twin&tag=quietrecover-20 から、記事が想定している商品(10段階・1〜12時間のタイマー)を開く
  - 見る場所: 商品ページ下部の「Product guides and documents」(User Manual の PDF)
  - 確認する内容: 寝ている間の使用についての記述(使ってよい/いけない/寝る前に切る)と、使ってはいけない人の一覧。書かれていれば記事 L93・L97・L159・L163 を説明書どおりに書き換えられる
- それ以外(型違い・マッサージ付き・1個売りと2個組の取り違え)は人間が確認済みとして扱った。Bed Buddy は1個売り BBF1998-12 の注意タグで冷凍・お手入れ・使用時間を確認したため、2個組だった場合も記事の記述(「Hot & Cold Wrap の注意タグ」として出典を明記)は同じブランド・同じ商品名の公式情報に基づく
