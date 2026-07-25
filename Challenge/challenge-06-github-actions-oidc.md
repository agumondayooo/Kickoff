# CI/CD構築課題⑥
## GitHub Actions から OIDC で AWS に安全に接続する

ここからはAWSネイティブのCodePipelineを離れ、GitHub Actionsへ移行します。
最初のステップとして、AWSの長期アクセスキーを一切使わずに、OIDC（OpenID Connect）でAWSの一時認証情報を取得する仕組みを構築します。

---

## 設定要件

| 項目 | 内容 |
|---|---|
| IAM OIDC プロバイダー | GitHub Actions用のOIDCプロバイダーをAWSに登録する |
| IAMロール | GitHub Actionsから引き受けられる専用ロールを作成する |
| 信頼関係（Trust Policy） | 特定のGitHubリポジトリ・ブランチからのみ引き受け可能に制限する |
| IAM権限 | ECRへのプッシュ権限のみを付与する（最小権限） |
| GitHub Actions ワークフロー | `.github/workflows/build.yml` を作成する |
| 動作確認 | アクセスキーを一切保存せずに、GitHub ActionsからECRへイメージをプッシュできることを確認する |

---

## AWS構成図

```
[GitHub リポジトリ]
        │ push
        ▼
┌─────────────────────────────────────┐
│         GitHub Actions               │
│                                       │
│  ① OIDCトークンをGitHubが発行          │
│     （このワークフロー実行に対する証明書） │
│            │                          │
│            ▼                          │
│  ② AWS STS に AssumeRoleWithWebIdentity│
│     リクエストを送信                    │
└────────────┬──────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│   IAM OIDC プロバイダー                │
│   token.actions.githubusercontent.com │
│            │                          │
│            ▼                          │
│   信頼関係チェック：                    │
│   ・リポジトリ名が一致するか             │
│   ・ブランチが一致するか                │
└────────────┬──────────────────────────┘
             │ 条件を満たせば
             ▼
      [IAMロール（一時的な認証情報）]
             │
             ▼
        [ECR にプッシュ]

❌ アクセスキー・シークレットキーは一切登場しない
```

---

## IAM OIDC プロバイダーの設定要件

| 設定項目 | 値 |
|---|---|
| プロバイダーURL | `https://token.actions.githubusercontent.com` |
| 対象者（Audience） | `sts.amazonaws.com` |

---

## IAMロールの信頼関係（Trust Policy）の要件

以下の条件を満たす信頼関係を作成すること：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::【アカウントID】:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:【GitHubユーザー名】/【リポジトリ名】:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

> `sub` の条件で「特定のリポジトリ・特定のブランチ」からのみ引き受け可能に制限している点が重要。
> ここを `repo:【GitHubユーザー名】/【リポジトリ名】:*` のように緩めると、同じリポジトリの別ブランチ（PRなど）からも引き受けられてしまう。

---

## GitHub Actions ワークフローの要件

`.github/workflows/build.yml` を作成し、以下の内容を満たすこと：

```yaml
name: Build and Push to ECR

on:
  push:
    branches: [main]

permissions:
  id-token: write   # OIDCトークンを発行するために必須
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - name: Configure AWS credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::【アカウントID】:role/【ロール名】
          aws-region: ap-northeast-1

      - name: Login to ECR
        id: ecr-login
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push image
        env:
          ECR_REPO_URI: ${{ steps.ecr-login.outputs.registry }}/【リポジトリ名】
        run: |
          IMAGE_TAG=${GITHUB_SHA::7}
          docker build -t $ECR_REPO_URI:latest -t $ECR_REPO_URI:$IMAGE_TAG .
          docker push $ECR_REPO_URI:latest
          docker push $ECR_REPO_URI:$IMAGE_TAG
```

---

## ゴール要件

