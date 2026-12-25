# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3K046OEUBXJ7`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"output": {"message": {"content": [{"text": "クラウド（Cloud）とは、インターネットを通じて提供される様々なサービスやリソースを指します。クラウドコンピューティングは、ユーザーがオンデマンドでアクセスでき、必要な分だけ利用できるITリソースやソフトウェアを提供する技術です。以下にいくつかの主要なクラウドサービスの種類を示します：\n\n1. **IaaS（Infrastructure as a Service）**：\n    - 仮想マシン、ストレージ、ネットワークなどの基盤となるハードウェアを提供します。\n    - 例：Amazon Web Services (AWS)、Microsoft Azure、Google Cloud Platform (GCP)。\n\n2. **PaaS（Platform as a Service）**：\n    - アプリケーション開発のためのプラットフォームと環境を提供します。\n    - 開発者がアプリケーションを開発、テスト、デプロイするためのツールやサービスが含まれます。\n    - 例：Heroku、Google App Engine。\n\n3. **SaaS（Software as a Service）**：\n    - アプリケーションソフトウェアをインターネット上で提供します。\n    - ユーザーはインターネットを通じてソフトウェアにアクセスし、使用します。\n    - 例：Google Workspace、Microsoft 365、Slack。\n\n4. **DaaS（Desktop as a Service）**：\n    - 仮想デスクトップ環境を提供し、ユーザーはインターネットを通じてデスクトップオペレーティングシステムやアプリケーションにアクセスします。\n    - 例：Citrix、VMware Horizon。\n\nクラウドコンピューティングの主な利点には以下があります：\n\n- **柔軟性とスケーラビリティ**：必要なリソースを瞬時に追加または削除できるため、ビジネスニーズの変化に素早く対応できます。\n- **コスト効率**：ハードウェアの購入やメンテナンスのコストを削減できます。従来のオンプレミスのITインフラに比べて、運用コストが低くなります。\n- **可用性と信頼性**：クラウドプロバイダーは高い可用性と災害復旧機能を提供し、データの喪失を防ぎます。\n- **自動更新とメンテナンス**：クラウドプロバイダーがソフトウェアやハードウェアの更新とメンテナンスを行います。\n\nクラウドコンピューティングは個人や企業にとって、柔軟性と効率性を提供する重要な技術となっています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 507, "totalTokens": 514, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: 3e95e458-177d-4a79-b9d8-df57a523b088	Duration: 2448.09 ms	Billed Duration: 2449 ms	Memory Size: 128 MB	Max Memory Used: 91 MB	
```

- 気づき・疑問：
  - Codespaces ではなく、Claude Code のクラウド環境から実行した（Terraform は 1.17.3）
  - ログには質問と回答の本文も残る（保持は 7 日）。個人情報を入力しないように注意が必要だと分かった

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：
  - 基礎：配布コード（simplechat）を Terraform で公開した
  - 実装：モデルを Nova Lite から Nova Micro に変えて比べ、元に戻した
  - 発展1：接続先を Gemini API に変え、AWS 上の Lambda から回答が返ることを確かめて、元に戻した
  - 前回の提出（PR #5）は、配布コードを使わずに作った別のアプリの記録だった。配布コードでやり直し、この内容に差し替えた
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-25 21:58（日本時間）に、画面から「クラウドって何ですか」と質問し、回答が返った。モデルは `us.amazon.nova-lite-v1:0`、入力 7・出力 507 トークン、実行時間 2.45 秒
  - 公開範囲：
    - 画面：URL を知っていれば、誰でもログイン画面まで開ける。質問するにはログインが必要
    - API：`allowed_emails` の利用者だけが使える。トークンなし、不正なトークンでは 401 になった
    - サインアップ：できない。API を直接呼んでも拒否された
    - 画面ファイルの S3：直接のアクセスは 403。CloudFront からだけ読める
  - 構成：

    | 役割 | リソース |
    |---|---|
    | 画面の配信 | `aws_cloudfront_distribution.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_object.frontend` など |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_stage.prod` など |
    | アプリの処理 | `aws_lambda_function.chat` |
    | 回答の生成 | Amazon Bedrock。`aws_iam_role_policy.chat_lambda_bedrock` で呼び出しを許可 |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |

  - 月額試算（無料利用枠を引く前。単価は 2026-12-25 に AWS Price List API で確認）：
    - 前提：1 回あたり入力 500・出力 500 トークン、Lambda の実行 6.7 秒（128 MB）。出力はログの 512 トークン（上限）から多めに置いた。入力は会話の履歴を含むと考えた仮定
    - Nova Lite の単価：100 万トークンあたり入力 0.06 ドル、出力 0.24 ドル
    - 推論の月額：20,000 回 ×（500 × 0.06 ＋ 500 × 0.24）÷ 100 万 ＝ 3.00 ドル

    | 課金対象（ドル） | 1 人・月 600 回 | 50 人・月 20,000 回 |
    |---|---|---|
    | 推論（Nova Lite） | 0.09 | 3.00 |
    | Lambda | 0.01 | 0.29 |
    | API Gateway（REST API） | 0.002 | 0.07 |
    | Cognito | 0.015 | 0.75 |
    | 合計 | 約 0.12 | 約 4.11 |

    - CloudFront・S3・CloudWatch Logs の料金は少額とみて、合計に入れていない
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）が行ったこと：コマンドの実行、plan の確認と適用、実装・発展1 の変更と検証、月額の試算、この解答の下書き（「気づき・疑問」を含む）
  - 自分で行ったこと：AWS への接続の承認、最初のデプロイ（36 件）の承認、Gemini API キーの登録、初回ログインとパスワードの設定、画面からの質問
  - 自分で確かめていないこと：実装・発展1 の plan は AI が内容を確かめて適用し、自分は適用の前に見ていない
