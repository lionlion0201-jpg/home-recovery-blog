# 03 アーキテクト 記事1の設計図(2026-12-12)

対象: マーケター提案1 `whoop-vs-apple-watch-sleep-tracking`
狙う語: `whoop vs apple watch for sleep`(主) / `whoop vs apple watch sleep tracking`(従・見出しと本文に自然に入れる)
Web調査: 0回(使っていない)。現行品の確認と仕様の照合はファクトチェッカーへ。

## 既存2記事との切り分け(重複させない軸)
| 記事 | 軸 |
|---|---|
| oura-ring-vs-whoop-sleep-tracking | 会員費の総額、シフト勤務・不規則な睡眠、バッテリー、Oura か Whoop か |
| apple-watch-vs-oura-ring-sleep-tracking | 手首か指か、Apple Watch に Oura を足すか、側臥位の快適さ、精度 |
| **本記事** | **画面あり(汎用スマートウォッチ)か画面なし(睡眠・回復専用バンド)か。夜の装着感、充電をどこに入れるか、会員費の有無、朝に見る情報の形** |

避けること: Oura の会員費の損益分岐の話(oura-vs-whoop と重なる)、「指 vs 手首」の精度論(apple-watch-vs-oura と重なる)。本記事で Oura に触れるのは1段落(「指輪型も選択肢」)と内部リンクのみ。

## 商品候補スコアリング
(各0〜2点。レビュー・紹介料は想定であり、数値は未確認。確認はファクトチェッカーとディレクターへ)

| 商品 | 検索意図 | 紹介料 | レビュー | 伝えやすさ | 比較軸 | 合計 |
|---|---|---|---|---|---|---|
| Apple Watch Series 11(GPS) | 2 | 1 | 2 | 2 | 2 | 9/10 |
| Whoop 5.0(Amazon に Whoop 製品の掲載があるか未確認。既存記事はAmazon検索リンクで運用) | 2 | 1 | 1 | 2 | 2 | 8/10 |
| Apple Watch Ultra 3(バッテリーの選択肢) | 1 | 2 | 2 | 1 | 2 | 8/10 |
| Apple Watch SE(budget 側) | 1 | 1 | 2 | 1 | 2 | 7/10 |
| Whoop MG(上位会員向け) | 1 | 1 | 1 | 1 | 1 | 5/10 |
| Oura Ring 4(別記事で扱う。本記事では紹介のみ) | 0 | 1 | 2 | 2 | 1 | 6/10 |

採用(7点以上の上位3件): Apple Watch Series 11 / Whoop 5.0 / Apple Watch Ultra 3
- 本文の主役は「Apple Watch Series 11 vs Whoop 5.0」の2者。Ultra 3 は「バッテリーの悩みなら」の補足枠、SE は「budget」の一言のみ(型番を深追いしない)。
- 世代名は古くなりやすい。見出し・タイトル・description には世代名を入れない(本文の表の見出しセルと CTA のリンク文字のみ)。
- Whoop MG は点数が低く載せない(1行触れるかどうかもファクトチェッカー次第)。

## 記事設計

### タイトル案(複数)
1. **Whoop vs. Apple Watch for Sleep: Which One Fits Your Nights?**(推奨。主語を完全一致で先頭に置く。既存 Whoop vs Oura のタイトル形式とそろえる)
2. Whoop vs. Apple Watch Sleep Tracking: Screen or No Screen?
3. Whoop or Apple Watch for Sleep? How to Choose by How You Wear It at Night

注: 60字以内。価格・世代名・「best」「cures」等は入れない。

### メタディスクリプション案(約150字以内)
- 推奨: "Whoop vs Apple Watch for sleep tracking: how each handles overnight comfort, charging, membership fees and morning insights, and who each one doesn't suit."
- 代案: "Comparing Whoop and Apple Watch sleep tracking? See how the screenless band and the smartwatch differ on comfort, charging, and data, plus who should skip each."
(いずれも主要語を入れた。価格・「best」は入れない)

