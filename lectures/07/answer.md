# 第7回 解答

> **配布コード（simplechat）との違い**：今回は配布コードと `problem.md` を参照する前に作業を始めたため、講義資料の構成図をもとに AI が新しく書いた Terraform とアプリを使った。役割の分担（CloudFront・S3・Cognito・API Gateway・Lambda・Bedrock・CloudWatch Logs）は同じだが、リソースの数、名前、ログの形式は `problem.md` の例と違う。下の結果は、すべて実際に作った環境のもの。Codespaces ではなく、Claude Code のクラウド環境から実行した。

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 21 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = [
          + "arm64",
        ]
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat.zip"
      + function_name                  = "aie-day7-chat"
      + handler                        = "handler.handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 256
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.13"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "jk86BUlyq+ZamotFQAoKFUs2mSu8MsUQBRS4QmHtw+8="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "dev"
          + "Project"     = "aie-day7"
          + "Purpose"     = "learning"
        }
      + timeout                        = 29
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MAX_TOKENS"    = "500"
              + "MODEL_ID"      = "amazon.nova-lite-v1:0"
              + "SYSTEM_PROMPT" = "あなたは親切なアシスタントです。日本語で簡潔に答えてください。"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 21 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EBWZ1IAAMU1QM`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：アプリが違うため `Using model` などの行はなく、アプリが出す記録と `REPORT` の行を載せる。画面から送った 3 問の分

```text
{"requestId": "23b20193-b638-4676-87cd-3fbcb6a4a2ee", "ms": 424, "status": 200, "inputTokens": 28, "outputTokens": 26, "stopReason": "end_turn"}
REPORT RequestId: 23b20193-b638-4676-87cd-3fbcb6a4a2ee	Duration: 426.91 ms	Billed Duration: 886 ms	Memory Size: 256 MB	Max Memory Used: 89 MB	Init Duration: 458.15 ms
{"requestId": "a9d6b4f0-663b-40e6-8288-4ca275ab47fc", "ms": 600, "status": 200, "inputTokens": 65, "outputTokens": 76, "stopReason": "end_turn"}
REPORT RequestId: a9d6b4f0-663b-40e6-8288-4ca275ab47fc	Duration: 602.43 ms	Billed Duration: 603 ms	Memory Size: 256 MB	Max Memory Used: 89 MB
{"requestId": "6d504c84-b8b2-48c4-94cb-60c4ba18ff75", "ms": 1379, "status": 200, "inputTokens": 152, "outputTokens": 250, "stopReason": "end_turn"}
REPORT RequestId: 6d504c84-b8b2-48c4-94cb-60c4ba18ff75	Duration: 1380.78 ms	Billed Duration: 1381 ms	Memory Size: 256 MB	Max Memory Used: 89 MB
```

- 気づき・疑問：
  - 会話を続けると、入力トークンが 28 → 65 → 152 と増えた。それまでの会話も毎回モデルへ送っているため
  - 最初の呼び出しだけ、起動の時間（`Init Duration`）が約 0.46 秒加わっていた

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2（基礎・実装・発展1・発展2 に取り組んだ。発展1 の「元に戻す」と、発展2-1 の手順 7 は、手順どおりには行っていない）
- やったこと：
  - 基礎：チャットアプリを Terraform で公開し、ログインから回答までを確かめた
  - 実装：応答指示を 1 か所変え、回答に出ていた Markdown の記号をなくした
  - 発展1：接続先を Gemini API に変えた版を作り、AWS 上の Lambda から回答が返ることを確かめた
  - 発展2：版とエイリアスでカナリア・切り戻し・切り替えを行い、続けて Gemini 版への切り替えを 3 か所の承認を挟んで試した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-25 21:07〜21:08（日本時間）に画面から 3 問を送り、すべて成功した。モデルは `amazon.nova-lite-v1:0`。トークン数と実行時間は上のログのとおり
  - 公開範囲：
    - 画面：URL を知っていれば、誰でもログイン画面まで開ける
    - API：登録済みの利用者だけが使える。トークンなし、不正なトークンでは 401 になった
    - サインアップ：できない。API を直接呼んでも拒否された
    - 画面ファイルの S3：直接のアクセスは 403。CloudFront からだけ読める
    - 利用量：API は毎秒 2 件程度、回答は 1 回 500 トークンまでに制限した
  - 構成：

    | 役割 | リソース |
    |---|---|
    | 画面の配信 | `aws_cloudfront_distribution.site` |
    | 画面ファイルの保存 | `aws_s3_bucket.site`、`aws_s3_object.site`、`aws_s3_object.config` |
    | 利用者の認証 | `aws_cognito_user_pool.users`、`aws_cognito_user_pool_client.web` |
    | API の入口 | `aws_apigatewayv2_api.api`、`aws_apigatewayv2_authorizer.jwt` など |
    | アプリの処理 | `aws_lambda_function.chat` |
    | 回答の生成 | Amazon Bedrock。`aws_iam_role_policy.chat` で Nova Lite の呼び出しだけを許可 |
    | ログ | `aws_cloudwatch_log_group.chat` |

  - 月額試算（無料利用枠を引く前。単価は 2026-12-25 に AWS Price List API で確認）：
    - 前提：1 問あたり入力 500・出力 250 トークン、処理 1.5 秒。単価は 100 万トークンあたり入力 0.06 ドル、出力 0.24 ドル
    - 推論の月額：600 問 ×（500 × 0.06 ＋ 250 × 0.24）÷ 100 万 ＝ 0.054 ドル

    | 課金対象 | 1 人・月 600 問 | 50 人・月 2 万問 |
    |---|---|---|
    | Bedrock（Nova Lite） | 0.054 | 1.800 |
    | Cognito | 0.015 | 0.750 |
    | Lambda | 0.003 | 0.104 |
    | API Gateway | 0.001 | 0.040 |
    | CloudFront | 0.001 | 0.029 |
    | S3・ログ | 0.001 未満 | 0.019 |
    | 合計（ドル） | 約 0.07 | 約 2.74 |

    - 発展1 で使った Secrets Manager は、キー 1 件につき月 0.40 ドルが別にかかる
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）が行ったこと：Terraform とアプリのコード作成、テスト、plan の作成と適用、公開範囲の確認、ログの照合、月額の試算、実装・発展1 の変更と比較、発展2-1 の全工程、この解答の下書き（「気づき・疑問」を含む）
  - 自分で行ったこと：AWS への接続の承認、作成内容・公開範囲・権限の要約を読んでの構築の承認、初回ログインとパスワードの変更、画面からの質問と回答の確認、Gemini API キーの登録、発展2-2 の承認
  - 自分で確かめていないこと：plan・コード・ログの原文は通して読んでおらず、AI の要約と集計表で判断した
- 気づき・疑問：
  - 判断基準は、試す前に決めておくことが大切だと分かった。版 2 はエラーがなく速かったが、目的の「3 文以内」を満たしていなかった
  - 一度動いただけでは、公開してよいとは言えない。Gemini 版は直接試した 2 問に成功したが、10% を流すと 10 件中 6 件が失敗した
  - 接続先を変えると、API の形だけでなく、キーの管理、利用の上限、データの送り先、費用も変わる
  - AI に任せる場合も、始める前に `problem.md` と配布コードを渡す必要があった。渡さなかったため、同じ構成でも別のコードになった

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：モデルへの応答指示（Lambda の環境変数 `SYSTEM_PROMPT`）に「見出し・箇条書き・太字などのMarkdown記法は使わず、普通の文章で書いてください。」を加えた。回答の `**` などが画面にそのまま表示され、読みにくかったため
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` の環境変数 `SYSTEM_PROMPT` だけ
- 変更の前後の結果（同じ質問での違い）：「クラウドの3つのサービスモデルについて、それぞれ説明してください」を、新旧の指示で Nova Lite へ直接 5 回ずつ送った。記号を含む回答は、変更前が 5 回中 5 回（各 12 か所）、変更後が 5 回中 0 回だった。再デプロイ後の Lambda でも 1 回試し、記号のない文章が返った
  - 最初に試した「クラウドとは何ですか」では、変更前から記号が出ず、差が分からなかった
