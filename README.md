# API de Chamados de Suporte

**Estudante:** Jonathan Oliveira Silva

## Objetivo do Projeto
Desenvolver a estrutura inicial de uma API REST para gerenciamento de chamados de suporte utilizando Python e Flask, com gerenciamento de ambiente e dependências realizado pelo `uv`.

## Instalação das Dependências
Com o `uv` instalado, execute o comando abaixo na raiz do projeto para sincronizar o ambiente virtual com as versões exatas travadas no `uv.lock`:

```bash
uv sync --locked
```

## Execução da Aplicação
Para iniciar o servidor Flask (inclusive em ambientes como GitHub Codespaces), execute:

```bash
uv run flask --app app run --host=0.0.0.0 --port=5000
```

## Como Acessar e Resposta Esperada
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
| `POST` | `/chamados` | Cadastra um novo chamado em memória | `201 Created` |
| `GET` | `/chamados` | Lista todos os chamados cadastrados | `200 OK` |
| `GET` | `/chamados/{id}` | Consulta um chamado específico pelo identificador | `200 OK` (ou `404 Not Found`) |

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