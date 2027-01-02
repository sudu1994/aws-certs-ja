# AWS Certified CloudOps Engineer – Associate (SOA-C03) 学習ガイド

AWS で動いているシステムを、**見張り、直し、守り続ける**力を問う試験です。以前の名前は **SysOps Administrator – Associate** でした。

公式試験ガイド **SOA-C03（バージョン 1.2、2026 年 10 月 29 日）** の全スキルに沿って作り、主な事実は 2027 年 1 月 2 日に AWS 公式ページで確認しました。

**AWS がはじめての人へ：** 先に [AI Practitioner](../aif-c01/README.md) と [Solutions Architect – Associate](../saa-c03/README.md) のガイドを読んでおくと、かなり楽になります。SAA は「どう作るか」、SOA は「**作ったあと、どう面倒を見るか**」を問います。

## 試験の概要

| 項目 | 内容 |
|---|---|
| 問題数 | 65 問（採点対象 50 問 + 採点されない 15 問。見分けはつきません） |
| 時間 | 130 分（1 問あたり 2 分） |
| 合格点 | 1,000 点中 720 点 |
| 合否の決まり方 | 全体の点数だけで決まります。分野ごとの足切りはありません |
| 出題形式 | 択一、複数選択 |
| 受験料 | 150 USD（ほかの AWS 認定に合格していれば、50% 割引を使えます） |
| 言語 | 日本語あり |
| 有効期間 | 3 年 |
| 前提資格 | なし（AWS の運用経験が 1 年ほどある人を想定） |

**間違えても減点はありません。全問に答えてください。**

### 出題分野

| 分野 | 内容 | 比率 | 採点対象の目安 |
|---|---|---|---|
| 1 | モニタリング、ログ、分析、修復、パフォーマンスの最適化 | **22%** | 約 11 問 |
| 2 | 信頼性とビジネス継続性 | **22%** | 約 11 問 |
| 3 | デプロイ、プロビジョニング、自動化 | **22%** | 約 11 問 |
| 4 | セキュリティとコンプライアンス | 16% | 約 8 問 |
| 5 | ネットワークとコンテンツ配信 | 18% | 約 9 問 |

どの分野も差が小さいので、**苦手な分野を残さない**ことが大切です。

### 範囲に入らないこと

公式ガイドでは、次の仕事は受験者に求められていません。

- 分散システム全体の設計
- CI/CD パイプラインの設計、複数 VPC やハイブリッドのネットワーク設計
- ソフトウェアの開発
- セキュリティやコンプライアンスの要件を決めること
- 費用の分析や請求の管理

## C02 から変わったこと

SOA-C02 は 2025 年 9 月 29 日で終わり、**9 月 30 日から SOA-C03** です。

| 変更 | 内容 |
|---|---|
| **名前** | SysOps Administrator → **CloudOps Engineer** |
| **分野の数** | 6 つから **5 つ**へ。コストと性能の分野は、分野 1 に入りました |
| **比率** | 信頼性 16% → **22%**、デプロイ 18% → **22%**、モニタリング 20% → 22% |
| **追加** | ECS / EKS での CloudWatch エージェント、**AWS CDK**、コンプライアンスの強制、**CloudWatch のネットワーク監視** |
| **削除** | S3 の静的ウェブサイトホスティング |

C03 のガイドも、2026 年に 2 回改訂されました。**Amazon Bedrock、AWS DevOps Agent、Kiro、AWS Security Agent、Amazon S3 Files、AWS Health Dashboard** などが加わっています。古い C03 の教材には載っていないことがあります。

## ファイル一覧

| ファイル | 内容 |
|---|---|
| [00-basics.md](00-basics.md) | 準備：運用の考え方、ネットワーク、ログ、バックアップの基礎と用語 |
| [01-monitoring.md](01-monitoring.md) | 分野 1：CloudWatch、EventBridge、Automation、性能の改善 |
| [02-reliability.md](02-reliability.md) | 分野 2：Auto Scaling、ヘルスチェック、バックアップ、災害対策 |
| [03-deployment.md](03-deployment.md) | 分野 3：CloudFormation、CDK、Systems Manager、自動化 |
| [04-security.md](04-security.md) | 分野 4：IAM、Config、暗号化、検出結果への対応 |
| [05-networking.md](05-networking.md) | 分野 5：VPC、Route 53、CloudFront、つながらないときの調査 |
| [06-cheat-sheet.md](06-cheat-sheet.md) | 直前対策：早見表、間違えやすい組み合わせ、数字 |
| [07-practice-questions.md](07-practice-questions.md) | 練習問題 40 問と解説 |

## 勉強の進め方（6 週間の例）

| 時期 | やること |
|---|---|
| 1 週目 | 基礎を読む。分野 1 の CloudWatch とアラーム |
| 2 週目 | 分野 1 の残り（EventBridge、Automation、性能）と分野 2 |
| 3 週目 | 分野 3。**CloudFormation の状態と Systems Manager の使い分け**を覚える |
| 4 週目 | 分野 4。「拒否された原因の調べ方」を自分の言葉で説明できるようにする |
| 5 週目 | 分野 5。つながらないときの確認順を覚える。練習問題を 1 回解く |
| 6 週目 | 間違えた分野を読み直し、チートシートを繰り返す。練習問題をもう 1 回解く |

### 手を動かすと覚えやすいもの

小さく作って、**終わったら必ず消して**ください。料金がかかるものがあります。

1. EC2 に CloudWatch エージェントを入れ、**メモリ使用率**のアラームを作る
2. Session Manager で、22 番ポートを開けずにサーバーへ入る
3. CloudFormation のスタックを作り、**変更セット**と**ドリフト検出**を試す
4. スタックをわざと失敗させ、イベントで**最初の失敗**を探す
5. セキュリティグループを間違え、**Reachability Analyzer** で原因を見つける
6. VPC フローログで `REJECT` を探す

**最初に AWS Budgets で予算アラートを設定しておくと安心です。**

## 📌 サービスの現状

| サービス | 現在の状況 |
|---|---|
| **RDS Performance Insights** | 2026 年 7 月 31 日に終了。**CloudWatch Database Insights** に移りました。試験ガイドには古い名前が残っています |
| **AWS DevOps Agent** | **AWS Ops Agent** に名称変更。試験ガイドは古い名前のままです |
| **AWS Security Agent** | **AWS Continuum** の一部になりました |
| **サポートプラン** | 2027 年 1 月 1 日に Developer、Business、Enterprise On-Ramp が終了（GovCloud を除く）。今は **Business Support+、Enterprise、Unified Operations** です |
| **Systems Manager の Change Manager、Incident Manager** | 2025 年 11 月 7 日から新規受付を終了 |
| **CloudTrail Lake、Audit Manager** | 新規受付を終了 |
| **Amazon DevOps Guru** | 2027 年 9 月 29 日にサポート終了予定 |
| **AWS OpsWorks** | 2024 年 5 月に終了。古い教材に出てきたら読み飛ばしてください |

**試験対策としては役割を覚え、実際の仕事では新しい選択肢を使う**、と分けて考えてください。数字の違いは[チートシートの表](06-cheat-sheet.md#5-古い教材と現在の違い)にあります。

## 公式リンク

- [試験ページ](https://aws.amazon.com/certification/certified-cloudops-engineer-associate/)
- [公式試験ガイド](https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03.html)
- [C02 と C03 の比較](https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03-comparison.html)
- [試験ガイドの改訂履歴](https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/soa-03-revisions.html)
- [新規受付を終えた AWS サービスの一覧](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html)
