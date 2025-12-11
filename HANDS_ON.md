# Agent Starter Pack ハンズオンガイド

このガイドは、Agent Starter Pack で提供される主要なエージェントテンプレートを、実際に手を動かして試すためのハンズオン資料です。
各ステップのコマンドをコピー＆ペーストして実行するだけで、様々なタイプのエージェント開発を体験できます。

---

## 事前準備

### 1. 必要なツールの確認
このハンズオンでは `uv` (高速な Python パッケージマネージャー) を使用します。まだインストールしていない場合は、以下のコマンドでインストールしてください。

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Google Cloud 認証
エージェントが Vertex AI (Gemini) を利用するために、Google Cloud への認証が必要です。
**注意**: 課金が有効な Google Cloud プロジェクトが必要です。

```bash
# アプリケーションのデフォルト認証情報を設定
gcloud auth application-default login
```

---

## ハンズオン 1: 基本的な会話エージェントを作る (`adk_base`)

まずは最も基本的な、「ReAct (推論+行動)」パターンで動作するエージェントを作成し、ローカル環境で動かしてみましょう。

### Step 1: プロジェクト作成
`uvx` コマンドを使って、ツールをインストールせずに直接実行します。

```bash
# プロジェクト作成
uvx agent-starter-pack create my-first-agent --agent adk_base --auto-approve
```

### Step 2: プレイグラウンドの起動
作成されたディレクトリに移動し、開発用の UI (Playground) を起動します。

```bash
cd my-first-agent

# 依存関係のインストールと Playground の起動
make install
make playground
```
→ ブラウザで UI が立ち上がります。「サンフランシスコの天気は？」などと聞いてみましょう。エージェントがツールを使って天気を調べて答えてくれます。

### Step 3: 確認が終わったら
ターミナルで `Ctrl+C` を押して停止し、親ディレクトリに戻っておきます。
```bash
cd ..
```

---

## ハンズオン 2: リアルタイム・マルチモーダルエージェント (`adk_live`)

次は、音声と映像でリアルタイムに対話できるエージェントです。Gemini Multimodal Live API を使用します。

### Step 1: プロジェクト作成

```bash
# Cloud Run 用の設定で作成
uvx agent-starter-pack create my-live-agent --agent adk_live --deployment-target cloud_run --session-type in_memory --auto-approve
```

### Step 2: バックエンド (Python) の起動
新しいターミナルを開き、以下のコマンドを実行します。

```bash
cd my-live-agent
make install
make playground
```
→ バックエンドサーバーが `http://localhost:8000` で起動します。

### Step 3: フロントエンド (React) の起動
**別のターミナル**を開き、フロントエンドを起動します。

```bash
cd my-live-agent/frontend
npm install
npm start
```
→ ブラウザで `http://localhost:3000` が開きます。マイクとカメラを許可し、▶ ボタンを押して話しかけてみましょう。

### Step 4: 確認が終わったら
両方のターミナルで `Ctrl+C` を押して停止し、親ディレクトリに戻っておきます。


---

## ハンズオン 3: RAG エージェントの構成確認 (`agentic_rag`)

社内ドキュメント検索などに使われる RAG エージェントを作成します。このテンプレートは Terraform によるインフラ構築がメインとなるため、ここではプロジェクト構成を確認します。

### Step 1: プロジェクト作成

```bash
uvx agent-starter-pack create my-rag-agent --agent agentic_rag --include-data-ingestion --datastore vertex_ai_search --auto-approve
```

### Step 2: 構成の確認
作成されたディレクトリを見てみましょう。RAG 特有のフォルダ構造が確認できます。

```bash
cd my-rag-agent
ls -F
```
*   `data_ingestion/`: ドキュメントを Vertex AI に取り込むためのパイプライン定義があります。
*   `deployment/terraform/`: Vertex AI Search やパイプラインのインフラ定義が含まれています。

RAG エージェントを本格的に動かすには、Terraform でクラウド環境を構築する必要があります（今回は作成のみ）。

```bash
cd ..
```

---

## ハンズオン 4: 高度なエージェント連携 (`langgraph_base`, `adk_a2a_base`)

複雑なフロー制御や、エージェント同士の連携 (Agent2Agent) を試すためのテンプレートです。

### LangGraph エージェント
LangChain の LangGraph を使ったエージェントを作成します。

```bash
uvx agent-starter-pack create my-graph-agent --agent langgraph_base --auto-approve
```

### ADK with A2A エージェント
ADK で Agent2Agent プロトコルに対応したエージェントを作成します。

```bash
uvx agent-starter-pack create my-a2a-agent --agent adk_a2a_base --auto-approve
```

これらのエージェントには `make inspector` コマンドが用意されており、A2A プロトコルが正しく実装されているかを検証ツールで確認できます。

---

## ハンズオン 5: CI/CD のセットアップ体験 (Dry Run)

最後に、作成したエージェントを本番運用に乗せるための CI/CD セットアップコマンドを体験します。
（実際には実行せず、ヘルプでオプションを確認します）

```bash
cd my-first-agent
uvx agent-starter-pack setup-cicd --help
```

実際にセットアップする場合は、以下のコマンド一つで GitHub リポジトリの作成から Google Cloud Build の設定までが完了します。

```bash
# (参考コマンド) 実行には Google Cloud プロジェクトの権限が必要です
# uvx agent-starter-pack setup-cicd --staging-project <STAGING_ID> --prod-project <PROD_ID>
```

---

## お掃除 (Cleanup)

ハンズオンで作成したディレクトリを削除します。

```bash
cd .. # 作業ディレクトリのルートに戻る
rm -rf my-first-agent my-live-agent my-rag-agent my-graph-agent my-a2a-agent
```

お疲れ様でした！これで Agent Starter Pack の主要な機能を一通り体験できました。
次は、気に入ったテンプレートを使って、オリジナルのエージェント開発に挑戦してみてください。
