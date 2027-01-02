# AWS Certified Developer – Associate (DVA-C03) 学習ガイド

AWS 上で動くアプリを、**作り、守り、届け、直す**力を問う試験です。Lambda、API Gateway、DynamoDB が中心で、C03 からは生成 AI の使い方と守り方も加わりました。

公式試験ガイド **DVA-C03** の全タスクに沿って作り、主な事実は 2027 年 1 月 2 日に AWS 公式ページで確認しました。

**AWS がはじめての人へ：** 先に [AI Practitioner](../aif-c01/README.md) と [Solutions Architect – Associate](../saa-c03/README.md) のガイドを読んでおくと、かなり楽になります。この試験の AI に関する問題は、AIF の知識がそのまま使えます。

## 試験の概要

| 項目 | 内容 |
|---|---|
| 問題数 | 65 問（採点対象 50 問 + 採点されない 15 問。見分けはつきません） |
| 時間 | 130 分（1 問あたり 2 分） |
| 合格点 | 1,000 点中 720 点 |
| 合否の決まり方 | 全体の点数だけで決まります。分野ごとの足切りはありません |
| 出題形式 | 択一（4 つから 1 つ）、複数選択（5 つ以上から 2 つ以上） |
| 受験料 | 150 USD（ほかの AWS 認定に合格していれば、50% 割引を使えます） |
| 言語 | 日本語あり |
| 有効期間 | 3 年 |
| 前提資格 | なし（AWS でのアプリ開発経験が 1 年以上ある人を想定） |

**間違えても減点はありません。全問に答えてください。**

### 出題分野

| 分野 | 内容 | 比率 | 採点対象の目安 |
|---|---|---|---|
| 1 | AWS のサービスによる開発 | **30%** | 約 15 問 |
| 2 | セキュリティ | **26%** | 約 13 問 |
| 3 | テストとデプロイ | 22% | 約 11 問 |
| 4 | トラブルシューティングと最適化 | 22% | 約 11 問 |

### 範囲に入らないこと

公式ガイドでは、次の仕事は受験者に求められていません。深追いしなくて大丈夫です。

- システム全体のアーキテクチャ設計、ネットワーク設計
- CI/CD パイプラインそのものの設計（**使うこと**は範囲内です）
- IAM ユーザーやサーバーの管理
- 基盤モデルの選定、プロンプトエンジニアリング、RAG の設計

## C02 から変わったこと

DVA-C02 は 2026 年 11 月 30 日で終わり、**12 月 1 日から DVA-C03** になりました。C02 向けの教材も大部分は使えますが、次の内容が足りません。

| 変更 | 内容 |
|---|---|
| **新しいタスク 2.3** | AI サービスのセキュリティ（利用権限、データの保護、入出力のフィルター、エージェントの制限、ログの保護） |
| **AI ツールの活用** | コード生成、テスト、CI/CD、エラー分析、最適化のそれぞれに追加 |
| **AI サービスの組み込み** | Amazon Bedrock などをアプリから使う |
| **明記されたもの** | 署名付き URL、コンテナイメージの作成と管理、ECS / EKS / Fargate へのデプロイ |
| **比率** | 開発 32% → 30%、デプロイ 24% → 22%、トラブルシューティング 18% → **22%** |

## ファイル一覧

| ファイル | 内容 |
|---|---|
| [00-basics.md](00-basics.md) | 準備：API、非同期、冪等性、認証などの基礎と用語 |
| [01-development.md](01-development.md) | 分野 1：メッセージング、API Gateway、Lambda、DynamoDB、Bedrock |
| [02-security.md](02-security.md) | 分野 2：Cognito、IAM、KMS、シークレット、AI のセキュリティ |
| [03-testing-deployment.md](03-testing-deployment.md) | 分野 3：パッケージ、SAM、CodePipeline、デプロイ戦略 |
| [04-troubleshooting.md](04-troubleshooting.md) | 分野 4：エラーの原因調査、ログとトレース、性能の改善 |
| [05-cheat-sheet.md](05-cheat-sheet.md) | 直前対策：早見表、間違えやすい組み合わせ、数字 |
| [06-practice-questions.md](06-practice-questions.md) | 練習問題 40 問と解説 |

## 勉強の進め方（6 週間の例）

| 時期 | やること |
|---|---|
| 1 週目 | 基礎を読む。分野 1 のメッセージングと API Gateway |
| 2 週目 | 分野 1 の Lambda と DynamoDB。**この 2 つが試験の中心です** |
| 3 週目 | 分野 2。Cognito と KMS は、手順を自分の言葉で説明できるようにする |
| 4 週目 | 分野 3。デプロイ戦略の表を覚える |
| 5 週目 | 分野 4。エラーと原因の表を覚える。練習問題を 1 回解く |
| 6 週目 | 間違えた分野を読み直し、チートシートを繰り返す。練習問題をもう 1 回解く |

### 手を動かすと覚えやすいもの

小さく作って、**終わったら必ず消して**ください。料金がかかるものがあります。

1. `sam init` で Lambda と API Gateway のアプリを作り、`sam local invoke` で動かす
2. Lambda がわざと `statusCode` を返さないようにして、**502** を見る
3. DynamoDB で `Query` と `Scan` を実行し、消費した容量を比べる
4. SQS と Lambda をつなぎ、失敗したメッセージがデッドレターキューに入るのを見る
5. エイリアスの重み付けで、新しいバージョンに 10% だけ流す
6. Bedrock の `Converse` API を呼び、ガードレールを付ける

**最初に AWS Budgets で予算アラートを設定しておくと安心です。**

## 📌 サービスの現状

| サービス | 現在の状況 |
|---|---|
| **Bedrock Agents** | 「Agents Classic」になり、新規受付を終了。新しく作るなら **AgentCore** |
| **AWS Copilot CLI** | 2026 年 6 月 12 日にサポート終了。代わりは **ECS Express Mode** や CDK。試験ガイドには残っています |
| **X-Ray の SDK とデーモン** | 2026 年 2 月 25 日からメンテナンスモード（セキュリティ修正のみ）。**OpenTelemetry** への移行が推奨。X-Ray 自体は使えます |
| **CodeCommit** | 一度は新規受付を止めましたが、**再開しました** |
| **CodeGuru Reviewer** | 2025 年 11 月 7 日から、新しいリポジトリを登録できません |
| **AWS DevOps Agent** | **AWS Ops Agent** に名称変更 |
| **EventBridge** | 新しい「Custom Event Bus」が登場。従来のルールとターゲットの方式は「Classic」と呼ばれます |
| **S3 Object Lambda、App Runner** | 新規受付を終了 |

**試験対策としては役割を覚え、実際の仕事では新しい選択肢を使う**、と分けて考えてください。数字の違いは[チートシートの表](05-cheat-sheet.md#5-古い教材と現在の違い)にあります。

## 公式リンク

- [試験ページ](https://aws.amazon.com/certification/certified-developer-associate/)
- [公式試験ガイド](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html)
- [C02 と C03 の比較](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html)
- [新規受付を終えた AWS サービスの一覧](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html)
