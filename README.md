# Angulinho — CRUD de Produtos

Front-end em Angular 22 com cadastro e login de usuários e CRUD de produtos consumindo uma API REST.

![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
![Vitest](https://img.shields.io/badge/testes-Vitest-6E9F18?logo=vitest&logoColor=white)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

> Contexto: projeto de estudo feito em setembro de 2026 para praticar o Angular moderno (componentes standalone, novo controle de fluxo `@for`/`@empty`, `loadComponent`). O repositório contém só o front-end; a API é um serviço separado em `http://localhost:3000`.

## Sobre

O app tem uma landing page com acesso a login e cadastro, uma tela inicial e o gerenciamento de produtos (nome e preço). Toda a comunicação é feita por `HttpClient` em dois serviços: `AuthService` (`/register` e `/login`) e `ProdutoService` (`/products`).

A estrutura segue o padrão atual do Angular CLI: componentes standalone, rotas declaradas em `app.routes.ts` (o login é carregado sob demanda com `loadComponent`), `provideHttpClient()` na configuração da aplicação e formulários com `FormsModule`/`ngModel`. Os testes usam Vitest com jsdom.

O login apenas valida as credenciais na API e redireciona para a tela inicial; não há guarda de rota nem armazenamento de sessão. Os números exibidos nos cards da tela inicial são fixos no template.

## Funcionalidades

- Landing page com acesso a login e cadastro
- Cadastro de usuário com nome, e-mail, senha e cargo (usuário ou administrador)
- Login com mensagem de erro vinda da API
- Listagem de produtos com preço formatado e estado vazio
- Cadastro de produto
- Página de detalhe com edição e exclusão (com confirmação)
- Layout responsivo

## Demonstração

| Landing page | Cadastro |
|---|---|
| ![Landing page](docs/screenshots/01-inicio.png) | ![Cadastro de usuário](docs/screenshots/03-cadastro.png) |

| Login | Detalhe do produto |
|---|---|
| ![Login](docs/screenshots/02-login.png) | ![Edição e exclusão de produto](docs/screenshots/05-produto-detalhe.png) |

![Lista e cadastro de produtos](docs/screenshots/04-produtos.png)

<img src="docs/screenshots/06-produtos-mobile.png" alt="Lista de produtos no celular" width="300">

As capturas foram feitas com uma API fictícia local que segue o contrato descrito abaixo.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Framework | Angular 22 (standalone components), RxJS 7 |
| Linguagem | TypeScript 6 |
| Estilo | SCSS |
| Testes | Vitest + jsdom |
| Formatação | Prettier |

## Estrutura do projeto

```
src/app/
├── landing-page/       # página pública inicial
├── login/ register/    # autenticação
├── home/               # tela inicial após o login
├── produto/            # lista e cadastro de produtos
├── produto-detalhe/    # edição e exclusão
├── navbar/             # menu superior
├── services/           # AuthService e ProdutoService
└── app.routes.ts
```

## Como executar

### Pré-requisitos

- Node.js 22 e npm
- Uma API rodando em `http://localhost:3000` com os endpoints abaixo

| Método | Rota | Corpo | Resposta |
|---|---|---|---|
| POST | `/register` | `{ name, email, password, cargo }` | `{ message, user }` |
| POST | `/login` | `{ email, password }` | `{ message, user }` (erro com `{ message }`) |
| GET | `/products` | — | `Product[]` |
| GET | `/products/:id` | — | `Product` |
| POST | `/products` | `{ name, price }` | `Product` |
| PUT | `/products/:id` | `{ name, price }` | `Product` |
| DELETE | `/products/:id` | — | — |

`Product` é `{ id: number, name: string, price: number }`. A API precisa liberar CORS para `http://localhost:4200`. O endereço fica nos serviços em `src/app/services/`.

### Instalação e execução

```bash
git clone https://github.com/EduardoLazaroo/angulinho.git
cd angulinho
npm ci
npm start          # http://localhost:4200
```

### Testes e build

```bash
npm test           # Vitest
npm run build      # saída em dist/angulinho
```

## Autor

**Eduardo Lázaro** — [GitHub](https://github.com/EduardoLazaroo) · [LinkedIn](https://www.linkedin.com/in/eduardo-lazaro666/)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
