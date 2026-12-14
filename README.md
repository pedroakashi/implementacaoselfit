# Deploy: taxa + DynamoDB no tfvars (+ melhorias opcionais)

Um deploy por repo:
- **Repo da `obterdadoscurva`**: código da taxa + tfvars de DEV com DynamoDB + (opcional) 3 melhorias
- **Repo da `gravardadosmurexuruguai`**: só o tfvars de DEV com `TABLE_NAME`

O tfvars só repete o que já está no console. Sem ele, o próximo deploy apaga o `TABLE_NAME` e o `TTL_DIAS`.

---

## PARTE A: Repo da `obterdadoscurva`

### A.1. Código da taxa
Aplique o **`README_taxa_obterdadoscurva.md`**:
1. `app/src/pilares_service.py`: substituir o arquivo inteiro.
2. `app/lambda_function.py`: trocar `filtrar_pilares(resposta)` por `filtrar_pilares(resposta, curva.convencao_prazo)`.
3. `app/tests/test_pilares_service.py`: colar os 4 testes no final.

### A.2. tfvars de **DEV**: variáveis de ambiente
Dentro do bloco das variáveis de ambiente, ajuste ou adicione estas linhas:
```hcl
"TABLE_NAME"    = "murex-curves-capture-dev",
"TTL_DIAS"      = "90",
"CAPITALIZACAO" = "exponencial",
```
- `TABLE_NAME` já existe com `""`: só troque o valor.
- `TTL_DIAS` e `CAPITALIZACAO` são linhas novas.
- O `CAPITALIZACAO` já é o padrão do código. Deixar explícito permite trocar para `"linear"` se o Alex confirmar, sem mexer no código.

### A.3. tfvars de **HOM**: não mexer no `TABLE_NAME`
Deixe `"TABLE_NAME" = ""` no HOM. A tabela `murex-curves-capture-hom` **ainda não existe**, e apontar para uma tabela inexistente quebra a captura em HOM.

### A.4. (Opcional) 3 melhorias do repo novo
Valem a pena para o teste do Kafka em HOM. **Antes, confira se o seu repo já tem cada uma:**

| Melhoria | Como saber se já tem |
|---|---|
| Log dos campos do evento inválido | Procure `_resumo_evento` no `app/lambda_function.py` |
| Mensagem clara no HTTP 204 | Procure `HTTP 204` no `app/src/im8_curvas_service.py` |
| 39ª curva (SEK) | Procure `2334` no `app/src/curvas_escopo.py` |

Se já tiver, pule.

#### A.4.1. Log dos campos do evento inválido: `app/lambda_function.py`

**1)** Procure a linha:
```python
            logger.error("Evento de curva inválido, descartado.", erro=str(e))
```
Troque por:
```python
            logger.error("Evento de curva inválido, descartado.", erro=str(e), **_resumo_evento(elemento))
```
> Se no seu arquivo a variável do laço não se chamar `elemento`, use o nome que estiver lá, aquele que é passado para `CurvaEventModel.from_event(...)`.

**2)** Cole esta função no final do arquivo:
```python
def _resumo_evento(elemento):
    """Campos e início do conteúdo de um evento inválido: no primeiro evento real do tópico, mostra os nomes
    dos campos que chegaram (para ajustar o curva_event_model.py se forem diferentes do esperado)."""
    try:
        campos = sorted(elemento.keys()) if isinstance(elemento, dict) else type(elemento).__name__
        amostra = json.dumps(elemento, ensure_ascii=False, default=str)[:500]
    except Exception:
        campos, amostra = "?", repr(elemento)[:500]
    return {"campos_recebidos": campos, "amostra_evento": amostra}
```
> Confira se existe `import json` no topo do arquivo.

**3)** Teste: cole no final de `app/tests/test_lambda_function.py`:
```python
def test_resumo_do_evento_invalido_mostra_os_campos_recebidos():
    """No primeiro evento real do tópico, se vier INVALIDO, o log mostra os nomes dos campos que chegaram."""
    resumo = lambda_function._resumo_evento({"cod_curva": "6475", "nom_curva": "ITLUP_KLm0_RM01"})
    assert resumo["campos_recebidos"] == ["cod_curva", "nom_curva"]
    assert "ITLUP_KLm0_RM01" in resumo["amostra_evento"]
    assert lambda_function._resumo_evento(None)["campos_recebidos"] == "NoneType"
```

#### A.4.2. Mensagem clara no HTTP 204: `app/src/im8_curvas_service.py`
No método `_get`, procure a linha `mensagem = response.reason` (logo antes do `raise HttpRequestError(...)`) e coloque **logo abaixo dela**:
```python
            if response.status_code == 204:                # resposta vazia: nada encontrado para essa curva/data
                mensagem = (f"{nome_chamada} sem conteúdo (HTTP 204) para a curva {curva.nome_curva}: "
                            "curva não encontrada no IM8 deste ambiente")
```
e confira se o `raise` logo abaixo usa `message=mensagem`:
```python
            raise HttpRequestError(message=mensagem, status_code=response.status_code,
                                   url_called=response.url, detalhe=detalhe)
```
> Se o seu `_get` não tiver a variável `mensagem` (usar `message=response.reason` direto), **pule esta melhoria**: ela depende da versão nova do arquivo.

