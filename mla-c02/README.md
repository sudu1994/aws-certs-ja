# AWS Certified Machine Learning Engineer – Associate (MLA-C02) 学習ガイド

機械学習 (ML) と生成 AI のモデルを、**準備し、作り、動かし、見守る**力を問う試験です。

公式試験ガイド **MLA-C02** の全スキルに沿って作り、主な事実は 2027 年 1 月 2 日に AWS 公式ページで確認しました。

**AWS がはじめての人へ：** 先に [AI Practitioner](../aif-c01/README.md) のガイドを読んでください。ML と生成 AI の言葉が、やさしく一通り出てきます。IAM、VPC、S3 に不安があれば [Solutions Architect – Associate](../saa-c03/README.md) も役立ちます。

## ⚠️ 申し込む前に：いまは切り替えの時期です

| 版 | 状況（2027 年 1 月 2 日に確認） | 日本語 |
|---|---|---|
| **MLA-C01** | **2027 年 1 月 13 日が最終日** | あり |
| **ME1-C02**（MLA-C02 のベータ） | 受付中。85 問、170 分、75 USD | **なし（英語のみ）** |
| **MLA-C02**（正式版） | 開始日は、確認した公式ページに載っていません | **正式版から提供予定** |

**日本語で受けたい人は、正式版の MLA-C02 を待つ**のが基本です。このガイドは C02 の範囲で書いてあります。C01 をすぐ受ける人は、下の「C01 から変わったこと」で、C01 だけに出る内容を足してください。

## 試験の概要（正式版）

| 項目 | 内容 |
|---|---|
| 問題数 | 採点対象 50 問 + 採点されない 15 問（見分けはつきません） |
| 合格点 | 1,000 点中 720 点 |
| 合否の決まり方 | 全体の点数だけで決まります。分野ごとの足切りはありません |
| 出題形式 | 択一、複数選択 |
| 前提資格 | なし |
| 想定する人 | SageMaker AI や Bedrock などを使った ML の経験が 1 年、関連する職種の経験が 1 年ほどある人 |

正式版の時間と受験料は、申し込み画面で確認してください（C01 は 130 分、150 USD です）。

**間違えても減点はありません。全問に答えてください。**

### 出題分野

| 分野 | 内容 | 比率 | 採点対象の目安 |
|---|---|---|---|
| 1 | ML と AI のためのデータ準備 | **28%** | 約 14 問 |
| 2 | ML モデルと基盤モデルの開発 | 24% | 約 12 問 |
| 3 | デプロイとオーケストレーション | 24% | 約 12 問 |
| 4 | 運用、モニタリング、セキュリティ | 24% | 約 12 問 |

### 範囲に入らないこと

- ML ソリューション全体を一から設計すること
- ML の戦略を決めたり、ベストプラクティスを指導したりすること
- 幅広い種類のサービスや新しい道具との統合
- 2 つ以上の ML 分野（自然言語処理、画像認識など）での深い専門作業

## C01 から変わったこと

**生成 AI が大きく増えました。** C01 の教材だけでは足りません。

| 変更 | 内容 |
|---|---|
| **比率** | モデル開発 26% → 24%、デプロイ 22% → **24%**。データ準備 28% と運用 24% は同じ |
| **追加（データ）** | ベクトルデータベース、埋め込み、RAG 用の文書準備、匿名化、ファインチューニング用データ |
| **追加（モデル）** | Bedrock のモデル選び、RAG の構成、BLEU や ROUGE、LLM を審査員にする評価、人による評価 |
| **追加（デプロイ）** | エージェント、ナレッジベース、GPU のスケーリング、プロンプト管理、RAG の自動更新 |
| **追加（運用）** | エージェントの監視、トークンの費用、Bedrock API キー、Guardrails、コードとイメージの検査 |
| **C01 だけの内容** | SageMaker Neo（エッジ向け最適化）、モデルの軽量化、独自コンテナの持ち込み (BYOC)、EFS や FSx への学習データの配置、EventBridge でのインフラ監視、容量不足の調査 |

C01 だけの内容も、考え方は実務で使います。このガイドでは短く触れています。

## ファイル一覧

