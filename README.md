# Teste ponta a ponta em DEV: versão final (taxa + DynamoDB + configuração Murex)

Versão em DEV:
- **`obterdadoscurva`**: taxa nos pilares + DynamoDB (`TABLE_NAME`, `TTL_DIAS`, `CAPITALIZACAO`)
- **`gravardadosmurexuruguai`**: DynamoDB (`TABLE_NAME`) + `curvas_murex_dev_teste.json` com ITLUP, CUI e USD_KLm0

Fluxo testado:

**evento → captura (IM8 + taxa) → DynamoDB → SQS (só as chaves) → gravação (lê do DynamoDB) → XML → status `DELIVERED`**

| Teste | O que prova | Resultado esperado |
|---|---|---|
| **T1**: CUI 10/12 | A correção da configuração Murex + o fluxo completo | `DELIVERED` |
| **T2**: USD_KLm0 10/12 | Curva grande (66 pilares) | `DELIVERED` |
| **T3**: repetir o T1 igual | Evento repetido | `DUPLICADA`, sem novo item |
| **T4**: CUI 10/12 com outro horário | Republicação com os mesmos pontos | `DUPLICADA` + item `DUPLICATE` |

> **Regras:**
> - Na fila principal (`murex-curves-queue-dev`), **nunca** use **Pesquisar mensagens**: só olhe os números e os gráficos.
> - Cada `data_inclusao` funciona **uma vez**. Use exatamente os horários deste guia.
> - Os gráficos e os logs mostram o horário em **UTC** (horário de Brasília **+3h**).

---

## PASSO 0: Preparar (antes dos testes)

### 0.1. Layer do CA na captura
1. Console → **Lambda** → **`obterdadoscurva`** → aba **Código** → role até **Camadas**.
2. Tem que aparecer **`cloudsec-itau-ca-bundle-lambda-layer`**, versão **15**.
3. Se não aparecer: **Adicionar uma camada** → **Especificar um ARN** → cole
   ```
   arn:aws:lambda:sa-east-1:984688426935:layer:cloudsec-itau-ca-bundle-lambda-layer:15
   ```
   → **Verificar** → **Adicionar**.

### 0.2. Variáveis da captura
**`obterdadoscurva`** → **Configuração** → **Variáveis de ambiente**:

| Chave | Valor |
|---|---|
| `TABLE_NAME` | `murex-curves-capture-dev` |
| `TTL_DIAS` | `90` |
| `CAPITALIZACAO` | `exponencial` |

### 0.3. Variáveis e gatilho da gravação
**`gravardadosmurexuruguai`** → **Configuração** → **Variáveis de ambiente**:

| Chave | Valor |
|---|---|
| `TABLE_NAME` | `murex-curves-capture-dev` |
| `CURVAS_MUREX_CONFIG` | `curvas_murex_dev_teste.json` |
| `DESTINO` | `local` |

Depois, no menu da esquerda → **Gatilhos** → tem que aparecer **SQS: murex-curves-queue-dev** com **state: Enabled**.

### 0.4. Zerar a DLQ
1. Console → **SQS** → clique em **`murex-curves-queue-dev-dlq`**.
2. Botão **Limpar** → digite o texto de confirmação → **Limpar**.
3. Espere **1 minuto** → atualize (↻) → **Mensagens disponíveis = 0**.

> A mensagem antiga da CUI (que falhou às 14:05 UTC) vai junto. Tudo bem: o T1 testa a CUI de novo.

### 0.5. Anotar o horário de início
Anote a hora local em que vai começar o T1, por exemplo **12:45** (= **15:45 UTC**).

---

## T1: CUI 10/12 (fluxo completo)

