# AWS 認定 日本語学習ガイド

チームで AWS 認定を取るための、日本語の学習ガイドです。AWS の知識がない人でも最初から読めるように、用語はその場で説明しています。

## まず読んでほしいこと：最初は AI Practitioner がおすすめです

個人的には、**最初に AI Practitioner (AIF-C01) を取り、そのあと下の順番で進む**ことをおすすめします。

- **カバー範囲が広いから。** AI・機械学習・生成 AI に加えて、IAM、暗号化、責任共有モデル、料金の考え方など、ほかの試験でも使う土台が一通り出てきます。
- **入門レベルだから。** コードを書く力や設計の経験は求められません。エンジニア以外の人も受けられます。
- **仕事ですぐ使えるから。** RAG、エージェント、ハルシネーション対策などは、どの職種でも会話に出てきます。
- **次の受験が安くなるから。** AWS 認定に 1 つ合格すると、次の試験で使える 50% 割引がもらえます。

## おすすめの順番

AWS が決めた順番ではなく、このリポジトリとしての提案です。AWS 認定に「先にこれを取らないと受けられない」という条件はありません。

| 順番 | 試験 | レベル | こんな人に | ガイド |
|---|---|---|---|---|
| **1** | **AI Practitioner (AIF-C01)** | 基礎 | **全員** | ✅ [aif-c01](aif-c01/README.md) |
| 2 | Solutions Architect – Associate (SAA-C03) | アソシエイト | 全員。AWS 全体の設計を学ぶ | ✅ [saa-c03](saa-c03/README.md) |
| 3 | Developer – Associate (DVA-C03) | アソシエイト | アプリ開発者 | ✅ [dva-c03](dva-c03/README.md) |
| 4 | CloudOps Engineer – Associate (SOA-C03) | アソシエイト | 運用・インフラ担当 | ✅ [soa-c03](soa-c03/README.md) |
| 5 | Data Engineer – Associate (DEA-C01) | アソシエイト | データ基盤担当 | 準備中 |
| 6 | Machine Learning Engineer – Associate (MLA-C02) | アソシエイト | ML・AI エンジニア | ✅ [mla-c02](mla-c02/README.md) |
| 7 | Security – Specialty (SCS-C03) | 専門 | セキュリティ担当 | 準備中 |
| 8 | DevOps Engineer – Professional (DOP-C02) | プロ | DVA か SOA のあと | 準備中 |
| 9 | Solutions Architect – Professional (SAP-C03) | プロ | SAA のあと | ✅ [sap-c03](sap-c03/README.md) |
| 10 | Generative AI Developer – Professional (AIP-C01) | プロ | 生成 AI アプリの開発者 | 準備中 |
| 別枠 | AI Business Strategist (AIB-C01) | ビジネス | 企画・営業・管理職。AIF の前後どちらでもよい | 準備中 |

**全部取る必要はありません。** 1 と 2 のあとは、自分の仕事に近いものを選んでください。

- **開発:** 1 → 2 → 3 → 8
- **インフラ・運用:** 1 → 2 → 4 → 8 → 9
- **データ・AI:** 1 → 2 → 5 → 6 → 10
- **企画・営業・管理職:** 1 → AIB

## 申し込む前に確認すること（2027 年 1 月 2 日に確認）

| 試験 | 状況 |
|---|---|
| Machine Learning Engineer – Associate | **切り替え中。** 現行の MLA-C01 は 2027 年 1 月 13 日が最終日です。改訂版は英語のみのベータ (ME1-C02) を受付中で、日本語は正式版 (MLA-C02) から提供される予定です。 |
| AI Business Strategist | ベータ期間中です。日本語で受験できます。 |
| Advanced Networking – Specialty (ANS-C01) | **2026 年 12 月 31 日で終了しました。** 新しく受験できないため、順番の表に入れていません。 |
| Developer – Associate | **DVA-C03 に切り替わりました。** DVA-C02 は 2026 年 11 月 30 日で終わり、12 月 1 日から DVA-C03 です。 |
| Solutions Architect – Professional | **SAP-C03 に切り替わりました。** SAP-C02 は 2026 年 11 月 16 日で終わり、11 月 17 日から SAP-C03 です。 |

日程は変わります。必ず [AWS 認定の公式サイト](https://aws.amazon.com/certification/) で最新情報を見てください。

## このガイドの決まりごと

- **サービス名は英語のまま**です。日本語の試験でも英語で表示されます。
- 📌 **現状メモ**は、新規受付の終了や名称変更など、実際の AWS の最新状況です。
- ⚠️ **ひっかけ**は、間違えやすいポイントです。
- 練習問題はすべてこのガイドのために作ったもので、実際の試験問題ではありません。
- 数値や制限は変わります。仕事で使うときは公式ドキュメントで確認してください。
