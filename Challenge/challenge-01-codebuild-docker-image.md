# CI/CD構築課題①
## CodeBuild で Docker イメージを自動ビルドする

GitHubにコードをpushすると、CodeBuildが自動でDockerイメージをビルドしてECRにプッシュする仕組みを構築します。
CI/CDパイプラインの「ビルド」工程の土台となる課題です。

---

## 設定要件

| 項目 | 内容 |
|---|---|
| リージョン | アジアパシフィック（東京）ap-northeast-1 |
| ソースリポジトリ | GitHub（CodeStar Connections 経由で接続） |
| ビルド環境 | CodeBuild マネージド環境（Amazon Linux 2、Dockerサポートを有効化） |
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
[CodeStar Connections]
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
- CodeStar Connectionsの接続状態のスクリーンショット（GitHubと連携済み）
- ビルド成功時のビルドログのスクリーンショット
- ECRリポジトリに2つのタグでイメージが届いていることが確認できるスクリーンショット

---

## ヒント・注意事項

**CodeBuildでDockerを使うための設定**
- CodeBuildのデフォルト環境ではDockerコマンドが使えない
- プロジェクト作成時に「特権付与（Privileged）」を有効にする必要がある
- これを忘れると `docker build` の実行時にエラーになる

**CodeStar Connections とは**
- GitHubとAWSサービスを安全に連携させるための仕組み
- 初回接続時にGitHub側で認可（OAuth）が必要
- 接続作成後はAWSコンソールの「Developer Tools → Settings → Connections」で状態を確認できる

**IAMロールに必要な最小権限**
- `ecr:GetAuthorizationToken`
- `ecr:BatchCheckLayerAvailability`
- `ecr:PutImage`
- `ecr:InitiateLayerUpload`
- `ecr:UploadLayerPart`
- `ecr:CompleteLayerUpload`
- ⚠️ `AmazonEC2ContainerRegistryFullAccess` のような広い権限ではなく、必要な操作だけを許可するポリシーを自分で作成してみること（実務でのIAM設計の練習）

**CODEBUILD_RESOLVED_SOURCE_VERSION とは**
- CodeBuildが自動で提供する環境変数で、ビルド対象のコミットハッシュ（フルサイズ）が入っている
- `cut -c 1-7` で先頭7文字を取り出すことで短縮ハッシュとして扱える

**ビルドのトリガー設定**
- CodeBuildプロジェクトの「トリガー」設定で「PUSH」イベントを選択する
- ブランチを指定しない場合は全ブランチへのpushでビルドが走るので、最初は `main` ブランチのみに絞ると管理しやすい

**ビルドキャッシュで高速化（発展）**
- 同じ依存関係を毎回ダウンロードしているとビルドが遅くなる
- CodeBuildの「キャッシュ」設定でS3キャッシュを有効にすると、Dockerレイヤーキャッシュを再利用できる場合がある
- 余裕があれば `cache: paths` の設定にも挑戦してみること

---

## 次の課題へ

課題②では、このCodeBuildの前後に「Source」「Deploy」のステージを追加してCodePipelineを構築します。
push一発でECSのタスクが新しいイメージに切り替わるところまで自動化します。