### T1.1. Disparar
1. **Lambda** → **`obterdadoscurva`** → aba **Testar** → marque **Criar novo evento**.
2. **Nome do evento**: `t1-cui-1012`
3. Em **JSON do evento**, apague tudo e cole:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6453",
        "nome_curva": "CUI_KLm0_RM01",
        "data_liberacao": "20261210",
        "data_inclusao": "2026-12-14T16:00:00Z"
      }
    }
  }
]
```

4. **Salvar** → **Testar** → abra **Detalhes**.

### T1.2. Resultado esperado da captura

| Campo | Valor esperado |
|---|---|
| `correlation_id` (no topo) | **anote** |
| `resultados[0].status` | `"CAPTURADA"` |
| `resultados[0].convencao_prazo` | `"DC - 360"` |
| `resultados[0].total_pilares` | `17` |
| `resultados[0].enviada_fila` | `true` |
| `resultados[0].pk` | `"CURVE#6453#20261210"` |
| `resultados[0].sk` | `"EVENT#2026-12-14T16:00:00Z"` |
| `resultados[0].mensagem_sqs` | só `correlation_id`, `pk`, `sk` e `curva` (**sem** `pilares`) |

### T1.3. Conferir na tabela
Espere **1 minuto**.
1. Console → **DynamoDB** → **Tabelas** → **`murex-curves-capture-dev`** → **Explorar itens da tabela** → **Executar**.
2. Ache **PK** `CURVE#6453#20261210` / **SK** `EVENT#2026-12-14T16:00:00Z`:

| Coluna | Valor esperado |
|---|---|
| `status` | **`DELIVERED`** ✅ |
| `correlationId` | o mesmo anotado no T1.2 |
| `totalPillars` | `17` |
| `deliveredFile` | `/tmp/curvas_xml/CUI_KLm0_RM01_20261210_v1_20261214T160000Z.xml` |
| `deliveredBytes` | um número |
| `deliveredFileHash` | um hash |
| `ttl` | um número (a expiração, daqui a 90 dias) |
| `lastError` | vazio |

3. Clique no item → **`pillars`** → abra um pilar → tem que ter: `data_vencimento`, `dias_corridos`, `dias_uteis`, `pu`, `fator` e **`taxa`**.
4. **📸 Print 1:** o item `DELIVERED`. **📸 Print 2:** um pilar com a `taxa`.

---

## T2: USD_KLm0 10/12 (curva grande)

1. **`obterdadoscurva`** → **Testar** → **Criar novo evento** → nome `t2-usd-1012`.
2. Cole:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "2305",
        "nome_curva": "USD_KLm0_RM01",
        "data_liberacao": "20261210",
        "data_inclusao": "2026-12-14T16:05:00Z"
      }
    }
  }
]
```

3. **Salvar** → **Testar** → esperado: `"CAPTURADA"`, `total_pilares` = **66**, `enviada_fila` = `true`.
4. Espere **1 minuto** → tabela → **Executar** → **PK** `CURVE#2305#20261210` / **SK** `EVENT#2026-12-14T16:05:00Z` → **`DELIVERED`** ✅
5. **📸 Print 3:** o item `DELIVERED` da USD.

---

## T3: Evento repetido (o mesmo evento do T1)

1. **`obterdadoscurva`** → **Testar** → no seletor de eventos, escolha **`t1-cui-1012`** (não mude nada) → **Testar**.
2. Esperado: `"status": "DUPLICADA"`, com o **mesmo** `sk` do T1 (`EVENT#2026-12-14T16:00:00Z`).
3. Tabela → **Executar** → **não** aparece item novo da CUI. O item do T1 continua `DELIVERED`.

---

## T4: Republicação com os mesmos pontos (CUI com outro horário)

1. **`obterdadoscurva`** → **Testar** → **Criar novo evento** → nome `t4-cui-1012-repub`.
2. Cole:

```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6453",
        "nome_curva": "CUI_KLm0_RM01",
        "data_liberacao": "20261210",
        "data_inclusao": "2026-12-14T16:10:00Z"
      }
    }
  }
]
```

3. **Salvar** → **Testar** → esperado: `"status": "DUPLICADA"`, agora com o **novo** `sk` (`EVENT#2026-12-14T16:10:00Z`).
4. Tabela → **Executar** → item **PK** `CURVE#6453#20261210` / **SK** `EVENT#2026-12-14T16:10:00Z`:

| Coluna | Valor esperado |
|---|---|
| `status` | **`DUPLICATE`** |
| `duplicateOf` | `EVENT#2026-12-14T16:00:00Z` (o item entregue no T1) |
| `payloadHash` | igual ao do item do T1 |

> **T3 x T4:** no T3 é o **mesmo evento** (nem busca no IM8). No T4 é um **evento novo**: a captura busca no IM8, vê que os pontos são idênticos aos de uma versão já entregue e **não reenvia** para o Murex.

---

## PASSO 5: Conferir a fila e a DLQ

Espere **3 a 5 minutos** depois do T4.

