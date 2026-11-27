# gas-corrective-report

現場巡回メモ・写真から客先提出用「是正報告書」を自動整形する Google Apps Script（GAS × Gemini API）プロジェクトです。

## ファイル構成

- `Code.gs`: スプレッドシート連携 GAS 本体（Gemini API 構造化出力、指数バックオフ、チャンク書き込み、冪等制御）
- `TEST_GUIDE.md`: スプレッドシート実機テスト手順書（3分クイックスタート）
- `test_data.tsv`: 実機テスト用の架空ダミーデータ（建築・設備・電気の3件）
- `zenn_article.md`: Zenn 公開用技術記事ドラフト
- `note_article.md`: Note 用解説記事ドラフト

## セットアップ・テスト手順

実機テストの手順は `TEST_GUIDE.md` を参照してください。

## セキュリティ方針

- Gemini APIキーおよび Google Drive フォルダIDはスプレッドシートやコード内に記載せず、GAS の `Script Properties` で管理します。
- 本リポジトリには秘密情報や実現場データを含めないでください。
