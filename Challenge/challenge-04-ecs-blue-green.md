# CI/CD構築課題④
## Amazon ECS ネイティブ Blue/Green デプロイを実現する

課題③までのローリング更新から、**ECSネイティブのBlue/Greenデプロイ**に切り替えます。
新旧バージョンを並行稼働させ、テスト用リスナーで検証してからトラフィックを切り替えることで、
より安全なデプロイを実現します。

---

## 📌 この課題の前提知識：2つのBlue/Green方式

ECSのBlue/Greenデプロイには**2つの方式**があり、Web上の記事は古い方式で書かれていることが多いため、
最初に違いを押さえておきます。

| | CodeDeploy方式（旧） | **ECSネイティブ方式（本課題で採用）** |
|---|---|---|
| デプロイコントローラー | `CODE_DEPLOY` | `ECS` |
| デプロイ戦略 | （CodeDeploy側で設定） | `BLUE_GREEN` |
| 必要なリソース | CodeDeployアプリケーション + デプロイグループ + `appspec.yaml` | **不要**（ECSサービス設定に統合） |
| 内部構造 | タスクセット（task set） | サービスリビジョン（service revision） |
| デプロイ起動方法 | CodeDeployの `CreateDeployment` | ECSの `UpdateService` |
| 検証フック | `appspec.yaml` にLambdaフックを記述 | サービス設定にライフサイクルフックを記述 |
| ロールバック | CodeDeploy側で制御 | ECS側で制御（bake time + アラーム） |

**なぜネイティブ方式を採用するのか**
- AWSは task set を「サービスリビジョンに置き換えられた古い構造」と明記しており、
  CodeDeploy方式からネイティブ方式への**移行ガイドを公式に公開している**
- デプロイ設定がECSサービス自身に統合されるため、管理するリソースが減る
- サービスリビジョン単位でデプロイ履歴・状態が追跡でき、可視性が高い
- CodePipelineのDeployステージは**課題②のまま変更不要**（`UpdateService` を呼ぶだけで済む）

> 💡 面接では「CodeDeploy方式も知っているが、現在AWSが推奨するネイティブ方式を選んだ」と
> 説明できると、単に手順をなぞっただけではないことが伝わります。

---

## 設定要件

| 項目 | 内容 |
|---|---|
| 前提 | 課題③のパイプラインが構築済みであること |
| ECSデプロイコントローラー | `ECS` のまま（変更不要） |
| デプロイ戦略 | `BLUE_GREEN` に変更する |
| ALB | リスナーを2つ作成する（本番用：80番、テスト用：8080番） |
| ターゲットグループ | プライマリ（Blue）用・代替（Green）用の2つを作成する。ターゲットタイプは `IP` |
| 本番リスナールール | ALBのリスナールールのARNをECSサービスに指定する |
| ECSインフラストラクチャロール | `AmazonECSInfrastructureRolePolicyForLoadBalancers` をアタッチしたIAMロールを作成する |
| bake time | デプロイ成功後、5分間は旧バージョン（Blue）を残してすぐに切り戻せるようにする |
| CodePipeline | **変更不要**（課題②のECS標準デプロイアクションのまま） |

---

## AWS構成図

```
                    [ALB]
          ┌──────────┴──────────┐
     本番リスナー:80      テストリスナー:8080
          │                     │
     （リスナールール）           │
          │                     │
          ▼                     ▼
   ┌─────────────┐       ┌─────────────┐
   │ プライマリTG  │       │  代替TG      │
   │（Blue/現行）  │       │（Green/新）  │
   └──────┬──────┘       └──────┬──────┘
          │                     │
    ┌─────┴─────┐         ┌─────┴─────┐
    │  ECSタスク │         │  ECSタスク │
    │  (v1)     │         │  (v2)     │
    └───────────┘         └───────────┘

デプロイの流れ（ECSが自動制御）：
① UpdateService でGreen（新サービスリビジョン）を起動
② 代替TGへ登録 → ヘルスチェック通過を待つ
③ テストリスナー(8080)経由でGreenの動作確認
   ※ TEST_TRAFFIC_SHIFT ライフサイクルステージ
④ 本番リスナールールを書き換えてトラフィックをGreenへ切替
   ※ PRODUCTION_TRAFFIC_SHIFT ライフサイクルステージ
⑤ bake time（5分）の間、BlueとGreenが並行稼働
⑥ 問題なければBlueのサービスリビジョンを終了
```

---

## ライフサイクルステージ

ECSネイティブBlue/Greenでは、デプロイが以下の段階に分かれており、
それぞれの段階で**Lambdaフック**（自動検証）や**Pauseフック**（手動確認待ち）を挟めます。

