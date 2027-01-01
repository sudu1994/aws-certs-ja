# SAA-C03 直前対策チートシート

試験前の 2 日間に繰り返し見るためのまとめです。右の列を隠して、答えを言えるか試してください。

**内容**

1. [解き方](#1-解き方)
2. [問題文の言葉から答えを出す](#2-問題文の言葉から答えを出す)
3. [間違えやすい組み合わせ](#3-間違えやすい組み合わせ)
4. [覚える数字](#4-覚える数字)
5. [古い教材と現在の違い](#5-古い教材と現在の違い)
6. [よくある間違い](#6-よくある間違い)
7. [当日のチェックリスト](#7-当日のチェックリスト)

---

## 1. 解き方

- 65 問を 130 分。**1 問 2 分**です。迷ったら印を付けて先へ進みます。
- 間違えても減点はありません。**必ず全問に答えます。**
- **最後の一文**を先に読み、優先する条件を確認します。

| 条件 | 最初に考えること |
|---|---|
| 運用の手間が最小 | マネージド、サーバーレス |
| 最も安い | 要件を満たさない案を消してから比べる |
| 高可用性 | 複数 AZ |
| コードを変えられない | 変更が必要な案を消す |
| 最も安全 | IAM ロール、暗号化、プライベート接続 |

---

## 2. 問題文の言葉から答えを出す

### セキュリティ

| 問題文の言葉 | 答え |
|---|---|
| EC2 のアプリから AWS を使う | IAM ロール |
| 外部の会社にアクセスさせる | IAM ロール + 外部 ID |
| 社員が 1 回のログインで複数アカウント | IAM Identity Center |
| オンプレミスの AD をそのまま使う | AD Connector |
| アプリの会員登録とログイン | Cognito ユーザープール |
| アプリから S3 に直接アップロード | Cognito ID プール |
| メンバーアカウントの操作を制限 | SCP |
| 組織外からのアクセスを拒否 | RCP、`aws:PrincipalOrgID` |
| 複数アカウント環境を早く安全に作る | Control Tower |
| 開発者に安全にロールを作らせる | アクセス許可の境界 |
| パスワードを自動で変更 | Secrets Manager |
| 設定値を無料で保管 | Parameter Store |
| SQL インジェクション、XSS | AWS WAF |
| DDoS の専門チーム、費用の保護 | Shield Advanced |
| VPC 全体の通信検査、ドメイン制限 | Network Firewall |
| 全アカウントに WAF ルールを適用 | Firewall Manager |
| 不審な動きの検出 | GuardDuty |
| S3 の個人情報を発見 | Macie |
| 脆弱性の検査 | Inspector |
| 検出結果の集約 | Security Hub |
| 原因の調査 | Detective |
| 誰が操作したか | CloudTrail |
| 設定の履歴、ルール違反 | AWS Config |
| AWS の監査報告書 | AWS Artifact |
| 専用の HSM | CloudHSM |
| 踏み台も SSH も使わずに接続 | Session Manager |
| 特定の IP を拒否 | ネットワーク ACL、WAF |
| 誰も 7 年間削除できない | S3 オブジェクトロック（コンプライアンスモード） |

### ネットワーク

| 問題文の言葉 | 答え |
|---|---|
| プライベートサブネットから外へ | NAT ゲートウェイ |
| IPv6 で外へ出るだけ | Egress-Only インターネットゲートウェイ |
| S3 / DynamoDB へ無料でプライベートに | ゲートウェイエンドポイント |
| オンプレミスから S3 へプライベートに | インターフェイスエンドポイント |
| IP が重なる VPC にサービスを公開 | PrivateLink |
| 数個の VPC をつなぐ | VPC ピアリング |
| 多数の VPC とオンプレミス | Transit Gateway |
| すぐに暗号化した接続 | Site-to-Site VPN |
| 安定した大容量の接続 | Direct Connect |
| 世界中に静的コンテンツを配信 | CloudFront |
| 固定 IP、UDP、速い切り替え | Global Accelerator |
| パスで振り分け | ALB |
| 固定 IP、超低遅延 | NLB |
| 他社製のファイアウォール機器 | GWLB |
| ドメインの頂点を ALB に向ける | Route 53 エイリアス |
| 最も速いリージョンへ | レイテンシールーティング |
| 国ごとに分ける | 位置情報ルーティング |
| 10% だけ新しい版へ | 加重ルーティング |
| S3 を CloudFront からだけ見せる | OAC |

### コンピューティングと連携

| 問題文の言葉 | 答え |
|---|---|
| 層を切り離す、急増を吸収 | SQS |
| 順序どおり、重複なし | SQS FIFO |
| 1 つのイベントを複数へ | SNS → 複数の SQS |
| AWS のイベントに反応、定期実行 | EventBridge |
| 分岐、再試行、人の承認 | Step Functions |
| 既存の JMS / AMQP | Amazon MQ |
| サーバーなしでコンテナ | Fargate |
| Kubernetes | EKS |
| 長いバッチを安く | AWS Batch + スポット |
| Spark / Hadoop | EMR |
| HPC の低遅延通信 | クラスタープレイスメントグループ + EFA |
| 重要なサーバーを別のハードウェアに | スプレッドプレイスメントグループ |
| 毎朝 9 時に増える | スケジュールスケーリング |
| CPU を 50% に保つ | ターゲット追跡 |
| 起動が遅い | ウォームプール、準備済みの AMI |
| 複数アカウントに同じ構成 | CloudFormation StackSets |
| 遅い場所を探す | X-Ray |
| EC2 のメモリを監視 | CloudWatch エージェント |

### ストレージ

| 問題文の言葉 | 答え |
|---|---|
| Linux の共有 | EFS |
| Windows の共有 | FSx for Windows File Server |
| HPC と S3 の連携 | FSx for Lustre |
| NetApp、複数プロトコル | FSx for NetApp ONTAP |
| 非常に高い IOPS のデータベース | io2 Block Express |
| 安い汎用ディスク | gp3 |
| 順番に読む大量データ | st1 |
| 一時データに最高速 | インスタンスストア |
| 使い方がわからない | S3 Intelligent-Tiering |
| 最も安い長期保存 | Glacier Deep Archive |
| 遠くから S3 へアップロード | Transfer Acceleration |
| 期限付きで見せる | 署名付き URL |
| オンプレミスから S3 をファイルとして | S3 ファイルゲートウェイ |
| テープの置き換え | テープゲートウェイ |
| ネットワーク経由でファイルを移す | DataSync |
| 回線が遅く、大量のデータ | Snowball Edge |
| 取引先が SFTP | Transfer Family |

### データベースと分析

| 問題文の言葉 | 答え |
|---|---|
| AZ 障害で自動切り替え | RDS マルチ AZ |
| レポートの読み取りを分ける | リードレプリカ |
| リージョン障害に備えるリレーショナル | Aurora Global Database |
| 負荷が読めないリレーショナル | Aurora Serverless v2 |
| 大規模なキーと値 | DynamoDB |
| マイクロ秒の読み取り | DAX |
| 複数リージョンで書き込み | DynamoDB グローバルテーブル |
| ランキング | ElastiCache のソート済みセット |
| Lambda の接続が多すぎる | RDS Proxy |
| つながりの分析 | Neptune |
| データウェアハウス | Redshift |
| S3 に直接 SQL | Athena |
| 列・行単位の権限 | Lake Formation |
| リアルタイム、読み直し | Kinesis Data Streams |
| 手間なく S3 へ | Data Firehose |
| SaaS → S3 | AppFlow |
| CSV → Parquet | Glue |
| ダッシュボード | Amazon Quick（Quick Sight） |
| Oracle → Aurora PostgreSQL | Schema Conversion + DMS |

### コスト

| 問題文の言葉 | 答え |
|---|---|
| 3 年間、同じファミリーで常時稼働 | EC2 Instance Savings Plans |
| 種類を変えるかも、Fargate や Lambda も | Compute Savings Plans |
| 途中で止まってもよい | スポット |
| ソケット単位のライセンス | Dedicated Hosts |
| 特定の AZ の容量を確保 | キャパシティ予約 |
| 予測が予算を超えたら通知 | Budgets |
| 傾向の分析、購入の推奨 | Cost Explorer |
| 最も詳しい明細 | CUR |
| ライトサイジング | Compute Optimizer |
| S3 の通信で NAT が高い | S3 ゲートウェイエンドポイント |
| ALB が多すぎる | 1 つの ALB + パスルール |
| データの利用者に料金を払わせる | リクエスタ支払い |
| 顧客ごとの API の上限 | 使用量プラン |

---

## 3. 間違えやすい組み合わせ

| A | B | 見分け方 |
|---|---|---|
| マルチ AZ | リードレプリカ | 可用性 / 性能 |
| パイロットライト | ウォームスタンバイ | サーバーが止まっている / 小さく動いている |
| セキュリティグループ | ネットワーク ACL | ステートフル・許可だけ / ステートレス・拒否もできる |
| ゲートウェイエンドポイント | インターフェイスエンドポイント | S3 と DynamoDB だけ・無料 / 多くのサービス・有料 |
| IAM Identity Center | Cognito | 社員 / 顧客 |
| ユーザープール | ID プール | ログイン / AWS の認証情報 |
| CloudTrail | Config | 誰が何をしたか / 設定がどう変わったか |
| GuardDuty | Inspector | 不審な動き / 脆弱性 |
| Secrets Manager | Parameter Store | 自動ローテーション / 無料 |
| KMS | CloudHSM | 共有・手軽 / 専用・自分だけで管理 |
| CloudFront | Global Accelerator | キャッシュ・HTTP / 固定 IP・TCP と UDP |
| レイテンシー | 位置情報 | 最も速い / 国で決める |
| SQS | SNS | ためる / 配る |
| Kinesis Data Streams | Firehose | 読み直せる / 届けるだけ |
| DataSync | Storage Gateway | 移す / 使い続ける |
| EFS | FSx for Windows | Linux / Windows |
| Athena | Redshift | たまに・S3 に直接 / 繰り返す複雑な分析 |
| Compute SP | EC2 Instance SP | 柔軟・66% / ファミリー固定・72% |
| Dedicated Hosts | 専有インスタンス | ライセンス持ち込み / 共有しないだけ |
| Budgets | Cost Explorer | 知らせる / 分析する |
| タスクロール | タスク実行ロール | アプリの権限 / ECS の権限 |

---

## 4. 覚える数字

| 項目 | 値 |
|---|---|
| サブネットで予約される IP | 5 個 |
| VPC の大きさ | /16〜/28 |
| エフェメラルポート | 1024〜65535 |
| NAT ゲートウェイの帯域 | 5 Gbps から 100 Gbps まで自動で拡大 |
| VPN の標準トンネル | 1.25 Gbps |
| S3 の 1 回の PUT | 5 GB まで |
| S3 の耐久性 | 99.999999999%（イレブンナイン） |
| IA / Glacier Instant と Flexible / Deep Archive の最低保存期間 | 30 日 / 90 日 / 180 日 |
| gp3 の基本性能 | 3,000 IOPS、125 MiB/s |
| io2 Block Express の最大 | 256,000 IOPS |
| スプレッドプレイスメントグループ | 1 つの AZ に 7 台 |
| SQS の保持期間 | 既定 4 日、最大 14 日 |
| SQS の可視性タイムアウト | 既定 30 秒、最大 12 時間 |
| SQS FIFO（通常モード） | 毎秒 300 件、まとめて送れば 3,000 件 |
| API Gateway のタイムアウト | 既定 29 秒 |
| DynamoDB の項目 | 400 KB |
| RCU / WCU | 4 KB / 1 KB |
| RDS の自動バックアップ | 最大 35 日 |
| Aurora | 3 AZ に 6 コピー、レプリカ 15 個 |
| Aurora のフェイルオーバー | 多くは 30 秒未満、通常 60 秒未満 |
| KMS キーの削除待ち | 7〜30 日 |
| スポットの中断通知 | 2 分前 |
| Savings Plans / RI | 1 年または 3 年 |

---

## 5. 古い教材と現在の違い

**サービスの状況が変わっても、試験問題がすぐ変わるとは限りません。** 両方を知っておくと安全です。

| 項目 | 古い教材 | 現在の公式情報 |
|---|---|---|
| Lambda の最長実行時間 | 15 分 | **30 分** |
| S3 オブジェクトの最大 | 5 TB | **50 TB** |
| S3 の読み取り（プレフィックスごと） | 5,500 回/秒 | **11,000 回/秒** |
| gp3 の最大 IOPS | 16,000 | **80,000** |
| SQS のメッセージ | 256 KB | **1 MiB** |
| Kinesis のレコード | 1 MB | **10 MiB** |
| Aurora の容量 | 128 TiB | **256 TiB**（新しいバージョン） |
| NAT ゲートウェイ | AZ ごとに置く | **リージョナル NAT ゲートウェイ**も選べる |
| SCP | 5 個、5,120 文字 | **10 個、10,240 文字** |
| Snowball Edge | 大量移行の定番 | **新規受付終了** |
| App Runner、CloudTrail Lake、Audit Manager、Simple AD | 選択肢にある | **新規受付終了** |
| Application Discovery Service、Migration Hub | 移行の定番 | **新規受付終了**。AWS Transform へ |
| Proton | 対象サービス | **提供終了** |
| Security Hub の基準チェック | Security Hub | **Security Hub CSPM** |

---

## 6. よくある間違い

1. **「動く」だけで選ぶ。** 優先する条件に一番合うかを確認する
2. **NAT ゲートウェイを S3 のために使う。** ゲートウェイエンドポイントのほうが安い
3. **マルチ AZ の予備から読もうとする。** インスタンス型では読めない
4. **SCP で権限を与えようとする。** SCP は上限だけ
5. **アクセスキーを使う。** ほぼ必ず IAM ロールが正解
6. **WAF を NLB に付ける。** 付けられない
7. **スポットをデータベースに使う。**
8. **Direct Connect は暗号化されると思う。** 既定ではされない
9. **開発環境に本番並みの構成を選ぶ。** 安い案が正解になる
10. **複数選択で、選ぶ数を間違える。** 「2 つ選択」を確認する

---

## 7. 当日のチェックリスト

- [ ] 本人確認書類を用意した
- [ ] オンライン受験なら、機材と部屋の確認を済ませた
- [ ] 30 分早く準備を始める
- [ ] 2 つの表を思い出せる：**DR の 4 つの戦略**、**EC2 の購入方法**
- [ ] S3 のストレージクラスを、安い順に言える
- [ ] 全問に答える

➡️ 仕上げは [練習問題](06-practice-questions.md)
