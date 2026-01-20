# NestJS + Docker + PostgreSQL

Este projeto demonstra a configuração de um ambiente **multi-container** utilizando **NestJS**, **Docker**, **Docker Compose** e **PostgreSQL**, seguindo boas práticas de segurança e organização.

---

## 🧱 Arquitetura

* NestJS rodando em container Node.js (Alpine)
* PostgreSQL em container separado
* Rede Docker customizada
* Persistência de dados via volumes
* Configuração via variáveis de ambiente

---

## 🚀 Como executar o projeto

### 1️⃣ Criar arquivo `.env`

```bash
cp .env.example .env
```

Edite os valores conforme necessário.

---

### 2️⃣ Subir os containers

```bash
docker compose up --build
```

---

### 3️⃣ Acessar a aplicação

```text
http://localhost:3000
```

---

## 🗄️ Banco de Dados

* Banco: PostgreSQL
* Usuário da aplicação: **nestuser**
* O usuário root não é utilizado pela aplicação
* Dados persistidos em volume Docker

---

## 🔍 Testar conexão com o banco

```bash
docker exec -it postgres_db psql -U nestuser -d nestdb
```

---

## 🔐 Segurança

* Credenciais via variáveis de ambiente
* Usuário de banco com permissões limitadas
* Sem valores sensíveis no código
* Containers isolados em rede própria

---

## 🧰 Tecnologias Utilizadas

* NestJS
* Docker
* Docker Compose
* PostgreSQL
* Node.js 20 Alpine

---

## 📌 Observações

* Suporte a múltiplos ambientes via `.env`
* Estrutura pronta para CI/CD
* Compatível com ORM como Prisma ou TypeORM
