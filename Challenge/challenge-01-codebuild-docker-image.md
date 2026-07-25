# CI/CD構築課題①
## CodeBuild で Docker イメージを自動ビルドする

GitHubにコードをpushすると、CodeBuildが自動でDockerイメージをビルドしてECRにプッシュする仕組みを構築します。
CI/CDパイプラインの「ビルド」工程の土台となる課題です。

---

## 設定要件

| 項目 | 内容 |
|---|---|
| リージョン | アジアパシフィック（東京）ap-northeast-1 |
| ソースリポジトリ | GitHub（AWS CodeConnections 経由で接続） |
| ビルド環境 | CodeBuild マネージド環境（Amazon Linux 2023、Dockerサポートを有効化） |
| コンテンツ | Nginxベースのシンプルな `Dockerfile` をリポジトリに含める |
| buildspec.yml | リポジトリのルートに配置する |
| ECRリポジトリ | 新規作成する |
| イメージタグ | `latest` と「コミットハッシュ（先頭7文字）」の2つを付与する |
| IAMロール | CodeBuild用のサービスロールを作成し、ECRへのプッシュに必要な権限のみを付与する |
| トリガー | GitHubへの `push` でCodeBuildが自動起動するよう設定する |

---

## AWS構成図

```
[GitHub リポジトリ]
        │
        │ git push
        ▼
[AWS CodeConnections]
   （GitHubとAWSの認証連携）
        │
        ▼
┌─────────────────────────────────┐
│           CodeBuild            │
│                                 │
│  buildspec.yml の実行：          │
│  ① ECRにログイン                │
│  ② docker build                │
│  ③ タグ付け（latest / コミット） │
│  ④ docker push                 │
└────────────┬────────────────────┘
             │
             ▼
        [ECR リポジトリ]
   イメージ：latest, abc1234
```

---

## buildspec.yml の要件

以下の内容を満たす `buildspec.yml` を作成すること：

```yaml
version: 0.2

phases:
  pre_build:
    commands:
      - echo ECRにログインします
      - aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin $ECR_REPO_URI
      - IMAGE_TAG=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
  build:
    commands:
      - echo Dockerイメージをビルドします
      - docker build -t $ECR_REPO_URI:latest -t $ECR_REPO_URI:$IMAGE_TAG .
  post_build:
    commands:
      - echo ECRにプッシュします
      - docker push $ECR_REPO_URI:latest
      - docker push $ECR_REPO_URI:$IMAGE_TAG
      - echo ビルド完了 イメージタグ $IMAGE_TAG
```

> `$ECR_REPO_URI` はCodeBuildの環境変数として設定すること（プロジェクト設定の「環境変数」から追加）。

---

## ゴール要件

- GitHubにpushすると自動でCodeBuildのビルドが開始されること
- ビルドが成功し、ECRに `latest` とコミットハッシュの2つのタグでイメージが届くこと
- CodeBuildのビルドログで `docker build` → `docker push` の各ステップが確認できること

---

## 提出物

- CodeBuildプロジェクトの「環境」設定画面のスクリーンショット（Dockerサポートが有効な状態）
- CodeConnectionsの接続状態のスクリーンショット（GitHubと連携済み・ステータスがAvailable）
- ビルド成功時のビルドログのスクリーンショット
- ECRリポジトリに2つのタグでイメージが届いていることが確認できるスクリーンショット

---

## ヒント・注意事項

**CodeBuildでDockerを使うための設定**
- CodeBuildのデフォルト環境ではDockerコマンドが使えない
- プロジェクト作成時に「特権付与（Privileged）」を有効にする必要がある
- これを忘れると `docker build` の実行時に `Cannot connect to the Docker daemon` エラーになる
- ⚠️ **実務での注意点**：特権モードはコンテナの隔離を緩める設定のため、AWS Security Hubの統制
  **CodeBuild.5「CodeBuildプロジェクト環境では特権モードを有効にすべきでない」** で検出対象になる。
  Dockerビルドが必要な場合は例外として許容しつつ、IAM権限の最小化・ビルド環境の固定といった
  周辺の締め付けとセットで運用するのが基本

