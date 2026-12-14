# Como ver a `gravardadosmurexuruguai` funcionando

Os logs da gravação **não estão chegando no CloudWatch** (o grupo `/aws/lambda/gravardadosmurexuruguai` está vazio; a causa está em investigação). Por isso, use os jeitos abaixo. **Nenhum deles depende do CloudWatch Logs.**

| # | Jeito | O que mostra | Tempo |
|---|---|---|---|
| 1 | **Aba Testar da gravação** | Resultado + log da execução **na tela** | 1 min |
| 2 | **Tabela do DynamoDB** | Status `DELIVERED` + arquivo, tamanho e hash do XML | 2 min |
| 3 | **Gráficos da fila SQS** | Mensagem enviada e consumida | 5 min |
| 4 | **Monitor da Lambda** | Invocações, erros e taxa de êxito | 2 min |
| 5 | **XML no seu computador** | O conteúdo do XML (idêntico ao gerado) | 5 min |

---

## 1. Aba Testar da gravação (o mais direto)

Roda **só a gravação**, com uma mensagem igual à que chega pela fila.

1. Console → **Lambda** → **`gravardadosmurexuruguai`** → aba **Testar**.
2. Marque **Criar novo evento** → **Nome do evento**: `itlup-sqs`.
3. Em **JSON do evento**, apague tudo e cole o conteúdo do arquivo **`evento_teste_gravardados_itlup.json`**.
4. **Salvar** → **Testar**.
5. Aparece o quadro verde **"Executando a função: bem-sucedida"** → clique em **Detalhes**.

**Em "Response", o esperado é:**
```json
{
  "batchItemFailures": [],
  "resultados": [
    {
      "codigo_curva": "6475",
      "status": "ENTREGUE",
      "arquivo": "/tmp/curvas_xml/ITLUP_KLm0_RM01_20261126_v1_20261126T180500Z.xml",
      "tamanho_bytes": 2800,
      "hash": "993470e5cf52513b28fb289e12e9d9f204ca3fccc3465eeb0b9b685dce0b7829",
      "pk": null,
      "sk": null
    }
  ]
}
```

**Logo abaixo, em "Saída do log"**, aparecem as linhas da execução, entre elas:
- `Início da lambda GravarDadosCurvas.`
- **`XML da curva entregue.`** (com `codigo_curva`, `arquivo` e `hash`)
- `Término.` com `total_ok: 1`, `total_erro: 0`

> Essa "Saída do log" vem **direto da execução**, então aparece mesmo com o CloudWatch vazio.
> O `pk`/`sk` vêm `null` porque essa mensagem de teste traz a curva completa (não as chaves da tabela). É normal.
> O `hash` igual a `993470e5...` prova que o XML é **byte a byte** o mesmo do XML de referência do Alex.

---

## 2. Tabela do DynamoDB (o fluxo real: captura → fila → gravação)

1. Rode uma captura na **`obterdadoscurva`** com um `data_inclusao` **novo** (veja o `TESTE_PONTA_A_PONTA_FINAL_DEV.md`).
2. Espere **1 minuto**.
3. Console → **DynamoDB** → **Tabelas** → **`murex-curves-capture-dev`** → **Explorar itens da tabela** → **Executar**.
4. Ache o item com o **PK**/**SK** do resultado da captura.

**A gravação funcionou se o item tiver:**

| Coluna | Valor | Quem grava |
|---|---|---|
| `status` | **`DELIVERED`** | a **gravação**, só **depois** de salvar o XML |
| `deliveredFile` | `/tmp/curvas_xml/<CURVA>_<data>_v1_<timestamp>.xml` | a gravação |
| `deliveredBytes` | tamanho do XML | a gravação |
| `deliveredFileHash` | hash do XML | a gravação |
| `templateSource` | `/var/task/src/curva_template.xml` | a gravação |

> Se o status ficar em `QUEUED`, a gravação não processou. Se ficar em `ERROR`, abra o item e leia o `lastError`.

---

## 3. Gráficos da fila SQS

1. Console → **SQS** → clique no **nome** `murex-curves-queue-dev` (**não** use "Pesquisar mensagens").
2. Aba **Monitoramento** → espere **3 a 5 minutos** depois do teste → atualizar (↻).
3. No horário do teste (**UTC = Brasília + 3h**):
   - **Número de mensagens enviadas** subiu → a captura mandou;
   - **Número de mensagens excluídas** subiu **igual** → **a gravação processou com sucesso** e apagou a mensagem.
4. **SQS** → lista de filas → **`murex-curves-queue-dev-dlq`** → **Mensagens disponíveis = 0**.

> O gatilho está com "Relatar falhas de itens em lote", então a mensagem **só é excluída se a gravação deu certo**.

---

## 4. Monitor da Lambda

1. **Lambda** → **`gravardadosmurexuruguai`** → aba **Monitor**.
2. Gráficos (horário em UTC):
   - **Invocações**: tem ponto no horário do teste → a Lambda foi chamada;
   - **Contagem de erros e taxa de êxito**: **Erros = 0** e **Taxa de êxito = 100%**.

> A taxa de êxito sozinha não basta (erro de configuração Murex também conta como "êxito" para o gráfico). Use junto com o 2 ou o 3.

---

## 5. Ver o conteúdo do XML

O XML fica no `/tmp` da Lambda e **não dá para baixar** (é apagado no fim da execução). Para ver o conteúdo, gere o **mesmo XML** no seu computador a partir do item do DynamoDB: siga o **`VER_XML_DA_CURVA.md`** (script `ferramentas/gerar_xml_local.py`). Se o `bytes` e o `sha256` baterem com o `deliveredBytes` e o `deliveredFileHash` do item, é o mesmo arquivo.

---

## Pendente: logs no CloudWatch

Para descobrir por que o grupo está vazio:
**Lambda** → **`gravardadosmurexuruguai`** → **Configuração** → **Ferramentas de monitoramento e operações** → seção **Configuração de registro em log** → print de:
- **Grupo de logs**
- **Formato do log**
- **Nível de log do aplicativo**
- **Nível de log do sistema**

Faça o mesmo na **`obterdadoscurva`** e compare.
