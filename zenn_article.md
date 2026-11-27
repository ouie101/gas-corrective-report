---
title: "【情シス・社内SE向け】GASから「学習されない」Geminiを安全に呼ぶ3つの方法と社内説明用チェックリスト"
emoji: "🛡️"
type: "tech"
topics: ["googleappsscript", "gemini", "vertexai", "セキュリティ", "情シス"]
published: false
---

## はじめに：「GASでAI使いたいんですが」の一言から始まる壁

現場から「スプレッドシートのデータをGeminiに読ませて、報告書を自動で作りたい」と相談されることが増えました。技術的にはGASから UrlFetchApp でAPIを叩けば終わりです。

情シスが悩むのは、その先です。

- 検索上位の記事は「Google AI Studioで無料のAPIキーを発行」で始まる
- そのキーに業務データを流してよいのか、誰も答えられない
- セキュリティ審査で「規約上どうなっているのか」と聞かれて詰まる

私は元ゼネコンの社内SEで、情報処理安全確保支援士です。現場の「早く使いたい」と、審査側の「根拠を出せ」の両方を見てきました。この記事は、後者に答えられる材料をそろえるためのものです。

## 1. 業務で「AI Studio無料枠」を使ってはいけない理由

結論から言うと、無料枠（Unpaid Services）に入力した内容は、Googleの製品改善・機械学習に使われ、人間のレビュアーが読む可能性があります。

Gemini API追加利用規約の該当箇所です（原文・抜粋）。

> When you use Unpaid Services, including, for example, Google AI Studio and the unpaid quota on Gemini API, Google uses the content you submit to the Services and any generated responses to provide, improve, and develop Google products and services and machine learning technologies, ...
> To help with quality and improve our products, human reviewers may read, annotate, and process your API input and output. ... Do not submit sensitive, confidential, or personal information to the Unpaid Services.

要点は3つです。
・プロンプト・応答の製品改善への利用: 無料枠はされる / 有料はされない
・人間による目視レビュー: 無料枠はあり得る / 有料は規約上の記載なし
・規約上の推奨: 無料枠は機密・個人情報を入力しない / 有料はDPA（データ処理補遺）に基づき処理

見落としやすい2点:
1. 課金状態はアカウントではなく「プロジェクト」で決まる（無料キーが1本でも残っていれば無料扱い）。
2. EEA・スイス・英国では無料枠でも有料条件が適用されるが、日本はこの例外に含まれない。

## 2. GASから「学習・レビューされない」Geminiを呼ぶ3方式

### 方式①：AI Studio「有料Tier」のAPIキー（最も手軽）
請求アカウントを紐づけたCloudプロジェクトでAPIキーを作り、GASから呼ぶ。
キーはスクリプトプロパティ（PropertiesService）に保存し、コードに直書きしない。

### 方式②：Vertex AI REST API ＋ サービスアカウントOAuth（最も堅牢）
Google Cloud側のエンタープライズ向けエンドポイントを使用。
IAMによる最小権限（roles/aiplatform.user）付与とCloud Audit Logsで監査証跡を担保。

### 方式③：Apps Script「Vertex AI Advanced Service」（公式組み込み）
エディタの「サービス」から追加し、実行ユーザーのOAuthで呼ぶため鍵管理が不要。

## 3. 比較マトリクス
・①有料Tierキー: 設定低 / 鍵管理注意 / 監査△
・②Vertex＋SA OAuth: 設定高 / 鍵JSON管理 / 監査◎
・③Advanced Service: 設定中 / 鍵不要 / 監査○〜◎

## 4. 社内説明用チェックリスト
A. データ取り扱い（有料プロジェクト、学習なし規約確認、機密区分照合）
B. 認証・鍵管理（プロパティ保存、閲覧者最小限、最小権限、ローテーション）
C. 入力データの統制（マスキング、プロンプトインジェクション対策、人間確認前提）
D. ログ・運用（Audit Logs追跡、予算アラート、台帳記録、定期規約確認）

## まとめ：実務への組み込み
私が実際に組んでいるのは、建設現場の写真と点検メモをスプレッドシートに集め、是正報告書のドラフトをGeminiで自動生成する仕組みです。
安全な接続方法と審査の通し方までを本稿で扱いました。写真入力のプロンプト設計、帳票テンプレートへの差し込み、指数バックオフ等の詳細な実装コードは、noteで別途まとめています。
