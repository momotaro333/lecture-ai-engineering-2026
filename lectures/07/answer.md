# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：# aws_lambda_function.chat will be created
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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```text

```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-da6427768e74e5089b57b67be4"
- STEP 4 の `cloudfront_distribution_id`：E1KPV2YY5Y3SN2
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-12T09:00:00.970000+00:00 2026/12/12/[$LATEST]7e41584d74684f6490fe994aeea0f64f Using model: us.amazon.nova-lite-v1:0
2026-12-12T09:00:01.806000+00:00 2026/12/12/[$LATEST]7e41584d74684f6490fe994aeea0f64f Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話したいことがありましたら、遠慮なく教えてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 30, "totalTokens": 32, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-12T09:00:01.810000+00:00 2026/12/12/[$LATEST]7e41584d74684f6490fe994aeea0f64f REPORT RequestId: 89285693-932b-4b3f-9e97-b0bcb37634e2    Duration: 2668.45 ms    Billed Duration: 3003 ms        Memory Size: 128 MB    Max Memory Used: 90 MB   Init Duration: 334.40 ms

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイ後、認証なしの API 呼び出しが拒否されること、ログイン後の質問に回答が返ること、Lambda のログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-12 09:00 UTC の呼び出しで Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）を使用。入力 2 トークン、出力 30 トークン。Lambda の実行時間は 2668.45 ms（初回起動時間 334.40 ms を含む）。
  - 公開範囲：CloudFront の画面 URL と API の入口はインターネットから到達できるが、チャットの利用には Cognito 認証が必要。ログインできるのは `allowed_emails` に登録された利用者のみで、サインアップは無効。認証なしの POST は HTTP 401 となり、チャット API は利用できない。URL は記載しない。
  - 構成（`terraform state list` で確認）：画面配信は `aws_cloudfront_distribution.website`、画面ファイルは `aws_s3_bucket.website` と `aws_s3_object.*`、認証は `aws_cognito_user_pool.chatbot`・`aws_cognito_user_pool_client.chatbot`・`aws_cognito_user.allowed`、API 入口は `aws_api_gateway_rest_api.chatbot`・`aws_api_gateway_method.chat_post` と Cognito authorizer、処理は `aws_lambda_function.chat`、回答生成の権限は `aws_iam_role_policy.chat_lambda_bedrock`、ログは `aws_cloudwatch_log_group.chat_lambda`。
  - 月額試算（推論のみ・無料枠適用前）：月 20,000 回（利用者 100 人 × 1 日 10 回 × 20 日）、各回の入力 2・出力 30 トークンが続くと仮定。Nova Lite の単価を入力 $0.06／100 万トークン、出力 $0.24／100 万トークンとして、`20,000 × (2 × 0.06 + 30 × 0.24) ÷ 1,000,000 = $0.1464/月`（約 $0.15/月）。これは短い質問 1 回のログを全リクエストに当てはめた概算で、会話履歴・再試行による増加分と Lambda、API Gateway、CloudFront、S3、CloudWatch Logs の料金は含まない。
- AI ツールを使った箇所と、自分で確かめた範囲：Copilot を記録整理と試算に使用。実装課題を試すため `temperature` を一時変更して Lambda に適用したが、基礎だけにする方針に戻した後、コードと AWS 側を元に戻した。最後に Terraform の plan が `No changes.` であることを確認した。ログ、出力、state list は AWS/Terraform の実行結果で確認した。
- 気づき・疑問：Nova と他の基盤モデルの違い

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
