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

- STEP 4 の apply の最後の行：画面の行は残っていなかった。apply 後に `terraform state list`（`data.` を除く）で 36 件を確認した。
- STEP 4 の `cloudfront_distribution_id`：E3MEYVIRIM8NPV
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T05:54:07.061000+00:00 2026/12/03/[$LATEST]db83443a8efb403dbe89986e14b176d5 Using model: us.amazon.nova-lite-v1:0
2026-12-03T05:54:10.262000+00:00 2026/12/03/[$LATEST]db83443a8efb403dbe89986e14b176d5 Bedrock response: {"output": {"message": {"content": [{"text": "（回答本文は省略）"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 345, "totalTokens": 347, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T05:54:10.282000+00:00 2026/12/03/[$LATEST]db83443a8efb403dbe89986e14b176d5 REPORT RequestId: 073eaf3b-4afc-45d7-a5f1-82c1974f7faa     Duration: 5055.50 ms    Billed Duration: 5416 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 359.53 ms
```

- 気づき・疑問：plan で先に中身を確認できるので、手作業の設定より安全だと感じた。ログイン前の API は認証で止まるので、Lambda は動かず、ログにも出ない。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：基礎で動作・公開範囲・構成・月額試算を記録した。実装でモデルを Nova Micro に変えて比べ、元に戻した。発展1で接続先を Gemini API に変えて動作と失敗を確かめ、元に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：Nova Lite で回答が返った（上の STEP 5 のログ）。
  - 公開範囲：ログインできるのは許可したメールアドレスだけ。API はトークンがないと 401。S3 は非公開で、CloudFront 経由だけで読める。
  - 構成：画面は CloudFront と S3、認証は Cognito、API は API Gateway、処理は Lambda、回答の生成は Bedrock、ログは CloudWatch Logs。
  - 月額試算（参考値）：公式ページで単価を確認できず、第三者サイトの値（入力 $0.06・出力 $0.24 / 100 万トークン）で計算した。月 20,000 回、1 回あたり入力 25・出力 150 トークンとして、約 $0.75/月。Lambda などの料金は含まない。
- AI ツールを使った箇所と、自分で確かめた範囲：AI（Claude）には、手順の案内、発展1 のコード案、出力の読み取りの補助、この `answer.md` の下書きを頼んだ。実行と結果の確認は、すべて自分の画面で行った。AI の予測が外れたこともあり、出力で確かめることが大事だと感じた。
- 気づき・疑問：実装で変更時の plan を保存し忘れた。同じ質問でも、出力トークン数がばらついた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`model_id` を Nova Lite から Nova Micro に変えた。小さいモデルで、速さと回答の違いを比べたかったから。
- plan の差分（最後の行と、変わるリソース）：変更時の plan は保存し忘れた。戻すときの plan は `Plan: 0 to add, 1 to change, 0 to destroy.` で、変わるのは `aws_lambda_function.chat` の `MODEL_ID` だけ。
- 変更の前後の結果（同じ質問での違い）：起動済みどうしで、Lite が約 1.14 秒、Micro が約 1.02 秒。出力量が違うので、速さの差とは言い切れない。Micro は「インフラストラク」と語の末尾が欠けた。
- 戻し方と、戻した結果：`model_id` を Lite に戻して apply した。ログの `Using model:` が Lite に戻り、plan が `No changes.` になった。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API、`gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：API キーはヘッダーで渡す。会話は `contents`、設定は `generationConfig` で送り、回答は `candidates` から読む。Bedrock とは項目名と役割名が違う。
- API キーの渡し方：Secrets Manager に保存し、Lambda には ARN だけを渡した。キーの値は plan にも state にも出ない。
- 観測した失敗と、その原因・修正の根拠：モデル名の誤りは 404、キーの誤りは 400、Bedrock 形式の本文は 400 になった。出力上限を 5 にすると、エラーにならずに途中で切れた（`finishReason` が `MAX_TOKENS`）。
- 動作の結果（Lambda のログなど）：2026-12-03 06:53 (UTC)。Gemini で回答が返り、入力 22・出力 93 トークン、`Duration` 約 3.32 秒。エラーはなかった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：発展2 には進まないが、元に戻した。plan は `Plan: 0 to add, 1 to change, 1 to destroy.`、ログは `Using model: us.amazon.nova-lite-v1:0`。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
- Secrets Manager のシークレットの削除：`simplechat/gemini-api-key` を削除した（Terraform の外で作ったため、手で削除）。