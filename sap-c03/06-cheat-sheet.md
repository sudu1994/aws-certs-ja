# チートシート

試験の直前に見直すページです。右側を隠して、言えるか確かめてください。

## 1. 解き方

1. **最後の文**を読む（手間、費用、停止時間、安全のどれか）
2. 選択肢をざっと見て、**違い**を見つける
3. 条件を探す（**数字、禁止、今あるもの**）
4. 条件に合わないものを消す
5. 2 つ残ったら、最後の文で決める
6. 3 分たったら、印を付けて次へ

## 2. 問題文の言葉から答えを出す

### アーキテクチャ

| 問題文 | 答え |
|---|---|
| 順番と重複なし | **SQS FIFO**（グループ ID を分ける） |
| 既存の JMS アプリ | **Amazon MQ** |
| 多くのアカウントのイベントを中央へ | **EventBridge のクロスアカウント** |
| イベントの受付をリージョン障害に強く | **EventBridge グローバルエンドポイント** |
| 監査できる長い流れ、失敗したら打ち消す | **Step Functions Standard（サーガ）** |
| 普通のコードで、長く待つ処理 | **Lambda durable functions** |
| S3 の数百万個を並列処理 | **Distributed Map** |
| VPC をまたぐサービス間通信と IAM 認可 | **VPC Lattice** |
| ECS の中のサービス発見 | **ECS Service Connect** |
| 客ごとに強く分ける / 安く共有 / 両方 | **サイロ / プール / ブリッジ** |
| エージェントを会社で安全に動かす | **AgentCore** |
| 一番止まりにくい Direct Connect | **2 ロケーション × 機器 2 台** |
| Direct Connect の安い予備 | **Site-to-Site VPN** |
| 専用線を暗号化 | **MACsec**、または IPsec VPN |
| 社内から AWS の名前を引く | **インバウンドエンドポイント** |
| AWS から社内の名前を引く、多くの VPC | **アウトバウンド + RAM**、Route 53 Profiles |
| データを建物の外に出せない | **Outposts** |
| 接続のない場所で Kubernetes | **EKS Anywhere** |
| 多くの VPC と VPN | **Transit Gateway** |
| 世界中をポリシーで | **Cloud WAN** |
| IP が重なる相手に 1 つのサービス | **PrivateLink** |
| IP の台帳 | **VPC IPAM** |
| 他社のファイアウォール | **Gateway Load Balancer** |
| 検査 VPC で通信が切れる | **アプライアンスモード** |
| DNS キャッシュに左右されない切り替え | **Global Accelerator** |
| データレイクの行を更新、削除 | **Iceberg (S3 Tables)** |
| 列や行ごとの権限 | **Lake Formation** |
| 複数リージョンで書けるリレーショナル | **Aurora DSQL** |
| 別リージョンへ約 1 秒で複製 | **Aurora Global Database** |
| 生データを見せずに他社と分析 | **Clean Rooms** |

### セキュリティ

| 問題文 | 答え |
|---|---|
| 退職者を自動で消す | **SCIM** |
| 外部の会社に権限 | **ロール + 外部 ID** |
| 開発者に安全にロールを作らせる | **アクセス許可の境界** |
| 社外の人を、うちのリソースに入れない | **RCP** |
| うちの人に、社外へ持ち出させない | **SCP + VPC エンドポイントポリシー** |
| 社内サーバーにアクセスキーなしで権限 | **IAM Roles Anywhere** |
| VPN なしで社内アプリ | **Verified Access** |
| 社内用の証明書 | **AWS Private CA** |
| 専用の HSM | **CloudHSM** |
| 鍵を AWS の外に | **XKS** |
| 将来の解読から通信を守る | **ML-KEM のハイブリッド TLS** |
| 量子に強い署名 | **KMS の ML-DSA** |
| 安全な新しいアカウントをすぐに | **Control Tower Account Factory** |
| 使えるリージョンを制限 | **SCP**（グローバルサービスは例外） |
| AMI の公開を組織で止める | **宣言型ポリシー** |
| 共通の形でセキュリティのログを集める | **Security Lake** |
| AWS の SOC レポート | **Artifact** |
| 生成 AI を地域の中だけで | **地域の推論プロファイル** |
| 利用者の権限でエージェントを動かす | **AgentCore Identity** |
| AI の操作を人が承認 | **Step Functions のタスクトークン** |

