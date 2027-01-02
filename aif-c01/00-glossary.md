# AIF-C01 用語集

日本語と英語の対訳です。英語の資料を読むときや、試験で英語表示に切り替えたときに使ってください。

## AI と ML

| 日本語 | 英語 | ひとことで |
|---|---|---|
| 人工知能 | Artificial Intelligence (AI) | 人間の知的な作業をさせる技術全体 |
| 機械学習 | Machine Learning (ML) | データからパターンを学ぶ |
| 深層学習 | Deep Learning | 層の多いニューラルネットワークを使う ML |
| ニューラルネットワーク | Neural network | 脳の神経をヒントにした構造 |
| 教師あり学習 | Supervised learning | 正解付きのデータで学ぶ |
| 教師なし学習 | Unsupervised learning | 正解なしで構造を見つける |
| 半教師あり学習 | Semi-supervised learning | 少しの正解付きデータと、大量の正解なしデータを使う |
| 自己教師あり学習 | Self-supervised learning | データ自身から問題と答えを作る |
| 強化学習 | Reinforcement learning | 報酬をもとに試行錯誤する |
| ラベル付きデータ | Labeled data | 正解が付いたデータ |
| 構造化データ | Structured data | 表のように整ったデータ |
| 非構造化データ | Unstructured data | 文章、画像、音声など |
| 時系列データ | Time-series data | 時間の順に並んだデータ |
| 分類 | Classification | カテゴリを予測する |
| 回帰 | Regression | 数値を予測する |
| クラスタリング | Clustering | 似たもの同士に分ける |
| 異常検知 | Anomaly detection | 普段と違うものを見つける |
| 特徴量 | Feature | モデルに渡す入力項目 |
| 特徴量エンジニアリング | Feature engineering | 役に立つ入力項目を作る |
| 探索的データ分析 | Exploratory data analysis (EDA) | データを観察して特徴をつかむ |
| ハイパーパラメータ | Hyperparameter | 学習前に人が決める設定 |
| 過学習 | Overfitting | 丸暗記して、新しいデータに弱い |
| 学習不足 | Underfitting | 単純すぎて学べていない |
| バイアス | Bias | 偏り。または単純すぎることによる誤差 |
| バリアンス | Variance | データの違いに敏感すぎることによる誤差 |
| 推論 | Inference | モデルに答えを出させる |
| コールドスタート | Cold start | 久しぶりの起動で待ち時間が出る |
| 混同行列 | Confusion matrix | 正解と予測の組み合わせの表 |
| 正解率 | Accuracy | 全体で当たった割合 |
| 適合率 | Precision | 陽性と言ったうち、本当だった割合 |
| 再現率 | Recall | 本当の陽性を見つけた割合 |
| F1 スコア | F1 score | 適合率と再現率のバランス |
| ドリフト | Drift | 時間とともに前提が変わること |
| 投資対効果 | Return on investment (ROI) | 費用に見合う効果があったか |
| コンピュータビジョン | Computer vision | 画像や動画を理解する技術 |
| 自然言語処理 | Natural language processing (NLP) | 人間の言葉を扱う技術 |
| 次元削減 | Dimensionality reduction | 項目数をまとめて減らす |
| 誤差逆伝播 | Backpropagation | 間違いをもとに重みを直す方法 |
| 正則化 | Regularization | 複雑になりすぎないよう抑える。過学習の対策 |
| ドロップアウト | Dropout | 学習中に一部をランダムに休ませる。過学習の対策 |
| 早期終了 | Early stopping | 過学習の前に学習を止める |
| 学習率 | Learning rate | 1 回に重みを直す大きさ |
| エポック | Epoch | 学習データを 1 周すること |
| 汎化 | Generalization | 新しいデータにもうまく対応できること |
| 話者の識別 | Speaker diarization | 誰が話したかを分ける |
| インテント / スロット | Intent / Slot | 利用者がしたいこと / 聞き取る情報 |
| カナリアリリース | Canary release | 一部の利用者だけで先に試す |
| 継続的トレーニング | Continuous training (CT) | 新しいデータで自動的に再学習する |