| ステージ | タイミング |
|---|---|
| `PRE_SCALE_UP` | Green起動前 |
| `POST_SCALE_UP` | Green起動後 |
| `TEST_TRAFFIC_SHIFT` | テストトラフィック切替時 |
| `POST_TEST_TRAFFIC_SHIFT` | テストトラフィック切替後 |
| `PRODUCTION_TRAFFIC_SHIFT` | 本番トラフィック切替時 |
| `POST_PRODUCTION_TRAFFIC_SHIFT` | 本番トラフィック切替後 |

> 本課題ではフックなしで構築し、余裕があれば `POST_TEST_TRAFFIC_SHIFT` に
> Pauseフック（手動で `ContinueServiceDeployment` を呼ぶまで停止）を追加してみること。

---

## ECSサービスの設定内容

コンソールまたはCLIで、ECSサービスに以下の設定を行います。
CLIで確認する場合の設定JSONは次の形になります。

```json
{
    "loadBalancers": [
        {
            "targetGroupArn": "arn:aws:elasticloadbalancing:...:targetgroup/blue-tg/xxxx",
            "containerName": "app-container",
            "containerPort": 80,
            "advancedConfiguration": {
                "alternateTargetGroupArn": "arn:aws:elasticloadbalancing:...:targetgroup/green-tg/yyyy",
                "productionListenerRule": "arn:aws:elasticloadbalancing:...:listener-rule/app/.../rule/zzzz",
                "roleArn": "arn:aws:iam::【アカウントID】:role/ecsInfrastructureRoleForLoadBalancers"
            }
        }
    ],
    "deploymentConfiguration": {
        "strategy": "BLUE_GREEN",
        "maximumPercent": 200,
        "minimumHealthyPercent": 100,
        "bakeTimeInMinutes": 5
    }
}
```

**各項目の意味**

| 項目 | 意味 |
|---|---|
| `targetGroupArn` | プライマリ（Blue）ターゲットグループ |
| `alternateTargetGroupArn` | 代替（Green）ターゲットグループ |
| `productionListenerRule` | ECSが書き換える本番リスナールールのARN |
| `roleArn` | ECSがELBを操作するためのインフラストラクチャロール |
| `strategy` | `BLUE_GREEN` を指定 |
| `bakeTimeInMinutes` | Blue/Green並行稼働時間（切り戻し猶予） |

---

## ゴール要件

- パイプライン実行後、ECSコンソールの「デプロイ」タブでBlue/Greenデプロイの進行状況が確認できること
- テストリスナー（8080番）で新バージョン（Green）の内容を、本番切り替え前に確認できること
- 本番リスナー（80番）でトラフィックがGreenへ切り替わること
- bake time（5分）の間、BlueとGreenの両方のサービスリビジョンが稼働していることが確認できること
- bake time中であれば、旧サービスリビジョンへロールバックできること

---

## 提出物

- ALBの2つのリスナー設定（80番・8080番）とリスナールールのスクリーンショット
- 2つのターゲットグループ（プライマリ・代替）の設定画面のスクリーンショット
- ECSサービスの「デプロイ設定」でデプロイ戦略が `BLUE_GREEN`、bake timeが5分になっている画面のスクリーンショット
- ECSインフラストラクチャロールのIAM設定画面のスクリーンショット
- デプロイ実行中のECSコンソール（サービスリビジョンとライフサイクルステージの進行が見える状態）のスクリーンショット
- テストリスナー（8080番）でGreen環境の動作確認をしたスクリーンショット
- 本番リスナー（80番）で切り替え後の内容が表示されているスクリーンショット
- ロールバック操作を行い、Blueに戻ったことを確認したスクリーンショット

---

## ヒント・注意事項

**Blue/Greenデプロイとローリング更新の違い**

| 項目 | ローリング更新（ROLLING） | Blue/Green（BLUE_GREEN） |
|---|---|---|
| 切り替え方 | タスクを少しずつ入れ替え | 新環境を全部用意してから切替 |
| ロールバック | 個別タスクの再デプロイが必要 | トラフィックを戻すだけで即時 |
| リソース使用量 | 通常時と大差なし | 一時的に2倍のリソースを使う |
| ロードバランサー | 必須ではない | **ALB / NLB / Service Connect が必須** |
| 向いている場面 | 軽微な変更・コスト重視 | 重要なリリース・即時ロールバックが必要な場面 |

**他に選べるデプロイ戦略**
- `LINEAR`：一定割合ずつ段階的にトラフィックを移す（例：10%ずつ）
- `CANARY`：まず少量のトラフィックを新版に流し、一定時間後に残りを一気に移す
- 実務ではリスクの大きさに応じて使い分ける。余裕があれば `CANARY` も試してみること

**テストリスナーの役割**
- 本番トラフィックを流す前に、新バージョン（Green）の動作を別ポートで確認できる
- 実務では「カナリアテスト」や「QA確認」のために使われることが多い
- 8080番はあくまで例。社内ルールで使われるポート番号は組織によって異なる
- パスベース・ヘッダーベースのルーティングルールでテストトラフィックを分離することも可能