### frontmatter 案
```
layout: post.njk
title: "Whoop vs. Apple Watch for Sleep: Which One Fits Your Nights?"
description: (上記)
date: (公開日)
tags: post
category: Wearables
```
カテゴリは既存の2記事と同じ Wearables にそろえる(マーケター案の sleep-tracking-aids は既存記事に無い値のため。サイト側のカテゴリ定義を確認のこと)。

### ターゲットキーワード
- 主: whoop vs apple watch for sleep
- 従: whoop vs apple watch sleep tracking(H2とFAQに1回ずつ程度。詰め込まない)
- 想定文字数: 2,200〜2,600語(英語)。既存2記事と同程度。

## 見出し構成(H2/H3)
0. 冒頭の注記(記事の最初。開示文 + 医療免責を既存 apple-watch-vs-oura 記事と同じ位置・同じ形式で)
   - "This post contains affiliate links… not a substitute for medical advice."
1. 導入(課題提起、2段落)
   - 夜に腕に着けるものなので、画面があるか・充電をいつするか・会員費があるかが決め手になる。「どちらが正確か」ではなく「自分の夜の過ごし方に合うか」で選ぶ、という立場を最初に示す。
   - 数字の優劣を断定しない(睡眠データは診断ではない旨を1文)。
2. H2: Whoop vs Apple Watch for Sleep: The Short Answer
   - 3〜4行の結論ボックス(「画面や通知もほしい → Apple Watch」「睡眠・回復だけを静かに見たい → Whoop」「どちらも合わない人 → 下のリンクへ」)。AI要約・スニペットに拾われやすい位置。
3. H2: Two Different Tools: A Smartwatch vs. a Screenless Recovery Band
   - H3: How Apple Watch Handles Sleep (睡眠は機能の一つ。睡眠アプリ・ステージ表示。※確認項目はファクトチェッカーへ)
   - H3: How Whoop Handles Sleep (画面なし、Sleep と Recovery、Strain。情報はアプリ中心)
4. H2: Whoop vs Apple Watch Sleep Tracking: Side-by-Side Comparison  **(比較表。Pinterest・SNS用画像の切り出し元)**
   - 表の列: 項目 / Apple Watch / Whoop
   - 行(価格は書かない): Form factor / Screen / 夜の装着感(素材・厚み) / Battery(目安は幅で、ファクトチェッカー確認後) / 充電のしかた(Whoop は装着したまま充電できる形式か) / Membership(Apple: 不要、Whoop: 必須) / 朝に見る情報の形 / Notifications・他機能 / Budget tier(budget / mid-range / premium の相対表現のみ) / 向いている人
   - 表の直後に「価格はリンク先で確認」の一文(金額なし)。
5. H2: Wearing Them at Night: Comfort, Charging, and Side Sleeping
   - H3: Comfort and Skin Contact (側臥位、手首の厚み、バンド素材、肌の弱い人)
   - H3: Where Does Charging Fit in Your Day? (Apple は日中のどこで充電するか、Ultra 3 の位置づけ。Whoop の充電方法)
   - H3: Notifications and Light at Bedtime (画面の光、夜間モード、おやすみモード。※機能名はファクトチェッカー確認)
6. H2: Membership vs. No Membership: What Changes in Practice
   - 金額は書かず「Apple Watch は本体のみ / Whoop は会員制」という構造だけを書く。「半年・1年の総額」は金額表記になるので書かない。読者向けには「月額が続くことを前提に判断する」ことと、Amazon 掲載の有無・会員のしくみは公式ページで確認、と案内。
7. H2: What You See Each Morning: Scores, Trends, and How Much to Trust Them
   - 睡眠スコア・Recovery などの出し方の違い。「数字は推定値であり診断ではない」「他の記事と同じく優劣は断定しない」。
   - H3: Neither Is a Medical Device (医療免責の専用小見出し。既存記事と同形式)
