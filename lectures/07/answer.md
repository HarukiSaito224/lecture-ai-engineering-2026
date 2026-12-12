# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```    # aws_lambda_function.chat will be created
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
- STEP 4 の `cloudfront_distribution_id`：E1P1ITY2D3ZL2X
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：  

```{"text": "AWS（Amazon Web Services）は、Amazon.comが提供するクラウドコンピューティングプラットフォームです。AWSは、幅広いクラウドサービスを提供しており、個人や企業が柔軟にITリソースを利用できるようにしています。\n\nAWSのサービスには、次のようなものがあります：\n\n1. **コンピューティング**: EC2（Elastic Compute Cloud）などの仮想サーバーサービス。\n2. **ストレージ**: S3（Simple Storage Service）などのオブジェクトストレージサービス。\n3. **データベース**: RDS（Relational Database Service）などのリレーショナルデータベースサービスやDynamoDBなどのNoSQLデータベースサービス。\n4. **ネットワーク**: VPC（Virtual Private Cloud）などの仮想プライベートクラウドサービス。\n5. **セキュリティ**: IAM（Identity and Access Management）などのアクセス管理サービス。\n6. **開発ツール**: CodeDeploy、CodePipelineなどのアプリケーション開発・デプロイメントサービス。\n7. **機械学習**: SageMakerなどの機械学習サービス。\n\nAWSは、オンデマンドでサービスを利用できるため、従来のITインフラに比べて柔軟性が高く、コスト効率も良いとされています。また、グローバルなデータセンターを持ち、世界中のどこからでもサービスを利用できます。"}  

```

