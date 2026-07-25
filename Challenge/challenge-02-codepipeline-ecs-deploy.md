# CI/CD構築課題②
## CodePipeline で ECS へ自動デプロイする

課題①のCodeBuildを土台に、CodePipelineで「Source → Build → Deploy」の3ステージをつなげます。
GitHubへのpush一発で、ECSサービスが新しいイメージに自動更新されるところまで構築します。

---

## 設定要件

| 項目 | 内容 |
|---|---|
| 前提 | 課題①のCodeBuild・ECRが構築済みであること |
| ECSクラスター・サービス | Fargateで稼働するECSサービスを事前に用意する（独立課題Aを参考に構築） |
| CodePipeline | 3ステージ（Source・Build・Deploy）のパイプラインを作成する |
| Sourceステージ | 課題①で作成したCodeConnections接続を使い、GitHubリポジトリの `main` ブランチを監視する |
| Buildステージ | 課題①のCodeBuildプロジェクトを使用する |
| Deployステージ | Amazon ECS（ローリング更新）アクションを使用する |
| imagedefinitions.json | CodeBuildの成果物としてDeployステージに渡す |
| アーティファクトS3バケット | パイプライン用のアーティファクト保管用バケットを作成する |

---

## AWS構成図

```
[GitHub: main ブランチ]
        │ push
        ▼
┌─────────────────────────────────────────────┐
│                CodePipeline                  │
│                                               │
│  ① Source                                    │
│     GitHubからソースコードを取得               │
│            │                                  │
│            ▼                                  │
│  ② Build（CodeBuild）                         │
│     Dockerイメージをビルド → ECRへプッシュ      │
│     imagedefinitions.json を生成               │
│            │                                  │
│            ▼                                  │
│  ③ Deploy（ECS）                              │
│     新イメージでECSサービスを更新               │
│     （ローリングアップデート）                   │
└──────────────────┬────────────────────────────┘
                    ▼
            [ECS サービス]
          タスクが新バージョンに
            順次入れ替わる
                    │
                    ▼
                [ALB] → ブラウザ
```

---

## buildspec.yml の追加要件

課題①の `buildspec.yml` に、ECSデプロイ用の `imagedefinitions.json` を生成する処理を追加します。

```yaml
version: 0.2

phases:
  pre_build:
    commands:
      - aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin $ECR_REPO_URI
      - IMAGE_TAG=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
  build:
    commands:
      - docker build -t $ECR_REPO_URI:latest -t $ECR_REPO_URI:$IMAGE_TAG .
  post_build:
    commands:
      - docker push $ECR_REPO_URI:latest
      - docker push $ECR_REPO_URI:$IMAGE_TAG
      - printf '[{"name":"%s","imageUri":"%s"}]' $CONTAINER_NAME $ECR_REPO_URI:$IMAGE_TAG > imagedefinitions.json
      - cat imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

> `$CONTAINER_NAME` はタスク定義内のコンテナ名と完全一致させること（一致しないとDeployステージが失敗する）。

---

## ゴール要件

- GitHubの `main` ブランチにpushすると、CodePipelineが自動で起動すること
- Source → Build → Deploy の3ステージがすべて成功すること
- ECSコンソールでデプロイのタイムラインが確認でき、タスクが新しいイメージに切り替わっていること
- ブラウザからALB経由でアクセスし、変更後の内容が反映されていること

---

## 提出物

- CodePipelineのパイプライン全体図のスクリーンショット（3ステージすべて成功している状態）
- Deployステージの詳細画面のスクリーンショット
- ECSサービスの「デプロイ」タブのスクリーンショット（ローリング更新の履歴が見える状態）
- pushから反映までの一連の流れがわかるよう、変更前後のブラウザ画面のスクリーンショット2枚

---

## ヒント・注意事項

**imagedefinitions.json の役割**
- ECSデプロイアクションが「どのコンテナに、どのイメージを使うか」を知るためのファイル
- 形式は固定：`[{"name": "コンテナ名", "imageUri": "イメージURI"}]`
- CodeBuildの成果物（artifacts）として明示的に出力する必要がある

**Deployステージで必要なIAM権限**
- CodePipelineのサービスロールに `ecs:UpdateService`、`ecs:DescribeServices` などの権限が必要
- パイプライン作成ウィザードで「新しいサービスロール」を選ぶと自動付与されるが、何の権限が付いたか確認する習慣をつけること

**Sourceステージ（CodeConnections）で必要なIAM権限**
- CodePipelineのサービスロールには、以下のように**2つのプレフィックスの両方**を許可する必要がある：

```json
{
    "Effect": "Allow",
    "Action": [
        "codeconnections:UseConnection",
        "codestar-connections:UseConnection"
    ],
    "Resource": "接続のARN"
}
```

- 2024年3月の改称（CodeStar Connections → CodeConnections）に伴い、
  呼び出し経路によって使われるプレフィックスが異なるため、AWS公式も両方の付与を推奨している
- 接続のARNは、**2024年7月1日以降にコンソールで作成したものは `arn:aws:codeconnections:...`**、
  それ以前に作成したものは `arn:aws:codestar-connections:...` になる。
  IAMポリシーの `Resource` は、実際の接続ARNのプレフィックスと一致させること

**ローリング更新の動き**
- ECSのデフォルトデプロイ方式は「ローリングアップデート」（`deploymentController: ECS` + `strategy: ROLLING`）
- 新しいタスクを起動 → ヘルスチェック通過を確認 → 古いタスクを停止、という順序で進む
- このため、デプロイ中も常にどちらかのバージョンが稼働しておりダウンタイムが発生しにくい
- 📌 現在のECSは `ECS` デプロイコントローラーのまま、デプロイ戦略として
  **`ROLLING` / `BLUE_GREEN` / `LINEAR` / `CANARY`** を選べる。
  課題④では、この構成のまま戦略だけを `BLUE_GREEN` に切り替える（パイプライン側の変更は不要）

**パイプライン失敗時のデバッグ手順**
```
1. どのステージで失敗したかを確認（Source/Build/Deploy）
2. Buildで失敗 → CodeBuildのログを確認
3. Deployで失敗 → ECSのイベントタブ、または
   CodePipelineのDeployステージの詳細を確認
