# Registro de testes manuais — Swagger UI

Testes executados de forma manual através da interface Swagger UI (`/apidocs/`) com o servidor recém-iniciado e armazenamento em memória.

---

### Passo 1 — Listar sem registros
- **Operação executada:** `GET /chamados`
- **Resultado esperado:** Status `200` e array JSON vazio (`[]`).
- **Status e resultado observados:** Status `200 OK`, corpo `[]`.
- **Situação:** Sucesso

---

### Passo 2 — Cadastrar dois chamados diferentes
- **Operação executada:** `POST /chamados` (duas requisições)
- **JSON enviado (1º chamado):**
```json
{
    "titulo": "Impressora sem conexão",
    "descricao": "A impressora do laboratório não aparece na rede.",
    "solicitante": "Ana",
    "prioridade": "media"
}
```

- **JSON enviado (2º chamado):**
```json
{
    "titulo": "Computador não liga",
    "descricao": "Estação 04 da sala 2 não dá sinal de energia.",
    "solicitante": "Carlos",
    "prioridade": "alta"
}
```

- **Resultado esperado:** Status `201` em ambos com IDs distintos e `"status": "aberto"`.
- **Status e resultado observados:** 
    - **1º chamado:** Status `201`, retornado com `"id": 1` e `"status": "aberto"`.
    - **2º chamado:** Status `201`, retornado com `"id": 2` e `"status": "aberto"`.
- **Situação:** Sucesso.

### Passo 3 — Listar os chamados
- **Operação executada:** `GET /chamados`
- **Resultado esperado:** Status `200` contendo os dois registros cadastrados.
- **Status e resultado observados:** Status `200 OK`, array JSON com os chamados de `"id": 1` e `"id": 2`.
- **Situação:** Sucesso.

### Passo 4 — Consultar cada chamado pelo ID
- **Operação executada:** `GET /chamados/1` e `GET /chamados/2`
- **Resultado esperado:** Status `200` e os dados correspondentes a cada ID.
- **Status e resultado observados:** Status `200 OK` para ambos, retornando individualmente os dados completos dos chamados `1` e `2`.
- **Situação:** Sucesso.

### Passo 5 — Atualizar o primeiro chamado
- **Operação executada:** `PUT /chamados/1`
- **JSON enviado:**
```json
{
    "titulo": "Impressora sem conexão - Cabo trocado",
    "descricao": "Substituído cabo de rede e reiniciado switch.",
    "solicitante": "Ana",
    "status": "em andamento",
    "prioridade": "alta"
}
```
- **Resultado esperado:** Status `200`, mesmo ID (`1`) e campos atualizados.
- **Status e resultado observados:** Status `200 OK`, retornado o objeto com `"id": 1`, `"status": "em andamento"` e `"prioridade": "alta"` e demais campos atualizados.
- **Situação:** Sucesso.

### Passo 6 — Consultar os dois chamados novamente
- **Operação executada:** `GET /chamados/1` e `GET /chamados/2`
- **Resultado esperado:** Status `200`, o primeiro chamado atualizado (`"id": 1`) e o segundo chamado preservado (`"id": 2`).
- **Status e resultado observados:** Status `200 OK` para ambos, chamado `1` exibiu os dados editados e chamado `2` permaneceu intacto com `"status": "aberto"`.
- **Situação:** Sucesso.

### Passo 7 — Excluir o primeiro chamado
- **Operação executada:** `DELETE /chamados/1`
- **Resultado esperado:** Status `204`, sem corpo na resposta.
- **Status e resultado observados:** Status `204`, corpo vazio.
- **Situação:** Sucesso.

### Passo 8 — Consultar o chamado excluído
- **Operação executada:** `GET /chamados/1`
- **Resultado esperado:** Status `404` e mensagem JSON informando que não foi encontrado.
- **Status e resultado observados:** Status `404 Not Found`, corpo `"mensagem": "Chamado não encontrado"`.
- **Situação:** Sucesso.

### Passo 9 — Listar novamente
- **Operação executada:** `GET /chamados`
- **Resultado esperado:** Status `200` contendo apenas o segundo chamado (`"id": 2`).
- **Status e resultado observados:** Status `200 OK`, array JSON contendo somente o chamado `"id": 2`.
- **Situação:** Sucesso.

### Passo 10 — Atualizar e excluir um ID inexistente
- **Operação executada:** `PUT /chamados/99` e `DELETE /chamados/99`
- **JSON enviado (no `PUT /chamados/99`):**
```json
{
  "titulo": "Teste inexistente",
  "descricao": "Tentativa de edição em ID inexistente.",
  "solicitante": "Ana",
  "status": "aberto",
  "prioridade": "baixa"
}
```
- **Resultado esperado:** Status `404` em ambas as operações, sem alterar os registros existentes.
- **Status e resultado observados:** Status `404 Not Found` com `"mensagem": "Chamado não encontrado"` no `PUT` e no `DELETE`.
- **Situação:** Sucesso.