# Ver o XML gerado (no S3) e os próximos passos

**Situação:** a captura e a gravação funcionam de ponta a ponta em DEV (`DELIVERED` na tabela, `ENTREGUE` no teste da gravação). O XML ainda vai para o `/tmp` da Lambda, que é temporário e não dá para baixar.

**Ideia:** criar **um bucket S3 de DEV para as curvas** e usar o mesmo bucket para duas coisas:
1. **`saida/`**: a gravação salva o XML aqui (`DESTINO = s3`), e dá para **baixar e abrir** o arquivo;
2. **`templates/`**: o template do Murex sai do código e passa a ser lido do bucket, que é o que o guia pede.

O código **já suporta as duas coisas**, sem deploy: é só criar o bucket e mudar variáveis no console.
A policy da gravação já tem `s3:GetObject`, `s3:PutObject` e `kms:GenerateDataKey`/`kms:Decrypt`.

| Parte | O quê | Depende de |
|---|---|---|
| **1** | Criar o bucket de DEV | Você (avisar o Well) |
| **2** | Gravar o XML no S3 e **baixar** | Parte 1 |
| **3** | Ler o template do S3 | Parte 1 |
| **4** | Passar para o tfvars | Partes 2 e 3 validadas |
| **5** | EFS do Murex (destino final) | Well |
| **6** | HOM + teste do Kafka | Você + Iago |

> Se o Well já tiver indicado um bucket (por exemplo, o de templates do fluxo de preços), **pule a Parte 1** e use o nome dele nas Partes 2 e 3.

---

## PARTE 1: Criar o bucket de DEV

1. Console → **S3** → **Criar bucket**.
2. **Tipo de bucket**: **Uso geral**.
3. **Nome do bucket**: `mx3-murex-curvas-dev-338890946726`
   > O nome de bucket é único no mundo todo. O número da conta no final evita conflito.
4. **Propriedade de objetos**: **ACLs desabilitadas** (padrão).
5. **Configurações de bloqueio do acesso público**: **Bloquear todo o acesso público** marcado (padrão).
6. **Versionamento de bucket**: **Ativar**.
7. **Criptografia padrão**: **Criptografia do lado do servidor com chaves gerenciadas pelo Amazon S3 (SSE-S3)** (padrão).
8. **Tags** → **Adicionar tag**:
   - `sigla` = `mx3`
   - `produto` = `Tesourariamurex`
   - `jornada` = `integracao-curvas`
9. **Criar bucket**.
10. **Conferir:** o bucket aparece na lista.

> **Se der erro ao criar** (`AccessDenied` ou bloqueio de política da empresa): seu perfil não pode criar bucket. Peça ao Well.

**Mensagem para o Well:**
> Well, criei pelo console o bucket `mx3-murex-curvas-dev-338890946726` em DEV (privado, versionado, SSE-S3), para a Lambda de gravação salvar os XMLs das curvas (`saida/`) e ler o template (`templates/`) enquanto o EFS não fica pronto. Tudo bem? Se preferir usar outro bucket (por exemplo, o de templates dos preços), eu aponto para ele.

---

## PARTE 2: Gravar o XML no S3 e baixar

### 2.1. Mudar as variáveis da gravação
1. **Lambda** → **`gravardadosmurexuruguai`** → **Configuração** → **Variáveis de ambiente** → **Editar**.
2. Ajuste ou adicione:

| Chave | Valor |
|---|---|
| `DESTINO` | `s3` |
| `SAIDA_BUCKET` | `mx3-murex-curvas-dev-338890946726` |
| `SAIDA_PREFIX` | `saida/dev/` |

3. **Salvar**.

### 2.2. Testar
1. Aba **Testar** → selecione o evento **`itlup-sqs-ok`** (o do `evento_teste_gravardados_itlup.json`) → **Testar**.
2. O esperado em **Response**:
   - `"status": "ENTREGUE"`
   - `"arquivo": "s3://mx3-murex-curvas-dev-338890946726/saida/dev/ITLUP_KLm0_RM01_20261126_v1_20261126T180500Z.xml"`
3. Na **Saída do log**, as linhas **"XML gravado no S3."** e **"XML da curva entregue."**.

### 2.3. Baixar e abrir o XML
1. **S3** → **`mx3-murex-curvas-dev-338890946726`** → pasta **`saida/`** → **`dev/`**.
2. Clique no arquivo **`ITLUP_KLm0_RM01_20261126_v1_20261126T180500Z.xml`** → **Baixar**.
3. Abra no **Bloco de Notas** ou no navegador.

**O que conferir no XML:**
- `rtsh:currency` = `UYU`, `rtsh:type` = `Dep.Gen.` e `rtsh:generator` = `UYU ITLUP CURVE`
- um `rtsh:maturity` por vértice: `O/N`, `1M`, `2M`, `3M`, `6M`, `1Y`, `2Y`...
- `mp:ask` e `mp:bid` com a **taxa em %**, por exemplo **`6.25`** no `1Y` (igual ao XML de referência do Alex)

### 2.4. Pelo fluxo real (captura → fila → gravação)
1. Rode uma captura na **`obterdadoscurva`** com um `data_inclusao` **novo** (CUI ou USD, 10/12).
2. Espere 1 minuto → **S3** → `saida/dev/` → atualizar → aparece o XML da curva → **Baixar**.
3. **DynamoDB** → o item → `deliveredFile` = `s3://.../saida/dev/<CURVA>_...xml`, com `status` = **`DELIVERED`**.

> **Atenção:** a mesma versão de curva **não sobrescreve** um arquivo diferente já existente. Para cada teste novo, use um `data_inclusao` novo.

---