4. よくある原因：
   - imagedefinitions.json のコンテナ名が一致していない
   - IAMロールの権限不足
   - タスク定義のヘルスチェックに失敗している
```

**アーティファクトS3バケットの暗号化**
- CodePipelineは自動でS3バケットを作成しアーティファクトを保管する
- デフォルトで暗号化（SSE-S3）が有効になっているか確認しておくこと（実務でのセキュリティ習慣）

---

## CDK で実装する場合のヒント

```typescript
import * as codepipeline from 'aws-cdk-lib/aws-codepipeline';
import * as actions from 'aws-cdk-lib/aws-codepipeline-actions';
import * as codebuild from 'aws-cdk-lib/aws-codebuild';

const sourceOutput = new codepipeline.Artifact();
const buildOutput = new codepipeline.Artifact();

const pipeline = new codepipeline.Pipeline(this, 'Pipeline', {
  pipelineName: 'ecs-deploy-pipeline',
});

pipeline.addStage({
  stageName: 'Source',
  actions: [
    // クラス名は CodeStarConnectionsSourceAction のまま（CDK・CodePipeline API上の
    // プロバイダー名 CodeStarSourceConnection は改称後も変更されていない）
    new actions.CodeStarConnectionsSourceAction({
      actionName: 'GitHub_Source',
      owner: 'あなたのGitHubユーザー名',
      repo: 'リポジトリ名',
      branch: 'main',
      // 2024年7月1日以降にコンソールで作成した接続は arn:aws:codeconnections:... になる
      // （それ以前の接続は arn:aws:codestar-connections:... のまま）
      connectionArn: 'arn:aws:codeconnections:ap-northeast-1:【アカウントID】:connection/【接続ID】',
      output: sourceOutput,
    }),
  ],
});

pipeline.addStage({
  stageName: 'Build',
  actions: [
    new actions.CodeBuildAction({
      actionName: 'DockerBuild',
      project: codeBuildProject, // 課題①で作成したプロジェクト
      input: sourceOutput,
      outputs: [buildOutput],
    }),
  ],
});

pipeline.addStage({
  stageName: 'Deploy',
  actions: [
    new actions.EcsDeployAction({
      actionName: 'ECS_Deploy',
      service: ecsService, // 既存のECSサービス
      input: buildOutput,
    }),
  ],
});
```

---

## 次の課題へ

課題③では、このパイプラインの Build ステージに「単体テスト」のゲートを追加します。
テストが失敗したコードはECSまで届かないようにし、品質を担保する仕組みを学びます。