- GitHubのSecretsに**AWSアクセスキーを一切登録せず**にワークフローが成功すること
- GitHub Actionsの実行ログで `Configure AWS credentials via OIDC` のステップが成功していること
- ECRに新しいイメージがプッシュされること
- 信頼関係の条件を試しに崩してみて（例：別ブランチからの実行）、意図通り拒否されることを確認する

---

## 提出物

- IAM OIDCプロバイダーの設定画面のスクリーンショット
- IAMロールの「信頼関係」タブのスクリーンショット
- GitHub Actionsのワークフロー実行ログのスクリーンショット（OIDC認証のステップが成功している状態）
- ECRに新しいイメージが届いていることが確認できるスクリーンショット
- GitHubリポジトリの Settings → Secrets を確認し、AWSの認証情報が登録されていない（空である）ことのスクリーンショット

---

## ヒント・注意事項

**なぜOIDCがアクセスキーより安全なのか**

| 方式 | リスク |
|---|---|
| アクセスキーをGitHub Secretsに保存 | キーが漏洩すると長期間悪用される可能性がある。ローテーションが必要 |
| OIDC（一時認証情報） | リクエストごとに短時間だけ有効な認証情報が発行される。漏洩しても影響が限定的 |

実務では「長期的な認証情報をどこにも置かない」という設計が強く推奨されています。

**Actionのバージョン指定について**
- 本課題では執筆時点の最新メジャーバージョンを指定している：

| Action | 指定バージョン |
|---|---|
| `actions/checkout` | `@v7` |
| `aws-actions/configure-aws-credentials` | `@v6` |
| `aws-actions/amazon-ecr-login` | `@v2` |

- ⚠️ Actionのバージョンは更新が早い。古い記事では `@v3` `@v4` などで書かれていることが多いため、
  **実装前に各リポジトリのReleasesページで最新メジャーを確認する習慣**をつけること
- メジャーバージョンが上がると入力パラメータが変わることがあるため、
  アップグレード時はリリースノートの破壊的変更に目を通すこと
- 💡 **実務でのセキュリティ強化**：`@v6` のようなタグ指定は「タグが差し替えられると別のコードが動く」
  リスクがある。厳格な環境ではコミットSHAで固定する
  （例：`uses: actions/checkout@8f4b7f8...  # v7.0.1`）。Dependabotと組み合わせると更新も自動化できる

**permissions の `id-token: write` を忘れるとどうなるか**
- このパーミッションがないと、GitHub ActionsはOIDCトークンを発行できない
- `configure-aws-credentials` のステップで認証エラーになる

**信頼関係の `sub` 条件のパターン**

| パターン | 意味 |
|---|---|
| `repo:org/repo:ref:refs/heads/main` | mainブランチからのみ |
| `repo:org/repo:pull_request` | プルリクエスト実行時のみ |
| `repo:org/repo:environment:production` | 特定のGitHub Environment使用時のみ |
| `repo:org/repo:*` | リポジトリ内のすべてのイベント（緩すぎるので非推奨） |

**最小権限の確認方法**
- 今回付与するIAM権限は「ECRへのプッシュ」のみに絞る
- もし誤って `AdministratorAccess` のような広い権限を付けてしまうと、
  ワークフローファイルが改ざんされた場合に被害が拡大するリスクがある
- IAMロールのポリシーを確認し、本当に必要な権限だけになっているか見直すこと

**信頼関係を試しに崩す確認方法（推奨）**
- ブランチを切って（例：`feature/test`）pushしてみる
- 信頼関係が `ref:refs/heads/main` に限定されていれば、
  そのブランチからのワークフローは `AssumeRoleWithWebIdentity` の時点で拒否される
- エラーメッセージ（`Not authorized to perform sts:AssumeRoleWithWebIdentity`）を確認することで、
  信頼関係が正しく機能していることを実感できる

---

## 次の課題へ

課題⑦では、このGitHub Actionsワークフローを拡張し、
`develop` ブランチはstaging環境へ自動デプロイ、`main` ブランチはprod環境へ手動承認後にデプロイする
多環境パイプラインを構築します。
