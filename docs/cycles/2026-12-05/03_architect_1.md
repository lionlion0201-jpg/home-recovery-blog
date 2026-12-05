# 03 アーキテクト設計図 1件目(2026-12-05)

対象: マーケター提案1 `red-light-therapy-vs-sauna-blanket`
本文は書かない。価格は budget / mid-range / premium のみ。金額・値引き率・クーポン・送料無料への言及は設計図の指示にも入れない。

## ネット確認の記録(WebSearch 5回 / 上限10回。現行品の確認のみ)
- HigherDOSE Infrared Sauna Blanket: メーカー公式サイト(higherdose.com)で現行品として販売。「V4」の名称は小売店の表記が中心で、公式ページに V4 表記があるかは未確認(記事では「HigherDOSE Infrared Sauna Blanket」と書く)。
- Hooga HG300: メーカー公式(hoogahealth.com)で現行品。
- PlatinumLED BioMax 300: メーカー公式(platinumtherapylights.com)で現行品。
- Mito Red: 公式サイトに「MitoPRO 2.0」という名前は見つからず、現行は「MitoPRO+」シリーズ。既存記事 red-light-therapy-vs-massage-gun は「Mito RED MitoPRO 2.0」と書いている。**既存記事側の商品名が古い可能性あり(要対応の候補)**。本記事ではMitoは使わない。
- 他の sauna blanket 現行品として公式サイトを確認できたもの: Sun Home Saunas、HEALiX、Saunny、CurrentBody、Sun Valley Saunas など。

## 商品候補スコアリング(比較記事)
注: 「レビュー」「紹介料」は私が確認していない推定値。確定はしない。採用順位に影響する箇所は下の確認依頼で補う。

| 商品 | 種別 | 検索意図 | 紹介料 | レビュー | 伝えやすさ | 比較軸 | 合計 |
|---|---|---|---|---|---|---|---|
| HigherDOSE Infrared Sauna Blanket | blanket / premium | 2 | 2 | 2 | 2 | 2 | 10/10 |
| Hooga HG300 | panel / budget〜mid-range | 2 | 1 | 2 | 1 | 2 | 8/10 |
| PlatinumLED BioMax 300 | panel / mid-range | 2 | 1 | 2 | 1 | 2 | 8/10 |
| Sun Home Saunas Infrared Sauna Blanket | blanket / mid-range | 2 | 1 | 1 | 2 | 2 | 8/10 |
| HEALiX Sauna Blanket | blanket / mid-range | 2 | 1 | 1 | 2 | 2 | 8/10 |
| Mito Red MitoPRO+ | panel / premium | 2 | 1 | 2 | 1 | 2 | 8/10 |

採用(上位3件): **HigherDOSE(blanket) / Hooga HG300(budget panel) / PlatinumLED BioMax 300(mid-range panel)**
- 採用の理由: blanket 1 + panel 2 で「どちらを先に買うか」の記事として、panel 側に価格段階(budget と mid-range)を持たせ、blanket は定番1件に絞る。Sun Home / HEALiX は「blanket の次点」として本文では名前を出さず、FAQ または比較表の注に回す案(ファクトチェック後に判断)。
- 注意: Hooga HG300 と PlatinumLED は既存の cold-plunge-vs-red-light-therapy でも紹介済み、HigherDOSE は cold-plunge-vs-sauna-blanket で紹介済み。商品の紹介文は流用せず、本記事の軸(置き場所・準備と片付け・使う時間帯・電気の安全面)で書き直す。
- アフィリエイトリンク: 既存記事と同じ Amazon 検索リンク形式(`tag=quietrecover-20`)。HigherDOSE は公式サイト中心の販売で Amazon に出品がない可能性があるため、既存記事と同様に「Amazon の掲載を確認」と書く。未登録のプレースホルダータグは使わない。

## 記事設計

### タイトル案(最初の案を推奨)
1. **Red Light Therapy vs. Sauna Blanket: Which Should You Buy First for Home Recovery?** (推奨。主語が狙う検索語そのまま)
2. Sauna Blanket or Red Light Panel for Recovery? How to Choose Your First Buy
3. Red Light Therapy vs. Sauna Blanket for Small Apartments: A Buyer's Guide

### 基本情報
- スラッグ: `red-light-therapy-vs-sauna-blanket`
- カテゴリ: Recovery
- メインキーワード(1つ): `red light therapy vs sauna blanket`
- 副キーワード(見出し・FAQに自然に入れる): `sauna blanket or red light panel for recovery`
- メタディスクリプション案(約150字、検索語を冒頭に): "Red light therapy vs. sauna blanket: compare setup time, space, safety, and who each is not for, so you can pick your first home recovery buy."
- 想定文字数: 2,300〜2,600語(既存の vs 記事と同程度)
- 書き方の声: we、誠実な buyer's guide。「使った」「テストした」は書かない。効能は「said to」「commonly associated with」で距離を置く。

