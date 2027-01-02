# AWS Certified AI Practitioner (AIF-C01) 学習ガイド

AI・機械学習・生成 AI の基礎と、それを支える AWS サービスを問う入門試験です。**作る力ではなく、正しく選んで安全に使う力**が問われます。

公式試験ガイド **v1.2（2026 年 10 月 29 日）** の全タスクに沿って作り、事実は 2027 年 1 月 2 日に AWS 公式ページで確認しました。

## 試験の概要

| 項目 | 内容 |
|---|---|
| 問題数 | 65 問（採点対象 50 問 + 採点されない 15 問。見分けはつきません） |
| 時間 | 90 分（1 問あたり約 80 秒） |
| 合格点 | 1,000 点中 700 点 |
| 合否の決まり方 | 全体の点数だけで決まります。分野ごとの足切りはありません |
| 出題形式 | 択一（4 つから 1 つ）、複数選択（5 つ以上から 2 つ以上） |
| 受験料 | 100 USD |
| 言語 | 日本語あり |
| 受験方法 | テストセンターまたはオンライン |
| 有効期間 | 3 年 |
| 前提資格 | なし（AWS の AI/ML に触れた経験が最大 6 か月程度の人を想定） |

**間違えても減点はありません。空欄は必ず不正解なので、全問に答えてください。**

### 出題分野

| 分野 | 内容 | 比率 | 採点対象の目安 |
|---|---|---|---|
| 1 | AI と ML の基礎 | 20% | 約 10 問 |
| 2 | 生成 AI の基礎 | 24% | 約 12 問 |
| 3 | 基盤モデルの応用 | **28%** | 約 14 問 |
| 4 | 責任ある AI のガイドライン | 14% | 約 7 問 |
| 5 | AI ソリューションのセキュリティ、コンプライアンス、ガバナンス | 14% | 約 7 問 |

分野 2 と 3 で **52%** です。時間がないときは、この 2 つを優先してください。

### 試験に出ないこと

モデルのコーディング、特徴量エンジニアリングの実装、ハイパーパラメータ調整、パイプラインの構築、数学的な分析、セキュリティ対策の実装は対象外です。**「何のためのものか」が言えれば十分**で、設定手順を覚える必要はありません。

## ファイル一覧

| ファイル | 内容 |
|---|---|
| [01-ai-ml-basics.md](01-ai-ml-basics.md) | 分野 1：AI と ML の基礎 |
| [02-genai-basics.md](02-genai-basics.md) | 分野 2：生成 AI の基礎 |
| [03-foundation-models.md](03-foundation-models.md) | 分野 3：基盤モデルの応用 |
| [04-responsible-ai.md](04-responsible-ai.md) | 分野 4：責任ある AI |
| [05-security-governance.md](05-security-governance.md) | 分野 5：セキュリティとガバナンス |
| [06-cheat-sheet.md](06-cheat-sheet.md) | 直前対策：早見表、混同しやすい組み合わせ、シナリオドリル |
| [07-practice-questions.md](07-practice-questions.md) | 練習問題 65 問と解説（本番と同じ問題数） |
| [08-aws-essentials.md](08-aws-essentials.md) | AWS の基礎知識（EC2、S3、データベース、料金など）と、対象サービスの一覧 |
| [09-scenarios.md](09-scenarios.md) | 総合シナリオ 8 つ。複数の知識を組み合わせて考える練習 |
| [00-glossary.md](00-glossary.md) | 用語集（日本語と英語の対訳） |

## 勉強の進め方（3 週間の例）

| 時期 | やること |
|---|---|
| 1 週目 | AWS が初めてなら、先に 08 を読む。そのあと分野 1 と 2 を読む。わからない言葉は用語集で確認する |
| 2 週目 | 分野 3 をじっくり読み、分野 4 と 5 を読む |
| 3 週目 前半 | 総合シナリオと練習問題を解く。間違えた問題は本文に戻って読み直す |
| 3 週目 後半 | チートシートのドリルを、答えを隠して繰り返す |
| 前日 | チートシートだけを見て、早く寝る |

各章の最後に「確認クイズ」があります。**読むだけで終わらせず、答えを声に出して言ってみる**と定着しやすくなります。

