# API de chamados de suporte

**Estudante:** Jonathan Oliveira Silva

## Objetivo do projeto
Desenvolver a estrutura inicial de uma API REST para gerenciamento de chamados de suporte utilizando Python e Flask, com gerenciamento de ambiente e dependências realizado pelo `uv`.

## Instalação das dependências
Com o `uv` instalado, execute o comando abaixo na raiz do projeto para sincronizar o ambiente virtual com as versões exatas travadas no `uv.lock`:

```bash
uv sync --locked
```

## Execução da aplicação
Para iniciar o servidor Flask (inclusive em ambientes como GitHub Codespaces), execute:

```bash
uv run flask --app app run --host=0.0.0.0 --port=5000
```

## Como acessar e qual a resposta esperada
Com a aplicação em execução, faça uma requisição `GET` para a rota inicial:

- **URL:** `http://localhost:5000/`
- **Teste via terminal:**
  ```bash
  curl -i http://localhost:5000/
  ```
- **Status HTTP esperado:** `200 OK`
- **Cabeçalho:** `Content-Type: application/json`
- **Corpo da resposta (JSON):**
  ```json
  {
    "mensagem": "API de chamados em funcionamento"
  }
  ```

## Endpoints de chamados

| Método | Rota | Descrição | Status |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Verifica se a API está em funcionamento | `200 OK` |
| `POST` | `/chamados` | Cadastra um novo chamado em memória | `201 Created` |
| `GET` | `/chamados` | Lista todos os chamados cadastrados | `200 OK` |
| `GET` | `/chamados/{chamado_id}` | Consulta um chamado específico pelo identificador | `200 OK` (ou `404 Not Found`) |
| `PUT` | `/chamados/{chamado_id}` | Atualiza os dados de um chamado existente | `200 OK` (ou `404 Not Found`) |
| `DELETE` | `/chamados/{chamado_id}` | Remove um chamado pelo ID | `204 No Content` (ou `404 Not Found`) |

## Exemplo de cadastro e consulta pelo terminal
> **Nota:** Os comandos abaixo seguem o padrão Bash (Linux, macOS, GitHub Codespaces ou Git Bash). No **Windows PowerShell**, utilize `curl.exe` em linha única com aspas escapadas (`\"`).

### 1. Cadastrar um chamado (`POST /chamados`)

**Requisição:**
```bash
curl -i -X POST http://localhost:5000/chamados \
  -H "Content-Type: application/json" \
  -d '{
    "titulo": "Impressora sem conexão",
    "descricao": "A impressora do laboratório não aparece na rede.",
    "solicitante": "Ana",
    "prioridade": "media"
  }'
```

**Resposta esperada:**
```bash
{
  "id": 1,
  "titulo": "Impressora sem conexão",
  "descricao": "A impressora do laboratório não aparece na rede.",
  "solicitante": "Ana",
  "prioridade": "media",
  "status": "aberto"
}
```

### 2. Listar todos os chamados (`GET /chamados`)

**Requisição:**
```bash
curl -i http://localhost:5000/chamados
```

**Resposta esperada:**
```bash
[
  {
    "id": 1,
    "titulo": "Impressora sem conexão",
    "descricao": "A impressora do laboratório não aparece na rede.",
    "solicitante": "Ana",
    "prioridade": "media",
    "status": "aberto"
  }
]
```

### 3. Consultar chamado por ID (`GET /chamados/{id}`)

**Requisição:**
```bash
curl -i http://localhost:5000/chamados/1
```

**Resposta esperada quando encontrado:**
```bash
{
  "id": 1,
  "titulo": "Impressora sem conexão",
  "descricao": "A impressora do laboratório não aparece na rede.",
  "solicitante": "Ana",
  "prioridade": "media",
  "status": "aberto"
}
```

**Resposta esperada quando não encontrado:**
```bash
{
  "mensagem": "Chamado não encontrado"
}
```

## Documentação interativa (Swagger)
Com a aplicação em execução, acesse:
- **Swagger UI:** `http://localhost:5000/apidocs/`
- **Especificação OpenAPI (JSON):** `http://localhost:5000/apispec_1.json`