- 戻し方と、戻した結果：応答指示を元の文に書き直して plan と apply をすれば戻せる。今回は読みやすくなった状態を続けて使うため、戻していない

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API の `gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：

  | 項目 | Bedrock（Nova Lite） | Gemini API |
  |---|---|---|
  | 認証 | Lambda の実行ロール（IAM） | ヘッダー `x-goog-api-key` |
  | 応答の指示 | `system` | `systemInstruction` |
  | 会話 | `messages`（`user`・`assistant`） | `contents`（`user`・`model`） |
  | 本文 | `content` の `text` | `parts` の `text` |
  | 生成量の上限 | `maxTokens` | `maxOutputTokens` |
  | 回答 | `output.message.content` | `candidates[0].content.parts` |
  | トークン数 | `usage` | `usageMetadata` |

- API キーの渡し方：AWS Secrets Manager。置き場所だけを Terraform で作り、値は自分で管理画面から登録した。値はコードにも state にも入らない。Lambda には、このシークレット 1 件の `secretsmanager:GetSecretValue` だけを許可した
- 観測した失敗と、その原因・修正の根拠：

  | 失敗 | 原因 | 対応 |
  |---|---|---|
  | 404 NOT_FOUND | 存在しないモデル名（確認のためわざと送った） | 502 として返し、ログに `gemini` と元のエラー名を残す |
  | 400 INVALID_ARGUMENT | `maxOutputTokens` に -1 を指定（確認のためわざと送った） | 同上 |
  | キーが見つからない | 登録したつもりのキーが、Secrets Manager に保存されていなかった | デプロイ前の確認で気づいて止め、登録し直した |
  | 429 RESOURCE_EXHAUSTED | Gemini API の利用上限 | 429 として区別して返す。発展2-2 で切り戻しの理由になった |
  | 503 UNAVAILABLE | Gemini API 側が一時的に利用できない | 502 として返す |

- 動作の結果（Lambda のログなど）：版 4 を直接呼び出し、2 問とも 200 だった

```text
{"requestId": "185ab088-480c-4f6d-ad9a-5cfc2921551a", "version": "4", "provider": "gemini", "ms": 1190, "status": 200, "inputTokens": 67, "outputTokens": 72, "stopReason": "STOP"}
```

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：設定とコードを元に戻す手順は行っていない。発展2-2 の題材として Gemini 版（版 4）を使い、最後にエイリアス `live` を Nova Lite の版 3 へ戻した。最新の設定は Gemini のままだが、利用者には版 3 だけが届く

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - 切り替える：Green のエラーが 0 件、応答時間の中央値が Blue の 1.2 倍以下、3 文以内の回答が 9 割以上
  - 切り戻す：どれか 1 つでも満たさない
- 2-1 Green の変更：応答指示に「3文以内で」を加えた（版 2）。切り戻した後、「前置きの文は書かず、最初の文から答えの内容に入ってください」と足した（版 3）
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 1 to destroy.`（削除 1 件は、Lambda を呼ぶ許可の置き換え）
  - Green の作成（版 2、版 3 とも）：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - カナリア・切り戻し・切り替え：いずれも `Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_alias.live` だけ）
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：エイリアス `live` へ同じ質問を送り、`ExecutedVersion` ごとに集計した

  | 段階 | 版 | 件数 | エラー | 応答時間の中央値 | 3 文以内 |
  |---|---|---|---|---|---|
  | 1 回目のカナリア（10%） | Blue：1 | 87 | 0 | 1.03 秒 | 0 件 |
  | | Green：2 | 13 | 0 | 0.65 秒 | 3 件（23%） |
  | 切り戻し後 | 1 | 30 | 0 | 1.07 秒 | 0 件 |
  | 2 回目のカナリア（10%） | Blue：1 | 136 | 0 | 1.02 秒 | 0 件 |
  | | Green：3 | 14 | 0 | 0.59 秒 | 13 件（93%） |
  | 切り替え後 | 3 | 30 | 0 | 0.53 秒 | 29 件（97%） |

