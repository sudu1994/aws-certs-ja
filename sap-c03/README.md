# AWS Certified Solutions Architect – Professional (SAP-C03) 学習ガイド

**大きな会社の、複雑な条件に合う設計**を選ぶ力を問う試験です。1 つのアプリではなく、たくさんのアカウント、リージョン、社内のシステムをまとめて考えます。

公式試験ガイド **SAP-C03** の全スキルに沿って作り、主な事実は 2027 年 1 月 2 日に AWS 公式ページで確認しました。

**先に読んでほしいもの：** [AI Practitioner](../aif-c01/README.md) と [Solutions Architect – Associate](../saa-c03/README.md) です。SAA の内容を知っている前提で進みます。[CloudOps Engineer](../soa-c03/README.md) も読んでおくと、分野 5 が楽になります。

## 試験の概要

| 項目 | 内容 |
|---|---|
| 問題数 | 75 問（採点対象 65 問 + 採点されない 10 問。見分けはつきません） |
| 時間 | 180 分（1 問あたり 2 分 24 秒） |
| 合格点 | 1,000 点中 **750 点**（アソシエイトの 720 点より高い） |
| 合否の決まり方 | 全体の点数だけで決まります。分野ごとの足切りはありません |
| 出題形式 | 択一、複数選択 |
| 受験料 | 300 USD（ほかの AWS 認定に合格していれば、50% 割引を使えます） |
| 言語 | 公式ページに日本語があります。申し込み画面で、試験コードと一緒に確認してください |
| 有効期間 | 3 年 |
| 前提資格 | なし（AWS の設計の経験が 2 年以上ある人を想定） |

**間違えても減点はありません。全問に答えてください。**

### 出題分野

| 分野 | 内容 | 比率 | 採点対象の目安 |
|---|---|---|---|
| 1 | クラウド向けのアーキテクチャの設計と実装 | **25%** | 約 16 問 |
| 2 | セキュリティ、コンプライアンス、ガバナンス | **25%** | 約 16 問 |
| 3 | コストを最適化した設計 | 15% | 約 10 問 |
| 4 | 回復力、移行、事業継続 | 15% | 約 10 問 |
| 5 | 運用上の優秀性と自動化 | **20%** | 約 13 問 |

**分野 1 と 2 で半分**です。

### 範囲に入らないこと

公式ガイドでは、次の仕事は受験者に求められていません。

- OS の深い知識
- AI/ML モデルの学習、ファインチューニング、データサイエンスの作業
- セキュリティ事故の詳しい調査（フォレンジック）
- アプリのコードの開発とデバッグ

## C02 から変わったこと

SAP-C02 は 2026 年 11 月 16 日で終わり、**11 月 17 日から SAP-C03** です。

| 変更 | 内容 |
|---|---|
| **分野の数** | 4 つから **5 つ**へ。**コスト**と**運用**が独立しました |
| **AI が追加** | 生成 AI の組み込み、**エージェント (AgentCore)**、RAG、SageMaker AI の推論、**AI の安全と費用** |
| **新しい設計** | **VPC Lattice**、**Lambda durable functions**、マルチテナント、IPv6 への移行、データレイクハウス |
| **新しい守り方** | **RCP**、IAM Roles Anywhere、**耐量子暗号**、脅威モデリング、データレジデンシー |
| **新しい運用** | イメージの署名、複数アカウントのパイプライン、Synthetics と RUM、安全な自動修復 |
| **対象に追加** | Bedrock、Cloud WAN、Clean Rooms、Security Lake、Verified Access、Resilience Hub、FIS、**AWS Transform** など |
| **一覧から削除** | IoT 全般、WorkSpaces と AppStream、個別の AI サービス（Lex、Rekognition など）、App Runner、Batch、Service Catalog など |

公式の比較を見ると、C02 の多くの内容は**別の分野に移っただけ**です。C02 の教材も役に立ちますが、上の「追加」は載っていないので、このガイドで補ってください。