**ECSインフラストラクチャロールを忘れない**
- ECSがリスナールールを書き換えるには、ELBを操作する権限が必要
- AWS管理ポリシー `AmazonECSInfrastructureRolePolicyForLoadBalancers` をアタッチしたロールを作成し、
  そのARNを `advancedConfiguration.roleArn` に指定する
- これを忘れるとデプロイがトラフィック切替の段階で失敗する（よくあるつまずきポイント）

**bake time の設定**
- Blue/Green並行稼働時間。0にすると即座にBlueが終了しロールバックできなくなる
- 最低でも5分程度は確保することを推奨
- 逆に長すぎると2倍のリソースを長時間使い続けることになるためコストに直結する

**NLBを使う場合の注意**
- Network Load Balancerを使う場合、`TEST_TRAFFIC_SHIFT` と `PRODUCTION_TRAFFIC_SHIFT` の
  各ステージで追加10分かかる（ECSが安全に切り替えられることを確認するため）

**既存サービスの移行について**
- CodeDeploy方式（`CODE_DEPLOY` コントローラー）から本方式へは、
  `UpdateService` で `deploymentController` を `ECS`、`strategy` を `BLUE_GREEN` に
  変更することで移行できる（AWS公式の移行ガイドあり）
- 移行時は、本番リスナーのデフォルトルールに**2つのターゲットグループを重み1と0で登録しておく**
  必要がある点に注意

---

## CDK で実装する場合のヒント

> ⚠️ ECSネイティブBlue/GreenのL2サポートはCDKのバージョンによって差があります。
> 使用中のaws-cdk-libのバージョンで `deploymentStrategy` などのプロパティが利用できるか確認し、
> 未対応の場合は下記のようにL1（CfnService）やエスケープハッチで設定します。

```typescript
import * as ecs from 'aws-cdk-lib/aws-ecs';
import * as elbv2 from 'aws-cdk-lib/aws-elasticloadbalancingv2';
import * as iam from 'aws-cdk-lib/aws-iam';

// Blue/Green用に2つのターゲットグループを作成
const blueTg = new elbv2.ApplicationTargetGroup(this, 'BlueTG', {
  vpc, port: 80, protocol: elbv2.ApplicationProtocol.HTTP,
  targetType: elbv2.TargetType.IP,
});
const greenTg = new elbv2.ApplicationTargetGroup(this, 'GreenTG', {
  vpc, port: 80, protocol: elbv2.ApplicationProtocol.HTTP,
  targetType: elbv2.TargetType.IP,
});

// 本番リスナーとテストリスナー
const prodListener = alb.addListener('ProdListener', {
  port: 80, defaultTargetGroups: [blueTg],
});
const testListener = alb.addListener('TestListener', {
  port: 8080, defaultTargetGroups: [greenTg],
});

// ECSがELBを操作するためのインフラストラクチャロール
const ecsElbRole = new iam.Role(this, 'EcsElbRole', {
  assumedBy: new iam.ServicePrincipal('ecs.amazonaws.com'),
  managedPolicies: [
    iam.ManagedPolicy.fromAwsManagedPolicyName(
      'service-role/AmazonECSInfrastructureRolePolicyForLoadBalancers'
    ),
  ],
});

// ECSサービス（デプロイコントローラーは ECS のまま、戦略を BLUE_GREEN に）
const service = new ecs.FargateService(this, 'Service', {
  cluster,
  taskDefinition,
  deploymentController: { type: ecs.DeploymentControllerType.ECS },
});

// L1（CfnService）で Blue/Green 固有の設定を適用する例
const cfnService = service.node.defaultChild as ecs.CfnService;
cfnService.addPropertyOverride('DeploymentConfiguration.Strategy', 'BLUE_GREEN');
cfnService.addPropertyOverride('DeploymentConfiguration.BakeTimeInMinutes', 5);
```

> **コンソール操作との対応関係**
> | コンソールの項目 | CDK/APIのプロパティ |
> |---|---|
> | デプロイ設定 → デプロイ戦略 | `deploymentConfiguration.strategy` |
> | デプロイ設定 → Bake time | `deploymentConfiguration.bakeTimeInMinutes` |
> | ロードバランシング → 代替ターゲットグループ | `advancedConfiguration.alternateTargetGroupArn` |
> | ロードバランシング → 本番リスナールール | `advancedConfiguration.productionListenerRule` |
> | ロードバランシング → サービスロール | `advancedConfiguration.roleArn` |

---

## 次の課題へ

課題⑤では、このBlue/Greenデプロイに「CloudWatchアラームによる自動ロールバック」を組み込みます。
人手を介さずに異常を検知して切り戻す仕組みを学びます。