- 気づき・疑問：
  - 接続先を変えると、API の形だけでなく、キーの管理、利用の上限、データの送り先も変わる
  - 画面には「Internal server error」としか出ないので、原因を調べるにはログが必要だった

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。より小さいモデルで、回答と速さがどう変わるかを見るため
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` の環境変数 `MODEL_ID` だけ
- 変更の前後の結果（同じ質問での違い）：「クラウドの3つのサービスモデルについて、それぞれ説明してください」を、Lambda へ直接 1 回ずつ送った

  | モデル | 入力 / 出力トークン | 実行時間 | 回答 |
  |---|---|---|---|
  | Nova Lite | 14 / 512 | 4.56 秒 | 各モデルの説明と、具体的なサービス名の例 |
  | Nova Micro | 14 / 512 | 4.16 秒 | 各モデルの説明と、メリット・デメリット |

  - どちらも出力の上限（512 トークン）で、回答が途中で切れた。1 回ずつの比較なので、速さの差があるとは言えない
- 戻し方と、戻した結果：`model_id` を元の値に書き直して plan と apply をした。`Plan: 0 to add, 1 to change, 0 to destroy.` で、ログは `Using model: us.amazon.nova-lite-v1:0` に戻った

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API。`gemini-3.5-flash-lite` は 1 日の上限に達していたため、`gemini-3.1-flash-lite` で動作を確かめた
- API の仕様（認証・リクエストとレスポンスの形）：`POST /v1beta/models/<モデル>:generateContent`

  | 項目 | Bedrock（Nova） | Gemini API |
  |---|---|---|
  | 認証 | Lambda の実行ロール（IAM） | ヘッダー `x-goog-api-key` |
  | 会話の履歴 | `messages`（`user`・`assistant`） | `contents`（`user`・`model`） |
  | 発言の本文 | `content` の `text` | `parts` の `text` |
  | 生成の設定 | `inferenceConfig` | `generationConfig` |
  | 回答 | `output.message.content[0].text` | `candidates[0].content.parts` |
  | トークン数 | `usage` | `usageMetadata` |

- API キーの渡し方：AWS Secrets Manager に、自分で管理画面から登録した。Terraform は `data "aws_secretsmanager_secret"` で ARN だけを読むので、キーの値は state に入らない。Lambda の実行ロールには、このシークレットだけを対象に `secretsmanager:GetSecretValue` を許可した。plan は `Plan: 1 to add, 1 to change, 0 to destroy.`（IAM ポリシーの追加と `aws_lambda_function.chat` の更新）
- 観測した失敗と、その原因・修正の根拠：

  | 失敗 | 原因と根拠 | 対応 |
  |---|---|---|
  | 429（デプロイ後の Lambda。画面に返る応答は 500） | ログに `generate_content_free_tier_requests, limit: 500`、`requests per day` と出た。`gemini-3.5-flash-lite` の無料枠の 1 日の上限 | 上限はモデルごとなので、`model_id` を `gemini-3.1-flash-lite` に変えた。plan は `0 to add, 1 to change, 0 to destroy` |
  | 404 NOT_FOUND（手元での確認） | 存在しないモデル名をわざと送った | 状態コードと理由がログに出ることを確かめた |

- 動作の結果（Lambda のログなど）：同じ質問に 200 で回答が返った。会話の履歴を引き継ぐことは、同じコードを手元で動かして確かめた

```text
Using model: gemini-3.1-flash-lite
Gemini usage: {"promptTokenCount": 12, "candidatesTokenCount": 508, "totalTokenCount": 520, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 12}], "serviceTier": "standard"}
END RequestId: 9c31bff4-7402-43a4-87c0-057c040fe5c5
REPORT RequestId: 9c31bff4-7402-43a4-87c0-057c040fe5c5	Duration: 5794.53 ms	Billed Duration: 6144 ms	Memory Size: 128 MB	Max Memory Used: 93 MB	Init Duration: 348.64 ms
```

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：発展2 には進まないが、元に戻した。`Plan: 0 to add, 1 to change, 1 to destroy.`（削除 1 件は、キーを読む IAM ポリシー）。ログは `Using model: us.amazon.nova-lite-v1:0`。もう一度 plan をして、差分がないことを確かめた

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：最終課題の提出が終わった後。使わないと決めた場合はその時点。Secrets Manager のキーも削除する）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
