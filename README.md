# AIVtuber Chat (GitHub Pages)

このフォルダをGitHubリポジトリのルートに置くと、GitHub Pagesで公開できます。

## ファイル

- `index.html` — AIVtuber本体（単一HTML版）
- `.nojekyll` — GitHub PagesのJekyll処理を無効化

## 公開手順

1. GitHubで新しいリポジトリを作成する（まずはPrivate推奨）。
2. このフォルダ内の `index.html`、`README.md`、`.nojekyll` をリポジトリ直下にアップロードする。
3. リポジトリの **Settings → Pages** を開く。
4. **Deploy from a branch** を選び、`main` ブランチの `/ (root)` を指定して保存する。
5. 表示された `https://ユーザー名.github.io/リポジトリ名/` をiPhoneのSafariで開く。

## WebLLMについて

- WebLLMはWebGPU対応ブラウザ・端末が必要です。GitHub PagesはHTTPSで配信されますが、HTTPSにしただけでiPhone SafariのWebGPU対応が保証されるわけではありません。
- 初回のモデル読み込みでは大きなデータをダウンロードします。通信環境と空きメモリを確保してください。
- Gemini APIキーはHTMLやGitリポジトリに書き込まないでください。アプリ画面から入力する運用にしてください。
- この版はWebLLM `0.2.82` を外部CDNから読み込みます。Three.js等の依存ライブラリもCDNを利用します。
- GitHub Pages上で動かす場合も、外部CDNへの通信が必要です。

## 動作確認の順番

1. ページが開き、Geminiで会話できることを確認。
2. WebLLMを接続してモデル読み込みが完了することを確認。
3. 会話エンジンをWebLLMに切り替え、短い質問を送る。
4. 診断欄のエンジン名・エラーを確認する。

このリポジトリは公開するとHTMLの内容が誰でも閲覧できます。APIキー、個人情報、非公開データをコミットしないでください。