8. H2: Who Should Choose Apple Watch, and Who Should Choose Whoop
   - H3: Apple Watch Fits You If… (箇条書き4〜5)
   - H3: Whoop Fits You If… (箇条書き4〜5)
   - H3: A Middle Option: Apple Watch Ultra 3 for Battery Life (短く。型番はファクトチェッカー確認後)
9. H2: Who Should Skip Both **(「向いていない人」。必須)**
   - 例: 腕に何も着けて寝たくない人(→ 指輪型・非装着型へ)、会員費を続けたくない人、数字を見ると不安になる人、睡眠の悩みが医療の相談が必要なレベルの人(いびき・日中の強い眠気・無呼吸が疑われる等は医療機関へ)。
10. H2: Quick Decision Checklist(チェックリスト型。画像切り出し第2候補)
    - 「はい」が多い方を選ぶ形式の6〜7項目。
11. H2: FAQ(3〜4問。主要語を自然に含める)
    - "Is Whoop or Apple Watch better for sleep tracking?" → 優劣を断定せず、夜の使い方で決まると答える。
    - "Can I wear an Apple Watch to bed every night?" → 充電の入れ方の話(確認後)。
    - "Do I have to pay a monthly fee for Whoop?" → 会員制であることのみ。金額は書かない。
    - "Are sleep scores accurate?" → 推定値であり診断ではない。
12. H2: The Bottom Line(まとめ・次のアクション)
    - 「どちらかを選ぶ → CTA」「どちらも違う → 内部リンク」の2択で終える。
13. 最後に免責の再掲(1〜2文): "This article is for general information only and is not medical advice."

## アフィリエイトリンク配置ポイント
全リンクは Amazon Associates US。形式は既存記事と同じ `https://www.amazon.com/s?k=...&tag=quietrecover-20`、`rel="nofollow sponsored" target="_blank"`、`<div class="cta-box">`。Amazon を開いての確認はしない。

| 位置 | 内容 | リンク先候補 |
|---|---|---|
| セクション4(比較表)の直後 | CTA 1: 両方の掲載を見る | `s?k=Apple+Watch+Series+11` と `s?k=whoop+5.0` |
| セクション5(夜の装着・充電)の後 | CTA 2: バッテリー重視の人向け | `s?k=Apple+Watch+Ultra+3` |
| セクション8(向き不向き)の後 | CTA 3: Whoop 側 | `s?k=whoop+band`(既存記事で使用中の語に合わせる) |
| セクション12(まとめ) | CTA 4: 最終 | Apple Watch と Whoop の2リンク |

- 方針: 4箇所以内。表の中にリンクは入れない。リンク文字は価格・割引・「best」を含めない。
- Whoop は公式の紹介プログラムの有無が未確認(マーケター提案の要対応)。Amazon に Whoop 製品の掲載が無い・または会員が別販売の場合は、CTA の Whoop 側を「公式サイトで確認」の記述に変える必要が出る。ディレクターとレビュワーにこの点を引き継ぐ。人間の確認が公開前に要る。
- 画像: Amazon の商品画像は使わない(ルール)。画像が要る場合は比較表の文字画像のみ。
- 金額・値引き・クーポン・送料無料・セール名はどこにも書かない。

## 内部リンク候補(すべて公開済み。記法は `{{ '/posts/xxx/' | url }}`)
いずれも既存記事が `{% whenPublished "slug" %}…{% endwhenPublished %}` を使っているので、同じ形で囲む。

