# 🛍️ Projeto Final — Bloco 02

API RESTful desenvolvida com **NestJS**, **TypeORM** e **MySQL** como projeto final do Bloco 02. A aplicação gerencia um catálogo de **produtos** e **categorias**, expondo endpoints CRUD completos para ambos os recursos.

---

## 🚀 Tecnologias

| Tecnologia | Versão |
|---|---|
| [NestJS](https://nestjs.com/) | ^11.0.1 |
| [TypeORM](https://typeorm.io/) | ^0.3.28 |
| [MySQL2](https://github.com/sidorares/node-mysql2) | ^3.22.0 |
| [TypeScript](https://www.typescriptlang.org/) | ^5.7.3 |
| [class-validator](https://github.com/typestack/class-validator) | ^0.15.1 |
| [class-transformer](https://github.com/typestack/class-transformer) | ^0.5.1 |

---

## 📋 Pré-requisitos

- [Node.js](https://nodejs.org/) (v18 ou superior)
- [npm](https://www.npmjs.com/)
- [MySQL](https://www.mysql.com/) rodando localmente

---

## ⚙️ Configuração do Banco de Dados

Crie o banco de dados no MySQL antes de iniciar a aplicação:

```sql
CREATE DATABASE db_projeto_final_b2;
```

As configurações de conexão estão em `src/app.module.ts`:

```ts
host: 'localhost',
port: 3306,
username: 'root',
password: 'root',
database: 'db_projeto_final_b2',
```

> ⚠️ Ajuste `username` e `password` conforme seu ambiente local.  
> O TypeORM está configurado com `synchronize: true`, portanto as tabelas serão criadas automaticamente na primeira execução.

---

## 🔧 Instalação e execução

```bash
# Instalar dependências
npm install

# Iniciar em modo desenvolvimento (com hot reload)
npm run start:dev

# Iniciar em modo produção
npm run start:prod
```

A API estará disponível em: `http://localhost:3000`

---

## 🗂️ Estrutura do Projeto

```
src/
├── categoria/
│   ├── controllers/     # Rotas HTTP de Categoria
│   ├── entities/        # Entidade Categoria (TypeORM)
│   ├── services/        # Lógica de negócio de Categoria
│   └── categoria.module.ts
├── produto/
│   ├── controllers/     # Rotas HTTP de Produto
│   ├── entities/        # Entidade Produto (TypeORM)
│   ├── services/        # Lógica de negócio de Produto
│   └── produto.module.ts
├── app.module.ts
├── app.controller.ts
├── app.service.ts
└── main.ts
```

---

## 📌 Endpoints

### Categorias — `/categorias`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/categorias` | Lista todas as categorias |
| `GET` | `/categorias/:id` | Busca categoria por ID |
| `GET` | `/categorias/descricao/:descricao` | Busca categorias por descrição |
| `POST` | `/categorias` | Cria uma nova categoria |
| `PUT` | `/categorias` | Atualiza uma categoria |
| `DELETE` | `/categorias/:id` | Remove uma categoria |

#### Exemplo de body — Categoria

```json
{
  "descricao": "Eletrônicos"
}
```

---

### Produtos — `/produtos`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/produtos` | Lista todos os produtos |
| `GET` | `/produtos/:id` | Busca produto por ID |
| `GET` | `/produtos/nome/:nome` | Busca produtos por nome |
| `POST` | `/produtos` | Cria um novo produto |
| `PUT` | `/produtos` | Atualiza um produto |
| `DELETE` | `/produtos/:id` | Remove um produto |

#### Exemplo de body — Produto

```json
{
  "nome": "Notebook",
  "preco": 3500.00,
  "categoria": {
    "id": 1
  }
}
```

---

## 🧩 Relacionamentos entre entidades

```
Categoria  1 ──────< Produto
```

- Uma **Categoria** pode ter muitos **Produtos** (`OneToMany`)
- Um **Produto** pertence a uma **Categoria** (`ManyToOne`)
- A deleção de uma categoria remove em cascata os produtos associados (`onDelete: "CASCADE"`)

---

## 🧪 Testes

```bash
# Testes unitários
npm run test

# Testes com coverage
npm run test:cov

# Testes end-to-end
npm run test:e2e
```

---

## 🧹 Qualidade de Código

O projeto utiliza **ESLint** e **Prettier** para padronização do código.

```bash
# Verificar e corrigir erros de lint
npm run lint

# Formatar código
npm run format
```

---

## 👩‍💻 Autora

Desenvolvido por **BiaNascimento** como projeto final do Bloco 02.
