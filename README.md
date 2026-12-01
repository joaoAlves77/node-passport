# Node Passport Authentication API

API de autenticação em Node.js, Express e TypeScript usando **Passport.js com a estratégia JWT**. O cadastro e o login retornam um token, e as rotas privadas são protegidas com token Bearer. Os dados ficam no PostgreSQL via Sequelize.

## 🛠️ Tecnologias

- Node.js + TypeScript
- Express
- Passport.js + `passport-jwt`
- JSON Web Token (`jsonwebtoken`)
- Sequelize + PostgreSQL

## 📁 Estrutura

```
src/
├── server.ts               # configuração do Express e inicialização do Passport
├── routes/api.ts           # definição das rotas
├── config/passport.ts      # estratégia JWT, geração de token e middleware privateRoute
├── controllers/apiController.ts
├── models/User.ts          # modelo Sequelize da tabela users
└── instances/pg.ts         # conexão com o PostgreSQL
```

## 📋 Pré-requisitos

- Node.js
- PostgreSQL rodando, com um banco criado
- Postman (ou similar) para testar

## ⚙️ Configuração

1. Clone e instale as dependências:

```bash
git clone https://github.com/joaoAlves77/node-passport.git
cd node-passport
npm install
```

2. Copie o `template.env` para `.env` e preencha:

```env
PORT=4000

PG_DB=auths
PG_USER=postgres
PG_PASSWORD=sua_senha
PG_PORT=5432

JWT_SECRET=uma_chave_secreta
```

3. Crie a tabela de usuários:

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL
);
```

4. Rode o servidor (o script `dev` usa o `nodemon`; se não tiver instalado, rode `npm i -D nodemon` antes):

```bash
npm run dev
```

O servidor sobe na porta definida em `PORT` (`http://localhost:4000` no exemplo acima).

## 🚀 Endpoints

Base: `http://localhost:4000`

> O servidor lê o corpo das requisições como **x-www-form-urlencoded**. No Postman, use Body → `x-www-form-urlencoded`.

### `POST /register`

Body: `email`, `password`

```json
{ "id": 1, "token": "seu-token-jwt" }
```

### `POST /login`

Body: `email`, `password`

```json
{ "status": true, "token": "seu-token-jwt" }
```

Com credenciais inválidas, retorna `{ "status": false }`.

### `GET /list` (rota protegida)

Header: `Authorization: Bearer <seu-token-jwt>`

```json
{ "list": ["email1@exemplo.com", "email2@exemplo.com"] }
```

Sem token válido, retorna `401` com `{ "error": "Not Authorized" }`.

## 🔒 Como a autenticação funciona

1. No cadastro ou login, a API gera um JWT com o `id` do usuário, assinado com `JWT_SECRET`.
2. Nas rotas privadas, o middleware `privateRoute` usa a estratégia `passport-jwt` para ler o token do header `Authorization: Bearer`.
3. A estratégia decodifica o token e busca o usuário pelo `id`. Se ele existir, a requisição segue; senão, retorna `401`.

## 🔧 Testando no Postman

1. `POST /register` com `email` e `password` → guarde o `token`.
2. `POST /login` com as mesmas credenciais → recebe um novo `token`.
3. `GET /list` com o header `Authorization: Bearer <token>` → lista os e-mails cadastrados.

## ⚠️ Limitações conhecidas

- As senhas são salvas e comparadas em texto puro. Em produção, use bcrypt ou similar.
- O token JWT não tem expiração definida.

## 📄 Licença

Este projeto está sob a licença MIT.