| ファイル | 内容 |
|---|---|
| [00-basics.md](00-basics.md) | 準備：ML の流れ、用語、評価指標、生成 AI の基礎 |
| [01-data-preparation.md](01-data-preparation.md) | 分野 1：集める、変換する、品質とバイアスを確かめる |
| [02-model-development.md](02-model-development.md) | 分野 2：選ぶ、学習する、評価する |
| [03-deployment.md](03-deployment.md) | 分野 3：エンドポイント、エージェント、RAG、パイプライン |
| [04-operations-security.md](04-operations-security.md) | 分野 4：監視、費用、セキュリティ |
| [05-cheat-sheet.md](05-cheat-sheet.md) | 直前対策：早見表、間違えやすい組み合わせ、数字 |
| [06-practice-questions.md](06-practice-questions.md) | 練習問題 40 問と解説 |

## 勉強の進め方（6 週間の例）

| 時期 | やること |
|---|---|
| 1 週目 | 基礎を読む。**評価指標を自分の言葉で説明できる**まで |
| 2 週目 | 分野 1。一番比率が高い分野です |
| 3 週目 | 分野 2。アルゴリズムの表と、学習がうまくいかないときの表を覚える |
| 4 週目 | 分野 3。**推論の 4 種類**と、複数モデルをまとめる 4 種類を区別する |
| 5 週目 | 分野 4。練習問題を 1 回解く |
| 6 週目 | 間違えた分野を読み直し、チートシートを繰り返す。練習問題をもう 1 回解く |

### 手を動かすと覚えやすいもの

小さく作って、**終わったら必ず消して**ください。**エンドポイントとノートブックは、使っていなくても料金がかかります。**

1. SageMaker AI で、XGBoost を小さな CSV で学習する
2. そのモデルを**サーバーレス推論**で公開し、呼び出して、消す
3. Bedrock で同じ質問を 2 つのモデルに送り、答えとトークン数を比べる
4. 自社の資料に見立てた PDF で、ナレッジベースを作る
5. Guardrails で電話番号を隠す
6. SageMaker Pipelines で「前処理 → 学習 → 評価 → 条件 → 登録」をつなぐ

**最初に AWS Budgets で予算アラートを設定しておくと安心です。**

## 📌 サービスの現状

この分野は、2026 年に大きく変わりました。**試験ガイドは役割で問う**ので、名前と役割は覚えておきます。

| サービス | 現在の状況 | 新しく作るなら |
|---|---|---|
| **SageMaker Clarify** | 新規受付を終了 | SHAP ライブラリ、pandas での計算。生成 AI は Bedrock Evaluations |
| **SageMaker Model Monitor** | 新規受付を終了 | AWS 公開の監視サンプル（MLflow + Evidently AI）、CloudWatch |
| **SageMaker Debugger** | 新規受付を終了 | フレームワークの機能、MLflow |
| **SageMaker Ground Truth、A2I** | 新規受付を終了 | Marketplace の業者、自作の確認画面 |
| **SageMaker Ground Truth Plus** | 2026 年 6 月 30 日に終了 | 同上 |
| **SageMaker Role Manager** | 新規受付を終了 | IAM、IAM Identity Center、CloudFormation / CDK |
| **SageMaker Profiler** | 2027 年 6 月 30 日にサポート終了予定 | PyTorch などのプロファイラーと CloudWatch |
| **Bedrock Agents** | 「Classic」になり、新規受付を終了 | **Bedrock AgentCore** |
| **Amazon Kendra** | 2026 年 7 月 30 日から新規受付を終了 | Bedrock Knowledge Bases |
| **Comprehend のトピック分析、イベント検出、プロンプト安全性分類** | 新規受付を終了。**PII の検出などは続いています** | Bedrock、Guardrails |
| **CodeGuru Reviewer** | 新しいリポジトリを追加できません | ほかのコード検査ツール |
| **Data Wrangler** | **SageMaker Canvas** に統合 | Canvas のデータ準備 |

「新規受付を終了」は、**すでに使っている会社は続けて使える**という意味です。

## 公式リンク

- [試験ページ](https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/)
- [公式試験ガイド (MLA-C02)](https://docs.aws.amazon.com/aws-certification/latest/machine-learning-engineer-associate-02/machine-learning-engineer-associate-02.html)
- [C01 と C02 の比較](https://docs.aws.amazon.com/aws-certification/latest/machine-learning-engineer-associate-02/mla-02-comparison.html)
- [試験範囲のサービス](https://docs.aws.amazon.com/aws-certification/latest/machine-learning-engineer-associate-02/mla-02-in-scope-services.html)
- [新規受付を終えた AWS サービスの一覧](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html)
