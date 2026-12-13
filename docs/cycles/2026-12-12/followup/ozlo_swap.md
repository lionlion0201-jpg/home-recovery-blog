# sleep-headphones-for-side-sleepers: 睡眠イヤホン枠を Soundcore Sleep A30 → Ozlo Sleepbuds 2 に差し替え(2026-12-13)

対象: `src/posts/sleep-headphones-for-side-sleepers.md`(下書きのまま。published: false / permalink: false / eleventyExcludeFromCollections: true は維持)
理由: Sleep A30 が Amazon US に出ない(人間確認)。Ozlo Sleepbuds 2 は Amazon 検索で上位に出る(人間確認)。
確認: `python3 scripts/build_review.py` → error 0 / warn 0(11本、本記事を含む)

## 変更した箇所

| 場所 | 変更内容 |
|---|---|
| フロントマター description | 変更なし(A30/ANC に触れていないため) |
| 冒頭 Quick answer の CTA ボックス | 「or you want noise reduction as well as sound」を削除。「small sleep earbuds designed to sit low in the ear are the next step」に |
| Sleep Headband vs. Sleep Earbuds「How much outside sound you hear」 | 「some models add noise reduction」を削除。「Many sleep earbuds cover background noise with masking sounds rather than active noise cancellation, so check how each model describes this」に |
| 比較表の前文 | 「The Ozlo Sleepbuds and the Soundcore Sleep A20」→「The Soundcore Sleep A20 and other sleep earbuds」 |
| 比較表 3列目 | 見出し「Sleep earbuds (Soundcore Sleep A30)」→「Sleep earbuds (Ozlo Sleepbuds 2)」。外の音の行「Some physical blocking, plus masking sounds (not active noise cancellation)」。充電の行「Needs charging in its case; check the listing for run time」。Best for「People who find headbands too warm or bulky」(noise reduction を削除)。価格帯 Premium は維持 |
| 比較表 4列目 | 見出し「Ozlo Sleepbuds / Soundcore Sleep A20」→「Soundcore Sleep A20 and other sleep earbuds」。価格帯「Mid-range to premium」→「Varies by model」。他の行は「See our earbuds guide」等のまま(earbuds 記事へ送る) |
| CozyPhones 節「Who it isn't right for」 | 「anyone who wants noise reduction rather than just sound」→「anyone who wants something that also blocks outside sound physically」 |
| 「### Soundcore Sleep A30 — …」節 | 「### Ozlo Sleepbuds 2 — If a Headband Feels Too Warm or Bulky」に全面書き換え。構成は同じ(What it's for / 説明2段落 / Things to keep in mind / Who it isn't right for)。A30 節に無かった CTA ボックスを他の2節と同じ形で追加(https://www.amazon.com/s?k=Ozlo+Sleepbuds+2&tag=quietrecover-20、rel="nofollow sponsored" target="_blank")。節末に「Soundcore also makes sleep earbuds, such as the Sleep A20 …」と earbuds 記事への内部リンク。A30・A30 Special への言及は削除 |
| Move to Earbuds If… | 「You want some help with outside noise…」→「You want something that sits in the ear and covers outside noise with a masking sound, and you don't need active noise cancellation.」 |
| Which Should You Try First? | 「…or you also want noise reduction: try sleep earbuds designed for side sleeping」→「A headband feels too warm or bulky: try small sleep earbuds designed to sit low in the ear, such as Ozlo Sleepbuds 2.」 |
| 最後の CTA ボックス「Prefer earbuds?」 | Ozlo Sleepbuds 2 の Amazon 検索リンク(同上 URL・rel・target)を追加し、earbuds 記事への内部リンクは残した |

本文中に「A30」は残っていない(grep 確認済み)。価格・セール名は書いていない。

## Ozlo Sleepbuds 2 について書いた主張(ファクトチェック対象)

公式(ozlosleep.com)で確かめる前提の一般的な特徴のみ。数字(電池時間・重さ・サイズ・価格)は書いていない。

1. 睡眠専用に設計された小型のイヤホン(small earbuds designed specifically for sleeping)
2. メーカーによると、耳から突き出さず耳の中に低く収まる形(shaped to sit low inside the ear rather than sticking out)
3. ANC(アクティブノイズキャンセリング)ではなく、ノイズマスキング方式。一定の音(落ち着く音・背景音など)を流して周りの音をかき消す
4. イヤホン内で鳴るアラームがある(an alarm that plays through the earbuds)
5. 充電ケースがあり、イヤホンはケースで充電する(charging case / needs charging in its case)
6. 価格帯は premium(相対表現のみ。ヘッドバンドより上)
7. 機能はアップデートで変わり得るので現在の掲載・メーカー説明を確認するよう案内(断定回避)
8. 物理的に外の音を一部遮る(耳に入れる形状による一般論。A30 節から引き継いだ文)

ほかに一般論として追加した文: 「Many sleep earbuds cover background noise with masking sounds rather than active noise cancellation」(Sleep Headband vs. Sleep Earbuds 節)。断定を避けて「check how each model describes this」を付けた。

## 安全面の書き方

- イヤホン内アラームについて「not a substitute for hearing a smoke alarm」と明記
- 医療免責(冒頭の Disclosure、安全節の Not medical advice)は変更なし
- we の一人称、実体験なし(「According to the manufacturer」「The maker also describes」)