### コスト

| 問題文 | 答え |
|---|---|
| EC2、Fargate、Lambda の間で変わる | **Compute Savings Plans** |
| DB の種類が変わりそう | **Database Savings Plans** |
| 必ず起動したい | **オンデマンドキャパシティ予約** |
| NAT の料金が高い（S3、DynamoDB） | **ゲートウェイエンドポイント** |
| 2 つの VPC の大量通信 | **VPC ピアリング** |
| MSK の AZ 間の料金 | **最も近いレプリカから読む** |
| 共有 EKS のチームごとの費用 | **分割コスト配分データ** |
| 共通費用を割り振る | **Cost Categories** |
| タグなしの作成を止める | **SCP** |
| いつもと違う増加 | **Cost Anomaly Detection** |
| アクセスの頻度が分からない | **Intelligent-Tiering** |
| IOPS のために大きな gp2 | **gp3** |
| Aurora の I/O 料金 | **I/O-Optimized** |
| オリジンへの取得を減らす | **Origin Shield** |

### 回復力と移行

| 問題文 | 答え |
|---|---|
| 多くのサーバーをそのまま、短い停止で | **AWS Transform MGN** |
| Oracle → Aurora PostgreSQL | **Schema Conversion + DMS** |
| SQL Server のアプリをあまり変えない | **Babelfish** |
| 止めずに少しずつ作り変える | **ストラングラーフィグ** |
| COBOL を Java に | **AWS Transform** |
| サーバーの DR、RPO 秒 | **Elastic Disaster Recovery** |
| RTO、RPO を守れるか評価 | **Resilience Hub** |
| リージョンの切り替えを順番どおりに | **ARC リージョンスイッチ** |
| AZ の障害から自動で外す | **ARC ゾーンオートシフト** |
| ルートでも消せない | **コンプライアンスモード** |
| 本番が乗っ取られても戻せる | **論理エアギャップボールト** |
| わざと壊して試す | **FIS + 停止条件** |

### 運用

| 問題文 | 答え |
|---|---|
| 新しいアカウントにも自動で配る | **サービスマネージド StackSets** |
| 作る前に CloudFormation を止める | **フック** |
| RDS のパスワードを書かない | **`ManageMasterUserPassword`** |
| アカウントをまたぐ成果物 | **カスタマーマネージドキー** |
| 署名のない Lambda を断る | **Signer + コード署名の設定** |
| プロンプトの質の関所 | **Bedrock Evaluations** |
| ベンダーに依存しない記録 | **ADOT** |
| 客より先に気づく | **Synthetics** |
| 本当の利用者の速さ | **RUM** |
| エラーバジェットの減りが速い | **SLO のバーンレートアラーム** |
| 自動修復で全部を壊さない | **レート制御とエラーのしきい値** |
| 毎朝の波、起動が遅い | **予測スケーリング + ウォームプール** |
| 新しいアカウントの上限 | **クォータリクエストテンプレート** |

## 3. 間違えやすい組み合わせ

| A | B | 見分け方 |
|---|---|---|
| SCP | RCP | うちの**人** / うちの**リソース** |
| フック、SCP | Config | 作る前 / 作った後 |
| パイロットライト | ウォームスタンバイ | 今すぐ客を受けられない / **受けられる** |
| Elastic Disaster Recovery | AWS Backup | 続けてコピー / 決まった時刻 |
| MGN | DMS | サーバー / データベース |
| DataSync | Storage Gateway | コピーする / 使い続ける |
| PrivateLink | Transit Gateway | 1 つのサービス / ネットワーク全体 |
| Route 53 | Global Accelerator | 名前で / 固定 IP で |
| Aurora Global Database | Aurora DSQL | 書くのは 1 か所 / **どこでも書ける** |
| Savings Plans | キャパシティ予約 | 安くする / 確保する |
| Budgets | Anomaly Detection | 決めた金額 / いつもと違う |
| ガバナンス | コンプライアンス | 権限があれば消せる / 誰も消せない |
| ユーザープール | ID プール | ログイン / AWS の認証情報 |
| Artifact | Config | AWS の書類 / 自分たちの設定 |
| Synthetics | RUM | ロボット / 本当の人 |
| ゾーンシフト | リージョンスイッチ | AZ / リージョン |
| ML-KEM | ML-DSA | 鍵の交換 / 署名 |
| ECS Anywhere | Outposts | 自分のサーバー / AWS の機器 |