#### A.4.3. 39ª curva: `app/src/curvas_escopo.py`
No dicionário de curvas, logo abaixo da linha do `JPY_KLm0_RM01`, adicione:
```python
    "2334": "SEK_KLm0_RM01",             # DC-360
```
Teste: cole no final de `app/tests/test_curvas_escopo.py`:
```python
def test_escopo_tem_as_39_curvas_do_guia(monkeypatch):
    monkeypatch.delenv("CURVAS_PERMITIDAS", raising=False)
    assert len(CURVAS_PADRAO) == 39
    assert CURVAS_PADRAO["2334"] == "SEK_KLm0_RM01"
    assert esta_no_escopo("2334")
```
> Se esse arquivo de teste não importar `CURVAS_PADRAO` e `esta_no_escopo`, adicione no topo: `from src.curvas_escopo import CURVAS_PADRAO, esta_no_escopo`

### A.5. Rodar os testes
No terminal, dentro da pasta `app`:
```
python -m pytest tests -q
```
Tudo tem que passar (`passed`, sem `failed`). Se falhar, **não faça commit**: me mande o print.

### A.6. Subir
1. GitHub Desktop → **Current branch** → **New branch** → `feature/taxa-dynamo-dev` (a partir da `develop`).
2. Commit: `Taxa nos pilares + DynamoDB no tfvars de DEV`
3. **Publish branch** → **Create Pull Request** → base **`develop`**.
4. Espere o **1-[FEAT] Build & PR** ficar verde → **merge** → acompanhe o **2-[DEV] Build & Deploy**.

### A.7. Depois do deploy
1. **Readicione a layer do CA**: **Lambda** → **`obterdadoscurva`** → **Código** → **Camadas** → **Adicionar uma camada** → **Especificar um ARN** →
   `arn:aws:lambda:sa-east-1:984688426935:layer:cloudsec-itau-ca-bundle-lambda-layer:15` → **Verificar** → **Adicionar**.
2. **Conferir as variáveis**: **Configuração** → **Variáveis de ambiente** → `TABLE_NAME`, `TTL_DIAS` e `CAPITALIZACAO` têm que estar lá com os valores do A.2.

---

## PARTE B: Repo da `gravardadosmurexuruguai`

### B.1. tfvars de **DEV**
No bloco das variáveis de ambiente, troque:
```hcl
"TABLE_NAME" = "murex-curves-capture-dev",
```
E confira, fora do bloco:
```hcl
availability_zones = ["sa-east-1b"]
```

### B.2. tfvars de **HOM**
Deixe `"TABLE_NAME" = ""`.

### B.3. Testar e subir
1. Na pasta `app`: `python -m pytest tests -q` → tudo `passed`.
2. Branch `feature/dynamo-dev` → commit `DynamoDB no tfvars de DEV` → PR para a `develop` → merge → deploy.
3. Depois do deploy: **Configuração** → **Variáveis de ambiente** → `TABLE_NAME` = `murex-curves-capture-dev`.

> Se os dois PRs forem ao mesmo tempo, não tem ordem obrigatória: o console já está com a tabela ligada nas duas, e o deploy só confirma os mesmos valores.

---

## PARTE C: Teste final (depois dos dois deploys)

### C.1. Captura com taxa + DynamoDB
1. **`obterdadoscurva`** → **Testar** → **Criar novo evento** → nome `pos-deploy-itlup`.
2. Cole (com um `data_inclusao` **novo**, para não cair em DUPLICADA):
```json
[
  {
    "payload": {
      "key": null,
      "value": {
        "codigo_curva": "6475",
        "nome_curva": "ITLUP_KLm0_RM01",
        "data_liberacao": "20261210",
        "data_inclusao": "2026-12-14T15:00:00Z"
      }
    }
  }
]
```
3. **Salvar** → **Testar** → esperado: `"status": "CAPTURADA"` e `"enviada_fila": true`.

### C.2. Conferir na tabela
1. **DynamoDB** → **`murex-curves-capture-dev`** → **Explorar itens da tabela**.
2. Item `CURVE#6475#20261210` / `EVENT#2026-12-14T15:00:00Z` → status **`DELIVERED`**.
3. Abra o item → campo **`pillars`** → cada pilar tem que ter **`taxa`**, além de `pu` e `fator`.
   A `taxa` vem em %, por exemplo `6.25` (no XML de referência do Alex, o pilar de 1 ano da ITLUP é 6,25%).
4. **Print disso para o Nath.**

---

## Se der erro

| Onde | O que aparece | O que fazer |
|---|---|---|
| A.5 | Teste falhando | Não commitar: print do erro |
| A.7 | Captura com erro de SSL / `ca_bundle.crt` | A layer do CA não foi readicionada (A.7.1) |
| C.1 | `AccessDeniedException ... dynamodb` | A policy não tem permissão na tabela: Well |
| C.2 | Pilares **sem** `taxa` | O deploy não pegou o código novo: confira se o A.1.2 (`curva.convencao_prazo`) foi aplicado |
| C.2 | `taxa: null` | A curva sem convenção no cadastro do IM8: me mande o item |
| C.2 | Status `QUEUED` parado | O `TABLE_NAME` da gravação está vazio: confira o B.3.3 |

---

## Checklist

- [ ] A.1: taxa aplicada no código
- [ ] A.2: tfvars DEV da captura com `TABLE_NAME`, `TTL_DIAS` e `CAPITALIZACAO`
- [ ] A.3: tfvars HOM da captura com `TABLE_NAME` vazio
- [ ] A.4: melhorias opcionais (se faltavam)
- [ ] A.5: testes passando
- [ ] A.6 e A.7: deploy + layer do CA + variáveis conferidas
- [ ] B: gravação com `TABLE_NAME` no tfvars DEV + deploy
- [ ] C: item `DELIVERED` com `taxa` nos pilares (print para o Nath)
