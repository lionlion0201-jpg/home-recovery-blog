# 設計図 2026-12-26 提案1: leg-elevation-pillow-after-standing-shift

## 要対応(執筆前に)
- 公式サイトで販売中と確認できたのは Lounge Doctor Leg Rest だけ(商品ページと注文リンクあり。在庫表示は未確認)。
- Carex と Lunix は公式ドメインに商品ページがあることを検索結果で見ただけで、現行販売・在庫は未確認(Carex は取得が 429 エラー)。ファクトチェッカーが確認し、不可なら差し替える。
- milliard.com は無関係に見える別ドメインへ転送されたため開いていない。メーカー公式として扱わず、記事にもリンクしない。
- ネット調査は上限の10回を使い切り(検索6、ページ取得4)。

## 商品候補スコアリング
レビューは Amazon を開いていないため全商品「未確認」(0点で計算)。紹介料は価格帯からの推定。

| 商品 | 形 | 検索意図 | 紹介料 | レビュー | 伝えやすさ | 比較軸 | 合計 |
|---|---|---|---|---|---|---|---|
| Lounge Doctor Leg Rest | 成形(contoured) | 2 | 2 | 未確認(0) | 2 | 2 | 8/10 |
| Carex Bed Buddy Leg Wedge | くさび(wedge) | 2 | 1 | 未確認(0) | 2 | 2 | 7/10 |
| Lunix LX6 3-Piece Wedge Pillow Set | 組み替え(adjustable) | 2 | 2 | 未確認(0) | 1 | 2 | 7/10 |
| Milliard Foam Leg Elevator | くさび | 2 | 1 | 未確認(0) | 2 | 1 | 6/10(公式未確認) |
| Avana Leg Wedge | 成形 | 2 | 1 | 未確認(0) | 2 | 1 | 6/10(公式は429で未確認) |
| Boyd Sleep Adjustable Memory Foam Wedge | 高さ調節 | 1 | 1 | 未確認(0) | 1 | 2 | 5/10(公式未確認) |

### 採用3商品と差し替え候補
| 枠 | 採用 | 差し替え候補 |
|---|---|---|
| Wedge | Carex Bed Buddy Leg Wedge | Milliard Foam Leg Elevator |
| Contoured | Lounge Doctor Leg Rest | Avana Leg Wedge |
| Adjustable | Lunix LX6 3-Piece Wedge Pillow Set | Boyd Sleep Adjustable Memory Foam Wedge |

- 差し替え候補は3つとも公式の現行販売が未確認。使う前に確認が必要。
- Lunix は脚専用ではない複数ピースのセット。脚に使う組み方と高さの変え方が公式で確認できなければ Adjustable 枠から外す。
- Boyd は上半身用の可能性がある。脚の下に使える記載がなければ使わない。

### Amazon リンク(検索リンク)
- https://www.amazon.com/s?k=Carex+Bed+Buddy+leg+wedge+pillow&tag=quietrecover-20
- https://www.amazon.com/s?k=Lounge+Doctor+Leg+Rest&tag=quietrecover-20
- https://www.amazon.com/s?k=Lunix+LX6+wedge+pillow+set&tag=quietrecover-20
- 差し替え用
  - https://www.amazon.com/s?k=Milliard+foam+leg+elevator+pillow&tag=quietrecover-20
  - https://www.amazon.com/s?k=Avana+leg+wedge+pillow&tag=quietrecover-20
  - https://www.amazon.com/s?k=Boyd+Sleep+adjustable+memory+foam+wedge+pillow&tag=quietrecover-20

リンクの属性は既存記事と同じ `rel="nofollow sponsored" target="_blank"`。

## 記事設計

- スラッグ: `leg-elevation-pillow-after-standing-shift`
- 主キーワード: `leg elevation pillow for tired legs`
- 補助キーワード: `leg pillow after standing all day`
- タイトル案
  1. (推奨) Leg Elevation Pillow for Tired Legs: Wedge, Contoured, or Adjustable?
  2. Leg Elevation Pillow for Tired Legs After a Standing Shift: How to Choose
  3. Choosing a Leg Elevation Pillow for Tired Legs: 3 Shapes Compared