- 気づき・疑問：problem.mdの指示に従っただけなのが影響してはいるが、時間的にはかなり短時間でweb上で動くサービスをデプロイできたということに驚きを感じた。リンクをコピーしてChromeに入力するだけでもアクセスできたため、実際にweb上に公開されているということを実感できた。  
今回の演習については完全に時間不足で、何を行っているのかというのがほとんど終えなかったので、その点が現在の疑問であり後ほど時間を取って再確認したい。  
2026/12/11追記  
課題の期限が12/14までだということに気が付いて課題に取り組んでいる。実行をたくさん繰り返す中で何となくの仕組みをだんだんつかめてきている感じがした。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：problem.mdの指示に従い宿題を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：  
動作：  
　時刻：2026-12-07T06:29:07  
　使ったモデル：us.amazon.nova-lite-v1:0  
　トークン数：5/274  
　実行時間：4473ms
公開範囲：APIやサインアップは、指定されたメールアドレスを持つ人(自分)以外アクセスできない。そのアドレス以外ではログインもサインインもできないため、サービスを全く利用できない。  
構成：CloudFrontにaws_cloudfrontから始まるものが、S3にaws_s3から始まるものが、API Gatewayにaws_api_gatewayから始まるものが、Cognitoにaws_cognitoから始まるものとAPI GatewayとCognitoを繋ぐaws_api_gateway_authorizer.cognitoが、Lambdaにそれ以外のリソース(aws_iam_role.chat_lambdaなど)が対応している。  
月額試算：質問数は利用者500人で一日1回と仮定して500回/日、月30日で15,000回とする。入力単価は1Mあたり0.06USD、出力単価は1Mあたり0.24USDで、入出力トークンは5/274なので、推論の月額は0.9909USDとなる。
- AI ツールを使った箇所と、自分で確かめた範囲：各リソースがどの役割に対応するかについてClaudeに質問し、Plan時のログと照らし合わせ確認した。  
　特に発展1においてQuriはじめAIツールを多用した。AIツールの出力を採用する際は、何をしているのかをまず自分で確認しようとし、不明な場合は出力しているコードがどういう働きをして何を得ようとしているのかであったり、自分の考えとそう家がある際は「これはどうなの？」というように逐一確認しながら利用した。  
また、課題終了後に理解を深める目的で課題の内容と講義内容に関連について質問の壁打ちを行った。
- 気づき・疑問：質問数の想定が少ないのかもしれないが、思ったよりも推論の月額が安価で驚いた。質問の内容が「AWSってなに？」というとても単純なものであったことが関係していると思うので、質問の内容によってどの程度変化するのかという点を疑問に感じた。  
　実装では、index.pyの内容が、lambdaがbedrockを呼び出す際に質問とともに伝わり、AIモデルの出力が調整されるということをtemperatureを通じて確認した。これまでのローカルで動かしていた際と仕組みは似ているなと感じた。  
　発展1では、Lambdaが情報をBedRockに渡すかGemini APIに渡すかで、index.pyであったりlambda.tfに書く内容の書き方が変化するということを確かめられた。この発展1を通じて、講義で説明されていたクラウドでどのように処理がされてAIモデルがブラウザ上で利用可能になっているのかということや、管理者視点でサービスの利用がLogとしてどのように確認できるのか、さらに実装の際のエラーに対してどう粘り強く対処するのかということを身をもって実感することができた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：simplechat/lambda/index.pyのtemperatureで、理由はモデルの出力の変化が大きそうだと考えたから。
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy.
- 変更の前後の結果（同じ質問での違い）：同じ、「AWSについて詳しく教えて」という質問への回答が少し変化した。  
具体的には、最初temperatureが0.7であったときは、AWSの提供するサービスの説明が説明口調であったが、1.0にすると箇条書きに変化した。取り上げるサービスや説明する内容については大きな変化がなかった。
- 戻し方と、戻した結果：git diffで差分を確認し、git restoreで元に戻した。戻して同じ質問をしたが出力は戻らず箇条書きだった。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API、gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：  
　まずブラウザから入力された質問に対して、Cognitoが認証しログイン成功の場合は成功のトークンと一緒に質問をAPI Gatewayに渡し、API Gatewayが検証し質問をLambdaに渡す。LambdaがAPIキーを取得(後述)し、Gemini APIに渡す。Geminiが解答を返し、Lambdaが整え、API Gatewayが出力を返す。
- API キーの渡し方：  
　terraformがSecret ManagerにあるAPIキーのARNを探しLambdaに渡し、ARNからSecrets ManagerでAPIキーを取得する権限を持つLambdaはAPIキーを取得し、質問と一緒にGemini APIに渡す。
- 観測した失敗と、その原因・修正の根拠：  
　非常にたくさんの失敗を犯し、観測された結果としては、ブラウザで質問を入力すると500であったり502のエラーが観測された。  
　原因は非常にたくさんあったが、いくつか取り上げるとすると、BedRock形式をgemini形式に移行しきれていなかったこと(assistant→modelやmessages→contentsなど)や、gemini形式への移行の際に混じったresponse処理において、本文を読むhttp_responseと辞書的に保存するresponse.bodyが混じっていたこと、利用モデルをgemini用に変更するのを忘れたことや変更したモデルが利用できないものだった故都があげられる。  
　修正の根拠としては配布資料、"aws logs tail"で確認したエラー文、CloudWatch Logsのエラー文やQuriの助言で追加し、CloudWatch LogsのLogStreamから確認できる404エラーの本文などを参考とした。
- 動作の結果（Lambda のログなど）：  
　実装と同じく、「AWSについて詳しく教えて」という質問をし、BedRockとは異なり提供するサービスのみではなくAWSを利用する利点にも触れていた。  
　LogStreamには今までにはなかったEND RequestIDという行が含まれていた。LogStreamを確認することで実行が具体的にどのように進んでいたのか、どこでエラーが起きていたのかということを確認できた。また、最後に成功した際のLogが一番負荷が高い呼び出しでなかったことが意外だった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：  
Plan: 0 to add, 1 to change, 1 to destroy.  
model_id = "gemini-3.5-flash-lite" -> "us.amazon.nova-lite-v1:0"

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

- 片付けの状況：後で行う（予定の時期：12/12ごろ）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
