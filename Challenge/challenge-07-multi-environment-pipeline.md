# CI/CD構築課題⑦
## staging / prod の多環境パイプライン

シリーズ最終課題です。課題⑥のGitHub Actionsワークフローを拡張し、
ブランチ戦略に応じて環境を自動的に切り分け、本番環境へのデプロイには手動承認を必須とする構成を構築します。

---

## 設定要件

| 項目 | 内容 |
|---|---|
| 前提 | 課題⑥のOIDC認証が構築済みであること |
| 環境 | staging用・prod用に、ECSクラスター・サービスをそれぞれ用意する（同一構成を2セット） |
| IAMロール | staging用・prod用に別々のIAMロールを作成する（権限を分離する） |
| ブランチ戦略 | `develop` ブランチへのpush → staging環境へ自動デプロイ |
| ブランチ戦略 | `main` ブランチへのpush → 手動承認後にprod環境へデプロイ |
| GitHub Environments | `staging` と `production` の2つのEnvironmentを作成する |
| 手動承認 | `production` Environmentに「Required reviewers」を設定する |
| ワークフロー | 1つのワークフローファイルでstaging/prodの両方を扱う構成にする |

---

## AWS構成図

```
                  [GitHub リポジトリ]
                          │
            ┌─────────────┴─────────────┐
            │                           │
      develop ブランチ              main ブランチ
       への push                    への push
            │                           │
            ▼                           ▼
  ┌──────────────────┐      ┌──────────────────────┐
  │  GitHub Actions   │      │   GitHub Actions      │
  │  staging環境用      │      │   production環境用     │
  │  自動実行           │      │                       │
  │                    │      │   ⏸ 手動承認待ち       │
  │                    │      │   （Required reviewer）│
  │                    │      │        │              │
  │                    │      │   承認後に実行          │
  └─────────┬──────────┘      └──────────┬────────────┘
            │                            │
       OIDCでstaging用              OIDCでprod用
       IAMロールを引受               IAMロールを引受
            │                            │
            ▼                            ▼
  ┌──────────────────┐      ┌──────────────────────┐
  │  ECS: staging     │      │  ECS: production       │
  │  クラスター         │      │  クラスター             │
  └──────────────────┘      └──────────────────────┘
```

---

## GitHub Environments の設定要件

### staging Environment
- Required reviewers：なし（自動デプロイ）
- Environment secrets：`STAGING_ROLE_ARN`

### production Environment
- Required reviewers：自分（または任意のレビュアー）を指定
- Environment secrets：`PRODUCTION_ROLE_ARN`
- Wait timer（任意）：承認後さらに数分待つオプションも試してみてもよい

---

## ワークフローファイルの要件

`.github/workflows/deploy.yml` を作成し、ブランチに応じて環境を出し分けること：

```yaml
name: Multi-Environment Deploy

on:
  push:
    branches: [develop, main]

permissions:
  id-token: write
  contents: read

jobs:
  determine-environment:
    runs-on: ubuntu-latest
    outputs:
      environment: ${{ steps.set-env.outputs.environment }}
      cluster: ${{ steps.set-env.outputs.cluster }}
    steps:
      - id: set-env
        run: |
          if [ "${{ github.ref }}" == "refs/heads/main" ]; then
            echo "environment=production" >> $GITHUB_OUTPUT
            echo "cluster=prod-cluster" >> $GITHUB_OUTPUT
          else
            echo "environment=staging" >> $GITHUB_OUTPUT
            echo "cluster=staging-cluster" >> $GITHUB_OUTPUT
          fi

  deploy:
    needs: determine-environment
    runs-on: ubuntu-latest
    environment: ${{ needs.determine-environment.outputs.environment }}
    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - name: Configure AWS credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ needs.determine-environment.outputs.environment == 'production' && secrets.PRODUCTION_ROLE_ARN || secrets.STAGING_ROLE_ARN }}
          aws-region: ap-northeast-1

      - name: Login to ECR
        id: ecr-login
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push image
        env:
          ECR_REPO_URI: ${{ steps.ecr-login.outputs.registry }}/app
        run: |
          IMAGE_TAG=${GITHUB_SHA::7}
          docker build -t $ECR_REPO_URI:$IMAGE_TAG .
          docker push $ECR_REPO_URI:$IMAGE_TAG

      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster ${{ needs.determine-environment.outputs.cluster }} \
            --service app-service \
            --force-new-deployment
```

