# Agent Starter Pack CLI 完全ガイド

Agent Starter Pack を使用して、Google Cloud 上で動作する AI エージェントを構築・デプロイするための完全なステップバイステップガイドです。このドキュメントでは、ツールのインストールからプロジェクトの作成、カスタマイズ、そして CI/CD パイプラインのセットアップまでを網羅しています。

## 目次

1. [はじめに](#1-はじめに)
2. [Step 1: ツールのインストール](#step-1-ツールのインストール)
3. [Step 2: プロジェクトの作成 (`create`)](#step-2-プロジェクトの作成-create)
4. [Step 3: 既存プロジェクトの機能拡張 (`enhance`)](#step-3-既存プロジェクトの機能拡張-enhance)
5. [Step 4: CI/CD パイプラインのセットアップ (`setup-cicd`)](#step-4-cicd-パイプラインのセットアップ-setup-cicd)
6. [Step 5: その他の便利機能](#step-5-その他の便利機能)

---

## 1. はじめに

**Agent Starter Pack CLI** は、AI エージェントの開発を加速するためのコマンドラインツールです。Google Cloud のベストプラクティスに基づいた構成（インフラ、テスト、CI/CD）を自動的にセットアップできるため、開発者は「エージェントのロジック」に集中できます。

---

## Step 1: ツールのインストール

Agent Starter Pack は Python 製のツールです。高速な Python パッケージマネージャーである `uv` を使用するのが推奨されますが、`pip` でも利用可能です。

### 推奨: `uv` を使用する場合 (インストール不要)

`uv` をインストール済みであれば、ツールをインストールせずに `uvx` コマンドで直接実行できます。

```bash
uvx agent-starter-pack --version
```

### `pip` を使用する場合 (標準的なインストール)

```bash
pip install agent-starter-pack
agent-starter-pack --version
```

---

## Step 2: プロジェクトの作成 (`create`)

新しいエージェントプロジェクトを作成するには `create` コマンドを使用します。対話形式で進めることも、フラグですべて指定することも可能です。

### 基本的な使い方

```bash
uvx agent-starter-pack create my-agent
```

実行すると、以下の設定を対話形式で選択します：
*   **Agent Template**: どのタイプのエージェントを作るか（例: `adk_base`）
*   **Deployment Target**: デプロイ先（例: `cloud_run` や `agent_engine`）
*   **CI/CD Runner**: 自動デプロイ環境（例: `google_cloud_build`）

### よく使うコマンド例

**1. すべてデフォルトで高速に作成 (Quick Start)**
```bash
uvx agent-starter-pack create -y
```

**2. プロトタイプ作成 (CI/CD や Terraform なし)**
とりあえずコードを試したい場合に最適です。
```bash
uvx agent-starter-pack create my-prototype -p
```

**3. 特定のテンプレートとデプロイ先を指定**
```bash
uvx agent-starter-pack create my-chat-bot \
  --agent adk_base \
  --deployment-target cloud_run
```

**4. 外部の Git リポジトリをテンプレートとして使用**
```bash
uvx agent-starter-pack create my-custom-agent \
  --agent https://github.com/user/my-template
```

### 主なオプション

| オプション | 短縮 | 説明 |
|---|---|---|
| `--agent` | `-a` | 使用するテンプレート（`adk_base`, `adk_live` など、または Git URL） |
| `--deployment-target` | `-d` | デプロイ先 (`cloud_run` または `agent_engine`) |
| `--prototype` | `-p` | CI/CD や Terraform を含めない最小構成で作成 |
| `--auto-approve` | `-y` | 確認プロンプトをスキップしてデフォルト値を使用 |

---

## Step 3: 既存プロジェクトの機能拡張 (`enhance`)

すでにコードがあるフォルダや、プロトタイプとして作成したプロジェクトに、後から機能を「追加」したい場合は `enhance` コマンドを使います。

### ユースケース

*   `-p` (プロトタイプ) で作ったプロジェクトに、後から CI/CD を追加したい
*   既存の Python プロジェクトを Agent Starter Pack 対応にしたい

### 使い方

プロジェクトのルートディレクトリで以下を実行します：

```bash
# CI/CD (Google Cloud Build) を追加
uvx agent-starter-pack enhance --cicd-runner google_cloud_build

# インフラ設定 (Terraform) を追加
uvx agent-starter-pack enhance --deployment-target cloud_run
```

デフォルトでは現在のディレクトリ (`.`) が対象になります。変更を加える前に、自動的に `.backup_xxx` という名前でバックアップが作成されるので安心です。

---

## Step 4: CI/CD パイプラインのセットアップ (`setup-cicd`)

プジェクト作成時に CI/CD を選択しただけでは、クラウド側の設定は完了していません。`setup-cicd` コマンドを使うと、Google Cloud プロジェクトと GitHub リポジトリの連携を **コマンド一発で** 完了できます。

> **注意**: このコマンドを実行するには、Google Cloud プロジェクトの作成権限が必要です。

### 実行方法

プロジェクトのルートディレクトリで実行します：

```bash
uvx agent-starter-pack setup-cicd
```

実行すると、対話形式で以下の情報を入力します：
1.  **Staging Project ID**: 検証環境用 Google Cloud プロジェクトID
2.  **Production Project ID**: 本番環境用 Google Cloud プロジェクトID

### 何が自動で行われるの？
*   Google Cloud Build (または GitHub Actions) の設定
*   必要な API の有効化
*   サービスアカウントと IAM 権限の設定
*   Terraform 用の GCS バケット作成

設定が完了したら、コードを Git にプッシュするだけでデプロイが始まります。

```bash
git add .
git commit -m "Initial commit"
git push origin main
```

---

## Step 5: その他の便利機能

### 利用可能なテンプレートの一覧表示 (`list`)

どんなエージェントテンプレートが使えるか確認したい場合に便利です。

```bash
uvx agent-starter-pack list
```

### Gemini Enterprise への登録 (`register-gemini-enterprise`)

デプロイしたエージェントを、Gemini アプリの「ツール」として登録し、チャットから呼び出せるようにします。

```bash
# 対話形式で登録
make register-gemini-enterprise
```

---

## まとめ: 典型的な開発フロー

1.  **作成**: `uvx agent-starter-pack create my-agent` でプロジェクト作成。
2.  **開発**: `cd my-agent` してローカルでエージェントのロジックを実装。
3.  **CI/CD設定**: `uvx agent-starter-pack setup-cicd` でクラウド環境を準備。
4.  **デプロイ**: `git push origin main` でクラウドへデプロイ。

これで、あなた専用の AI エージェント開発基盤が整いました！
