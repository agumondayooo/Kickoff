# CI/CD構築課題③
## テスト自動化ゲートの追加

課題②のパイプラインに「単体テスト」のステージを追加します。
テストが失敗した場合はビルドそのものを失敗させ、不具合のあるコードがECSまで届かないようにします。

---

## 設定要件

| 項目 | 内容 |
|---|---|
| 前提 | 課題②のCodePipelineが構築済みであること |
| アプリケーション | 簡単なAPIサーバー（Python/Flask または Node.js/Express）に置き換える |
| 単体テスト | 最低3つのテストケースを作成する（正常系2つ・異常系1つ以上） |
| buildspec.yml | `pre_build` フェーズでテストを実行し、失敗時はビルド全体を失敗させる |
| テストレポート | CodeBuildのテストレポート機能でテスト結果を可視化する |
| 意図的な失敗確認 | テストを失敗させるコードをpushし、パイプラインが止まることを確認する |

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
│            │                                  │
│            ▼                                  │
│  ② Build（CodeBuild）                         │
│     ┌─────────────────────────┐               │
│     │ pre_build: 単体テスト実行  │               │
│     │   ✅ 成功 → 次へ進む       │               │
│     │   ❌ 失敗 → ビルド失敗     │──┐            │
│     └─────────────────────────┘  │            │
│            │                     │            │
│            ▼                     │            │
│     build: Dockerビルド           │            │
│     post_build: ECRプッシュ        │            │
│            │                     │            │
│            ▼                     ▼            │
│  ③ Deploy（ECS）              パイプライン停止  │
│     実行されない（テスト失敗時）  Slackなどへ通知可│
└───────────────────────────────────────────────┘
```

---

## アプリケーションとテストの要件

### Python / Flask の場合

```python
# app.py
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/health')
def health():
    return jsonify({'status': 'ok'})

@app.route('/add/<int:a>/<int:b>')
def add(a, b):
    return jsonify({'result': a + b})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=80)
```

```python
# test_app.py
import pytest
from app import app

@pytest.fixture
def client():
    return app.test_client()

def test_health_check(client):
    response = client.get('/health')
    assert response.status_code == 200
    assert response.json['status'] == 'ok'

def test_add_positive_numbers(client):
    response = client.get('/add/3/5')
    assert response.json['result'] == 8

def test_add_returns_integer(client):
    response = client.get('/add/2/2')
    assert isinstance(response.json['result'], int)
```

### buildspec.yml の更新

```yaml
version: 0.2

phases:
  install:
    runtime-versions:
      python: 3.13
    commands:
      - pip install -r requirements.txt
      - pip install pytest pytest-html

  pre_build:
    commands:
      - echo 単体テストを実行します
      - python -m pytest test_app.py --junitxml=test-results.xml
      - echo テスト合格 ビルドを継続します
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

reports:
  pytest-reports:
    files:
      - test-results.xml
    file-format: JUNITXML

artifacts:
  files:
    - imagedefinitions.json
```

---

## ゴール要件

- テストがすべて成功するコードをpushすると、パイプラインが最後まで成功すること
- 意図的にテストを失敗させるコード（例：`assert response.json['result'] == 999`）をpushすると、Buildステージで停止しDeployステージが実行されないこと
- CodeBuildの「テストレポート」タブで、成功/失敗したテストケースの一覧が確認できること

---

## 提出物

- テストコード（`test_app.py` など）の内容のスクリーンショットまたはコード
- テスト成功時のCodeBuildログとテストレポートのスクリーンショット
- 意図的にテストを失敗させたときのCodeBuildログのスクリーンショット（失敗箇所が明確にわかる状態）
- テスト失敗時にCodePipelineがDeployステージまで到達していないことがわかるスクリーンショット

---

## ヒント・注意事項

**なぜテストをpre_buildで実行するのか**
- Dockerイメージのビルドより前にテストを実行することで、不要なビルド時間・ECRへのプッシュを節約できる
- 「早く失敗する（Fail Fast）」という考え方はCI/CD設計の基本原則

**ランタイムバージョンは必ず明示する**
- `runtime-versions` を書かないと、CodeBuildはそのイメージのデフォルト版を使う
- デフォルト版は、旧バージョンがEOL（サポート終了）を迎えると**予告なく変わる**
- 「コードを変えていないのにビルドが壊れた」を防ぐため、AWS公式もバージョンの明示を推奨している
- Amazon Linux 2023 standard:5.0 / 6.0 では Python 3.9〜3.14 が利用可能
  （本課題では安定版の 3.13 を指定。3.12 でも動作するが、より新しい版が出ている点は認識しておくこと）

**CodeBuildのテストレポート機能**
- `reports` セクションでJUnit XML形式のテスト結果を指定すると、
  CodeBuildコンソールの「テストレポート」タブでグラフィカルに結果を確認できる
- 実務では「テストが何件中何件通ったか」を一目で把握できるため重宝される機能

**異常系テストの重要性**
- 正常系（期待通りの入力）だけでなく、異常系（不正な入力やエッジケース）のテストも書く
- 例：負の数を渡したときの挙動、0で割ったときの挙動など
- 実務のコードレビューでは「異常系のテストがあるか」がよく確認される観点

**意図的にテストを失敗させる練習の意義**
- 「テストが失敗したらデプロイが止まる」という当たり前の動作を、実際に目で見て確認することが重要
- 本番で初めて気づくのではなく、CI/CDの仕組みそのものを事前に検証しておく習慣をつける

**テストカバレッジ（発展）**
- 余裕があれば `pytest-cov` を使ってカバレッジ計測にも挑戦してみること
- 「どの行がテストされていないか」を可視化できる

---

## 次の課題へ

課題④では、ローリング更新からECSネイティブのBlue/Greenデプロイ方式に切り替えます。
新旧の環境を並行稼働させることで、よりリスクの低いデプロイ手法を学びます。
