# 04 ファクトチェック 追加確認(2026-12-05)

人間の Amazon 確認(HigherDOSE の出品2種類、Dreamegg の比較表・安全情報の画像2枚)を反映し、残りを公式情報で調べた。Amazon は開いていない。価格は記事に書いていない(画像に写っている価格も不使用)。
注: higherdose.com・dreamegg.com は WebFetch が 429/接続確認ページで開けなかったため、公式ドメインに絞った検索の抜粋と、HigherDOSE が自社 Shopify CDN で公開している取扱説明書 PDF(本文を取得して確認)を使った。

## ファクトチェック結果: red-light-therapy-vs-sauna-blanket

| # | 行 | 主張(要約) | 判定 | 根拠URL | 対応 |
|---|---|---|---|---|---|
| 1 | L128 | HigherDOSE は自社サイトと他の小売店で販売(Amazon を含む) | 確認済み | 人間の Amazon 確認(2026-12-05、出品2種類)/ https://www.sephora.com/product/P508197 | 「including Amazon」を追記 |
| 2 | L135 | Amazon にあるか分からない前提の文言 | 誤り(古い前提) | 人間の Amazon 確認 | 「Amazon にある。複数の版が出ることがあるのでモデル名を確認。出品者が HigherDOSE 本体か正規販売店かを確認」に修正 |
| 3 | L141 | CTA の文言「Check Amazon listings for HigherDOSE」 | 修正(文言のみ) | 同上 | 「Check HigherDOSE on Amazon」に変更。URL・tag・rel は触らず |
| 4 | L135 | Amazon の2種類が何か | 未確認 | https://higherdose.com/collections/sauna-blanket-collection (公式: 黒と限定のリネン柄)/ 小売店では V3(面ファスナー)と V4(ファスナー)が併売: https://www.dickssportinggoods.com/p/higherdose-infrared-sauna-blanket-22yhzav4snblnktxxeac/22yhzav4snblnktxxeac | 版の違いか色違いか特定できず。記事は特定の版を前提にしていない(「Infrared Sauna Blanket」としか書いていない)ので矛盾はない。「more than one version may appear. Check the model name」と書いた |
| 5 | L111 | 「Some manuals」にペースメーカー等の警告がある | 確認済み(具体化) | https://cdn.shopify.com/s/files/1/2262/6551/files/Sauna_Blanket_V3_-_Manual.pdf?4654 (HigherDOSE V3 取扱説明書 p.3「CONSULT A DOCTOR BEFORE USE … NOT RECOMMENDED WITHOUT YOUR DOCTOR'S APPROVAL」: heart defibrillator or other implantable devices / metal or other body implants, including breast implants / pregnant or breastfeeding) | 「HigherDOSE's manual for its V3 blanket, for example, says…」に具体化。「pacemaker」という語は説明書に無いため使わず、説明書の語(defibrillator / implantable device)に合わせた。版で違う可能性を明記 |
| 6 | L240 | 子どもへの使用(前回は未確認で弱めていた) | 確認済み | 同上 V3 説明書 p.5「Do not use this heated product with an infant, child …」 | 「HigherDOSE's V3 manual, for example, says not to use the blanket with an infant or child」を追記 |
| 7 | L63 | 「bed, couch, or yoga mat の上に広げる」 | 一部誤り(説明書と食い違い) | 同上 p.5・p.7「Do not use … on a waterbed, latex or memory foam bed or couch」/ HD TIP: massage table or yoga mat | 「説明書が認める面(ヨガマットなど)。低反発などのベッド・ソファを除外する説明書があるので確認」に修正 |
| 8 | L236 | ペースメーカー等・金属インプラントは医師に相談 | 確認済み | 同上 | なし(#5 と整合) |

集計: 確認済み 4(#1, #5, #6, #8。#3 は文言のみの修正) / 一部のモデルのみ 0 / 未確認 1(#4) / 誤り 2(#2, #7) / 修正 6 箇所(L63, L111, L128, L135, L141, L240)

## ファクトチェック結果: white-noise-machine-for-snoring-partner

| # | 行 | 主張(要約) | 判定 | 根拠URL | 対応 |
|---|---|---|---|---|---|
| 1 | L87, L126 | Classic D1 は 24 音 | 確認済み | Dreamegg's Amazon listing(人間確認の画像 dreamegg_compare_amazon.webp)/ https://dreamegg.com/products/classic-d1 | 表と本文に「24」を追記 |
| 2 | L88 | 電源: コンセント式(前回は「公式で確認できず」) | 確認済み | Dreamegg's Amazon listing(Rechargeable Battery: なし) | 「Plugs in; no rechargeable battery, per Dreamegg's Amazon listing」に修正。ケーブル・アダプターの形(USB かどうか)は確認できないため書いていない |
| 3 | L90, L128 | 常夜灯あり | 確認済み | 同上(Night Light: あり)/ dreamegg.com 製品ページ | 出典に Amazon listing を併記 |
| 4 | L126 | タイマー 30/60/90 分・常時 | 確認済み(Amazon の掲載) | 同上(Timer: 30/60/90 min/Always on) | 本文に追記。注: 公式サイトの使い方の検索抜粋に「15〜90分」とあり、Amazon の表と食い違う可能性(公式ページは開けず未確定) |
| 5 | L87 | ブラウンノイズの有無 | 未確認 | 公式の音のリストは見つからず(購入者レビューのみに記載。根拠にしない) | 「check the listing for brown noise」のまま |
| 6 | L90, L128 | 常夜灯を消せるか | 未確認 | 公式の使い方は「Light ボタンで明るさ調整」までの抜粋のみ。第三者サイト(manuals.plus)の説明書に on/off の記載があるとの検索抜粋はあるが、本文は 403 で開けず | 「check whether it can be turned off」のまま |
| 7 | L74 | 音量を控える(聴覚) | 確認済み(出典追加) | Dreamegg's Amazon listing の Safety Information(画像 dreamegg_d1_important_info_amazon.webp)「Limit noise exposure to protect hearing」 | 既存の音量の注意に、Dreamegg の安全情報を例として添えた。新しい健康主張は足していない |
| 8 | L78 | コード・小物の注意 | 確認済み(出典追加) | 同上「Do not use if power cord is damaged」 | 「コードが傷んだ機械は使わない」を1文追加 |

集計: 確認済み 6 / 一部のモデルのみ 0 / 未確認 2(#5, #6) / 誤り 1(#2 の前回判定「電源未確認」を訂正) / 修正 6 箇所(L74, L78, L87, L88, L90, L126)
補足: 「3歳未満は対象外」「浴室・水の近くで使わない」は記事に対応する記述が無いため足していない。

## 修正後チェック
- `scripts/review_lib.py` の `check_article`(公開予定日 2026-12-08 で仮実行)・`check_amazon_policy`: 2本とも error・warn 0 件
- Amazon リンク: 記事1は 9 本、記事2は 6 本。すべて `tag=quietrecover-20` 付き
- 金額表記($+数字): 0 件

## まだ人間確認として残るもの
- HigherDOSE: Amazon の2種類が版違い(V3/V4 など)か色違いか。購入ページの出品者が HigherDOSE 本体か。現行版(V4)の説明書の禁忌が V3 と同じか(記事は「V3 の説明書では」と明記しているので公開の妨げではない)
- Dreamegg Classic D1: ブラウンノイズの有無、常夜灯を消せるか(記事は "check" のままで公開の妨げではない)。タイマーの最短時間が公式では15分の可能性(記事は Amazon の掲載どおり 30/60/90 分・常時)
