# ディレクター判定 2: loftie-vs-hatch-restore-phone-free-bedroom(2026-12-18)

## 照合したファイル(すべて実際に Read)
| ファイル | 照合した見出し・箇所 |
|---|---|
| `docs/agents/director.md` | チェックリスト / 最終公開承認について / 出力フォーマット |
| `海外アフィ/rule of foreign affiliate.md`(共通ルール。読み込み成功) | サイトの声 / 絶対NG表現 / セール記事・価格の書き方(守ること 1〜6) / 読者への姿勢 / 各エージェントの境界 |
| `docs/agents/reviewer.md` | 執筆ルール(一人称テスト表現禁止・効果断定禁止・CTAボックス・nofollow sponsored・quietrecover-20) |
| `docs/cycles/2026-12-18/03_architect_2.md` | 見出し構成(H2/H3) 0〜12 / 比較表の軸 / 向いていない人 / CTA配置 / 医療免責の位置 / 内部リンク / 差別化 |
| `docs/cycles/2026-12-18/04_factcheck_2.md` | 結果表 #1〜#21 / 修正後の確認 / 人間確認として残すもの(Hatch 無料体験) / Amazon 確認リスト |
| `src/posts/loftie-vs-hatch-restore-phone-free-bedroom.md` | 全256行 |
| 内部リンク先4本のフロントマター / `sunrise-alarm-clocks-wake-up-light-comparison` と `light-therapy-lamp-vs-sunrise-alarm-clock` の見出し一覧 / `white-noise-machine-without-light` の Loftie 節 | 重複・公開状態の確認 |
| `scripts/review_lib.py` | `check_article` / `check_amazon_policy` を実行 |

## 機械チェックの結果
- `check_article(post, posts, config)`: **issues 0**
- `check_amazon_policy(body, config)`: **issues 0**
- 手作業 grep: `$`+数字・% off・coupon・free shipping・Prime・Black Friday なし / "we tested" "always" "guaranteed" "cures" "everyone should" なし / `YOURTAG` なし / 素の `](/posts/` なし

## チェックリスト
| 項目 | 結果 | 根拠 |
|---|---|---|
| 共通ルール(ジャンル・文体 we・NG表現・読者への姿勢)と矛盾しない | OK(1点を除く) | 一人称は we。L13 で「使っていない」と明示。効果断定なし(L46 "may make that change easier")。ただし下記「指摘1」は読者への姿勢(後悔されない密度)と正確性に関わる |
| 設計図の見出し構成から逸脱していない | OK | H2 0〜12・各H3が設計図どおり。タイトルは案2、メイン/副キーワードとも見出しに入っている |
| 絶対NG表現なし | OK | 上記 grep・目視 |
| 「向いていない人」 | OK | L212〜219。設計図の6項目すべて |
| rel="nofollow sponsored" | OK | Amazon リンク6本すべて |
| tag=quietrecover-20 | OK | 6本すべて。プレースホルダーなし |
| 内部リンクが `{{ '/posts/xxx/' \| url }}` 形式 | OK | 5箇所すべて |
| 未設定 ASP のプレースホルダーなし | OK | |
| 手書き価格なし | OK | 価格帯は "Premium" の相対表現のみ。値引き・クーポン・送料・セール名なし。Amazon 画像なし |
| 医療免責 | OK | L49 ボックス(見出し2末尾)、L256 短縮版(まとめ末尾)。設計図どおり |
| FTC 開示 | OK | L13 冒頭+各CTA直近(L74・L154・L176・L251) |
| タイトル・メタディスクリプションの重複 | OK | 全50記事で重複なし |
| フロントマター形式 | OK | layout / title / description / date / tags あり。`published: false` / `permalink: false` / `eleventyExcludeFromCollections: true` の3点あり |
| 内部リンク先が公開済み | OK | 4本とも `published: false` なし。publishAt: sunrise 10/07、white-noise-without-light 11/06、day-sleepers 11/25、light-therapy 12/18 09:00 JST(確認時刻 12/18 23:15 JST で公開済み) |
| 既存2記事との主題の重複 | OK(許容範囲) | sunrise-alarm-clocks は Hatch・Philips・Lumie の3機種で「起きる側」が主題、Loftie を扱っていない。app/subscription 節(L151〜)は一般論のチェックリストで、本記事は2機種の具体差(初期設定・Loftie+/Hatch+・オフライン)なので書き分けできている。light-therapy とは lux・光療法を扱わず、1リンクで誘導するだけ。重複は「中」だが取り下げ水準ではない |