- メタディスクリプション案: Shopping for a leg elevation pillow for tired legs? Compare wedge, contoured, and adjustable picks for use after standing all day. Not medical advice.
- front matter: `layout: post.njk` / `tags: post` / `category: Recovery`。`date` と `publishAt` は公開判断時に人間が決める
- 想定文字数: 1,600〜2,000語(既存2本より短く)

## 体裁(既存2本に合わせる)
- 冒頭は斜体の開示文: 広告リンク、医療アドバイスではない、公式サイト・公開情報に基づく、自分たちでは使っていない、説明書の注意が本記事より優先
- 本文は "we"。"I" や使用感を装う表現は使わない
- 比較表、チェックリスト、`<div class="cta-box">`、FAQ、末尾の斜体免責

## 重複を避ける
- 電動機器(着圧ブーツ、温感フットマッサージャー)の仕組み・研究・比較は繰り返さず、リンクで送る
- この記事の軸は、電源の要らない枕の「形・高さ・長さ・寝返り・置き場所・カバーの洗濯」

## 見出し構成

導入(見出しなし)
- 帰宅後に脚が重く、ソファやベッドで脚を上げたい場面。主キーワードを最初の段落に入れる
- 先に結論: 形(wedge / contoured / adjustable)は、脚の置き方と寝返り・収納の希望で選ぶ
- "Before you shop" の太字注意: 片脚だけの腫れ、急な腫れ、痛み、熱感があれば、枕ではなく受診。該当節へ誘導

### H2: What a Leg Elevation Pillow for Tired Legs Is, and What It Isn't
- クッションで脚を高い位置に支える道具。治療器具ではなく、医師指示の着圧や処置の代わりではない
- むくみ・血行・静脈瘤・痛みへの効果は述べない。メーカーの効能表現は引用しない

### H2: Wedge, Contoured, or Adjustable: How the Shapes Differ
- H3: Wedge(平らな斜面。形が単純)
- H3: Contoured(脚の形に沿うくぼみ・曲線。置き方が決まる)
- H3: Adjustable(ピースの組み替えなどで高さや角度を変える。部品が増える)

### H2: Before Choosing a Leg Pillow After Standing All Day: Height, Length, and Sleep Position
- H3: How High Is It?(高いほど良いとは書かない)
- H3: Does It Support the Whole Lower Leg?(ふくらはぎ〜かかと。かかとや膝裏の一点に当たらないか)
- H3: Will You Fall Asleep on It?(寝返り。仰向け以外では合いにくいことがある。一晩中使えるかは説明書次第)
- H3: Couch, Bed, and Storage(置き場所と大きさ)
- H3: Can You Wash the Cover?

### H2: 3 Leg Elevation Pillows Compared(比較表)
| | Carex Bed Buddy | Lounge Doctor | Lunix LX6 |
- 行: Shape / Height options / Length and width / Fill material / Removable cover / Cover washing / Pieces to store / Best for / May not suit / Price tier
- 値はファクトチェッカー確認分だけ記入。確認できない欄は "Not confirmed; check the listing"
- Price tier の仮置き(要確認): Carex = budget、Lounge Doctor = premium、Lunix = mid-range〜premium。"tentative" を付ける
- 表の直後に CTA ボックス(3商品まとめ)

### H2: The 3 Picks
各商品は「What it's for / 仕様の要点 / Who it may suit / Who it may not suit / CTAボックス」。
- H3: Carex Bed Buddy Leg Wedge
  - 向く: 単純な斜面でよい、部品を増やしたくない
  - 向かない: 高さを変えたい、脚の形に沿う支えがほしい
- H3: Lounge Doctor Leg Rest
  - 向く: 脚の置き位置が決まる成形タイプがほしい
  - 向かない: 予算重視、頻繁に寝返りする、収納が狭い。サイズ選びが要る場合は採寸できない人も
  - 冷却ジェル版は別商品として混同しない
- H3: Lunix LX6 3-Piece Wedge Pillow Set
  - 向く: 組み方を変えたい、脚以外にも使いたい
  - 向かない: 脚専用の一体型がほしい、部品の置き場がない

