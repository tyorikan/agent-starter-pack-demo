# Agent Starter Pack へようこそ！

**Production-Ready Agents on Google Cloud, faster.**

Agent Starter Pack は、Google Cloud 上で本番環境に対応した高品質な AI エージェントを迅速に開発・デプロイするために設計された、統合開発キットです。

アイデアのプロトタイピングから、堅牢な CI/CD パイプラインを通じた本番デプロイ、そして運用後のモニタリングまで、エージェント開発のライフサイクル全体を加速させるためのベストプラクティスが詰まっています。

![Agent Starter Pack Architecture](https://github.com/GoogleCloudPlatform/agent-starter-pack/raw/main/docs/images/ags_high_level_architecture.png)

## 🎯 開発者にとってのメリットとユーザージャーニー

あなたはアプリケーション開発者として、以下のような体験を通じて、アイデアを迅速に形にすることができます。

1.  **エージェントの選択**: まず、作りたいエージェントの種類に応じて、最適なテンプレートを選びます。（例: `adk_base` で基本的な会話エージェント、 `agentic_rag` で社内ドキュメント検索ボット）
2.  **プロジェクトの生成**: `agent-starter-pack create` コマンド一つで、エージェントのコード、テスト、デプロイ用のインフラ定義 (Terraform) まで含んだプロジェクトが自動生成されます。
3.  **ロジックの実装**: あなたは生成された `app/` ディレクトリ内のコードを修正し、エージェントの具体的な振る舞いやビジネスロジックの実装に集中します。
4.  **ローカルでのテスト**: `make playground` を実行するだけで、ローカル環境でチャット UI が立ち上がり、すぐにエージェントの動作を試せます。
5.  **クラウドへのデプロイ**: `agent-starter-pack setup-cicd` で CI/CD パイプラインをセットアップし、`git push` するだけで、ステージング環境、そして本番環境へと自動的にデプロイが進行します。
6.  **運用の監視**: デプロイ後は、Cloud Trace や BigQuery を通じて、エージェントのパフォーマンスや利用状況を詳細に監視・分析できます。

このスターターパックを使えば、面倒なインフラ設定やパイプライン構築に時間を費やすことなく、**エージェント自身の価値を高めること**に専念できます。

---

## 📚 ガイドとドキュメント

このプロジェクトを最大限に活用するための主要なドキュメントです。

| ドキュメント | 概要 |
| :--- | :--- |
| **[HANDS_ON.md](./HANDS_ON.md)** | **（まずはここから！）** 主要なエージェントテンプレートを、コマンドをコピー＆ペーストするだけで実際に体験できるハンズオンガイドです。 |
| **[AGENTS_AND_GUIDES.md](./AGENTS_AND_GUIDES.md)** | 各エージェントテンプレート（`adk_base`, `agentic_rag` など）の詳細な解説と、開発から運用までのライフサイクル全体を網羅した開発ガイドです。 |
| **[CLI_GUIDE.md](./CLI_GUIDE.md)** | `agent-starter-pack` コマンドラインツールの使い方をステップバイステップで解説する完全ガイドです。 |

---
## クイックスタート

いますぐ基本的な会話エージェントを試すには、以下のコマンドを実行してください。

**事前準備:**
- `uv` (Python パッケージマネージャー)
- `gcloud` CLI (認証済み)

```bash
# 1. プロジェクトの作成
uvx agent-starter-pack create my-first-agent --agent adk_base --auto-approve

# 2. 開発環境の起動
cd my-first-agent
make install
make playground
```

ブラウザで `http://localhost:8501` が開きます。エージェントとの対話をお楽しみください！