### 5.1. Gráficos da fila principal
1. **SQS** → clique no **nome** `murex-curves-queue-dev` → aba **Monitoramento** → atualize (↻).
2. No horário dos testes (UTC):

| Gráfico | Esperado |
|---|---|
| **Número de mensagens enviadas** | subiu **2** (T1 e T2; T3 e T4 não enviam) |
| **Número de mensagens excluídas** | subiu **2** (a gravação processou as duas) |
| **Número aproximado de mensagens visíveis** | **0** |

### 5.2. DLQ
**SQS** → lista de filas → linha **`murex-curves-queue-dev-dlq`** → **Mensagens disponíveis = 0** ✅

---

## PASSO 6: Log da gravação (evidência do XML)

1. Console → **CloudWatch** → menu da esquerda **Logs** → **Logs Insights** (ou **Log Analytics**).
2. **Escopo da consulta**:
   - Chip **Grupo de logs** = `/aws/lambda/gravardadosmurexuruguai`
   - Se houver o chip **Classe de log**, **remova** clicando no **x**.
3. **Período** (canto superior direito): **1h**. Se os testes foram há mais de 1h, use **3h**.
4. Apague o texto da caixa de código e cole:
```
fields @timestamp, @message
| filter @message like /entregue/
| sort @timestamp desc
| limit 20
```
5. **Executar**.
6. Esperado: **2 linhas** "XML da curva entregue.", uma com `codigo_curva: 6453` e outra com `2305`. Abra a da CUI (setinha **▸**) → o `correlation_id` tem que ser o **mesmo** do T1.2.
7. **📸 Print 4:** a linha da CUI aberta.

> Se vier "Sem resultados" com **0 B escaneados**: confira se o chip **Classe de log** foi removido e se o período cobre o horário dos testes. Se continuar 0 B, não tem problema: os Passos 5.1 e 5.2 e o status `DELIVERED` na tabela já comprovam o fluxo.

---

## Se der algo diferente

| Onde | O que aparece | Causa | O que fazer |
|---|---|---|---|
| T1/T2 | Erro de SSL / `ca_bundle.crt` | A layer do CA saiu | Passo 0.1 |
| T1/T2 | `"ERRO"` com `Internal Server Error` | O IM8 respondeu 500 | Esperar 15 min e repetir com **outro horário** no `data_inclusao` |
| T1/T2 | `"ERRO"` com "sem pontos" / HTTP 204 | O IM8 sem pontos nessa data | Trocar `20261210` por `20261209` |
| T1/T2 | `"DUPLICADA"` logo de primeira | Esse `data_inclusao` já foi usado | Trocar o horário (ex.: `16:01:00Z`) |
| T1.3 | `status` = `QUEUED` | A gravação ainda não processou | Esperar mais 1 min; se continuar, olhar a DLQ |
| T1.3 | `status` = `ERROR`, `lastError` "sem configuração Murex" | O deploy da gravação não levou o JSON novo | Conferir o `app/src/curvas_murex_dev_teste.json` no repo e o `CURVAS_MUREX_CONFIG` |
| T1.3 | `status` = `ERROR`, outro `lastError` | Falha na gravação | Print do `lastError` |
| T1.3 | Pilar sem `taxa` | O código da taxa não está na captura | Print do item |
| 5.2 | DLQ > 0 | A gravação falhou 3 vezes | **Pesquisar mensagens** na DLQ (pode, só na DLQ) → print do corpo + Passo 6 com `filter @message like /Falha\|rro/` |

---

## Checklist e evidências

- [ ] Passo 0: layer, variáveis, gatilho e DLQ zerada
- [ ] T1: CUI `DELIVERED` com `taxa` nos pilares → **📸 Prints 1 e 2**
- [ ] T2: USD_KLm0 `DELIVERED` (66 pilares) → **📸 Print 3**
- [ ] T3: `DUPLICADA` (evento repetido, sem item novo)
- [ ] T4: `DUPLICADA` + item `DUPLICATE` com `duplicateOf`
- [ ] Passo 5: enviadas = excluídas = 2, DLQ = 0
- [ ] Passo 6: log "XML da curva entregue." com o mesmo `correlation_id` → **📸 Print 4**

Tudo marcado: **fluxo de DEV validado na versão final.** Os prints 1 a 4 servem de evidência para o Nacho, o Alex e o Well.
