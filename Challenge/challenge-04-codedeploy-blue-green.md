# CI/CD構築課題④
## CodeDeploy で Blue/Green デプロイを実現する

課題③までのローリング更新から、CodeDeployを使ったBlue/Green方式に切り替えます。
新旧バージョンを並行稼働させ、トラフィックを一気に切り替えることでより安全なデプロイを実現します。

---

## 設定要件

| 項目 | 内容 |
|---|---|
| 前提 | 課題③のパイプラインが構築済みであること |
| ECSデプロイコントローラー | `CODE_DEPLOY` タイプに変更する |
| ALB | リスナーを2つ作成する（本番用：80番、テスト用：8080番） |
| ターゲットグループ | Blue用・Green用の2つを作成する |
| CodeDeployアプリケーション | 「ECS」プラットフォームでアプリケーションを作成する |
| デプロイグループ | Blue/Greenデプロイの設定を行う |
| appspec.yaml | CodeDeployが読み込むデプロイ仕様ファイルをリポジトリに追加する |
| CodePipeline | DeployステージのアクションをECSからCodeDeployに変更する |
| 切り戻し時間 | デプロイ成功後、5分間は旧バージョン（Blue）を残してすぐに切り戻せるようにする |

---

## AWS構成図

```
                    [ALB]
          ┌──────────┴──────────┐
     本番リスナー:80      テストリスナー:8080
          │                     │
          ▼                     ▼
   ┌─────────────┐       ┌─────────────┐
   │ Blue TG     │       │ Green TG    │
   │（現行バージョン）│      │（新バージョン）│
   └──────┬──────┘       └──────┬──────┘
          │                     │
    ┌─────┴─────┐         ┌─────┴─────┐
    │  ECSタスク │         │  ECSタスク │
    │  (v1)    │         │  (v2)     │
    └──────────┘         └───────────┘

デプロイの流れ：
① Green環境（新バージョン）を起動
② テストリスナー(8080)でGreenの動作確認
③ 本番リスナー(80)のトラフィックをGreenへ一斉切替
④ Blue環境は5分間待機状態で保持（即時切り戻し用）
⑤ 問題なければBlue環境を終了
```

---

## appspec.yaml の要件

リポジトリのルートに以下の内容を満たす `appspec.yaml` を作成すること：

```yaml
version: 0.0
Resources:
  - TargetService:
      Type: AWS::ECS::Service
      Properties:
        TaskDefinition: <TASK_DEFINITION>
        LoadBalancerInfo:
          ContainerName: "app-container"
          ContainerPort: 80
        PlatformVersion: "LATEST"
```

> `<TASK_DEFINITION>` はCodePipelineが実行時に自動で置き換えるプレースホルダーです。

---

## ゴール要件

- パイプライン実行後、CodeDeployコンソールでBlue/Greenデプロイの進行状況が確認できること
- テストリスナー（8080番）で新バージョン（Green）の内容を、本番切り替え前に確認できること
- 本番リスナー（80番）でトラフィックが一斉にGreenへ切り替わること
- デプロイ完了から5分以内であれば、CodeDeployコンソールから「ロールバック」操作でBlueに即座に戻せること

---

## 提出物

- ALBの2つのリスナー設定（80番・8080番）のスクリーンショット
- CodeDeployアプリケーション・デプロイグループの設定画面のスクリーンショット
- デプロイ実行中のCodeDeployコンソール（トラフィックシフトの進行状況が見える状態）のスクリーンショット
- テストリスナー（8080番）でGreen環境の動作確認をしたスクリーンショット
- 本番リスナー（80番）で切り替え後の内容が表示されているスクリーンショット
- 手動でロールバック操作を行い、Blueに戻ったことを確認したスクリーンショット

---

## ヒント・注意事項

**Blue/Greenデプロイとローリング更新の違い**

| 項目 | ローリング更新 | Blue/Green |
|---|---|---|
| 切り替え方 | タスクを少しずつ入れ替え | 新環境を全部用意してから一斉切替 |
| ロールバック | 個別タスクの再デプロイが必要 | トラフィックを戻すだけで即時 |
| リソース使用量 | 通常時と大差なし | 一時的に2倍のリソースを使う |
| 向いている場面 | 軽微な変更・コスト重視 | 重要なリリース・即時ロールバックが必要な場面 |

**テストリスナーの役割**
- 本番トラフィックを流す前に、新バージョン（Green）の動作を別ポートで確認できる
- 実務では「カナリアテスト」や「QA確認」のために使われることが多い
- 8080番はあくまで例。社内ルールで使われるポート番号は組織によって異なる

**CodeDeployのデプロイ設定**
- `CodeDeployDefault.ECSAllAtOnce`：全トラフィックを一気に切替（今回使用）
- `CodeDeployDefault.ECSLinear10PercentEvery1Minutes`：10%ずつ段階的に切替
- 実務ではリスクに応じて段階的デプロイ設定を選ぶこともある。余裕があれば試してみること

**ECSサービスのデプロイコントローラー変更時の注意**
- 既存のECSサービスを `ECS` コントローラーから `CODE_DEPLOY` に変更することはできない
- サービスを作り直す必要がある場合があるため、既存サービスがある場合は新規作成して切り替えること

**「待機時間（Termination Wait Time）」の設定**
- デプロイグループの設定で「Blue環境の終了を何分後にするか」を指定できる
- 0分にすると即座にBlue環境が終了しロールバックができなくなるため、最低でも5分程度は確保することを推奨

---

## CDK で実装する場合のヒント

```typescript
import * as ecs from 'aws-cdk-lib/aws-ecs';
import * as codedeploy from 'aws-cdk-lib/aws-codedeploy';
import * as elbv2 from 'aws-cdk-lib/aws-elasticloadbalancingv2';

// Blue/Green用に2つのターゲットグループを作成
const blueTg = new elbv2.ApplicationTargetGroup(this, 'BlueTG', {
  vpc, port: 80, targetType: elbv2.TargetType.IP,
});
const greenTg = new elbv2.ApplicationTargetGroup(this, 'GreenTG', {
  vpc, port: 80, targetType: elbv2.TargetType.IP,
});

// 本番リスナーとテストリスナー
const prodListener = alb.addListener('ProdListener', { port: 80, defaultTargetGroups: [blueTg] });
const testListener = alb.addListener('TestListener', { port: 8080, defaultTargetGroups: [greenTg] });

// ECSサービス（デプロイコントローラーをCODE_DEPLOYに）
const service = new ecs.FargateService(this, 'Service', {
  cluster,
  taskDefinition,
  deploymentController: { type: ecs.DeploymentControllerType.CODE_DEPLOY },
});

// CodeDeployアプリケーション・デプロイグループ
const cdApp = new codedeploy.EcsApplication(this, 'CodeDeployApp');
new codedeploy.EcsDeploymentGroup(this, 'DeploymentGroup', {
  application: cdApp,
  service,
  blueGreenDeploymentConfig: {
    blueTargetGroup: blueTg,
    greenTargetGroup: greenTg,
    listener: prodListener,
    testListener: testListener,
    terminationWaitTime: cdk.Duration.minutes(5),
  },
  deploymentConfig: codedeploy.EcsDeploymentConfig.ALL_AT_ONCE,
});
```

---

## 次の課題へ

課題⑤では、このBlue/Greenデプロイに「CloudWatchアラームによる自動ロールバック」を組み込みます。
人手を介さずに異常を検知して切り戻す仕組みを学びます。
