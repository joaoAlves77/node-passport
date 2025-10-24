# Node Passport Authentication API

Este é um projeto de API de autenticação usando Node.js, Express, TypeScript e PostgreSQL com autenticação via Passport JWT.

## 🛠️ Tecnologias Utilizadas

- Node.js
- TypeScript
- Express
- PostgreSQL
- Passport JWT
- Sequelize

## 📋 Pré-requisitos

- Node.js instalado
- PostgreSQL instalado e configurado
- Postman ou outra ferramenta similar para testar APIs

## ⚙️ Configuração

1. Clone o repositório:

```bash
git clone https://github.com/joaoAlves77/node-passport.git
```

2. Instale as dependências:

```bash
npm install
```

3. Configure as variáveis de ambiente:

- Copie o arquivo `template.env` para `.env`
- Preencha as variáveis com suas configurações

## 🚀 Endpoints da API

### 1. Registro de Usuário

- **URL**: `/register`
- **Método**: POST
- **Body**:

```json
{
  "email": "seu@email.com",
  "password": "suasenha"
}
```

- **Resposta de Sucesso**:

```json
{
  "id": 1,
  "token": "seu-token-jwt"
}
```

### 2. Login

- **URL**: `/login`
- **Método**: POST
- **Body**:

```json
{
  "email": "seu@email.com",
  "password": "suasenha"
}
```

- **Resposta de Sucesso**:

```json
{
  "status": true,
  "token": "seu-token-jwt"
}
```

### 3. Listar Usuários (Rota Protegida)

- **URL**: `/list`
- **Método**: GET
- **Headers**:
  - Authorization: Bearer {seu-token-jwt}
- **Resposta de Sucesso**:

```json
{
  "list": ["email1@exemplo.com", "email2@exemplo.com"]
}
```

## 🔧 Como Testar no Postman

1. **Criar um novo usuário**:

   - Abra o Postman
   - Crie uma nova requisição POST para `http://localhost:PORTA/register`
   - No body, selecione "raw" e "JSON"
   - Insira o JSON com email e senha
   - Envie a requisição
   - Guarde o token retornado

2. **Fazer login**:

   - Crie uma nova requisição POST para `http://localhost:PORTA/login`
   - No body, insira as mesmas credenciais
   - Envie a requisição
   - Você receberá um novo token

3. **Listar usuários**:
   - Crie uma nova requisição GET para `http://localhost:PORTA/list`
   - Na aba Headers, adicione:
     - Key: Authorization
     - Value: Bearer {seu-token-jwt}
   - Envie a requisição
   - Você verá a lista de emails cadastrados

## 🔒 Autenticação

O projeto utiliza JWT (JSON Web Tokens) para autenticação. Para acessar rotas protegidas:

1. Obtenha um token através do registro ou login
2. Inclua o token no header Authorization de suas requisições:
   - `Authorization: Bearer seu-token-jwt`

## ⚠️ Observações

- Certifique-se de que o PostgreSQL está rodando antes de iniciar a aplicação
- As senhas neste exemplo não estão sendo criptografadas (em um ambiente de produção, use bcrypt ou similar)
- O token JWT expira após um determinado período

## 📄 Licença

Este projeto está sob a licença MIT.
