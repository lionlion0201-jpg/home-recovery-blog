# 04b ファクトチェック 再確認(2026-12-05)

対象: `src/posts/red-light-therapy-vs-sauna-blanket.md` の書き直しで変わった5行(L22, L32, L122, L186, L209)と、整合確認として L63。変更内容は `06_reviewer_fix.md` を参照。
根拠: HigherDOSE V3 取扱説明書 PDF(https://cdn.shopify.com/s/files/1/2262/6551/files/Sauna_Blanket_V3_-_Manual.pdf?4654)。今回、PDF 本文を取得して原文を再確認した。Amazon は開いていない。

## 説明書の該当箇所(原文)
- p.5「WHERE DO I USE? The sauna blanket can be placed on any heat-resistant surface.」
- p.5「HD TIP: Place your sauna blanket on a massage table or yoga mat!」
- p.5「Do not use this heated product on a waterbed, latex or memory foam bed or couch. Do not use on mechanically adjustable bed, bunk bed, or child's crib/bed.」
- p.5「CAUTION: If using this heated product on your bed, couch, or rug, please ensure it is not made of syn-(以下、素材の注意)」

## 照合表

| # | 行 | 変更後の主張 | 判定 | 根拠 | 対応 |
|---|---|---|---|---|---|
| 1 | L22 | 横になる床のスペースがあり、ベッドで使う前に説明書を確認 | 確認済み | p.5「any heat-resistant surface」/ ベッドは種類により禁止(上記) | なし。「ベッドは確認」は説明書と矛盾しない |
| 2 | L32 | 床またはマット(説明書が認める面)で使う | 確認済み | p.5「any heat-resistant surface」+ マットは HD TIP。「説明書が認める」と限定してあり言い過ぎでない | なし |
| 3 | L122 | 「well-known」を削除 | 確認済み(主張を減らした変更) | 照合対象の主張がなくなった | なし |
| 4 | L186 | 説明書が認める面、例: ヨガマット | 確認済み | p.5 HD TIP(massage table or yoga mat) | なし |
| 5 | L209 | 床またはマット(説明書が認める)で横になる | 確認済み | 同上 | なし |
| 6 | L63(整合確認) | 認められた面に広げる。説明書によっては低反発などのベッド・ソファを除外 | 確認済み | p.5 の禁止リスト | なし |

集計: 確認済み 6 / 未確認 0 / 誤り 0 / 修正 0 箇所
補足: 「ベッドで使えない」とは断定していない(説明書は特定のベッド・ソファのみ禁止、他は素材の注意つきで条件付き)。ブランドを変えた別の説明書は未確認だが、記事は「説明書が認める面」「確認する」と書いており矛盾しない。
