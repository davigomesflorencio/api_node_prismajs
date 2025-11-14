# Projeto Node.js - API de Produtos

API RESTful desenvolvida em Node.js para gerenciamento de produtos, utilizando Express, Prisma ORM e validação com Zod.

## 📋 Índice

- [Tecnologias](#-tecnologias)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
- [Configuração](#-configuração)
- [Comandos do Node](#-comandos-do-node)
- [Endpoints da API](#-endpoints-da-api)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Exemplos de Uso](#-exemplos-de-uso)

## 🚀 Tecnologias

### Dependências Principais

- **Express** (`^5.1.0`) - Framework web para Node.js, utilizado para criar a API REST
- **Prisma Client** (`^6.19.0`) - ORM (Object-Relational Mapping) moderno para TypeScript e Node.js
- **Zod** (`^4.1.12`) - Biblioteca de validação de esquemas TypeScript-first
- **dotenv** (`^17.2.3`) - Carregamento de variáveis de ambiente a partir de arquivo `.env`

### Dependências de Desenvolvimento

- **Nodemon** (`^3.1.11`) - Ferramenta que monitora mudanças nos arquivos e reinicia automaticamente o servidor
- **Prisma CLI** (`^6.19.0`) - Ferramenta de linha de comando para gerenciar o Prisma

### Banco de Dados

- **SQLite** - Banco de dados relacional leve, utilizado através do Prisma

## 📦 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- **Node.js** (versão 18 ou superior)
- **npm** (geralmente vem com o Node.js) ou **yarn**

## 🔧 Instalação

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd projeto_node
```

2. Instale as dependências:
```bash
npm install
```

3. Configure as variáveis de ambiente (veja seção [Configuração](#-configuração))

4. Execute as migrações do Prisma:
```bash
npm run prisma:generate
npm run prisma:migrate
```

## ⚙️ Configuração

Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:

```env
PORT=3000
DATABASE_URL="file:../db/data.sqlite"
```

**Nota:** O `DATABASE_URL` já está configurado no `schema.prisma` como `file:../db/data.sqlite`. Se necessário, você pode alterar essa configuração.

## 🎯 Comandos do Node

O projeto possui os seguintes scripts definidos no `package.json`:

### Scripts de Desenvolvimento

```bash
# Inicia o servidor em modo desenvolvimento com hot-reload (nodemon)
npm run dev
```

### Scripts de Produção

```bash
# Inicia o servidor em modo produção
npm start
```

### Scripts do Prisma

```bash
# Gera o Prisma Client baseado no schema
npm run prisma:generate

# Cria e executa uma nova migração do banco de dados
npm run prisma:migrate

# Aplica as migrações pendentes (usado em produção)
npm run prisma:deploy

# Abre o Prisma Studio (interface visual para o banco de dados)
npm run prisma:studio
```

### Scripts de Teste

```bash
# Executa os testes (atualmente não implementado)
npm test
```

## 📡 Endpoints da API

A API está disponível na porta **3000** (ou na porta definida na variável `PORT`).

### Base URL
```
http://localhost:3000
```

### Endpoints Disponíveis

#### 1. Health Check

Verifica se o servidor está funcionando.

- **URL:** `GET /health`
- **Descrição:** Endpoint de verificação de saúde do servidor
- **Resposta de Sucesso:**
  ```json
  {
    "ok": true
  }
  ```
- **Status Code:** `200 OK`

---

#### 2. Listar Todos os Produtos

Retorna uma lista de todos os produtos cadastrados, ordenados por ID em ordem decrescente (mais recentes primeiro).

- **URL:** `GET /products`
- **Descrição:** Retorna todos os produtos do banco de dados
- **Parâmetros:** Nenhum
- **Resposta de Sucesso:**
  ```json
  [
    {
      "id": 1,
      "name": "Produto Exemplo",
      "price_cents": 5000,
      "published": true,
      "createdAt": "2024-01-15T10:30:00.000Z",
      "updatedAt": "2024-01-15T10:30:00.000Z"
    }
  ]
  ```
- **Status Code:** `200 OK`

---

#### 3. Criar Novo Produto

Cria um novo produto no banco de dados com validação de dados.

- **URL:** `POST /products`
- **Descrição:** Cria um novo produto
- **Content-Type:** `application/json`
- **Body (JSON):**
  ```json
  {
    "name": "Nome do Produto",
    "price_cents": 5000,
    "published": false
  }
  ```

- **Validações:**
  - `name`: String obrigatória, mínimo 3 caracteres, máximo 80 caracteres
  - `price_cents`: Número inteiro obrigatório, mínimo 100, máximo 1.000.000
  - `published`: Boolean (opcional, padrão: `false`)

- **Resposta de Sucesso:**
  ```json
  {
    "id": 1,
    "name": "Nome do Produto",
    "price_cents": 5000,
    "published": false,
    "createdAt": "2024-01-15T10:30:00.000Z",
    "updatedAt": "2024-01-15T10:30:00.000Z"
  }
  ```
- **Status Code:** `201 Created`

- **Resposta de Erro (Validação):**
  ```json
  {
    "error": "Invalid request body",
    "details": [
      {
        "code": "too_small",
        "minimum": 3,
        "type": "string",
        "inclusive": true,
        "exact": false,
        "message": "O nome deve ter pelo menos 3 caracteres",
        "path": ["name"]
      }
    ]
  }
  ```
- **Status Code:** `400 Bad Request`

- **Resposta de Erro (Servidor):**
  ```json
  {
    "error": "server_error",
    "details": "Mensagem de erro do servidor"
  }
  ```
- **Status Code:** `500 Internal Server Error`

---

## 📁 Estrutura do Projeto

```
projeto_node/
├── db/
│   └── data.sqlite          # Banco de dados SQLite
├── prisma/
│   └── schema.prisma        # Schema do Prisma (modelo de dados)
├── src/
│   ├── db/
│   │   └── prisma.js        # Configuração e instância do Prisma Client
│   ├── routes/
│   │   └── product.js       # Rotas relacionadas a produtos
│   ├── validation/
│   │   └── productSchema.js # Esquema de validação Zod para produtos
│   └── server.js            # Arquivo principal do servidor Express
├── .gitignore               # Arquivos ignorados pelo Git
├── package.json             # Dependências e scripts do projeto
├── package-lock.json        # Lock file das dependências
├── prisma.config.ts         # Configuração do Prisma
└── README.md                 # Este arquivo
```

## 💡 Exemplos de Uso

### Exemplo 1: Verificar se o servidor está rodando

```bash
curl http://localhost:3000/health
```

**Resposta:**
```json
{
  "ok": true
}
```

### Exemplo 2: Listar todos os produtos

```bash
curl http://localhost:3000/products
```

**Resposta:**
```json
[
  {
    "id": 1,
    "name": "Notebook",
    "price_cents": 350000,
    "published": true,
    "createdAt": "2024-01-15T10:30:00.000Z",
    "updatedAt": "2024-01-15T10:30:00.000Z"
  }
]
```

### Exemplo 3: Criar um novo produto

```bash
curl -X POST http://localhost:3000/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mouse Gamer",
    "price_cents": 15000,
    "published": true
  }'
```

**Resposta:**
```json
{
  "id": 2,
  "name": "Mouse Gamer",
  "price_cents": 15000,
  "published": true,
  "createdAt": "2024-01-15T11:00:00.000Z",
  "updatedAt": "2024-01-15T11:00:00.000Z"
}
```

### Exemplo 4: Tentativa de criar produto com dados inválidos

```bash
curl -X POST http://localhost:3000/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "AB",
    "price_cents": 50
  }'
```

**Resposta:**
```json
{
  "error": "Invalid request body",
  "details": [
    {
      "code": "too_small",
      "minimum": 3,
      "type": "string",
      "inclusive": true,
      "exact": false,
      "message": "O nome deve ter pelo menos 3 caracteres",
      "path": ["name"]
    },
    {
      "code": "too_small",
      "minimum": 100,
      "type": "number",
      "inclusive": true,
      "exact": false,
      "message": "O preço deve ser no minimo 100",
      "path": ["price_cents"]
    }
  ]
}
```

## 🗄️ Modelo de Dados

### Product

| Campo        | Tipo    | Descrição                                    | Validações                    |
|--------------|---------|----------------------------------------------|-------------------------------|
| `id`         | Int     | Identificador único (auto-incremento)        | Gerado automaticamente        |
| `name`       | String  | Nome do produto                              | 3-80 caracteres               |
| `price_cents`| Int     | Preço em centavos                            | 100 - 1.000.000               |
| `published`  | Boolean | Indica se o produto está publicado           | Padrão: `false`               |
| `createdAt`  | DateTime| Data de criação                              | Gerado automaticamente        |
| `updatedAt`  | DateTime| Data da última atualização                   | Atualizado automaticamente    |

## 🔍 Observações Importantes

1. **Porta Padrão:** O servidor roda na porta `3000` por padrão, mas pode ser alterada através da variável de ambiente `PORT`.

2. **Banco de Dados:** O banco de dados SQLite é criado automaticamente na pasta `db/` quando a primeira migração é executada.

3. **Validação:** Todos os dados de entrada são validados usando Zod antes de serem salvos no banco de dados.

4. **Modo Desenvolvimento:** Use `npm run dev` durante o desenvolvimento para ter hot-reload automático.

5. **Prisma Studio:** Use `npm run prisma:studio` para visualizar e gerenciar os dados do banco de forma visual através de uma interface web.

## 📝 Licença

ISC

---

**Desenvolvido com ❤️ usando Node.js, Express, Prisma e Zod**