## 既存記事との差別化(重複回避)
| 既存記事 | その記事の軸 | 本記事で使わないこと |
|---|---|---|
| cold-plunge-vs-red-light-therapy | 冷水 vs 光。仕組み・対象の悩み・アパートの設置 | 冷水の話。「仕組みの解説」を長く書かない |
| cold-plunge-vs-sauna-blanket | 冷 vs 温の対比、組み合わせ(contrast)の将来像 | contrast の話、「両方持つなら」の章 |
| sauna-blanket-vs-home-sauna | blanket 対 据え置きサウナ(価格・設置場所) | 据え置きサウナとの比較 |
| red-light-therapy-devices-for-home | 赤色光の機種タイプ別(handheld / mid-size / full-body)ガイド | 機種タイプ別の解説。サイズ選びは1文で上記記事へ送る |
| red-light-therapy-vs-massage-gun | 「機械的 vs 受動的」、筋肉痛のタイプ別 | 筋肉痛のタイプ分け |

**本記事だけの軸**(ここが差別化の核): 「熱で体を温める道具」と「熱を出さない光の道具」を、**1回のセッションの現実**で比べる。
1. 準備と片付けの手間(広げる・コードを引く・汗の始末・拭き取り・収納)
2. 使う時間帯(運動後すぐ / 就寝前 / 朝。就寝前の熱は寝つきに影響し得る、は断定せず「人による」)
3. 置き場所(blanket は床かベッドの上に横になる。panel は壁・ドア・スタンドの前に立つか座る)
4. 電気と熱の安全面(blanket: 温度設定・自動オフ・折り目・寝落ち。panel: 目の保護、近づける距離、タイマー)
5. 手入れ(blanket: 汗の拭き取り・内側の乾燥。panel: 表面の拭き取り)
6. 「続けやすさ」: 1回が10〜30分の待機時間なので、続けられる形を選ぶ視点

## 見出し構成(H2/H3)

導入(見出しなし・約200語): 運動後の疲れや日々のこりで機器を探し、熱(sauna blanket)と光(red light panel)の間で迷う。どちらも「場所と時間をとる」ので、先に1台だけ選ぶ必要がある。この記事は仕組みの解説より「1回の使い方の現実」で比べる、と宣言。**免責の一文(情報提供であり医療アドバイスではない)をここに置く**(既存記事の斜体 Disclosure 行を冒頭に入れる)。

1. **[CTAボックス 1: Quick answer]** 導入直後。結論ファーストの短い答え(例: 手間を最小にして続けたいなら panel、heat の心地よさと入浴代わりの時間が欲しいなら blanket、を条件つきで)。リンクなし、または比較表への誘導のみ。
2. H2: Red Light Therapy vs. Sauna Blanket at a Glance(比較表①: 概要)
   - 表の行: 種別 / 体への当たり方(光 vs 熱) / 1回の長さの目安 / 置き場所 / 準備の手間 / 片付けの手間 / ランニングで必要なもの / 相対価格 / 向く場面
   - Pinterest で画像化する用の表。商品名は入れず種別で比べる。
   - 相対価格: blanket = mid-range〜premium、panel = budget〜mid-range〜premium(価格帯ごとに分かれる)