**AWS CodeConnections とは**
- GitHubとAWSサービスを安全に連携させるための仕組み
- 初回接続時にGitHub側で認可（OAuth）が必要
- 接続作成後はAWSコンソールの「CodeBuild → 設定 → 接続」で状態を確認できる
  （CodePipelineなど他のDeveloper Toolsサービスの左メニューからも同じ画面に到達できる）
- 📌 **名称変更に注意**：2024年3月29日に「AWS CodeStar Connections」から
  「**AWS CodeConnections**」に改称された。古い記事・チュートリアルでは旧名で説明されていることが多い。
  IAMのサービスプレフィックスも `codestar-connections` から `codeconnections` に変わったが、
  **旧プレフィックスも引き続き有効**（後方互換のため両方が動く）

**IAMロールに必要な最小権限**
- `ecr:GetAuthorizationToken`（リソースは `*` にする必要がある。トークン取得はリポジトリ単位ではないため）
- `ecr:BatchCheckLayerAvailability`
- `ecr:InitiateLayerUpload`
- `ecr:UploadLayerPart`
- `ecr:CompleteLayerUpload`
- `ecr:PutImage`
- `ecr:BatchGetImage`（既存レイヤーの再利用時に必要。AWS公式の推奨最小セットに含まれる）
- ⚠️ `AmazonEC2ContainerRegistryFullAccess` のような広い権限ではなく、必要な操作だけを許可するポリシーを自分で作成してみること（実務でのIAM設計の練習）
- 💡 `docker push` が「レイヤー確認 → アップロード開始 → 分割送信 → 完了通知 → マニフェスト登録」という
  複数のAPI呼び出しに分解されているため、権限もAPI単位で必要になる

**CODEBUILD_RESOLVED_SOURCE_VERSION とは**
- CodeBuildが自動で提供する環境変数で、ビルド対象のコミットハッシュ（フルサイズ）が入っている
- `cut -c 1-7` で先頭7文字を取り出すことで短縮ハッシュとして扱える

**ビルドのトリガー設定**
- CodeBuildプロジェクトの「トリガー」設定で「PUSH」イベントを選択する
- ブランチを指定しない場合は全ブランチへのpushでビルドが走るので、最初は `main` ブランチのみに絞ると管理しやすい

**ビルドキャッシュで高速化（発展）**
- 同じ依存関係を毎回ダウンロードしているとビルドが遅くなる
- CodeBuildのキャッシュには**2種類**あり、用途が異なる点に注意：

| キャッシュ種別 | 設定値 | 用途 |
|---|---|---|
| ローカルキャッシュ | `LOCAL_DOCKER_LAYER_CACHE` | **Dockerレイヤーキャッシュ専用**。特権モード有効なLinuxビルドでのみ利用可 |
| ローカルキャッシュ | `LOCAL_SOURCE_CACHE` | Gitのソース・メタデータをキャッシュ |
| ローカルキャッシュ | `LOCAL_CUSTOM_CACHE` | buildspecの `cache: paths` で指定した任意ディレクトリ |
| S3キャッシュ | `S3` | `cache: paths` で指定したディレクトリをS3に保存。ビルド環境をまたいで共有できる |

- ⚠️ **Dockerレイヤーキャッシュは S3キャッシュでは効かない**。`LOCAL_DOCKER_LAYER_CACHE` を使うこと
- ローカルキャッシュは同じビルドホストが再利用された場合のみヒットするため、必ず効くとは限らない
- 余裕があれば両方を試し、ビルド時間の差を計測してみること

---

## 次の課題へ

課題②では、このCodeBuildの前後に「Source」「Deploy」のステージを追加してCodePipelineを構築します。
push一発でECSのタスクが新しいイメージに切り替わるところまで自動化します。
