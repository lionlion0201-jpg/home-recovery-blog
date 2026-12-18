# ファクトチェック 2: loftie-vs-hatch-restore-phone-free-bedroom(2026-12-18)

対象: `src/posts/loftie-vs-hatch-restore-phone-free-bedroom.md`
手順: `docs/agents/fact_checker.md`。Amazon は開いていない(WebFetch・ブラウザとも)。価格・金額は調べず、書き足していない。

情報源の取得状況:
- loftie.com のセットアップ・サポートページは WebFetch で取得できた。製品ページ(/products/loftie)は 429 で取得できず、検索結果の公式ページ抜粋で確認した
- help.hatch.co は WebFetch が 403。公式ヘルプの記事タイトルと抜粋(検索結果)で確認した。hatch.co の製品ページ・FAQ・controls guide は取得できた

## ファクトチェック結果: loftie-vs-hatch-restore-phone-free-bedroom

行番号は修正後の記事。

| # | 行 | 項目 | 記事の記述(修正前の要約) | 公式情報 | 判定 | 根拠URL | 修正内容 |
|---|---|---|---|---|---|---|---|
| 1 | L21, L58 | Loftie の現行モデル名 | Loftie Clock(小売では Smart Alarm Clock / Alarm Clock 表記もある) | 公式サイトの表記は "Loftie Clock"(ページタイトルに "Loftie Alarm Clock" もある)。"Clock 2" は見当たらない。派生に Red Shell・Refurbished | 確認済み | https://loftie.com/pages/loftie-set-up / https://loftie.com/products/loftie | なし |
| 2 | L21, L58 | Hatch Restore 3 が現行 | 現行モデルは Restore 3 | 公式製品ページは Restore 3 のみ販売(2025年1月発表) | 確認済み | https://www.hatch.co/restore-3 / https://prnewswire.com/news-releases/new-year-new-hatch-introducing-restore-3-a-phone-free-smart-sleep-clock-that-helps-create-the-perfect-sleep-routine-302338698.html | なし |
| 3 | L21, L241 | Restore 2 の販売状況 | 「販売終了と報じられている」 | Hatch ヘルプ「Do you still sell Restore 2?」で、Restore 2 はもう製造していないと回答 | 確認済み(表現を公式に合わせた) | https://help.hatch.co/hc/en-us/articles/34769571287959-Do-you-still-sell-Restore-2 | "Hatch says it no longer makes the Restore 2" に修正(2箇所) |
| 4 | L27, L59, L85, L148, L225 | Loftie: 初期設定にアプリが要るか | 「アプリが何に必要か確認できなかった」 | 公式: "You need the app for setup."、2.4GHz Wi-Fi に接続。設定後は "pairing to the app is completely optional"、機能は本体で使える | 誤り(未確認扱いだったが公式に明記あり) | https://loftie.com/pages/loftie-set-up / https://loftie.com/pages/loftie-clock-support | 「初期設定はアプリと Wi-Fi が必要、その後アプリは任意(Loftie によると)」に修正 |
| 5 | L60, L85, L139 | Loftie: 日常操作はボタンで可能 | アラーム・スヌーズ・ナイトライト・Blackout は本体ボタン | 公式: アラーム・音・ナイトライトは本体ボタンで操作できる。Blackout はスヌーズ長押し | 確認済み | https://loftie.com/pages/loftie-clock-support | 表のセルを公式の範囲(alarms, sounds, snooze, night light)に修正 |
| 6 | L61, L95, L148 | Loftie: 会員プランの有無 | 「別プランがあるか確認できなかった」 | 任意の Loftie+ 会員(アプリでの追加機能)あり。本体の 100+ の音は会員なしで使える | 誤り(未確認扱いだったが公式に記載あり) | https://byloftie.com/products/loftie / https://byloftie.com/products/loftie-plus | 「任意の Loftie+ がある、内蔵音は会員なしで使える」に修正。金額は書いていない |
| 7 | L63, L95, L128, L141 | Loftie: 100+ の音、ホワイト・ブラウンノイズ | 100 以上の内蔵音、white / brown noise を含む | 公式: 100+ original audio tracks、noise の色に brown を含む | 確認済み | https://loftie.com/products/loftie / https://loftie.com/pages/calming-sounds | なし |
| 8 | L62, L116, L146, FAQ | Loftie: sunrise アラームではない | sunrise alarm として売られていない | 公式製品ページ: "The Loftie Clock is not a sunrise alarm"。sunrise は別製品 Loftie Lamp | 確認済み | https://loftie.com/products/loftie / https://loftie.com/pages/sunrise-alarm-clock | なし |
| 9 | L64, L114 | Loftie: 2段階アラーム | 穏やかな音のあと、少し後に2回目の音。間隔の数字は書かない | 公式: "Every alarm has two parts"。最初の音が鳴ったあと自動でスヌーズし、強めの2回目が続く | 確認済み | https://loftie.com/pages/loftie-clock-support | なし(数字は記事の方針どおり書かない) |
| 10 | L65, L128, L140 | Loftie: Blackout Mode / Red Mode / ナイトライト | Blackout で画面が消える、スヌーズ1回押しでナイトライト、Red Mode あり | 公式: スヌーズ長押しで画面とナイトライトの両方が消える。短押しでナイトライト切替。Red Mode はアプリで設定 | 確認済み(補足あり) | https://loftie.com/pages/loftie-clock-support / https://byloftie.com/pages/clock-light | 「画面とナイトライトが消える」「Red Mode はアプリで設定」に修正 |
| 11 | L66, L101, L237 | Loftie: Wi-Fi なしの動作 | 「確認できない」 | 公式: Wi-Fi は「セットアップ・ソフト更新・新しいコンテンツのみ」。設定後はオフラインモードで使える | 誤り(未確認扱いだったが公式に記載あり) | https://loftie.com/pages/loftie-clock-support | 「設定後はオフラインモードあり」に修正 |
| 12 | L105 | Loftie: 予備バッテリー | バッテリーあり。公式ページ同士で時間が食い違うので数字は書かない | バッテリーありは確認。食い違いは今回確認できず | 一部未確認 | https://loftie.com/pages/loftie-clock-support | 「食い違う」の記述を削り、「時間はサポートページで確認」に修正。数字は書かない |
| 13 | L59, L87 | Hatch: 初期設定にアプリが要るか | セットアップは Hatch アプリ前提 | 公式: Restore 3 の Wi-Fi 接続と初期設定にはスマホと Hatch Sleep アプリが必要。設定を変えるときもスマホが役立つ | 確認済み | https://help.hatch.co/hc/en-us/articles/32214490351511-Is-Restore-3-Phone-Free | 公式の言い方に合わせて修正 |
| 14 | L60, L87 | Hatch: 本体での操作 | 「一部は本体で、多くはアプリ」 | 公式 controls guide: 大きいボタン+ダイヤル(音量・ルーティン開始/停止・スヌーズ・アラーム停止)、一時停止ボタン、アラームのオン/オフ切替 | 確認済み(具体化) | https://www.hatch.co/quickstart/restore-3/controls-guide | 公式に載っている操作だけを挙げる形に修正 |
| 15 | L61, L93, L165, FAQ | Hatch+ 会員の有無・会員なしで使える範囲 | 任意の Hatch+ で追加コンテンツ。本体は会員なしで使える | 公式 FAQ: "a subscription is not required"。睡眠音・光・Sunrise Alarm・Rest reminder は会員なしで使える。Hatch+ の音は星マーク | 確認済み | https://www.hatch.co/faqs / https://help.hatch.co/hc/en-us/articles/24037840436247-Is-Hatch-Required-for-your-Restore / https://help.hatch.co/hc/en-us/articles/33599031105559-What-sounds-do-I-get-for-free | なし |
| 16 | L62, L120 | Hatch: sunrise 型の光 | 起床前に光が徐々に明るくなり、音が加わる | 公式: "Original sunrise alarm clock"。起床30〜60分前から光と音が徐々に増す | 確認済み | https://www.hatch.co/restore-3 / https://www.hatch.co/blog/sunrise-alarm-clock-productivity | なし |
| 17 | L120 | Hatch: 就寝時の光 | 暗めの読書灯、消えていく光 | 就寝前の暖色の暗い光(Unwind)は確認。Restore 3 の「読書灯」は公式で確認できず | 未確認(一部) | https://www.hatch.co/blog/light-for-a-better-sleep-routine | 「wind-down routine の一部として暖色の暗い光」に弱めた |
| 18 | L63 | Hatch: 内蔵の睡眠音・アラーム音 | 内蔵の睡眠音・起床音あり。Hatch+ で追加 | 公式: 無料の睡眠音・アラーム音あり。Hatch+ で追加 | 確認済み | https://help.hatch.co/hc/en-us/articles/33599031105559-What-sounds-do-I-get-for-free | なし |
| 19 | L65, L129, L164 | Hatch: 時計表示を消せる | quickstart guide で、表示を隠せてタップで時刻表示 | 公式: アプリで Clock Display を Always Off / Off at Night にできる。隠しているときはタップで時刻が出る(controls guide) | 確認済み(出典名を修正) | https://help.hatch.co/hc/en-us/articles/41557298745623-Restore-3-Clock-Display-Settings-Guide / https://www.hatch.co/quickstart/restore-3/controls-guide | 出典を "help pages" / "controls guide" に修正 |
| 20 | L66, L101, L237 | Hatch: Wi-Fi なしの動作 | 「確認できない」 | 公式: Restore 3 は Wi-Fi が必要(2.4GHz)。オフライン時に何が動くかの記載は見つからず | 一部確認(必要なことは確認、オフライン挙動は未確認) | https://help.hatch.co/hc/en-us/articles/41557487456663-Is-Wi-Fi-required / https://www.hatch.co/quickstart/restore-3/controls-guide | 「Hatch は Wi-Fi が必要としている。オフライン時の挙動は明記なし」に修正 |
| 21 | L67, L172 | 価格帯 | 両方 premium | 金額は調べない方針。相対表現のみ | 照合対象外 | - | なし |