3. H2: What Each Does (and Doesn't) Do, in Two Minutes
   - H3: A sauna blanket warms you with heat(温めて汗をかく。効能は断定せず said to / commonly associated with)
   - H3: A red light panel gives off light, not heat(熱の感覚を求める人には物足りない場合がある)
   - 各100語程度。仕組みの深掘りは red-light-therapy-devices-for-home へ送る。
4. H2: Setup, Space, and Cleanup: What a Session Really Looks Like(本記事の核・約500語)
   - H3: Sauna blanket: unroll, plug in, lie down, wipe down(準備と片付け)
   - H3: Red light panel: mount or stand, set distance, set timer
   - H3: Small apartments and renters(賃貸・ドア掛け・収納の観点)
5. H2: When in the Day Each One Fits(使う時間帯)
   - 運動後 / 就寝前 / 朝の流れに入れやすいのはどちらか。睡眠への影響は断定せず、人によると書く。就寝前の使い方は、sleep 系サイトの読者向けに1段落。
6. H2: Safety, Heat, and Electricity: What to Check Before You Buy
   - H3: Sauna blanket: temperature limits, auto shut-off, 折り目、寝落ちしないこと、使用説明書に従う
   - H3: Red light panel: eye protection, distance and timer, 薬(光に敏感になる薬)を使っている場合は医師に確認
   - 細かい仕様値は書かず、「確認すべき項目」として列挙する。具体値はファクトチェック後。
7. H2: Our Shortlist: One Sauna Blanket and Two Red Light Panels
   - H3: Best Sauna Blanket to Start With: HigherDOSE Infrared Sauna Blanket (premium)
   - **[CTAボックス 2: 商品CTA]**
   - H3: Budget Red Light Panel: Hooga HG300 (budget〜mid-range)
   - **[CTAボックス 3: 商品CTA]**
   - H3: Mid-Range Red Light Panel for Longer Sessions: PlatinumLED BioMax 300 (mid-range)
   - **[CTAボックス 4: 商品CTA]**
   - 各商品は「記事の軸(準備・片付け・置き場所・安全)」で書く。「使った/テストした」を装わない。冒頭に「hands-on testing ではない、調査用の候補リスト」と既存記事同様に明記。
8. H2: Side-by-Side Comparison of the Three Picks(比較表②: 商品別)
   - 列: HigherDOSE blanket / Hooga HG300 / PlatinumLED BioMax 300
   - 行: 種別 / 相対価格 / 置き場所 / 準備の手間 / 片付けの手間 / 手入れ / 向いている人 / 向いていない人
   - 表の直後に **[CTAボックス 5: 3商品の横並びリンク]**
9. H2: Which Should You Buy First? A Quick Decision Guide
   - H3: Choose a sauna blanket first if...(温かさそのものが目的 / ベッドか床に10〜30分横になれる / 汗の後始末がいやではない)
   - H3: Choose a red light panel first if...(熱が苦手・暑い部屋が苦手 / 立てかける場所がある / 短い時間で習慣化したい)
   - H3: If you can't decide, start with the lower-friction one(手間の少ない方から。blanket と panel のどちらが少ないかは暮らし方次第、と両論)
10. H2: Who Should Skip Each One(向いていない人・**必須**)
    - H3: Skip or ask a doctor first before a sauna blanket: 心臓・血圧、妊娠、熱に弱い・暑さで体調を崩しやすい、感覚が鈍い皮膚(糖尿病などの神経障害)、発熱中、飲酒後、体温調節が難しい子ども・高齢の方 など。医師に相談を促す書き方。
    - H3: Skip or ask a doctor first before a red light panel: 光に敏感になる薬・状態、目の病気、妊娠、皮膚がん歴や皮膚の病気、がんの治療中、など。同様に医師への相談を促す。
    - H3: Not a good fit for either: 痛みが続く・けがが疑われる場合は、機器より先に受診。「治す」ことは書かない。
    - 末尾に **医療免責ボックス**(情報提供であり医療アドバイスではない。使用説明書と医師の指示を優先)。
11. H2: FAQ(H3 の Q&A 4〜5問、FAQ構造化データ向け)
    - Is red light therapy better than a sauna blanket for recovery? (「どちらが上」と言わず、目的と手間で選ぶ、と答える)
    - Can you use a sauna blanket and a red light panel on the same day? (注意点つき。決めつけず説明書と医師へ)
    - Do I need both?(順番の考え方)
    - Which is easier to use in a small apartment or rental?
    - Is it okay to use a sauna blanket before bed?(断定しない。説明書と体調に合わせる)
12. H2: The Bottom Line
    - 3〜4文のまとめ。**[CTAボックス 6: まとめのCTA(3商品へ)]**。免責の1文を末尾に再掲(短く)。

## アフィリエイトリンク配置ポイント
| 位置 | 内容 | リンク先 |
|---|---|---|
| 導入直後(CTAボックス1) | Quick answer。リンクは置かず、比較表へ促す | なし(読者の信頼優先) |
| 見出し7の各商品の直後(CTAボックス2〜4) | 商品名 + 1文 + 「Check the current price on Amazon」 | Amazon Associates US(検索リンク形式、`tag=quietrecover-20`) |
| 見出し8の比較表の直後(CTAボックス5) | 3商品を横並びで | 同上 |
| まとめ(CTAボックス6) | 3商品へ | 同上 |
- 外部リンクは `rel="nofollow sponsored" target="_blank"`。ボタン文言は価格を書かず「Check the current price on Amazon」程度に。
- 先頭の Disclosure 行は既存記事と同じ形で必ず入れる(FTC)。
- Impact / ShareASale 等のブランド直販案件(HigherDOSE / Hooga / PlatinumLED / Mito)があるかは `docs/asp_playbook.md` に記載がなかったため **未確認**。ある場合は人間の判断で差し替え(要確認)。

## 内部リンク先(本文中は必ず `{{ '/posts/<slug>/' | url }}` 形式)
- `{{ '/posts/red-light-therapy-vs-massage-gun/' | url }}` — 見出し9 または FAQ。「筋肉痛が主なら massage gun との比較も」(勝ち記事へ双方向)
- `{{ '/posts/sauna-blanket-vs-home-sauna/' | url }}` — 見出し3(blanket 側)または見出し9。「blanket か据え置きサウナかで迷うなら」
- `{{ '/posts/red-light-therapy-devices-for-home/' | url }}` — 見出し3(panel 側)。「panel のサイズ・タイプ選びはこちら」
- `{{ '/posts/cold-plunge-vs-red-light-therapy/' | url }}` — 見出し9(If you can't decide)。「冷水を含めて比べたい場合」
- `{{ '/posts/cold-plunge-vs-sauna-blanket/' | url }}` — 見出し9 またはまとめ。同上
- 公開後の逆方向リンク(手動対応): red-light-therapy-vs-massage-gun、sauna-blanket-vs-home-sauna、red-light-therapy-devices-for-home の「関連記事」から本記事へ。これは本記事公開の後工程(本文変更は別承認)。

## Pinterest・SNS で切り出せる要素
- 比較表①(概要)、比較表②(商品別)、「Choose X first if...」のチェックリスト、「Who should skip」のリスト。

## 医療・安全まわりの設計方針
- 見出しは「Does X Work?」型を避け、比較・選び方の型にする(上記のとおり)。「Cures」「Detox」「Boosts」などの断定語は使わない。
- 効能は「said to」「commonly associated with」。HigherDOSE の公式ページにある detox 系の訴求は、そのまま引用しない。
- 免責は3か所: 冒頭の Disclosure 行、見出し10の末尾の医療免責ボックス、まとめの1文。

## ファクトチェッカーへの確認依頼
共通
- 本記事の「said to / commonly associated with」の記述に出てくる効果(回復感・筋肉のこわばり感・リラックス)は、根拠を過大に言っていないか。
- sauna blanket と red light の併用についての記述が、メーカー説明書・医師の一般的な指針に反していないか。
- 内部リンク先5本が公開済みで、スラッグが正しいか。

商品別
- HigherDOSE Infrared Sauna Blanket: 現行名称(「V4」表記が公式にあるか)、温度段階の数、最高温度の目安、自動オフ・タイマーの有無と時間、折りたたみ時のサイズ、素材の手入れ方法(汗の拭き取り)、使用時の注意(妊娠・ペースメーカー・医療機器・金属インプラント・飲酒後など)、Amazon に出品があるか(公式サイト中心の販売の可能性)。公式サイトの「detox」等の表現は本記事で使わない。
- Hooga HG300: 現行品か(上位機種との関係)、波長(660nm / 850nm)、サイズ、自動タイマーの有無、使用距離、目の保護の注記、保証、Amazon に出品があるか。第三者サイトの出力(照度)の数値が公式と食い違っているので、本記事では数値を使わないか、使う場合は公式値のみ。
- PlatinumLED BioMax 300: 現行品か、波長数(公式の表記が資料により異なる)、サイズ、スタンドの付属有無、目の保護の注記、保証、Amazon に出品があるか。
- 見出し5(時間帯): 就寝前に熱を使うと睡眠に影響し得るという一般論を書く場合、根拠が必要。難しければ「人による。説明書と体調に合わせる」だけにする。

安全情報の確認先
- 赤色光(光線療法)機器: 米国 FDA(医療機器としての扱い・一般向け wellness 機器の注意)、各メーカーの使用説明書。
- 加熱機器(sauna blanket): 各メーカーの使用説明書の禁忌・注意事項、CPSC(米国消費者製品安全委員会)の電気暖房用品の一般的な注意、サウナや高温浴の一般的な健康上の注意(Cleveland Clinic、Mayo Clinic など公的・医療機関の一般向け情報)。
- 妊娠・心臓・血圧・薬(光感受性)に関する禁忌: 各メーカー説明書と、上記の医療機関の一般向け情報。

## 要対応(進行役向け)
1. 既存記事 red-light-therapy-vs-massage-gun の「Mito RED MitoPRO 2.0」は、公式サイトで現行の名称(MitoPRO+ シリーズ)と一致しない可能性。ファクトチェッカーまたは編集長で確認。
2. ブランド直販の ASP 案件の有無(HigherDOSE / Hooga / PlatinumLED)は `asp_playbook.md` に記載がなく未確認。
