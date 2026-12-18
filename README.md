# ティーズ・アート 年末年始ドローン空撮無料キャンペーン LP（別デザイン版）

ビルド不要の静的サイトです。`index.html` と `images/` だけで動きます。

## 公開手順（GitHub + Vercel）
1. GitHubで新しいリポジトリを作成し、このフォルダの中身（index.html / images / README.md）をそのままアップロード
2. Vercel → Add New → Project → 作成したリポジトリを Import
3. Framework Preset は「Other」、Build Command・Output Directory は空欄のまま Deploy
4. 発行されたURLで表示を確認（独自ドメインは Vercel の Settings → Domains から設定）

## 差し替えポイント
- サンプル映像: `youtube-nocookie.com/embed/NyGxxwHFnq0` を別動画IDに変えれば差し替え可能
- 写真: `images/` 内の同名ファイルを上書き（16:9推奨）。現在はイメージ写真のため「イメージ」表記あり
- 申込期間・プラン価格・注意事項は index.html 内のテキストを直接編集
