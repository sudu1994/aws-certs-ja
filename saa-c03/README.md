# AWS Certified Solutions Architect – Associate (SAA-C03) 学習ガイド

AWS のサービスを組み合わせて、**安全で、止まりにくく、速く、安い**仕組みを設計する力を問う試験です。AWS 全体を学べるので、どの職種にも役立ちます。

公式試験ガイド **v1.1（2026 年 10 月 29 日）** の全タスクに沿って作り、主な事実は 2027 年 1 月 2 日に AWS 公式ページで確認しました。

**AWS がはじめての人へ：** 先に [AI Practitioner のガイド](../aif-c01/README.md) を終えておくことをおすすめします。IAM、暗号化、責任共有モデル、料金の考え方など、共通の土台ができます。

## 試験の概要

| 項目 | 内容 |
|---|---|
| 問題数 | 65 問（採点対象 50 問 + 採点されない 15 問。見分けはつきません） |
| 時間 | 130 分（1 問あたり 2 分） |
| 合格点 | 1,000 点中 720 点 |
| 合否の決まり方 | 全体の点数だけで決まります。分野ごとの足切りはありません |
| 出題形式 | 択一（4 つから 1 つ）、複数選択（5 つ以上から 2 つ以上） |
| 受験料 | 150 USD（AIF に合格していれば、50% 割引を使えます） |
| 言語 | 日本語あり |
| 有効期間 | 3 年 |
| 前提資格 | なし（AWS での設計経験が 1 年以上ある人を想定） |

**間違えても減点はありません。全問に答えてください。**

試験では、一部のサービス名が短い名前で表示されます。正式な名前は、試験画面のヘルプから確認できます。

### 出題分野

| 分野 | 内容 | 比率 | 採点対象の目安 |
|---|---|---|---|
| 1 | セキュアなアーキテクチャの設計 | **30%** | 約 15 問 |
| 2 | 弾力性に優れたアーキテクチャの設計 | 26% | 約 13 問 |
| 3 | 高パフォーマンスなアーキテクチャの設計 | 24% | 約 12 問 |
| 4 | コストを最適化したアーキテクチャの設計 | 20% | 約 10 問 |

## ファイル一覧

| ファイル | 内容 |
|---|---|
| [00-basics.md](00-basics.md) | 準備：ネットワーク、ストレージ、データベースなどの基礎と用語 |
| [01-secure.md](01-secure.md) | 分野 1：IAM、VPC、暗号化、セキュリティサービス |
| [02-resilient.md](02-resilient.md) | 分野 2：疎結合、Auto Scaling、高可用性、災害対策 |
| [03-performance.md](03-performance.md) | 分野 3：ストレージ、データベース、ネットワーク、データ処理の選び方 |
| [04-cost.md](04-cost.md) | 分野 4：ストレージクラス、購入方法、転送料金 |
| [05-cheat-sheet.md](05-cheat-sheet.md) | 直前対策：早見表、間違えやすい組み合わせ、数字 |
| [06-practice-questions.md](06-practice-questions.md) | 練習問題 40 問と解説 |

## 勉強の進め方（6 週間の例）

| 時期 | やること |
|---|---|
| 1 週目 | 基礎を読む。分野 1 の IAM と複数アカウントまで |
| 2 週目 | 分野 1 の残り。**VPC の図を自分で描けるようにする** |
| 3 週目 | 分野 2。DR の 4 つの戦略と、メッセージング系の違いを覚える |
| 4 週目 | 分野 3。データベースとストレージの選び方の表を覚える |
| 5 週目 | 分野 4。練習問題を 1 回解く |
| 6 週目 | 間違えた分野を読み直し、チートシートを繰り返す。練習問題をもう 1 回解く |

### 手を動かすと覚えやすいもの

小さく作って、**終わったら必ず消して**ください。料金がかかるものがあります。

1. VPC、パブリックとプライベートのサブネット、ルートテーブルを作る
2. EC2 に IAM ロールを付け、アクセスキーなしで S3 を読む
3. ALB と Auto Scaling を作り、1 台を止めて自動で復旧するのを見る
4. S3 のライフサイクルルールを設定する
5. SNS から 2 つの SQS にメッセージを配る

**最初に AWS Budgets で予算アラートを設定しておくと安心です。**

## 📌 古い教材を使うときの注意

AWS のサービスは、この 1〜2 年で大きく変わりました。

- **新規受付を終えたサービス**：Snowball Edge、App Runner、CloudTrail Lake、Audit Manager、Simple AD、S3 Object Lambda、S3 Select、Application Discovery Service、Migration Hub、Data Pipeline など
- **提供を終えたサービス**：AWS Proton
- **増えた上限**：Lambda の実行時間、S3 のオブジェクトサイズ、gp3 の IOPS、SQS のメッセージサイズなど

試験ガイドの対象サービスには、Snow Family、Proton、Data Pipeline、Application Discovery Service など、すでに受付や提供を終えたものも残っています。**試験対策としては役割を覚え、実際の仕事では新しい選択肢を使う**、と分けて考えてください。詳しい比較は[チートシートの表](05-cheat-sheet.md#5-古い教材と現在の違い)にあります。

## 公式リンク

- [試験ページ](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- [公式試験ガイド](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html)
- [新規受付を終えた AWS サービスの一覧](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html)
- [AWS Well-Architected フレームワーク](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
