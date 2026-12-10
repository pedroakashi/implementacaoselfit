# Preencher todos os campos com (Obrigatorio)

project:
  language: python

build:
  python-version: '3.12'      # Default: '3.11'. Versao que o projeto sera buildado
  working-directory: 'app'    # Default: '.'. Pasta onde se encontra o projeto e os comandos serão executados a partir dela
  architecture: 'x64'         # Default: 'x64'. Arquitetura a qual será feito o build. Opções: x64, x86 e arm64.
  requirement-path: 'requirements.txt'

test:
  working-directory: 'app'
  requirement-path: 'requirements-tests.txt'

publish:
  exclude-folder-or-file: 'off' # Informe o nome do(s) arquivo(s) ou diretório(s) caso desejar excluí-lo(s) do empacotamento
  deploy-only: '.'
  copy-all-dependency: true
  install-dependency-path: '.'

infra:
  terraform:
    version: "1.5.7"            # Versão do Terraform a ser utilizada
    working-directory: 'infra/' # Obrigatorio informar o Path de infraestrutura
    aws-statefile-acl: "private"
    aws-s3-data-retention: 0
    aws-s3-data-classification: "Interna"
    aws-tech-team-email: "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    aws-owner-contact-email: "CRTRTProdOpsNovosProdutos@correio.itau.com.br"
    destroy: "false"

deploy:
  aws:
    dev:
      account: "338890946726"   # Tesourariamurex-dev
      region:  "sa-east-1"
    hom:
      account: "494148151653"   # Tesourariamurex-hom
      region:  "sa-east-1"
    prod:
      account: "140871378767"   # Tesourariamurex-prod
      region:  "sa-east-1"

quality:
  sonar:
    language: python            # A linguagem que será feita a análise de código
    working-directory: 'app'    # O path que se encontra o projeto
    projectPropertiesPath: ''   # O path que se encontra o arquivo sonar-project.properties
    parameters: ''              # Parametros adicionais para o build Ex. -Dsonar.projectKey=myproject

security:
  fortify:
    environment-analyse: 'public_cloud' # Default: 'private_cloud'. Associado a instancia do fortify (Obrigatorio)
    sigla-app: 'MX3-L1001'              # Sigla app cadastrada no BOH (Obrigatorio) - trocar quando o El passar a do repositório
    sigla: 'MX3'                        # Sigla cadastrada no BOH (Obrigatorio)
    nome-aws: 'AWS_APP'                 # TROCAR: copiar o nome-aws do .iupipes.yml da obterdadospreco (Obrigatorio)
    produto-aws: 'Tesourariamurex'      # Nome da conta AWS (Obrigatorio)

taac:
  dev:
    failOnError: false ##Em caso de teste com falha, o step do taac apresenta erro(fica vermelho)
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL" ##Tipo de maquina codebuild provisionado para executar o teste
  hom:
    failOnError: false
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL"

p4all:
  dev:
    failOnError: false ##Em caso de teste com falha, o step do Performance4All apresenta erro (fica vermelho)
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL" ##Tipo de máquina codebuild provisionado para executar o teste
  hom:
    failOnError: false
    codebuild:
      computeType: "BUILD_GENERAL1_SMALL"
