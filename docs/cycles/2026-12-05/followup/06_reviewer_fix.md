# 06 レビュワー修正(2026-12-05 ディレクター差し戻し対応)

対象: `src/posts/red-light-therapy-vs-sauna-blanket.md`
根拠: `05_director_followup.md` の指摘1・2 / `04_factcheck_followup.md` #7(HigherDOSE V3 説明書 p.5・p.7「waterbed, latex or memory foam bed or couch では使わない」、HD TIP: massage table or yoga mat)

方針: 文言の差し替えのみ。L63 の考え方(説明書が認める面で使う。ベッドで使う前に説明書を確認)に4か所をそろえ、L122 の評価語を外した。新しい主張・価格・見出しの追加なし。

## 変更した行

### L22(Quick answer)
- 前: `... and you have a bed or floor to lie on and don't mind dealing with sweat, ...`
- 後: `... and you have floor space to lie on (check the manual before using it on a bed) and don't mind dealing with sweat, ...`

### L32(比較表 Where it lives・サウナブランケット)
- 前: `Folded in a closet; used on a bed or floor`
- 後: `Folded in a closet; used on a floor or mat the manual allows`

### L122(Shortlist の導入)
- 前: `We chose one well-known sauna blanket and two red light panels at different price tiers, ...`
- 後: `We chose one sauna blanket and two red light panels at different price tiers, ...`

### L186(3商品の比較表 HigherDOSE 欄)
- 前: `Folded in a closet; used on a bed or floor`
- 後: `Folded in a closet; used on a surface the manual allows, such as a yoga mat`

### L209(Choose a sauna blanket first if...)
- 前: `You can lie on a bed or floor, undisturbed, for a full session a few times a week.`
- 後: `You can lie on a floor or mat the manual allows, undisturbed, for a full session a few times a week.`

## 修正後チェック
- `check_article`(公開予定日 2026-12-08 で仮実行): 指摘 0 件(error・warn なし)
- `check_amazon_policy`: 指摘 0 件
- 本文中の "bed or floor"・"well-known": 0 件
- 上記5行以外の変更なし(変更前ファイルとの差分で確認)