- 2-1 切り替えたか、切り戻したか、その理由：版 2 は速くエラーもなかったが、3 文以内の基準を満たさず切り戻した。基準は変えずに指示を直し、すべてを満たした版 3 へ切り替えた。Green は 13〜14 件と少ないので、割合の誤差は大きい
- 2-1 切り戻しにかかった時間：約 12 秒（plan の作成から apply の完了まで）
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：未実施
- 2-2 使った AI と、指示（貼り付け）：Claude Code（クラウド環境）。`problem.md` の指示の例は使っていない。はじめの指示は次のとおりで、承認の場所と基準は AI が提案し、自分が了承した

```text
基礎→実装→発展1 2も実行して発展の内容をanswer.mdに記入してほしいです。
```

  - Green の変更：接続先を Nova Lite から Gemini API に変える（版 4）
  - 判断の基準：エラーが 0 件（429 を含む）、応答時間の中央値が 3 秒以下、3 文以内が 9 割以上、記号入りが 0 件
- 2-2 ① デプロイの報告と、自分の判断：plan は `0 to add, 1 to change, 0 to destroy`。変わるのは接続先の設定だけで、適用しても利用者には流れないという報告を読み、承認した。適用後に基準を確認し、カナリアの開始も承認した
- 2-2 ② カナリアの状況の報告と、自分の判断：10% を流し、100 件で比べた。Gemini 版は 10 件中 6 件がエラーで基準を満たさず、AI は切り戻しを提案した。提案どおり切り戻しを承認した

  | 版 | 件数 | エラー | 応答時間の中央値（成功分） | 3 文以内（成功分） |
  |---|---|---|---|---|
  | Blue：3（Nova Lite） | 90 | 0 | 0.56 秒 | 84 件（93%） |
  | Green：4（Gemini） | 10 | 6（429 が 4 件、503 が 2 件） | 1.71 秒 | 4 件中 4 件 |

- 2-2 ③ 切り替えの報告と、自分の判断：切り戻しの plan は `0 to add, 1 to change, 0 to destroy` で、版 4 への振り分けを外すだけ。約 14 秒で終わり、その後の 50 件はすべて版 3 が答え、エラーは 0 件だった。plan は ② の承認の後に AI が確かめて続けて適用したため、適用前に止まる形にはならなかった。適用後の報告を読み、完了を承認した
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - 2-1 も AI が実行したため、自分で行った場合との比較はできていない
  - AI は、配布コードと `problem.md` がないまま、別のコードを書いて進めた
  - ③ は、適用の前に止めて plan を報告する形になっていなかった
  - 実装の比較で、AI が最初に選んだ質問では差が出ず、質問を変えてやり直した
  - 報告は要約が中心だった。plan やコマンドの原文も見せるように、はじめに指示しておくべきだった

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：最終課題の提出が終わった後。使わないと決めた場合はその時点。Secrets Manager のキーも削除する）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
