# Teste ponta a ponta em DEV: captura → fila → gravação

Fluxo testado:

**evento ITLUP → `obterdadoscurva` → SQS `murex-curves-queue-dev` → `gravardadosmurexuruguai` → XML**

Tempo total: cerca de 15 minutos. Faça os passos **na ordem**, sem pular.

> Regra do teste: **nunca** clique em "Pesquisar mensagens" na fila principal (`murex-curves-queue-dev`). Isso tira a mensagem da Lambda e, depois de 3 vezes, ela vai para a DLQ. Na fila principal, olhe só os números.

---

## PASSO 0: Preparar (uma vez, antes de começar)

### 0.1. Conferir a layer do CA na captura
1. Console AWS → barra de pesquisa do topo → digite **Lambda** → clique em **Lambda**.
2. Clique em **`obterdadoscurva`**.
3. Aba **Código** → role até o fim da página → seção **Camadas**.
4. Tem que aparecer **`cloudsec-itau-ca-bundle-lambda-layer`**.
   - Se **não** aparecer: clique em **Adicionar uma camada** → marque **Especificar um ARN** → cole
     `arn:aws:lambda:sa-east-1:984688426935:layer:cloudsec-itau-ca-bundle-lambda-layer:15`
     → **Verificar** → **Adicionar**.

### 0.2. Conferir o gatilho da gravação
1. Volte para **Lambda** → clique em **`gravardadosmurexuruguai`**.
2. Aba **Configuração** → menu da esquerda **Gatilhos**.
3. Tem que aparecer **SQS: murex-curves-queue-dev**, com estado **Habilitado**.

### 0.3. Zerar a DLQ
1. Console → pesquise **SQS** → clique em **Simple Queue Service**.
2. Na lista, clique em **`murex-curves-queue-dev-dlq`**.
3. Botão **Limpar** (canto superior direito) → digite o texto que o console pedir → **Limpar**.
4. Espere **1 minuto** → clique em **atualizar** (ícone ↻).
5. Confira: **Mensagens disponíveis = 0**.

### 0.4. Anotar o estado da fila principal
1. Volte para a lista de filas → **não clique** na `murex-curves-queue-dev`, só olhe a linha dela.
2. Anote as colunas **Mensagens disponíveis** e **Mensagens em andamento**. O esperado é **0 e 0**.

### 0.5. Anotar o horário
Anote o horário exato em que você vai começar o Passo 1, por exemplo **14:10**. Em UTC são **+3 horas** (17:10 UTC). Vai precisar dele no Passo 4.

---

## PASSO 1: Disparar a captura

