# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行： Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`： "E1CRN1DVWYCUL7"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！お元気ですか？今日は何か特別な予定がありますか？お手伝いできることがあれば、いつでも聞いてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 37, "totalTokens": 43, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: a1098a3d-fef8-475f-a7fa-f079240ca253    Duration: 6196.02 ms    Billed Duration: 6542 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 345.01 ms

Bedrock response: {"output": {"message": {"content": [{"text": "夜のウォーキング、いいですね！夜の散歩はリラックス効果が高く、心身ともにリフレッシュできる時間になります。ただし、安全に注意しながら楽しんでください。\n\n### 夜のウォーキングの注意点\n\n1. **服装**: 暖かく、光反射テープを付けた服装がおすすめです。\n2. **照明**: ヘッドライトやランタンを持っておくと安全です。\n3. **道**: 人が少ない道を選ぶと安心です。\n4. **携帯**: スマートフォンを持ち歩いて、緊急時に連絡を取れるように。\n\n### ウォーキングの効果\n\n- **ストレス解消**: 夜の散歩は日中のストレスを解消するのに効果的。\n- **睡眠の質アップ**: 適度な運動は睡眠の質を高めます。\n- **自然を感じる**: 夜の静けさと自然を感じることで心が落ち着きます。\n\n楽しい夜のウォーキングをお過ごしください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 52, "outputTokens": 225, "totalTokens": 277, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: 1938c586-fb12-4701-953b-76a1ef858c82    Duration: 5532.80 ms    Billed Duration: 5867 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 333.53 ms

Bedrock response: {"output": {"message": {"content": [{"text": "眠くなってきたときは、ウォーキングを適度に調整するのが良いかもしれません。眠気を感じたら、ゆっくりとした歩調に切り替えたり、短時間休憩を取ってみてはどうでしょうか？\n\n### 眠気対策のヒント\n\n1. **深呼吸**: 深呼吸をすることで血流が良くなり、眠気覚ましになります。\n2. **ストレッチ**: 簡単なストレッチで体を動かしましょう。\n3. **軽い運動**: 腕回しや足踏みなど、軽い運動で血行を促進します。\n4. **水分補給**: 水やお茶を飲むことで目覚めやすくなります。\n\n眠気は体が休みたい合図なので、無理はせず、体が求める休息を取ってくださいね。安全第一で、ゆっくり休んでください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 285, "outputTokens": 192, "totalTokens": 477, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: b9d288ff-2112-4775-92a4-4fe68f0bf434    Duration: 6104.18 ms    Billed Duration: 6452 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 346.97 ms
```

- 気づき・疑問： 手順に従うことで実施できたが、何が行われているのか理解できなかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 ~~/ 発展1 / 発展2~~
- やったこと： 初回デプロイをし、動作確認
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作 : Bedrockのトークン数、Lambdaの各時間（Duration、Billed Duration、Init Duration）
  - 公開範囲 :  登録したメールアドレスのみが使用可能で、ログインしないと認証エラーが出て何もできない
  - 構成 : 
    - 画面の配信（CDN）: `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存: `aws_s3_bucket.*`、`aws_s3_object.*`
    - 利用者の認証: `aws_cognito_user.allowed`、`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`
    - API の入口: `aws_api_gateway_*`
    - アプリの処理: `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.*`
    - 回答の生成: `aws_iam_role_policy.chat_lambda_bedrock`
    - ログ: `aws_cloudwatch_log_group.chat_lambda`
  - 月額試算 : 
    - 1日あたり働く従業員が50名の店舗（定休日なし）で簡単な会話を行うことを仮定
    - 1カ月の質問数（仮定） : 50人 × 10回/日 × 30日 = 15,000回
    - 1回あたりのトークン数(1回あたり会話を3回行ったと仮定) : 入力 285、出力 192
    - 使ったモデル（us.amazon.nova-lite-v1:0）の100万トークンあたりの単価 : 入力 $0.06、出力 $0.24
    - 推論月額 : 15,000 × (285 × 0.06 + 192 × 0.24) / 1,000,000 = 15,000 × (17.1 + 46.08) / 1,000,000 = $0.9477
- AI ツールを使った箇所と、自分で確かめた範囲： 自分で確かめた
- 気づき・疑問： 料金プランには種類があり、それぞれ料金が異なる。どのモデルを使うか、どの程度利用するかによって月額が変わってくるため、精緻な利用想定を行うことが大切に感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：モデルの変更　us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
- plan の差分（最後の行と、変わるリソース）：

```text
Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```

- 変更の前後の結果（同じ質問での違い）： 入力・出力トークン数が減り、Durationも短くなった。ただし、偶然の可能性もあり
- 戻し方と、戻した結果：モデルを元に戻しplan、applyを実行。aws logs tailでusing modelが変わっていることを確認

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

- 片付けの状況：済 ~~/ 後で行う（予定の時期：　　）~~
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