## PARTE 3: Ler o template do S3

### 3.1. Subir o template
1. **S3** → **`mx3-murex-curvas-dev-338890946726`** → **Criar pasta** → `templates` → dentro dela, crie as pastas `dev` → `BASE` → `curva` → `v1`.
   O caminho final é: `templates/dev/BASE/curva/v1/`
2. Dentro de `v1/`: **Carregar** → **Adicionar arquivos** → escolha o **`app/src/curva_template.xml`** do repo da gravação.
   > Suba **direto do Explorador de Arquivos**. Não abra nem salve no VS Code antes.
3. **Carregar**.
4. **Conferir:** o objeto `templates/dev/BASE/curva/v1/curva_template.xml` existe.

### 3.2. Apontar a gravação para o template
**Lambda** → **`gravardadosmurexuruguai`** → **Configuração** → **Variáveis de ambiente** → **Editar**:

| Chave | Valor |
|---|---|
| `TEMPLATES_BUCKET` | `mx3-murex-curvas-dev-338890946726` |
| `TEMPLATES_PREFIX` | `templates/dev/BASE/curva/v1/` |
| `TEMPLATE_CURVA` | `curva_template.xml` |

**Salvar.**

### 3.3. Testar
Rode uma captura nova (CUI ou USD com um `data_inclusao` novo) → espere 1 minuto → **DynamoDB** → o item:

| Coluna | Esperado |
|---|---|
| `status` | **`DELIVERED`** |
| `templateSource` | **`s3://mx3-murex-curvas-dev-338890946726/templates/dev/BASE/curva/v1/curva_template.xml`** ✅ |
| `deliveredFile` | `s3://mx3-murex-curvas-dev-338890946726/saida/dev/...xml` |

> Antes, o `templateSource` mostrava `/var/task/src/curva_template.xml` (o template de dentro do código).

---

## PARTE 4: Passar para o tfvars (para não perder no próximo deploy)

Repo da **gravação** → branch `feature/bucket-curvas-dev` (a partir da `develop`) → **tfvars de DEV**, dentro das variáveis de ambiente:

```hcl
"DESTINO"          = "s3",
"SAIDA_BUCKET"     = "mx3-murex-curvas-dev-338890946726",
"SAIDA_PREFIX"     = "saida/dev/",
"TEMPLATES_BUCKET" = "mx3-murex-curvas-dev-338890946726",
"TEMPLATES_PREFIX" = "templates/dev/BASE/curva/v1/",
"TEMPLATE_CURVA"   = "curva_template.xml",
```

> Se o tfvars tiver `"SAIDA_DIR" = "/tmp/curvas_xml"`, pode deixar: com `DESTINO = s3`, ele é ignorado.

Testes → commit → PR para a `develop` → merge → deploy → conferir as variáveis no console.

---

## PARTE 5: EFS do Murex (destino final)

O S3 é **provisório**, para conseguirmos ver o XML. O destino final do guia é o **Murex EFS**, onde o Murex lê os arquivos.
Depende do Well: file system, access point, caminho da pasta, mount target na VPC-PRODUCT/1b, security group (porta 2049) e permissão de EFS na policy.
Siga a **Parte B** do `BUCKET_TEMPLATES_E_EFS_MUREX.md`. Quando ligar, troque só:

| Chave | Valor |
|---|---|
| `DESTINO` | `efs` |
| `SAIDA_DIR` | `/mnt/murex/<pasta do Murex>` |

O template continua vindo do S3 (Parte 3).

---

## PARTE 6: HOM + teste do Kafka (em paralelo, não depende de ninguém)

1. Filas `murex-curves-queue-hom` + `murex-curves-queue-hom-dlq`
2. Tabela `murex-curves-capture-hom` (mesma configuração da de DEV)
3. Credencial HOM no `InfraSecretsMX3` da conta de HOM
4. Bucket de HOM (mesmo padrão da Parte 1, com o número da conta de HOM)
5. tfvars de HOM das duas Lambdas
6. Sigla-App + TAAC liberados para promover
7. Com tudo em HOM, combinar com o **Iago** a publicação no **tópico Kafka** → validar o fluxo **assíncrono**, que nunca foi testado

> Posso montar o README de HOM no mesmo formato quando você quiser começar.

---

## Se der erro

| Onde | O que aparece | O que fazer |
|---|---|---|
| Parte 1 | `AccessDenied` ao criar o bucket | Pedir o bucket ao Well |
| 2.2 | `AccessDenied` em `PutObject` | A policy ou a KMS bloqueando: print → Well |
| 2.2 | `NoSuchBucket` | Conferir o nome do `SAIDA_BUCKET` |
| 2.2 / 2.4 | `arquivo já existe com conteúdo diferente` | Usar um `data_inclusao` novo |
| 3.3 | `NoSuchKey` | O `TEMPLATES_PREFIX` sem a `/` final, ou o nome do arquivo diferente |
| 3.3 | `o template deve ter exatamente uma palavra-chave 'dadoslambda'` | O template foi alterado: suba de novo o arquivo do repo |
| 3.3 | `templateSource` continua `/var/task/...` | O `TEMPLATES_BUCKET` está vazio ou não foi salvo |

---

## Checklist

- [ ] Parte 1: bucket criado (ou indicado pelo Well) e o Well avisado
- [ ] Parte 2: XML baixado do S3 e aberto (taxa `6.25` no `1Y` da ITLUP)
- [ ] Parte 3: `templateSource` = `s3://...`
- [ ] Parte 4: variáveis no tfvars de DEV (PR + deploy)
- [ ] Parte 5: EFS (quando o Well responder)
- [ ] Parte 6: HOM + Kafka