1. **Lambda** → **`obterdadoscurva`** → aba **Testar**.
2. Marque **Criar novo evento**.
3. **Nome do evento**: `ponta-a-ponta-itlup`
4. **Configurações de compartilhamento de eventos**: **Privado**.
5. Em **JSON do evento**, apague tudo e cole **exatamente** isto:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6475",
        "nome_curva": "ITLUP_KLm0_RM01",
        "data_liberacao": "20261210",
        "data_inclusao": "2026-12-10T21:00:00Z"
      }
    }
  }
]
```

6. Clique em **Salvar** → depois em **Testar**. O tipo de invocação pode ficar no padrão, **Síncrono**.

### O que tem que aparecer
Quadro verde **"Executando a função: êxito"** → clique em **Detalhes**. No JSON de resultado:

| Campo | Valor esperado |
|---|---|
| `correlation_id` (no topo) | um código como `5d335766-f5a9-11f1-...` → **ANOTE** |
| `resultados[0].status` | `"CAPTURADA"` |
| `resultados[0].total_pilares` | `16` |
| `resultados[0].enviada_fila` | `true` |

**Se aparecer outra coisa:**

| Resultado | Causa | O que fazer |
|---|---|---|
| Erro com `ca_bundle.crt` ou SSL | A layer do CA saiu | Volte ao **0.1** |
| `"status": "ERRO"` com "sem pontos" ou "HTTP 204" | O IM8 não tem a curva nessa data | Troque `20261210` por `20261209` e teste de novo |
| `"enviada_fila": false` | Falha ao mandar para a SQS | Print do resultado |

---

## PASSO 2: Ver a mensagem passando pela fila

Faça logo depois do Passo 1.

1. **SQS** → lista de filas → olhe a linha **`murex-curves-queue-dev`**. **Não clique nela.**
2. Clique em **atualizar** (↻) algumas vezes durante cerca de 30 segundos.
3. O esperado:
   - **Mensagens disponíveis** pode subir para 1 por alguns segundos e **volta para 0**.
   - **Mensagens em andamento** pode mostrar 1 rapidamente e **volta para 0**.

Se a mensagem ficar **parada em "Mensagens disponíveis" por mais de 1 minuto**, a gravação não está consumindo. Volte ao **0.2** (gatilho).

---

## PASSO 3: Confirmar que a gravação não falhou

Espere **3 minutos** depois do Passo 1.

1. **SQS** → lista de filas → olhe a linha **`murex-curves-queue-dev-dlq`** → atualizar (↻).
2. O esperado: **Mensagens disponíveis = 0**.
   - **0:** a gravação processou com sucesso. ✅
   - **1 ou mais:** a gravação falhou com a curva. Vá para "Se a DLQ encheu", no fim deste guia.

---

## PASSO 4: Ver o log da gravação (a prova do XML)

1. Console → pesquise **CloudWatch** → clique em **CloudWatch**.
2. Menu da esquerda → **Logs** → **Logs Insights** (pode abrir como **Log Analytics**, é a mesma coisa).
3. Em **Escopo da consulta**:
   - O chip **Grupo de logs** tem que ser **`/aws/lambda/gravardadosmurexuruguai`**. Se não for, clique em **Pesquise para adicionar um filtro** e selecione esse grupo.
   - Se houver um chip **Classe de log = Essentials...**, **remova** clicando no **x** dele.
4. **Período** (canto superior direito): clique em **1h**.
   Se o Passo 1 foi há mais de 1 hora, clique em **3h**.
5. Na caixa de código, **apague tudo** e cole:

```
fields @timestamp, @message
| filter @message like /entregue/
| sort @timestamp desc
| limit 20
```

6. Clique em **Executar** (ou **Ctrl + Enter**).

### O que tem que aparecer
Uma linha **"XML da curva entregue."**. Clique na setinha **▸** para abrir e confira:

| Campo | Valor esperado |
|---|---|
| `codigo_curva` | `6475` |
| `correlation_id` | **o mesmo** que você anotou no Passo 1 |
| `arquivo` | `/tmp/curvas_xml/ITLUP_KLm0_RM01_20261210_v1_20261210T210000Z.xml` |
| `tamanho_bytes` | um número, por volta de 3.000 |

**Correlation ID igual nas duas Lambdas = fluxo validado de ponta a ponta. ✅** Tire um print dessa linha como evidência.

### Se vier "Sem resultados"
1. Confira se o **Bytes estimados escaneados** está em **0 B**. Se estiver, a consulta não leu nada:
   - Confirme que o chip **Classe de log** foi removido.
   - Confirme o período: ele tem que **cobrir o horário do Passo 1**, em UTC (horário de Brasília + 3h).
2. Se mesmo assim der 0 B, confira o grupo de logs da Lambda:
   **Lambda** → **`gravardadosmurexuruguai`** → **Configuração** → **Ferramentas de monitoramento e operações** → **Configuração de registro em log** → anote o **Grupo de logs CloudWatch** → use **esse** nome no chip do item 3.

---

## PASSO 5 (opcional): Ver o log da captura

Igual ao Passo 4, mas com o grupo **`/aws/lambda/obterdadoscurva`** e a consulta:

```
fields @timestamp, @message
| filter @message like /capturada|enviada/
| sort @timestamp desc
| limit 20
```

O esperado são as linhas **"Curva capturada."** e **"Mensagem enviada para a fila de curvas."**, com o mesmo `correlation_id`.

---

## Teste rápido só da gravação (sem a captura)

Use quando quiser testar só a `gravardadosmurexuruguai`.

1. **Lambda** → **`gravardadosmurexuruguai`** → **Testar** → **Criar novo evento** → nome `itlup-sqs`.
2. Cole o conteúdo do arquivo **`evento_teste_gravardados_itlup.json`** → **Salvar** → **Testar**.
3. O esperado, em **Detalhes**:
   - `"status": "ENTREGUE"`
   - `"batchItemFailures": []`
   - na **Saída do log**: a linha **"XML da curva entregue."**

---

## Se a DLQ encheu (Passo 3 com 1 ou mais)

1. **SQS** → clique em **`murex-curves-queue-dev-dlq`** → **Enviar e receber mensagens** → **Pesquisar mensagens**. Na DLQ pode, porque ela não alimenta nenhuma Lambda.
2. Clique no **ID** da mensagem → aba **Corpo** → print.
3. Rode o Passo 4 trocando a consulta por:

```
fields @timestamp, @message
| filter @message like /Falha|rro/
| sort @timestamp desc
| limit 20
```

4. Mande os dois prints (o corpo da mensagem e a linha de erro).

| Erro no log | Causa | O que fazer |
|---|---|---|
| `sem configuração Murex` | Curva fora do `curvas_murex_dev_teste.json` | Conferir o `CURVAS_MUREX_CONFIG` nas variáveis de ambiente da gravação |
| `mensagem com chaves do DynamoDB, mas TABLE_NAME não está configurada` | A captura está com `TABLE_NAME` e a gravação não | Colocar o mesmo `TABLE_NAME` na gravação |
| `arquivo já existe com conteúdo diferente` | Mesmo evento reenviado com pontos diferentes | Trocar o horário do `data_inclusao` no evento do Passo 1 |

---

## Checklist final

- [ ] Passo 1: `CAPTURADA`, 16 pilares, `enviada_fila: true`, correlation_id anotado
- [ ] Passo 2: fila principal voltou para 0
- [ ] Passo 3: DLQ em 0 depois de 3 minutos
- [ ] Passo 4: linha "XML da curva entregue." com o **mesmo** correlation_id (print)

Os 4 marcados: **fluxo validado em DEV.**
