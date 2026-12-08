# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EE1WRM21GR749`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ：

```text
2026-12-08T00:05:20.321000+00:00 2026/12/08/[$LATEST]fbb9a6e43b5c43958bc1bec66491cc8b Using model: us.amazon.nova-lite-v1:0
2026-12-08T00:05:26.126000+00:00 2026/12/08/[$LATEST]fbb9a6e43b5c43958bc1bec66491cc8b Bedrock response: {"output": {"message": {"content": [{"text": "Terraform es una herramienta de código abierto para la construcción, cambio y versión de infraestructura de TI. Desarrollado por HashiCorp, permite a los usuarios definir su infraestructura como código, utilizando un lenguaje de configuración declarativo conocido como HashiCorp Configuration Language (HCL) o JSON. Con Terraform, los equipos de TI pueden gestionar y provisionar recursos de infraestructura de manera segura y eficiente.\n\nA continuación se presentan algunas características clave de Terraform:\n\n1. **Declarativo**: Los usuarios describen la infraestructura deseada en archivos de configuración, y Terraform se encarga de realizar los cambios necesarios para alcanzar ese estado deseado.\n\n2. **Multi-proveedor**: Terraform soporta una amplia variedad de proveedores de servicios en la nube (como AWS, Azure, Google Cloud Platform, etc.), así como servicios SaaS y infraestructura local.\n\n3. **Estado remoto**: Terraform puede almacenar el estado de la infraestructura en un backend remoto y seguro, lo que permite a los equipos colaborar y mantener el estado de la infraestructura de manera consistente.\n\n4. **Módulos reutilizables**: Los usuarios pueden crear y compartir módulos Terraform para encapsular y reutilizar configuraciones de infraestructura.\n\n5. **Gráfico de dependencias**: Terraform genera un gráfico de dependencias que ayuda a visualizar cómo están interconectados los recursos y facilita la planificación de cambios en la infraestructura.\n\n6. **Planificación**: Antes de realizar cambios reales en la infraestructura, Terraform puede mostrar un plan de acción que indica qué se creará, actualizará o eliminará.\n\n7. **Control de versiones**: Al igual que con cualquier otro código, las configuraciones de Terraform pueden almacenarse en un sistema de control de versiones para hacer seguimiento de los cambios y colaborar de manera efectiva.\n\nTerraform es ampliamente utilizado para la automatización de infraestructura, la gestión de la nube, la orquestación de servicios y la implementación continua de infraestructura (CI/CD). Su enfoque basado en código y su capacidad para manejar múltiples proveedores lo convierten en una herramienta valiosa para equipos de DevOps y administradores de sistemas."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 422, "totalTokens": 425, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-08T00:05:26.129000+00:00 2026/12/08/[$LATEST]fbb9a6e43b5c43958bc1bec66491cc8b REPORT RequestId: 49fe8393-0ea1-420e-aeed-7eea76931528	Duration: 7552.66 ms	Billed Duration: 7905 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 351.37 ms
```

- 気づき・疑問：The direct Bedrock test in STEP 1 gave `ThrottlingException` (too many tokens per day) because the account is new, but the app still answered through the course's shared Bedrock role. Without login the API returns 401 from API Gateway, so the Lambda is never called.

## 宿題

- どこまで進んだか：実装
- やったこと：Deployed the app (basic), then changed the model from Nova Lite to Nova Micro, read the plan, applied it, asked the same question, and changed it back. After that I destroyed everything.
- 基礎の記録：
  - 動作: 2026-12-08 00:05 UTC, model `us.amazon.nova-lite-v1:0`, question "que es Terraform", 3 input tokens / 422 output tokens, Lambda duration about 7.6 s (128 MB, 92 MB used).
  - 公開範囲: Anyone can open the CloudFront page, but only the address in `allowed_emails` can sign in. There is no sign-up. The API needs a Cognito token; without it you get 401, so you can't chat or call the Lambda.
  - 構成: Screen = S3 + CloudFront (`aws_s3_bucket.website`, `aws_s3_object.frontend` / `index_html` / `config_js`, `aws_cloudfront_distribution.website`); login = Cognito (`aws_cognito_user_pool.chatbot`, `aws_cognito_user_pool_client.chatbot`, `aws_cognito_user.allowed`); API = API Gateway (`aws_api_gateway_rest_api.chatbot`, `aws_api_gateway_authorizer.cognito`, `aws_api_gateway_method.chat_post`, stage `prod`); logic = Lambda (`aws_lambda_function.chat`, `aws_iam_role.chat_lambda`); answers = Bedrock (permission in `aws_iam_role_policy.chat_lambda_bedrock`); logs = `aws_cloudwatch_log_group.chat_lambda`. `terraform state list` showed 44 entries (36 resources plus data sources).
  - 月額試算: 100 users × 10 questions/day × 20 days = 20,000 questions. Nova Lite is $0.06 per 1M input tokens and $0.24 per 1M output tokens. Per question: 3 × 0.06/1M + 422 × 0.24/1M ≈ $0.000101. Month ≈ 20,000 × 0.000101 ≈ **$2.0**. This is for single questions; in a longer conversation the history is sent again as input, so the input part grows. Lambda, API Gateway, CloudFront, S3 and Logs are extra (before free tier).
- AI ツールを使った箇所と、自分で確かめた範囲：I used Claude to run the commands and draft this file. I logged in to the app myself, asked the questions and read both answers. The numbers come from the plan, apply and log output in `lectures/07/runs/`.
- 気づき・疑問：Nova Micro stopped at the token limit (`stopReason: max_tokens`, 512 tokens) and the answer was cut in the middle of a code example. Nova Lite finished on its own with 422 tokens. A cheaper model may need a larger `maxTokens` or a shorter-answer prompt.

### 実装 の記録

- 変更したところと理由：`terraform.tfvars` `model_id` = `us.amazon.nova-micro-v1:0`. I wanted to see if the cheaper, smaller model is good enough for this chat.
- plan の差分：`Plan: 0 to add, 1 to change, 0 to destroy.` — only `aws_lambda_function.chat` is updated in-place: `MODEL_ID` `"us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"`. No destroy or replace.
- 変更の前後の結果：Same question ("que es Terraform").
  - Lite: 3 in / 422 out tokens, `end_turn`, about 7.6 s, complete answer with 7 points.
  - Micro: 4 in / 512 out tokens, `max_tokens`, about 8.1 s, similar content but cut off in the HCL example.
- 戻し方と、戻した結果：Set `model_id` back to `us.amazon.nova-lite-v1:0` in `terraform.tfvars` (it is not in Git, so by hand), then plan and apply. Plan: `Plan: 0 to add, 1 to change, 0 to destroy.` (`MODEL_ID` micro -> lite), apply `0 added, 1 changed, 0 destroyed`, and `terraform output model_id` shows `us.amazon.nova-lite-v1:0` again.

### 発展1 の記録

- Not done.

### 発展2 の記録

- Not done.

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