集計: 確認済み 13 / 一部のモデルのみ 0 / 未確認 3(#12, #17, #20 の一部) / 誤り 3(#4, #6, #11。いずれも「未確認」と書いていたが公式に答えがあったもの。内容が逆だった記述はなし) / 修正 20 箇所

補足: 「一部のモデルのみ」に当たるもの(Red Shell だけ本体下部に赤いナイトライトがある等)は記事に書かれていないため対象なし。

## 修正後の確認
- `scripts/review_lib.py` の `check_article()`(`check_amazon_policy()` を含む)を実行: issues 0(error 0 / warn 0)。`check_amazon_policy()` 単独でも 0
- `tag=quietrecover-20` 6箇所・`rel="nofollow sponsored"` 6箇所(修正前と同じ)。`$` 付きの金額なし
- フロントマター・CTA の構造・冒頭と末尾の免責・内部リンクは変更なし

## 人間確認として残すもの
- Amazon 確認(下のリスト参照)
- Hatch の初期設定で Hatch+ の無料体験の登録を求められる(Hatch ヘルプ「I can't set up my Restore 3 without a free trial, is this normal?」https://help.hatch.co/hc/en-us/articles/36254920407575 。後で解約できる)。記事は「Hatch+ は任意」とだけ書いている。新しい主張を足さない方針のため加えていない。会員なしで使いたい読者には大事な点なので、1文足すかどうかは編集長・人間が判断
- Loftie の予備バッテリーの持続時間: サポートページに数字がある。記事は数字を書かない方針のまま
- help.hatch.co は 403 で本文を直接読めず、検索結果の公式抜粋で判定した。気になる場合は人間がブラウザで #3・#13・#15・#20 の記事を開いて確認

## Amazon 確認リスト(人間用)

`python3 scripts/list_amazon_links.py loftie-vs-hatch-restore-phone-free-bedroom` の結果より。2本とも tag_ok: true。配送先を米国の郵便番号(例: 10001)にしてから開く。

| 商品 | 検索リンク | 記事で前提にしていること(形・方式・機能) | 見つからない・ずれのときの対応 |
|---|---|---|---|
| Loftie Clock(記事 L75・L155・L252) | https://www.amazon.com/s?k=Loftie+Clock&tag=quietrecover-20 | 白いベッドサイド時計。sunrise アラームではなく、音中心の2段階アラーム。100+ の内蔵音、Blackout Mode(画面とナイトライトを消す)。"Loftie Smart Alarm Clock" / "Loftie Alarm Clock" 表記も一致とみなす。Red Shell・整備品が出ても Loftie Clock なら一致。Loftie Lamp(sunrise ライト)しか出ない場合は「ずれ」 | 差し替え先は設計図で決まっていない。2機種比較の記事のため、Loftie が見つからない場合は記事を承認せず、アーキテクト・ディレクターに戻す(候補: sunrise-alarm-clocks-wake-up-light-comparison への Loftie 追記に切替えるという設計図の代替案)。リンクだけ外す場合は CTA から Loftie の行を消さず、公式サイトへの誘導に替えるかを人間が判断 |
| Hatch Restore 3(記事 L76・L177・L253) | https://www.amazon.com/s?k=Hatch+Restore+3&tag=quietrecover-20 | Hatch の第3世代 Restore。sunrise 型の光+音、ボタンとダイヤル付き、Hatch アプリでルーティン設定、任意の Hatch+。Restore 2 や初代 Restore、Hatch Sleep Clock が上位に出る場合は「ずれ」 | 差し替え先は設計図で決まっていない。Restore 3 が見つからない場合は記事を承認せず、アーキテクト・ディレクターに戻す。Restore 2 への差し替えは不可(Hatch は製造終了、記事は Restore 3 のみ扱う方針) |

## 再確認(差し戻し後)
対象: レビュワーが足した3文(Membership 節 / FAQ / Alternative 節)。help.hatch.co の記事本文は WebFetch で 403。WebSearch が返した Hatch 公式ヘルプの要約で確認した。

根拠URL:
- https://help.hatch.co/hc/en-us/articles/36254920407575 (Restore 3 の設定で無料体験の登録が必要と説明。いつでも解約でき、基本機能は使い続けられる)
- https://help.hatch.co/hc/en-us/articles/28695009952535 (Is Hatch+ Required?)
- https://help.hatch.co/hc/en-us/articles/31399857130007 (How do I cancel Hatch+?)

| 文 | 判定 | 根拠・修正 |
|---|---|---|
| 1. Membership 節「According to Hatch's help center, the app may prompt you to start a Hatch+ free trial during setup, which you can cancel afterward.」 | OK(範囲内) | Hatch は「設定時に無料体験の登録が必要」と説明しており、記事の "may prompt" はそれより弱い。解約可能も一致。金額・日数なし。変更なし |
| 2. FAQ「…Hatch notes that setup may prompt you to start a Hatch+ free trial, which you can cancel afterward.」 | OK | 同上。変更なし |
| 3. Alternative 節「…so if you'd rather not sign up, check Hatch's help center for the setup steps before you buy.」 | 超過の恐れ → 修正 | 「登録を避けられる」と読める。Hatch は設定に必要と説明しており、避けられるとは言っていない。「Setup may prompt you to start a Hatch+ free trial, which you can cancel afterward, so check Hatch's help center for the current setup steps before you buy.」に弱めた |

補足: 体験期間(30日)・自動更新の注意はヘルプにあるが、指示どおり記事には書いていない。
機械チェック(修正後): check_article / check_amazon_policy とも error 0。tag=quietrecover-20 と rel="nofollow sponsored" は変更なし。

## 再確認(差し戻し2回目の後・進行役)
2回目の修正で3文の "may prompt" が "requires starting a Hatch+ free trial, which you can cancel afterward" になった。上の再確認で照合済みの Hatch 公式ヘルプ(Restore 3 の設定で無料体験の登録が必要・いつでも解約できる)の範囲内で、新しい主張・数字・金額は増えていない。判定: OK(修正なし)。
