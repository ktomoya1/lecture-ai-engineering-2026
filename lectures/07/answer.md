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
      + source_code_hash               = "yr8KS91rKOG5qhpSU52R/WVXcLel5qjRTdAml51NOro="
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
- STEP 4 の `cloudfront_distribution_id`：`E3396TY5Z3JE84`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は`{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T04:49:01.108000+00:00 2026/12/07/[$LATEST]ce001bfd81de4df08a3ea475818adb47 Using model: us.amazon.nova-lite-v1:0
2026-12-07T04:49:03.929000+00:00 2026/12/07/[$LATEST]ce001bfd81de4df08a3ea475818adb47 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！Bedrock LLM チャットボットはさまざまなことができるので、以下にいくつか例を挙げてみます。\n\n1. **情報提供**  \n   一般的な知識、ニュース、天気予報、スポーツ結果など、幅広いトピックについて最新の情報を提供します。\n\n2. **対話**  \n   日常的な会話から、特定の話題についての詳細な議論まで、自然な会話をすることができます。\n\n3. **言語翻訳**  \n   複数の言語間での翻訳が可能で、英語、日本語、スペイン語、フランス語など多数の言語をサポートしています。\n\n4. **文書作成**  \n   レジュメ、メール、ブログ記事、マーケティングコンテンツなどの作成を支援します。\n\n5. **学習と教育**  \n   特定の科目やトピックについて質問に答え、学習を支援します。例えば、数学の問題を解説したり、歴史の事実を提供したりします。\n\n6. **技術サポート**  \n   ソフトウェアやハードウェアのトラブルシューティング、プログラミングの質問への回答など、技術的なサポートを提供します。\n\n7. **エンターテイメント**  \n   ジョーク、トリビア、映画や本のレコメンデーションなど、楽しい情報を提供します。\n\n8. **カスタマイズされたアドバイス**  \n   特定のニーズに合わせたアドバイスを提供します。例えば、フィットネスプラン、料理レシピ、旅行プランなどです。\n\n9. **言語学習**  \n   言語学習のサポートを行い、単語の意味、文法の説明、練習問題を提供します。\n\n10. **クリエイティブな作業**  \n    ストーリーの作成、アイデアの生成、詩や歌の作成など、創造的なプロジェクトの支援が可能です。\n\nこれらの機能は、チャットボットの設定や具体的な用途によって異なりますが、基本的な機能としてはこのようなことが挙げられます。どういったサポートが必要なのでしょうか？具体的な質問やリクエストがあれば、それについてもお手伝いできるかもしれません！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 18, "outputTokens": 458, "totalTokens": 476, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T04:49:03.948000+00:00 2026/12/07/[$LATEST]ce001bfd81de4df08a3ea475818adb47 REPORT RequestId: 145602e6-15c2-4c99-8a03-18c9ea48d921	Duration: 4655.01 ms	Billed Duration: 5011 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 355.60 ms
```

- 気づき・疑問：ログインせずに`curl`でAPIを呼ぶと401が返り、直後のLambdaのログには何も残らなかった。トークンが無い呼び出しは入口のAPI Gatewayで止まり、LambdaやBedrockまでは届かないことを、ログが空であることで確かめられた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習のSTEP 1〜5でアプリをデプロイし、ログイン・質問・ログイン前の401・Lambdaのログを確かめた。そのうえで、動作・公開範囲・構成・月額試算を下に記録した。演習はCodespacesではなくローカル（Terraform 1.17.2、AWS CLI v2）で行った
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作（STEP 5のLambdaのログから）：時刻2026-12-07T04:49:03Z（日本時間13:49）、モデル`us.amazon.nova-lite-v1:0`、トークン数は入力18・出力458・合計476、実行時間Duration 4655.01 ms（Billed Duration 5011 ms、Init Duration 355.60 ms、Max Memory Used 90 MB / 128 MB）
  - 公開範囲：
    - 画面のURL：URLを知っていれば誰でも開け、ログイン画面までは表示される（ログインせずに`curl`で200）。ログインの処理はCognitoに送られるが、ユーザーは`allowed_emails`のアドレスしかいないので、それ以外の人はログイン画面で止まる
    - サインアップ：Cognitoが`allow_admin_create_user_only = true`で、管理者が作ったユーザーだけ。画面にCreate Accountのタブはなく、誰も自分では登録できない
    - API：ログインしないとトークンが発行されないので、API Gatewayが401で断る（STEP 5の`curl`）。Lambda・Bedrockまで届かないので、LLMを使えない
  - 構成（`terraform state list`の36個を、problem.mdの「演習で作るアプリ」の表の役割に対応させた）：
    - 画面の配信（CloudFront）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存（S3）：`aws_s3_bucket.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`、`aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]`、`aws_s3_object.index_html`
    - 利用者の認証（Cognito）：`aws_cognito_user.allowed[0]`、`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`
    - APIの入口（API Gateway）：`aws_api_gateway_rest_api.chatbot`ほか`aws_api_gateway_*`の17個
    - アプリの処理（Lambda）：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - 回答の生成（Bedrock）：`aws_iam_role_policy.chat_lambda_bedrock`（Bedrock自体はリソースとして作らず、Lambdaに呼び出す権限を与える）
    - ログ（CloudWatch Logs）：`aws_cloudwatch_log_group.chat_lambda`
  - 月額試算（推論＝Bedrockの分だけ。無料利用枠を引く前）：約$2.22／月
    - 質問数：利用者100人×1日10回×20日=20,000回／月（problem.mdの例の値。ChatGPT全体の平均は1人1日約5回なので、多めの見積もり）
    - トークン数：STEP 5のログの`usage`（入力18、出力458）を1回分とした
    - 単価：`us.amazon.nova-lite-v1:0`（Nova Lite）、Bedrockの料金ページのGeo Cross-region inferenceのStandard Tierで、入力$0.06・出力$0.24（100万トークンあたり）
    - 計算：20,000×（18×$0.06＋458×$0.24）÷1,000,000=20,000×$0.000111=$2.22（入力$0.0216、出力$2.1984）
    - 前提の注意：会話を続けると、それまでの会話も入力に入るので、入力トークンは増える。出力が金額のほとんど（約99%）を占めるので、回答の長さ（`maxTokens`）が月額を大きく左右する。Lambda・API Gateway・CloudFront・S3・CloudWatch Logsの料金は含めていない
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）が実行した：ツールの導入、SSOの設定とプロファイル作成、state用バケットの作成、画面のビルド、`terraform.tfvars`の作成、init・validate・plan、planの要点の確認、仮パスワードの再送、Bedrockの単価の確認と月額の計算、answer.mdへの貼り付け
  - 自分で行い確かめた：SSOの許可、`terraform apply`、`terraform output`・`curl`・`aws logs tail`・`terraform state list`の実行、画面でのログインと質問、構成の対応づけ、ログからの動作の値の読み取り、公開範囲の判断、質問数の仮定
- 気づき・疑問：月額2ドルは安いと思ったが、モデルの性能を上げるごとに料金は跳ね上がるのだろうと思った。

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

- 片付けの状況：済（2026-12-07）。AWS CLIで、S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs・IAMロールにsimplechatのリソースが残っていないことを確かめた
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
