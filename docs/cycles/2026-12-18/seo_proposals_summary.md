# SEO改善案(2026-12-18)

提案ファイル: docs/seo/proposals/2026-12-18.json(記事ファイルは未変更。反映は承認後)

## 選定の状況
- 平均4〜20位かつ表示2回以上の検索語を持つ記事のうち、11/20以降に改善済みの記事(red-light-therapy-vs-massage-gun など)は除外した。
- 'ring light' 'lantern' 'slow cooker' など記事と無関係な語、'orion intelligence'(oura-ring-vs-whoop)は根拠にしていない。
- 条件を満たす記事が2本だけだったため2本。いずれも表示が少なく(検索語は3〜7回)、効果は断定できない。

## 1. white-noise-machines-vs-sound-machines-light-sleepers
- 狙う語: best white noise machine for light sleepers(10.4位・表示7)。ページ全体は7.1位・表示111。
- タイトル: Best Noise Machines for Light Sleepers: White Noise vs. Fan vs. Smart Sound Machines Compared → Best White Noise Machine for Light Sleepers: Fan vs. Digital vs. Smart Compared
- 説明文: 'noise machine' を 'best white noise machine' に寄せる。
- 本文: 「Which One Should You Buy?」の直後に、記事内の比較だけで答える3文(ループが気になるなら機械式、安く種類が欲しいならデジタル、起床も困るならスマート)を追加。
- リンク: 公開済みの portable-white-noise-machine-athletes-hotel への1項目(ホテル・出張向け)。

## 2. portable-white-noise-machine-athletes-hotel
- 狙う語: best white noise machine for runners(7.7位・表示3)。同記事の 'athletes' の語は4.3位・表示27で既に上位。
- 説明文: 'athletes' に 'or runners'、'race weekends' を追加。タイトルは変更なし。
- 本文: FAQに「ランナーのレース遠征向けはどれか」を追加。記事内の内容(最軽量のRohm、ファン音のSNOOZ、枕元に置かない、アラーム確認)のみ。パフォーマンス効果は断定しない旨を明記。

## 注意
- 価格・金額・割引率・健康効果の断定・実体験の記述は入れていない。一人称は we。
- `scripts/seo_improvements.py list` で変更前→変更後が表示され、エラーなし。old は全てファイル内で1回だけ出現することを確認済み。