## ファクトチェッカー保留事項の判断: Hatch の初期設定で Hatch+ 無料体験の登録を求める点
**記事に足すべき。差し戻し理由に含める。**
- 本記事の主な読者は「アプリや会員を避けたい人」。記事は Hatch+ を「任意」「No(会員は不要)」と書き(L61・L93・L165・L185・L229)、"I don't want a membership" への回答も「任意なので乗り換え理由にならない」としている(L185)。初期設定の段階で無料体験の登録を求められる事実を書かないと、購入後に「任意と書いてあったのに登録させられた」と感じさせるおそれがあり、共通ルールの「正確性」「買った後に後悔されない密度」に反する
- 「会員は不要」という記述自体は誤りではない(後で解約できる)ので、書き換えではなく補足1文で足りる

## 判定: 差し戻し

### 差し戻し指示
- 指摘事項1: [L93 Membership 節の Hatch 段落] → "The device works without it." の直後に、Hatch のヘルプセンターによると初期設定の途中で Hatch+ の無料体験の開始を求められる場合があり、体験は後で解約できる旨を1文で加える(例: "Hatch's help center notes that setup may ask you to start a Hatch+ free trial, which you can cancel afterward." 程度。断定を避け、出典を Hatch に帰属させる)。金額・体験期間の日数は書かない
- 指摘事項2: [L229 FAQ "Does Hatch Restore 3 need a membership?"] → "No." の回答に同じ趣旨を短く加える(「会員は必須ではないが、初期設定で無料体験の登録を求められることがある、と Hatch は説明している」)
- 指摘事項3: [L185 Alternative 節 "I don't want a membership."] → 「Hatch+ は任意」の後に、設定時に無料体験の登録が出る場合があるので、登録を避けたい人は事前に Hatch のヘルプで手順を確認するよう一言添える
- 指摘事項4(ファクトチェッカーへ): 出典 https://help.hatch.co/hc/en-us/articles/36254920407575 は 403 で本文未読(検索結果の抜粋のみ)。追記した文言が抜粋の範囲を超えていないかを再確認する。可能なら人間がブラウザで記事本文を開いて確認

→ 差し戻し先: レビュワー(指摘1〜3)→ ファクトチェッカー(指摘4)。修正は3箇所の補足のみで、見出し構成・CTA・リンクは変更不要。修正後に `check_article` を再実行し、ディレクターへ再提出

## 任意(差し戻し理由ではない)
- 設計図では light-therapy への内部リンクを FAQ にも置く案だったが、現状は「向いていない人」のみ。なくても可
- 比較表に「向いていない人」の行がない(設計図の軸10)。"Best for" 行と本文の「向いていない人」節で足りているため問題にしない
- 別記事の不整合(本記事の判定とは無関係): `white-noise-machine-without-light` L118・L120 は「Loftie の公式ページ同士でバッテリー時間が食い違う」「Blackout Mode でナイトライトも消えるか確認できない」と書いているが、今回の FC #10・#12 で「長押しで画面とナイトライトの両方が消える」「食い違いは確認できず」となった。公開中記事なので、別作業で直すか人間が判断

## 人間に残すもの(差し戻し理由にしない)
- Amazon 確認(FC の Amazon 確認リスト2件。Loftie が見つからない場合は記事を承認せず設計図の代替案へ)
- 最終公開承認は人間が行う