### H2: A Quick Checklist Before You Buy
- 使う場所(ソファ/ベッド)の奥行きを測る
- 身長・脚の長さと枕の長さを比べる
- 仰向けで過ごせる時間があるかを考える
- カバーの洗い方と返品条件を確認する
- 次の受診の節に該当しないか確認する
- 脚を上げるだけならまず手持ちのもので高さの好みを試せる(無理な姿勢はしない)

### H2: Who Should Ask a Doctor Before Raising Their Legs
- 使う前に医師へ相談: 心臓の病気、腎臓の病気、血栓の既往、妊娠中、手術後
- 追加候補(確認が取れた場合のみ): 脚の動脈の血流の病気、呼吸の苦しさ、股関節・膝・腰の不調、足の感覚が鈍い
- 受診: 片脚だけの腫れ、急な腫れ、痛み、熱感、赤みや変色。腫れが続く・繰り返す・悪化する場合も
- すぐ救急: 息苦しさ、胸の痛み、血を含む咳
- 使用中にしびれ・痛み・息苦しさが出たら中止

### H2: FAQ
1. Is a wedge or a contoured leg pillow better for tired legs?(好みと姿勢次第。優劣は断定しない)
2. Can I sleep with my legs on an elevation pillow all night?(説明書と医師の指示に従う)
3. How high should my legs be?(万人向けの数値は示さない。無理のない高さ。指示がある人はそれに従う)
4. Will it reduce swelling from standing all day?(言えないと答え、受診の目安へ)
5. Can I use a regular bed pillow instead?(試せるが、崩れやすさなどの形の違いを中立に説明)

### H2: Which Shape Should You Choose After a Long Shift?
- 単純なもの: Carex / 脚の形に沿うもの: Lounge Doctor / 組み替えたい: Lunix
- 該当症状・持病がある人: 今は買わず医師へ
- 末尾に3商品の CTA と斜体の医療免責("general information only, not medical advice")

## 内部リンク(公開済みのみ)
- `{{ '/posts/compression-boots-for-nurses-full-leg-vs-calf/' | url }}` — 電動の機器と比べたい人向け(形の説明の後)
- `{{ '/posts/heated-foot-massagers-nurses-standing-workers/' | url }}` — 足裏・足首がつらい人向け(導入の後)
- `{{ '/posts/massage-gun-vs-compression-boots-recovery/' | url }}` — 運動後のケアを探す人向け(まとめ付近)

## ファクトチェッカーへの確認依頼

### 全商品共通
- メーカー公式で現行品として販売中か(在庫切れ・廃番を含む)
- 正式な商品名と型番、Amazon 検索名が一致するか
- 形、高さ(調節段階)、長さ・幅、中材、カバーの着脱、洗い方
- メーカーが示す用途、使用上の注意、使ってはいけない人、長時間・就寝中の使用の扱い
- 価格帯の相対区分(記事に金額は書かない)

### 商品ごと
- Carex Bed Buddy Leg Wedge(https://carex.com/products/bed-buddy-leg-wedge-pillows): 現行販売かが最優先。温冷機能の有無、複数モデルの有無
- Lounge Doctor Leg Rest(https://www.loungedoctor.com/products/lounge-doctor-leg-rest): 在庫、サイズ展開と選び方、冷却ジェル版との違い、メーカーの静脈に関する表現は記事に使わないことの確認
- Lunix LX6(https://lunixinc.com/products/lx6-3pcs-orthopedic-bed-wedge-pillow-system-navy): 脚を上げる使い方の公式記載、高さを変えられるか、ピース構成、カバーが外せないピースの有無(検索結果の要約では頭用の小ピースは外せないとあった。未確認)
- 差し替えを使う場合: Milliard(本物の公式サイトの特定から)、Avana(avanacomfort.com、今回は429)、Boyd Sleep(脚に使えるか)

### 安全上の注意で確認する機関・説明書
- 各商品の説明書・公式の注意書き
- CDC: 深部静脈血栓症と肺塞栓の症状
- MedlinePlus(NIH): 足・脚のむくみで受診する目安
- NHLBI: 心不全、末梢動脈疾患(脚を上げると不調が出る場合があるか)
- NIDDK: 腎臓病とむくみ
- ACOG: 妊娠中の仰向け姿勢