## 4. 覚える数字

| 項目 | 値 |
|---|---|
| 試験 | 75 問、180 分、750 点 |
| Step Functions | Standard 1 年、Express 5 分 |
| Lambda durable functions | 最長 1 年 |
| API Gateway WebSocket | 接続 2 時間、無通信 10 分 |
| VPN の標準トンネル | 最大 1.25 Gbps |
| DX 専用接続 | 1、10、100、400 Gbps |
| DX の SLA | 最大の回復性 99.99%、高い回復性 99.9% |
| Aurora Global Database | 副リージョン最大 10 |
| DynamoDB の強い一貫性モード | 3 リージョン |
| Savings Plans の割引 | Compute 66%、EC2 72%、SageMaker AI 64%、Database 35%（最大） |
| スポット | 最大 90% |
| S3 の最低期間 | IA 30 日、Glacier IR と Flexible 90 日、Deep Archive 180 日 |
| S3 RTC | 99.9% を 15 分以内に |
| KMS | ローテーション 90〜2,560 日、削除待ち 7〜30 日 |
| gp3 | 基本 3,000 IOPS、gp2 より最大 20% 安い |
| 99.9% のエラーバジェット | 30 日で約 43 分 |

## 5. 古い教材と現在の違い

| 古い説明 | 現在 |
|---|---|
| サービスメッシュは App Mesh | 終了。**VPC Lattice、Service Connect** |
| 大量データは Snowball | 新規受付を終了。**DataSync、Data Transfer Terminal** |
| 移行の調査は Application Discovery Service | 新規受付を終了。**AWS Transform** |
| Application Migration Service | **AWS Transform MGN** |
| 証拠集めは Audit Manager | 新規受付を終了。Config など |
| CloudTrail を SQL で調べるなら CloudTrail Lake | 新規受付を終了。**S3 + Athena** など |
| S3 Gateway エンドポイントで社内から接続 | できない。**インターフェイスエンドポイント** |
| 複数リージョンで書けるのは DynamoDB だけ | **Aurora DSQL** も |
| DynamoDB グローバルテーブルは結果整合だけ | **強い一貫性モード**がある |
| RCP は S3、STS、KMS、SQS、Secrets Manager だけ | DynamoDB、Cognito なども追加 |
| コンテナの署名は自分の道具で | **ECR マネージド署名** |
| CodeCommit は新規に使えない | **再開** |

## 6. よくある間違い

1. 問題文を最初から全部読んで、時間がなくなる
2. 「動くから」という理由で選び、条件を見落とす
3. RPO、RTO より良すぎる、高い DR を選ぶ
4. 「手間が最も少ない」のに、EC2 に自分で作る
5. 組織全体の問題なのに、アカウントごとの設定を選ぶ
6. 長期のアクセスキーを選ぶ
7. Config で「止められる」と思う
8. 昔の正解（App Mesh、Snowball など）を選ぶ
9. 複数選択で、選ぶ数を間違える
10. 1 問に 5 分以上使う

## 7. 当日のチェックリスト

- [ ] 申し込んだ試験コードと言語を確認した
- [ ] 本人確認の書類を用意した
- [ ] 時間の目安：60 分で 25 問、120 分で 50 問、残り 60 分で 25 問と見直し
- [ ] 途中で 1 回、目を閉じて休む
- [ ] 空欄を残さない（減点はありません）

➡️ 次は [練習問題](07-practice-questions.md)