## 📌 古い教材を使うときの注意

AIF-C01 の範囲も AWS のサービスも、2026 年に大きく変わりました。古い教材や模試には、次のような内容が残っています。

### 1. 新規の受付を終えたサービスが「正解」になっている

| サービス | 状況 | AWS が案内する代わりの手段 |
|---|---|---|
| Amazon Bedrock Agents（現在の名前は **Agents Classic**） | 新規受付終了 | **Amazon Bedrock AgentCore** |
| Amazon Q Business | 新規受付終了 | **Amazon Quick** |
| Amazon Q Developer の IDE プラグイン | 2027 年 4 月 30 日にサポート終了 | **Kiro** |
| Amazon Kendra | 新規受付終了 | **Bedrock Managed Knowledge Base** |
| SageMaker Clarify | 新規受付終了 | オープンソースの SHAP や監視ソリューション。基盤モデルの評価は Bedrock Evaluations |
| SageMaker Model Monitor | 新規受付終了 | オープンソースの監視ソリューション + Quick Sight + CloudWatch |
| SageMaker Ground Truth、Amazon A2I | 新規受付終了 | 公式ページに特定の代替サービスの記載なし |
| AWS Audit Manager | 新規受付終了 | AWS Config の**コンフォーマンスパック** |
| Amazon Forecast | 新規受付終了 | SageMaker Canvas |
| Amazon Fraud Detector | 新規受付終了 | AutoGluon（オープンソース）、SageMaker AI、AWS WAF |
| Amazon Lookout for Vision / Equipment / Metrics、Amazon Mechanical Turk | **提供終了** | — |

「新規受付終了」は、既存の利用者は引き続き使えるという意味です。

**試験ではどう考えるか：** これらのサービスは、v1.2 の対象サービス一覧にも出題目標にも名前がありません（Bedrock は対象ですが、Agents Classic は挙げられていません）。ただし一覧は「すべてではない」と明記されており、問題の入れ替えに時間がかかる可能性もあります。**考え方（バイアス検出、ドリフト監視、人間による確認など）は必ず理解し、旧サービス名は見たらわかる程度**にしておくのが安全です。

### 2. 出題形式が古い

並べ替え、マッチング、ケーススタディがあると書いた教材がありますが、現在の公式ガイドに載っているのは**択一と複数選択だけ**です。手順の順番は理解に役立つので、このガイドでも扱います。

### 3. 事実が古い、または不正確

| 古い教材の説明 | 現在の正しい内容 |
|---|---|
| Bedrock のカスタムモデルには Provisioned Throughput が**必須** | 対応モデルなら**オンデマンド**でも使えます |
| Guardrails のグラウンディングのしきい値は高・中・低 | **数値**で指定します（例：0.7）。高・中・低はコンテンツフィルターの強度です |
| Guardrails の保護機能は 5 種類 | **自動推論チェック**を含めて 6 種類です |
| Trusted Advisor の全項目には Business サポートが必要 | 現在は **Business Support+**、Enterprise Support、Unified Operations のいずれかです |
| ナレッジベースのデータは必ず S3 を経由する | マネージド型は SharePoint、Confluence、Google Drive、OneDrive などにも接続できます |
| リアルタイム推論のペイロードは約 6 MB | 現在のドキュメントでは **25 MB** までです |
| Nova Canvas（画像）、Nova Reel（動画）を使う | AWS の一覧では、**2026 年 9 月 30 日**が提供終了日です。役割だけ覚えれば十分です |
| 文章の生成に Titan Text を使う | 現在のモデル一覧にありません。埋め込み用の Titan は残っています |
| Well-Architected の柱は 5 つ | **持続可能性**を加えた 6 つです |
| Textract の Queries は 1 ページ 30 問まで | 非同期処理なら 30 問、**同期処理なら 15 問**です |
| ベクトルデータベースの答えに MemoryDB がある | MemoryDB は、試験ガイドの一覧にありません |

## 公式リンク

- [試験ページ](https://aws.amazon.com/certification/certified-ai-practitioner/)
- [公式試験ガイド](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html)
- [新規受付を終えた AWS サービスの一覧](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html)