## 生成 AI

| 日本語 | 英語 | ひとことで |
|---|---|---|
| 生成 AI | Generative AI | 新しいコンテンツを作る AI |
| 基盤モデル | Foundation model (FM) | 多くの仕事に使える大きなモデル |
| 大規模言語モデル | Large language model (LLM) | 言語が得意な基盤モデル |
| トークン | Token | 文章を処理する単位 |
| 埋め込み | Embedding | 意味を数値の並びにしたもの |
| コンテキストウィンドウ | Context window | 一度に扱える量の上限 |
| 自己注意 | Self-attention | 言葉同士の関係を捉える仕組み |
| 拡散モデル | Diffusion model | ノイズを取り除いて画像などを作る |
| マルチモーダル | Multimodal | 文章、画像、音声など複数の種類を扱う |
| ハルシネーション | Hallucination | もっともらしい誤り |
| 非決定性 | Nondeterminism | 同じ入力でも出力が変わる |
| エージェント型 AI | Agentic AI | 計画し、行動する AI |
| ツールの使用 | Tool use | AI が外部の機能を呼び出す |
| オーケストレーション | Orchestration | 手順や担当を管理する |
| モデルコンテキストプロトコル | Model Context Protocol (MCP) | AI とツールをつなぐ共通規格 |
| コンテキストエンジニアリング | Context engineering | モデルに見せる情報全体の設計 |
| コサイン類似度 | Cosine similarity | ベクトルの向きの近さ |
| 潜在空間 | Latent space | モデルが特徴を内部で表している空間 |
| 敵対的生成ネットワーク | Generative adversarial network (GAN) | 作る役と見破る役を競わせる |
| 変分オートエンコーダ | Variational autoencoder (VAE) | 圧縮と復元でデータを作る |
| プロンプトルーティング | Prompt routing | 質問に合うモデルへ振り分ける |
| クロスリージョン推論 | Cross-Region inference | 複数のリージョンで処理を分散する |
| ナレッジカットオフ | Knowledge cutoff | 学習したデータの最新の時点 |

## 基盤モデルの応用

| 日本語 | 英語 | ひとことで |
|---|---|---|
| 検索拡張生成 | Retrieval Augmented Generation (RAG) | 文書を探してから答える |
| チャンク分割 | Chunking | 文書を小さく分ける |
| セマンティック検索 | Semantic search | 意味で探す |
| 温度 | Temperature | ランダムさの設定 |
| 最大トークン数 | Max tokens | 回答の長さの上限 |
| プロンプトキャッシュ | Prompt caching | 繰り返す前置きを再利用する |
| ゼロショット | Zero-shot | 例なしで頼む |
| フューショット | Few-shot | 例をいくつか見せる |
| 思考の連鎖 | Chain-of-thought | 段階的に考えさせる |
| ネガティブプロンプト | Negative prompt | 含めないものを伝える |
| プロンプトインジェクション | Prompt injection | 悪意のある指示で上書きする |
| ジェイルブレイク | Jailbreaking | 安全の仕組みをすり抜ける |
| ポイズニング | Poisoning | データに有害なものを混ぜる |
| 事前トレーニング | Pre-training | 最初の大規模な学習 |
| 継続的事前トレーニング | Continuous / continued pre-training | 専門分野の文章で学習を続ける |
| ファインチューニング | Fine-tuning | 特定の仕事に合わせて調整する |
| 指示チューニング | Instruction tuning | 指示に従えるように調整する |
| 転移学習 | Transfer learning | 学んだことを別の仕事に活かす |
| モデル蒸留 | Model distillation | 大きいモデルの力を小さいモデルに移す |
| 人間のフィードバックによる強化学習 | Reinforcement learning from human feedback (RLHF) | 人間の好みに合わせる |
| LLM による評価 | LLM-as-a-judge | 別の LLM が採点する |
| ベンチマークデータセット | Benchmark dataset | 比較のための共通問題 |
| インコンテキスト学習 | In-context learning | プロンプトの例から、その場で学ばせる |
| システムプロンプト | System prompt | 会話の前に決める役割とルール |
| 貪欲法 | Greedy decoding | いつも最も確率の高い言葉を選ぶ |
| 停止シーケンス | Stop sequence | 出たら生成を止める文字列 |
| ハイブリッド検索 | Hybrid search | 意味とキーワードの両方で探す |
| リランキング | Reranking | 検索結果を関連の高い順に並べ直す |
| ハイジャック | Hijacking | 悪意のある指示でモデルを乗っ取る |
| プロンプトリーキング | Prompt leaking | システムプロンプトなどを漏らす |
| ドメイン適応 | Domain adaptation | 特定の分野に合わせる |
| AI の評価による強化学習 | Reinforcement learning from AI feedback (RLAIF) | 人間の代わりに AI が評価する |
| 報酬モデル | Reward model | 回答の良さを点数で予測する |

