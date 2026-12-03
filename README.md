# 弾着レポート

SIUSスコアシートの点数・座標から、全体図と10発ごとのシリーズ図を表示する静的Webアプリです。GitHub Pagesで公開できます。

## 機能

- AP、AR、HR、50m SBの標的表示
- CSV読み込みとSIUS印刷スコアシート画像のOCR
- 10発シリーズごとの点数、弾着図、平均弾着点、群径表示
- X-countの自動集計と手入力
- A4印刷／PDF出力
- OCR処理はブラウザー内で実行し、選択した画像をサーバーへ送信しません

## GitHub Pagesで公開する

1. このZIPを展開し、中のファイルを新しいGitHubリポジトリのルートへアップロードします。`index.html`がリポジトリ直下にある状態にしてください。
2. `main`ブランチへコミットします。
3. GitHubリポジトリの **Settings → Pages → Build and deployment → Source** で **GitHub Actions** を選びます。
4. **Actions**タブで`Deploy to GitHub Pages`の実行完了を確認します。以降、`main`へのpushごとに自動公開されます。

公開URLは通常 `https://<GitHubユーザー名>.github.io/<リポジトリ名>/` です。GitHub公式の手順は[GitHub Pagesの公開元設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)を参照してください。

## ローカルで確認する

ブラウザーから直接`index.html`を開くのではなく、フォルダー内で簡易HTTPサーバーを起動してください。Pythonがある場合は次のコマンドを使えます。

```bash
python -m http.server 8000
```

その後、`http://localhost:8000/`を開きます。

## データとライセンス

公開用パッケージは空のショットデータから始まり、実射記録を初期サンプルとして含めていません。CSVやOCRで読み込んだデータはブラウザー上で処理され、アプリ側で保存しません。

OCRに使用するTesseract.jsとコアファイルのライセンス表示は`vendor/ocr/`内に同梱しています。アプリ本体の再利用条件を定めるライセンスは未設定です。公開者が必要に応じて追加してください。