## ファイル一覧

| ファイル | 内容 |
|---|---|
| [00-basics.md](00-basics.md) | 準備：長い問題文の読み方、組織、ネットワーク、分散システムの言葉 |
| [01-architecture.md](01-architecture.md) | 分野 1：メッセージング、AI、ハイブリッド、ネットワーク、データ |
| [02-security-governance.md](02-security-governance.md) | 分野 2：ID、暗号化、SCP と RCP、データの場所、AI の安全 |
| [03-cost.md](03-cost.md) | 分野 3：買い方、通信料金、費用の配分、ストレージ |
| [04-resilience-migration.md](04-resilience-migration.md) | 分野 4：移行、災害対策、バックアップ、カオスエンジニアリング |
| [05-operations.md](05-operations.md) | 分野 5：IaC、CI/CD、監視、自動化 |
| [06-cheat-sheet.md](06-cheat-sheet.md) | 直前対策：早見表、間違えやすい組み合わせ、数字 |
| [07-practice-questions.md](07-practice-questions.md) | 練習問題 40 問と解説 |

## 勉強の進め方（8 週間の例）

| 時期 | やること |
|---|---|
| 1 週目 | 準備の章。**最後の文から読む**練習をする。弱い所は SAA のガイドに戻る |
| 2〜3 週目 | 分野 1。**「たくさんの VPC をつなぐ」とハイブリッド**を図に描く |
| 4 週目 | 分野 2。**SCP と RCP の違い**を人に説明できるようにする |
| 5 週目 | 分野 3 と、分野 4 の移行 |
| 6 週目 | 分野 4 の DR と、分野 5。**4 つの DR の表**を覚える。練習問題を 1 回解く |
| 7 週目 | 間違えた分野を読み直す。公式の練習問題を解く |
| 8 週目 | 3 時間続けて問題を解く練習。チートシートを繰り返す |

### 勉強のこつ

- **正解以外の 3 つが、なぜ違うか**を言えるようにする。SAP で一番力がつく方法です
- サービスを 1 つずつではなく、**似たもの同士を比べて**覚える
- 図を描く。アカウント、VPC、矢印だけで十分です
- **3 時間の集中力**も準備する。途中で少し目を休める時間を決めておく

## 📌 サービスの現状

古い教材では正解だったものが、今は新しく使えないことがあります。

| サービス | 現在の状況 |
|---|---|
| **AWS App Mesh** | 2026 年 9 月 30 日に終了。**VPC Lattice** か **ECS Service Connect** |
| **AWS Application Migration Service** | **AWS Transform MGN** に名称変更 |
| **AWS Snowball Edge** | 新規受付を終了。DataSync、**Data Transfer Terminal** |
| **Application Discovery Service、Migration Hub** | 新規受付を終了。**AWS Transform** |
| **AWS Mainframe Modernization** | 新規受付を終了。**AWS Transform** |
| **AWS Audit Manager、CloudTrail Lake** | 新規受付を終了 |
| **ARC 準備状況チェック** | 新規受付を終了。ルーティングコントロールとリージョンスイッチは使えます |
| **Systems Manager の Change Manager、Incident Manager** | 新規受付を終了 |
| **AWS App Runner** | 新規受付を終了 |
| **Amazon Bedrock Agents (Classic)、SageMaker Model Monitor** | 新規受付を終了。エージェントは **AgentCore** |
| **AWS CodeCommit** | 新規受付を**再開** |

**試験対策としては役割を覚え、実際の仕事では新しい選択肢を使う**、と分けて考えてください。

## 公式リンク

- [試験ページ](https://aws.amazon.com/certification/certified-solutions-architect-professional/)
- [公式試験ガイド](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html)
- [C02 と C03 の比較](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-comparison.html)
- [新規受付を終えた AWS サービスの一覧](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html)