> `environment:` キーをジョブに指定すると、GitHubがそのEnvironmentに設定された承認フローを自動的に適用する。

---

## ゴール要件

- `develop` ブランチにpushすると、承認なしでstaging環境へ自動デプロイされること
- `main` ブランチにpushすると、ワークフローが「承認待ち」状態で一時停止すること
- 指定したレビュアーが承認すると、production環境へのデプロイが開始されること
- staging用とprod用で、それぞれ異なるIAMロール（異なる権限スコープ）が使われていることをログで確認できること

---

## 提出物

- GitHub Environmentsの設定画面のスクリーンショット（`staging` と `production` の2つ、Required reviewersの設定が見える状態）
- `develop` ブランチへのpushでstagingに自動デプロイされたワークフロー実行ログのスクリーンショット
- `main` ブランチへのpushで「承認待ち」状態になっているワークフロー画面のスクリーンショット
- 承認操作を行った画面のスクリーンショット
- 承認後にproductionへのデプロイが完了したログのスクリーンショット
- staging用・production用それぞれのIAMロールのスクリーンショット（権限が分離されていることがわかる状態）

---

## ヒント・注意事項

**なぜ環境ごとにIAMロールを分けるのか**
- staging用の認証情報が漏洩しても、production環境には影響が及ばない
- 「最小権限の原則」を環境単位でも適用する考え方
- 実務では「staging用の権限でprodを誤って触ってしまう事故」を防ぐ意味でも重要

**GitHub Environmentsの承認フロー**
- `environment:` を指定したジョブは、そのEnvironmentにRequired reviewersが設定されていると
  実行前に「Review pending」状態で停止する
- 指定されたレビュアーがGitHub上の「Review deployments」ボタンから承認・却下を行える
- 却下するとワークフローはそこで終了し、デプロイは実行されない

**ブランチ戦略の考え方（Git Flow の簡易版）**

```
feature/xxx ブランチ → develop へマージ → staging環境で動作確認
                              │
                         問題なければ
                              ▼
                       main へマージ → 承認 → production環境へ
```

実務では他にも「Trunk Based Development」など様々なブランチ戦略があるが、
今回は最もシンプルな「develop/main の2ブランチ運用」で体験する。

**Environment Secretsとリポジトリ Secretsの違い**
- リポジトリ Secrets：すべてのワークフローからアクセス可能
- Environment Secrets：そのEnvironmentを指定したジョブからのみアクセス可能
- production用のロールARNは、必ずEnvironment Secretsとして登録し、
  stagingのジョブから誤って参照されないようにする

**Wait Timer の活用（発展）**
- production Environmentに「Wait timer」を設定すると、
  承認後さらに指定時間待ってからデプロイを開始できる
- 「承認したけど、やっぱり少し待ちたい」という実務のシナリオに対応できる

**force-new-deployment の挙動**
- `aws ecs update-service --force-new-deployment` は、
  タスク定義に変更がなくても強制的に新しいタスクを起動させるオプション
- 実務では「イメージタグは `latest` のまま中身だけ更新した」ケースなどで使われる
- 今回のように厳密にタグを指定してデプロイする場合は、
  タスク定義自体を新しいイメージタグで更新してから `update-service` する方法も学んでおくとよい（発展）
- 📌 課題④でECSサービスのデプロイ戦略を `BLUE_GREEN` にしている場合、
  この `update-service` がそのままBlue/Greenデプロイのトリガーになる。
  prod環境だけ `BLUE_GREEN`、staging環境は `ROLLING`（コスト重視）といった
  環境ごとの使い分けも実務ではよく行われる

---

## シリーズ完了

おめでとうございます！7課題を通じて、以下を体験しました：

```
手動操作のデプロイ
    ↓
CodeBuildで自動ビルド（課題①）
    ↓
CodePipelineで自動デプロイ（課題②）
    ↓
テスト自動化ゲート（課題③）
    ↓
Blue/Greenデプロイ（課題④）
    ↓
異常検知による自動ロールバック（課題⑤）
    ↓
GitHub Actions + OIDC への移行（課題⑥）
    ↓
多環境・承認フロー付きパイプライン（課題⑦）
```

これは多くの実務現場で実際に運用されているCI/CDパイプラインの典型的な進化の過程です。
「なぜこの仕組みが必要なのか」を一つずつ体験しながら理解できたはずです。

次のステップとしては、Terraformでこれらのインフラをコード化する、
ArgoCDなどのGitOpsツールを学ぶ、といった発展的な学習がおすすめです。
