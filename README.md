# Litt Hair Design 公式ホームページ

津山の美容室 Litt（リット）の公式ホームページ。静的HTMLサイト。

キャッチコピー：**URBAN DESIGN, IN TSUYAMA.**（都市レベルの技術と体験を、津山で。）

## ページ構成

| ファイル | 内容 |
|---|---|
| `index.html` | トップ（コンセプト・メニュー・スタイル・スタッフ・アクセス・INFILL・リクルート導線） |
| `concept.html` | コンセプト（全席半個室／日本庭園／技術／代表紹介） |
| `menu.html` | メニュー・料金（目安表記＋ホットペッパー誘導） |
| `staff.html` | スタッフ紹介（スタイリスト7名＋アシスタント4名） |
| `style.html` | スタイルギャラリー |
| `access.html` | アクセス（住所・営業時間・駐車場・地図） |
| `recruit.html` | リクルート（募集要項・DX訴求） |

予約導線：ホットペッパービューティーメイン、次にLINE予約、電話 0868-35-3288。

## デプロイ方法（Vercel）

1. Vercelダッシュボード → Add New → Project
2. このリポジトリ（yatto-taguchi/litt-homepage）を Import
3. Framework Preset は「Other」、Root Directory は `./` のまま Deploy
4. 以降は `main` へのpushで自動デプロイ

ドメイン litt-design.jp への切り替えは、プレビュー確認後にVercelの Domains 設定とDNS変更で行う。

## 画像について

現在のHTMLは画像を base64 データURIで埋め込んだ形（GitHubコネクタ経由のpushがバイナリファイルに対応していないため）。
元画像は `assets/` 配下（店内・スタイル・スタッフ・ロゴ）にあり、通常のgit pushができる環境では
HTMLの `src` を `assets/...` 参照に戻して画像ファイルをそのまま置く形が望ましい。