## 修正(レビュワー)
根拠: `04_factcheck_2.md`「人間確認として残すもの」の Hatch ヘルプ(https://help.hatch.co/hc/en-us/articles/36254920407575 、初期設定で Hatch+ 無料体験の登録を求められる・後で解約できる)。金額・体験期間は書いていない。断定を避け "may prompt" とし、出典を Hatch に帰属させた。他の箇所は変更なし。

| 箇所 | 追加した1文 |
|---|---|
| 指摘1: Membership 節の Hatch 段落("The device works without it." の直後) | "According to Hatch's help center, the app may prompt you to start a Hatch+ free trial during setup, which you can cancel afterward." |
| 指摘2: FAQ "Does Hatch Restore 3 need a membership?" | "The device works with its built-in features without it, though Hatch notes that setup may prompt you to start a Hatch+ free trial, which you can cancel afterward."(既存文の後半に追加) |
| 指摘3: Alternative 節 "I don't want a membership." | "Setup may prompt you to start a Hatch+ free trial, so if you'd rather not sign up, check Hatch's help center for the setup steps before you buy." |

- 機械チェック(修正後): `check_article` issues 0 / `check_amazon_policy` issues 0
- 次: ファクトチェッカー(指摘4: 追記文言がヘルプ記事抜粋の範囲内かの再確認)

## 再判定(2回目の提出)

### 照合したファイル(すべて実際に読んだ)
| ファイル | 照合した箇所 |
|---|---|
| `docs/agents/director.md` | チェックリスト / 出力フォーマット / 最終公開承認 |
| `海外アフィ/rule of foreign affiliate.md`(共通ルール。読み込み成功) | サイトの声 / 絶対NG表現 / 価格の書き方 / 読者への姿勢 |
| `docs/cycles/2026-12-18/05_director_2.md` | 前回の差し戻し指示1〜4 / 「## 修正(レビュワー)」 |
| `docs/cycles/2026-12-18/04_factcheck_2.md` | 結果表 / 人間確認 / 「## 再確認(差し戻し後)」 |
| `src/posts/loftie-vs-hatch-restore-phone-free-bedroom.md` | 全256行 |
| `scripts/review_lib.py` | `check_article` / `check_amazon_policy` を実行 |

### 機械チェック
- `check_article`: issues 0 / `check_amazon_policy`: issues 0
- `tag=quietrecover-20` 6本・`rel="nofollow sponsored"` 6本(Amazon リンク6本すべて)
- 手作業 grep: `$`+数字・% off・coupon・free shipping・Prime・Black Friday・YOURTAG・"we tested"・"guaranteed"・"cures"・"everyone should"・素の `](/posts/` なし
- 免責: L13(冒頭)・L49(ボックス)・L256(末尾)あり
- 下書き3行: `published: false` / `permalink: false` / `eleventyExcludeFromCollections: true` あり

### 前回指摘の解消状況
| 指摘 | 状況 |
|---|---|
| 1. Membership 節(L93) | 追記あり。ただし表現の強さに問題(下記) |
| 2. FAQ(L229) | 追記あり。同上 |
| 3. Alternative 節(L185) | 追記あり。FC が「避けられる」と読める部分を削除済み。同上 |
| 4. FC による範囲確認 | 実施済み。新たな問題は表現の弱さのみ |
| その他 | 3箇所以外の変更なし。新しいNG表現・価格・リンク不備なし |

### "may prompt" の強さの判断: 誤解を招く。直すべき
- Hatch 公式ヘルプは、Restore 3 の設定には無料体験の開始が「必要」と説明している(ヘルプ記事の題名自体が「無料体験なしでは設定できないが正常か」という問い)。記事の "may prompt"(求められることがある)は「出ないこともある/断れることもある」と読める
- この記事の主な読者は「会員を避けたい人」で、L185 は "I don't want a membership." への答え。この読者が一番知りたい点を、公式より弱く書いている。購入後に「必ず登録させられた」と感じさせるおそれがあり、共通ルールの「正確性」「買った後に後悔されない密度」に反する
- 直し方は3箇所の "may prompt" を言い切りに替えるだけ。金額・体験期間・自動更新は前回どおり書かない

## 判定: 差し戻し

- 指摘事項1: [L93 Membership 節] "the app may prompt you to start a Hatch+ free trial during setup, which you can cancel afterward." → "setting up the Restore 3 requires starting a Hatch+ free trial, which you can cancel afterward." に替える("According to Hatch's help center," は残す)
- 指摘事項2: [L229 FAQ] "though Hatch notes that setup may prompt you to start a Hatch+ free trial, which you can cancel afterward." → "though Hatch notes that setup requires starting a Hatch+ free trial, which you can cancel afterward." に替える。冒頭の "No." は残してよい(会員の継続は不要なため)
- 指摘事項3: [L185 Alternative 節] "Setup may prompt you to start a Hatch+ free trial, which you can cancel afterward," → "Hatch says setup requires starting a Hatch+ free trial, which you can cancel afterward," に替える。後半("so check Hatch's help center for the current setup steps before you buy.")は残す
→ 差し戻し先: レビュワー(3箇所の言い換えのみ。見出し・CTA・リンクは変更不要)。修正後に `check_article` を再実行し、ディレクターへ再提出。FC の再確認は不要(FC 再確認で「必要」と確認済みの内容に合わせるだけのため)

## 人間に残すもの(差し戻し理由にしない)
- Amazon 確認(04_factcheck_2.md の Amazon 確認リスト2件)
- help.hatch.co は 403 のため本文は検索結果の要約で確認。気になる場合は人間がブラウザで https://help.hatch.co/hc/en-us/articles/36254920407575 を開いて確認
- 最終公開承認は人間が行う

## 修正(レビュワー・2回目)

差し戻し指示1〜3のとおり、3箇所の "may prompt" を公式ヘルプ(https://help.hatch.co/hc/en-us/articles/36254920407575)どおりの「必要」に言い切った。解約できる旨は 04_factcheck_2.md の再確認で確認済みの範囲のみ。金額・体験期間・自動更新は書いていない。見出し・CTA・リンク・その他の文は変更なし。

| 箇所 | 修正前 | 修正後 |
|---|---|---|
| L93 Membership 節 | According to Hatch's help center, the app may prompt you to start a Hatch+ free trial during setup, which you can cancel afterward. | According to Hatch's help center, setting up the Restore 3 requires starting a Hatch+ free trial, which you can cancel afterward. |
| L185 Alternative 節 | Setup may prompt you to start a Hatch+ free trial, which you can cancel afterward, so check Hatch's help center for the current setup steps before you buy. | Hatch says setup requires starting a Hatch+ free trial, which you can cancel afterward, so check Hatch's help center for the current setup steps before you buy. |
| L229 FAQ | …though Hatch notes that setup may prompt you to start a Hatch+ free trial, which you can cancel afterward. | …though Hatch notes that setup requires starting a Hatch+ free trial, which you can cancel afterward. |

機械チェック(修正後): `check_article` issues 0 / `check_amazon_policy` issues 0(error 0)。`tag=quietrecover-20` 6本・`rel="nofollow sponsored"` 6本で変更なし。`$`+数字なし。記事内に "may prompt" は残っていない。

## 最終判定(3回目の提出)

### 照合したファイル(すべて実際に読んだ)
| ファイル | 照合した箇所 |
|---|---|
| `docs/agents/director.md` | チェックリスト / 最終公開承認について / 出力フォーマット |
| `海外アフィ/rule of foreign affiliate.md`(共通ルール。読み込み成功) | サイトの声 / 絶対NG表現 / セール記事・価格の書き方 / 読者への姿勢 / 各エージェントの境界 |
| `docs/cycles/2026-12-18/05_director_2.md` | 判定1・2回目の差し戻し指示 / 修正(レビュワー)1・2回目 |
| `docs/cycles/2026-12-18/04_factcheck_2.md` | 結果表 #1〜#21 / 人間確認 / Amazon 確認リスト / 再確認(差し戻し後)/ 再確認(差し戻し2回目の後・進行役) |
| `src/posts/loftie-vs-hatch-restore-phone-free-bedroom.md` | 全256行 |
| 内部リンク先4本(`load_posts()` で下書き判定・公開日) | sunrise-alarm-clocks 10/07、white-noise-without-light 11/06、day-sleepers 11/25、light-therapy 12/18 09:00 JST。4本とも下書きではない(確認時刻 12/18 23:22 JST で公開済み) |
| `scripts/review_lib.py` | `check_article` / `check_amazon_policy` を実行 |

### 機械チェック
- `check_article`: issues 0 / `check_amazon_policy`: issues 0
- `tag=quietrecover-20` 6本・`rel="nofollow sponsored"` 6本(Amazon リンク6本すべて)
- grep: `$`+数字・% off・coupon・free shipping・Prime・Black Friday・YOURTAG・"we tested"・"always"・"guaranteed"・"cures"・"everyone should"・素の `](/posts/`・"may prompt" いずれもなし。"I" は読者の発言の引用と FAQ の質問文のみ(L187・L188・L235・L239)
- 内部リンク5箇所すべて `{{ '/posts/xxx/' | url }}` 形式
- FTC 開示: L13 冒頭+各CTA直近(L74・L154・L176・L251)
- 医療免責: L13・L49(ボックス)・L256
- 下書き3行: `published: false` / `permalink: false` / `eleventyExcludeFromCollections: true` あり

### 前回指摘の解消状況
| 指摘 | 状況 |
|---|---|
| 1. L93 Membership 節 | 解消。"According to Hatch's help center, setting up the Restore 3 requires starting a Hatch+ free trial, which you can cancel afterward." |
| 2. L229 FAQ | 解消。"…though Hatch notes that setup requires starting a Hatch+ free trial, which you can cancel afterward." |
| 3. L185 Alternative 節 | 解消。"Hatch says setup requires starting a Hatch+ free trial, which you can cancel afterward, so check…" |
| FC の確認 | 04_factcheck_2.md 末尾の再確認2つで、公式ヘルプ(設定に無料体験の登録が必要・解約できる)の範囲内と確認済み |
| 新たな問題 | なし。3箇所以外の変更なし。金額・体験期間・新しい主張の追加なし |

## 判定: 承認

- プロモーターへ引き渡し可能(ディレクターの判定はチェックリスト照合まで。公開の最終承認は人間が行う)

### 人間確認として残る項目(差し戻し理由にしない)
1. **Amazon 確認**(04_factcheck_2.md の Amazon 確認リスト2件。米国の郵便番号で開く)。Loftie Clock または Hatch Restore 3 が見つからない・別製品しか出ない場合は、この承認を取り消して公開しない(設計図の代替案へ戻す)
2. **Hatch の無料体験の扱い**: help.hatch.co は 403 で本文を直接読めておらず、検索結果の公式要約で確認した。必要なら https://help.hatch.co/hc/en-us/articles/36254920407575 をブラウザで開いて「設定に無料体験が必要・解約できる」を確認。なお FC によるとヘルプには体験終了後の自動更新の注意もあるが、記事は指示どおり書いていない("cancel afterward" で足りるかは人間が判断)
3. **最終公開承認**(下書き3行を外して公開日を決める作業を含む)
4. 別記事の件(本記事の承認とは無関係): `white-noise-machine-without-light` L118・L120 の Loftie の記述が今回の FC #10・#12 と食い違う。別作業で直すか人間が判断