## 責任ある AI とセキュリティ

| 日本語 | 英語 | ひとことで |
|---|---|---|
| 責任ある AI | Responsible AI | 公平・安全・説明できる AI |
| 公平性 | Fairness | 特定の集団を不利にしない |
| 包括性 | Inclusivity | 誰も取り残さない |
| 堅牢性 | Robustness | 予想外の入力でも正しく動く |
| 真実性 | Veracity | 内容が正しい |
| 透明性 | Transparency | 使用や限界をオープンにする |
| 説明可能性 | Explainability | 結果の理由を説明できる |
| 解釈可能性 | Interpretability | 内部の仕組みを理解できる |
| ガードレール | Guardrails | 安全のためのフィルター |
| 有害性 | Toxicity | 攻撃的、有害な内容 |
| グラウンディング | Grounding | 信頼できる情報に結び付ける |
| ヒューマンインザループ | Human-in-the-loop | 途中に人間の確認を入れる |
| サブグループ分析 | Subgroup analysis | 集団ごとに性能を比べる |
| 責任共有モデル | Shared responsibility model | AWS とお客様の分担 |
| 最小権限 | Least privilege | 必要な権限だけを与える |
| 保管時の暗号化 | Encryption at rest | 保存中のデータを守る |
| 転送時の暗号化 | Encryption in transit | 通信中のデータを守る |
| 個人を特定できる情報 | Personally identifiable information (PII) | 氏名、電話番号など |
| データリネージ | Data lineage | データがたどった経路 |
| データレジデンシー | Data residency | データを置く場所の決まり |
| 監査証跡 | Audit trail | 誰が何をしたかの記録 |
| 脆弱性 | Vulnerability | 攻撃に使われうる弱点 |
| 制御可能性 | Controllability | 人間が監視し、止められる |
| 電子透かし | Watermark | AI が作ったことを示す目印 |
| 知的財産 | Intellectual property (IP) | 著作権、特許など |
| プライバシー強化技術 | Privacy-enhancing technologies (PETs) | 匿名化や差分プライバシーなど |
| 差分プライバシー | Differential privacy | ノイズを加えて個人を守る |
| データの来歴 | Data provenance | データの出所 |
| 脅威の検出 | Threat detection | 攻撃や不審な動きを見つける |
| 多層防御 | Defense in depth | 何重にも守る |
| 事業提携契約 | Business Associate Addendum (BAA) | 米国の医療情報を扱うための AWS との契約 |
| 部門をまたいだ | Cross-functional | 法務や技術などが一緒に取り組む |

## よく出る問題文

| 英語 | 日本語 |
|---|---|
| with the LEAST operational overhead | 運用上のオーバーヘッドが最小になる方法で |
| MOST cost-effectively | 最もコスト効率よく |
| Which solution will meet these requirements? | この要件を満たすソリューションはどれですか。 |
| (Choose two.) | （2 つ選択してください。） |
| Which of the following is NOT ... ? | 次のうち、…ではないものはどれですか。（**否定に注意**） |
| with minimal development effort | 開発の手間が最小になる方法で |
| without retraining the model | モデルを再トレーニングせずに |
| without traversing the public internet | インターネットを通らずに |
