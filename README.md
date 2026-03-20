# 英語表現トレーナー

赤文字の英語表現を覚えるための、GitHub Pages で公開できる静的アプリです。

## できること

- 日本語から英文を思い出す英作文モード
- 名詞部分を答える穴埋めモード
- `localStorage` を使った簡易的な復習スケジューリング
- 一覧検索、苦手カード表示、学習履歴リセット
- 同じリポジトリ内の mp3 を使った音声再生

## GitHub Pages で公開する手順

1. このフォルダを GitHub リポジトリに push します。
2. GitHub の `Settings` -> `Pages` を開きます。
3. `Build and deployment` で `Deploy from a branch` を選びます。
4. ブランチを `main`、フォルダを `/ (root)` に設定します。
5. 数分後に公開 URL が発行されます。

`index.html` がルートにあるので、追加ビルドなしでそのまま公開できます。

## 音声ファイル

音声を使う場合は、たとえば以下のように配置します。

```text
audio/
  presentation-sentence.mp3
  presentation-phrase.mp3
  session-sentence.mp3
  ...
```

アプリの設定画面で音声フォルダ名を `audio` にしておけば読み込まれます。