| 配置 | リンク先 | 文脈 |
|---|---|---|
| 導入の後半、またはセクション3 | oura-ring-vs-whoop-sleep-tracking | "If you're also weighing a ring, see our Whoop vs. Oura guide"(Whoop の会員費の詳細はこちら) |
| セクション5(装着感)またはセクション8 | apple-watch-vs-oura-ring-sleep-tracking | 手首が合わない人向けの「指輪型」の比較へ |
| セクション6(会員費) | smart-ring-no-subscription-oura-alternative | 月額が嫌な人の受け皿 |
| セクション9(向いていない人) | sleep-mask-for-side-sleepers | 側臥位の悩みで手首装着が合わない人が、光や耳の圧迫を先に直す選択肢 |
| セクション9(同上、任意) | weighted-blankets-sleep-anxiety | 数字を見ると不安になる人の「数字に頼らない」選択肢(既存記事の流れと同じ) |

- 最低2本が条件。上の5本のうち上位3本は必須、残りは任意。
- 逆方向(既存2記事から本記事へ)のリンク追加は別作業(レビュワー/人間)。`oura-ring-vs-whoop-sleep-tracking` と `apple-watch-vs-oura-ring-sleep-tracking` の末尾付近に1文ずつ入れる提案。本記事の公開後に実施。

## 画像・SNS化しやすい要素
- 比較表(セクション4): X・Pinterest 用の1枚画像に。
- 結論ボックス(セクション2)と決定チェックリスト(セクション10): 切り出し用。

## 見出しの言い回しの注意
- "Which One Fits"型、"Do You Need…?"型を使う。"Is Whoop Better for Sleep?" は優劣の断定になるため見出しにしない(FAQ内は条件付きの答えにする)。
- 医療効果(睡眠が改善する、治る等)を見出しに入れない。

## ファクトチェッカーへの確認依頼
設計図の段階で数値・仕様は集めていない。以下を公式情報で照合する。

共通
- 現行品の名称・世代(Apple Watch Series 11 / Ultra 3 / SE、Whoop 5.0 / MG)がメーカー公式で現行品として販売されているか。古い世代名が本文に残らないように。

Apple Watch(Apple 公式サポート・仕様ページ)
- 睡眠トラッキングの機能(睡眠ステージ、睡眠スコアの有無、Sleep Apnea 通知などの扱い)。記事の表現は「通知機能の有無」のみで、診断とは書かない。
- バッテリー駆動時間(Series 11、SE、Ultra 3)の公称値と、公称値の条件(使い方の前提)。
- 充電方法・充電にかかる時間の目安(朝のうちの充電で足りるか)の公称情報。
- 睡眠フォーカス、おやすみモード、夜間の画面表示の設定。
- 睡眠データを見るアプリ(iPhone の画面)。Apple Watch は iPhone が必要か。
- 睡眠スコアを出すか出さないか(世代・OS により異なる可能性)。

Whoop(Whoop 公式サイト・公式サポート)
- Whoop 5.0 / MG の違い、現行販売されているか。
- 会員制の構造(本体が会員に含まれるか、別売りか)。金額は確認しても本文に書かない。
- バッテリー駆動時間の公称値、装着したまま充電できる方式か。
- 画面の有無、通知・アラーム機能(振動アラームなど)の有無。
- 睡眠に関する指標(Sleep、Recovery、Strain、Sleep Need など)の名称と意味。
- 装着位置(手首・二の腕・衣服用のバンド)、素材、防水の公称値。
- Amazon での扱い(Whoop 製品が Amazon で販売されているか、リンク先として成立するか)。
- 紹介プログラム(アフィリエイト)の有無と規約。**人間の確認事項**。

安全・医療面(機関・説明書)
- Apple 公式サポート、Whoop 公式サポートの該当ページ(「医療機器ではない」「診断用ではない」旨の記載)。
- 睡眠データについての FDA / 医療機関の一般的な案内(睡眠トラッカーは診断に使わない)は、Sleep Foundation または AASM の一般向け案内から1本確認。

## 人間への要対応
1. Whoop の紹介プログラムの有無と規約、Amazon での Whoop 販売の有無(公開前に必要)。無い場合は CTA の Whoop 側を差し替える。
2. カテゴリ名: 既存2記事は Wearables。マーケター案の sleep-tracking-aids を使うかどうかの決定(設計図は Wearables で作成)。
