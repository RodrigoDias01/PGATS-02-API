# API de Transferências e Usuários

Esta API permite registrar usuários, realizar login, consultar usuários e efetuar transferências, com regras de negócio para aprendizado de testes e automação de APIs.

## Tecnologias
- Node.js
- Express
- Swagger (documentação)
- Banco de dados em memória (variáveis)

## Instalação

1. Clone o repositório ou copie os arquivos para seu ambiente.
 git clone <repo-url>
 cd pgats-02-api

2. Instale as dependências:

npm install express swagger-ui-express bcryptjs


## Como rodar

- Para iniciar o servidor:

node server.js

- A API estará disponível em http://localhost:3000
- A documentação Swagger estará em http://localhost:3000/api-docs

## Endpoints

- `POST /register` — Registra novo usuário
- `POST /login` — Realiza login
- `GET /users` — Lista usuários
- `POST /transfer` — Realiza transferência
- `GET /transfers` — Lista transferências
- `GET /api-docs` — Documentação Swagger

## Regras de negócio
- Login exige usuário e senha.
- Não é possível registrar usuários duplicados.
- Transferências para destinatários não favorecidos só podem ser feitas se o valor for menor que R$ 5.000,00.
- O banco de dados é em memória (os dados são perdidos ao reiniciar o servidor).

## Testes

Para testar a API, utilize ferramentas como Postman, Insomnia ou scripts automatizados (ex: Supertest).

## Documentação

Acesse a documentação Swagger em: [http://localhost:3000/api-docs]

---

> Projeto para fins de estudo de testes e automação de APIs.
