# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E278BSS0PQOQRE
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-06T01:25:38.746000+00:00 2026/12/06/[$LATEST]240c692ca92e481fb98325f973295a2a Using model: us.amazon.nova-lite-v1:0
2026-12-06T01:25:43.196000+00:00 2026/12/06/[$LATEST]240c692ca92e481fb98325f973295a2a Bedrock response: {"output": {"message": {"content": [{"text": "SFTは複数の意味を持つ頭字語であり、文脈によって異なる意味を持ちます。以下にいくつかの一般的な意味を示します：\n\n1. **Software Transactional Memory (STM)**: SFTはSTMの一部として使われることがあります。STMは、マルチスレッドアプリケーションにおける同時性制御を容易にするために開発されたソフトウェア技術です。\n\n2. **Software Testing**: ソフトウェアテスト（Software Testing）を指す場合もあります。これは、ソフトウェアが期待通りに動作するかどうかを確認するためのプロセスです。\n\n3. **Shareholder Funds Transfer**: 企業財務の文脈で、SFTは株主資金の移転（Shareholder Funds Transfer）を意味することがあります。\n\n4. **Surface-to-Fleet (SFT)**: 軍事分野で、SFTは対艦ミサイルや対艦攻撃手段を表す場合があります。\n\n5. **Stable Fee Token (SFT)**: ブロックチェーンや暗号通貨の分野では、SFTは安定した手数料トークン（Stable Fee Token）を指す場合があります。\n\nこれらの例は、SFTが異なる分野で異なる意味を持つ可能性があることを示しています。具体的な意味を理解するには、文脈を確認する必要があります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 278, "totalTokens": 282, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T01:25:43.207000+00:00 2026/12/06/[$LATEST]240c692ca92e481fb98325f973295a2a REPORT RequestId: 4815989d-3a1f-4dc2-ac5b-f7d4df20f5d4    Duration: 6187.61 ms      Billed Duration: 6516 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 328.18 ms
```
- 気づき・疑問：手順通り実施できたものの、全体を把握できていない。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイを完了し、動作を確認した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
```
時刻：2026-12-06T01:25:38
使ったモデル：us.amazon.nova-lite-v1:0
トークン数：282
実行時間：6187.61 ms
公開範囲：メールアドレスとパスワードを知っている私だけ利用できる。ログインしないとAPIが使えない。
```
構成：
```
$ terraform state list
data.archive_file.chat_lambda
data.aws_caller_identity.current
画面の配信
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
data.aws_iam_policy_document.chat_lambda_bedrock
data.aws_iam_policy_document.lambda_assume_role
data.aws_iam_policy_document.website_bucket
data.aws_region.current
API の入口
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
ログ
aws_cloudwatch_log_group.chat_lambda
利用者の認証
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
アプリの処理
aws_lambda_function.chat
aws_lambda_permission.api_gateway
画面ファイルの保存
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html
```
月額試算：
```
利用者 10 人 × 1 日 20 回 × 20 日 = 4,000 回
4,000 ×（100 × 0.06/1,000,000 ＋ 300 × 0.24/1,000,000）=$0.312
```
- AI ツールを使った箇所と、自分で確かめた範囲：AIツール利用なし
- 気づき・疑問：構成をすべて把握することはできなかった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：モデルをus.amazon.nova-micro-v1:0に変更
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy
- 変更の前後の結果（同じ質問での違い）：試した質問ではあまり変わらなかった。
- 戻し方と、戻した結果：simplechat/terraform/terraform.tfvarsを編集しplan、applyを実行。戻した結果は元通り。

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

- 片付けの状況：済（予定の時期：　　）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-************-us-east-1 を削除しました。
