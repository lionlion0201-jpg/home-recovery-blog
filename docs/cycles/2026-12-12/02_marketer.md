# 02 マーケター(2026-12-12)

## 前提(データの状態)
- アナリスト所見: 記事の比較・型の比較ともに「データ不足」(セッション最大6/100、affiliate_click 全記事0)。選定理由に「データ」の根拠は使わず、従来方針(悩みの検索語 + 買う気のある語 + 勝っている記事の周辺)で選ぶ。
- 前回(12/05)の提案2本(red-light-therapy-vs-sauna-blanket、white-noise-machine-for-snoring-partner)は現在 src/posts に下書き(published: false)として存在する。今回は種にせず、重複を避ける。
- 避けたもの:
  - 下書き9本と同テーマ(heated-seat-massager、non-wearable-sleep-tracker、quiet-air-purifier ほか)。
  - couples 2記事の取り合い(dual heating and cooling)。決定待ちのため新記事にしない。
  - 「orion intelligence」: 製品・機能が未確認。
  - Hatch 系の機種名対決: 下書き light-therapy-lamp-vs-sunrise-alarm-clock と同分野のため見送り(順位67〜89位で根拠も薄い)。
  - クリスマス・年末セール・ギフト色の強いテーマ、期間限定セール名、価格表記。
- 公開は数日後〜1月の想定。両テーマとも季節に依存しない。

## 提案1: Whoop vs Apple Watch(睡眠トラッキング)

- テーマ名: Whoop vs. Apple Watch for Sleep Tracking: Which Fits Your Nights?
- 仮スラッグ: whoop-vs-apple-watch-sleep-tracking
- 狙う検索語: `whoop vs apple watch for sleep` / `whoop vs apple watch sleep tracking`
- カテゴリ: sleep-tracking-aids
- 想定読者: 睡眠の記録機器を選んでいる段階で、「画面付きの腕時計型」か「画面なしのバンド型」かで迷っている人。毎晩つけて寝るので装着感・充電のタイミング・月額の有無が判断軸になる。
- 選定理由:
  - 事実(データに基づく部分): 検索表示が最も多い記事は oura-vs-whoop(132回、平均41.7位)。次いで Apple Watch vs Oura も機種名を含む語で表示が出ている(25〜70位)。ただし表示100未満の記事が大半でクリックは0、「データ不足」。傾向の結論には使わない。
  - 事実: 公開36本に Oura を含む比較(Oura vs Whoop、Oura vs Apple Watch)はあるが、Whoop と Apple Watch の組み合わせは無い。3記事の三角形が1辺欠けている。
  - 推測: 「A vs B」型は購入直前の比較検索になりやすい。同じ読者層の3記事を内部リンクで束ねると、既存2記事(順位が低い)の底上げにもなる可能性がある。需要の大きさは未検証。
  - 従来方針: 単価が高い機器カテゴリ。Whoop は会員制で、購入導線の有無は `asp_playbook.md` で要確認。
- 注意: 機種の世代名(Apple Watch の型番など)は古くなりやすい。検索語は世代名なしの総称を主にする。睡眠データは医療診断ではない旨を明記する。
- 狙うASP: Amazon Associates US(Apple Watch)。Whoop は紹介プログラムの有無と規約を要確認。
- 内部リンク候補(公開済み):
  1. oura-ring-vs-whoop-sleep-tracking(同じ検索語群。双方向)
  2. apple-watch-vs-oura-ring-sleep-tracking(双方向)
  3. smart-ring-no-subscription-oura-alternative(月額なしを重視する読者の受け皿)

## 提案2: 横向き寝のための睡眠用ヘッドホン

- テーマ名: Best Sleep Headphones for Side Sleepers: Headband vs. Earbuds
- 仮スラッグ: sleep-headphones-for-side-sleepers
- 狙う検索語: `best sleep headphones for side sleepers` / `sleep headband vs sleep earbuds`
- カテゴリ: sleep-environment
- 想定読者: 横向きで寝ると耳が当たって痛い、イヤホンが外れる、寝返りで音が止まる、という悩みで音を流しながら寝たい人。パートナーを起こしたくない、同居の音を遮りたい人も含む。
- 選定理由:
  - 事実(データに基づく部分): 該当する検索データは無い(アナリスト所見に語なし)。したがって「データ不足のため従来方針」。
  - 事実: 既存の sleep-earbuds-vs-earplugs-snoring-partner は「いびきを遮る耳栓かイヤホン」、sleep-mask-for-side-sleepers は「マスク」。「横向き寝 × 音を流すヘッドバンド型/イヤホン型」は記事が無い。
  - 推測: 「for 〜(悩み)」+「best」の買う気のある語。ノイズ・睡眠環境の記事群(1ページ目に入っている)と読者が重なり、内部リンクで補完しやすい。需要は未検証。
  - 取り合いの注意: sleep-earbuds 記事と「sleep earbuds」の語で接する。本記事は「横向き寝の圧迫・外れ」を主軸にし、公開後に同じ検索語で2記事が出ないかを確認する。sleep-mask-for-side-sleepers の「耳の圧迫」とも近いので、リンクで役割を分ける。
  - 予備案: 静音ファン(quiet fan for bedroom)。冬は需要が弱い可能性があり、今回は見送り。
- 注意: 音量の上げすぎ・長時間の使用による耳への負担と、外の音(警報など)が聞こえにくくなる点は書く(情報提供であり医療アドバイスではない旨も明記)。
- 狙うASP: Amazon Associates US が基本。ブランド直販の案件は `asp_playbook.md` で要確認。
- 内部リンク候補(公開済み):
  1. sleep-earbuds-vs-earplugs-snoring-partner
  2. sleep-mask-for-side-sleepers(登録済み。横向き寝の悩みで同じ読者)
  3. white-noise-machines-vs-sound-machines-light-sleepers(耳に着けない選択肢への誘導。1ページ目の記事)

## 人間への要対応
- 提案1: Whoop のアフィリエイト導線(紹介プログラムの有無・規約)の確認は、公開前までに必要。
- アナリスト所見の持ち越し項目(未登録4本の登録リクエスト、couples 2記事の方針決定、orion の確認、ピン取得停止)は本提案とは独立。引き続き人間作業。
