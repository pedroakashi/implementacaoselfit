#################################################################################
# Configurações básicas do recurso no ambiente de Homologação
#################################################################################
availability_zones = ["sa-east-1b", "sa-east-1c"]   # CONFERIR: em HOM a 1a pode ter IP; ver as zonas da obterdadospreco
function_name      = "obterdadoscurva"
runtime            = "python3.12"
handler            = "lambda_function.lambda_handler"
description        = "Captura de curvas IM8 para o Murex Uruguai"
account_name       = "Tesourariamurex"               # CONFERIR com o tfvars de HOM da obterdadospreco
environment_variables = {
  "ENVIRONMENT"         = "HOM",
  "VALIDATE"            = "TRUE",
  "AWS_REGION_NAME"     = "sa-east-1",
  "SECRET_MANAGER_NAME" = "InfraSecretsMX3",
  "AWS_LAMBDA_CLIENT_ID" = "CLIENT_ID_LAMBDA_OBTER_DADOS_CURVA",
  "AWS_LAMBDA_SECRET_ID" = "SECRET_ID_LAMBDA_OBTER_DADOS_CURVA",
  "URLSts"              = "<URL DO STS DE HOM>",     # CONFERIR: copiar o URLSts do tfvars de HOM da obterdadospreco
  "URL_IM8_CURVAS"      = "https://curvas-v1-distribuiprecoscorporativos.api-sp.hom.aws.cloud.ihf",
  "CA_CERT_PATH"        = "/opt/certs/ca_bundle.crt",
  "FILA_CURVAS_URL"     = "https://sqs.sa-east-1.amazonaws.com/494148151653/murex-curves-queue-hom",
  "TABLE_NAME"          = "",
  "CURVAS_PERMITIDAS"   = "",
  "LOG_JSON"            = "true"
}
owner_team_email = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
tech_team_email  = "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
squad_id         = "Plataforma Offshore"
sigla            = "mx3"
