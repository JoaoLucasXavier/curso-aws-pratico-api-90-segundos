# API REST com LoopBack 4, MySQL e Docker (Curso AWS na Prática)

![Node.js](https://img.shields.io/badge/Node.js-14-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![LoopBack](https://img.shields.io/badge/LoopBack-4-3F5DFF?logo=loopback&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-5.7-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

API REST de **cadastro de produtos** feita com **LoopBack 4 (Node.js + TypeScript)** e **MySQL**, com ambiente de desenvolvimento em **Docker** e a aplicação gerenciada pelo **PM2**. O ambiente prepara a base de uma API que depois vai para a nuvem da AWS.

> **Origem:** este repositório é um fork do material da aula 5 do curso **AWS na Prática**, do canal [Um Inventor Qualquer](https://www.youtube.com/c/UmInventorQualquer) (vídeo: [Criando uma API em 90 segundos](https://youtu.be/bU4M9tZhsTs)). Usei o projeto para estudar e corrigi o build da imagem Docker da API: o pacote `mysql-client` foi trocado por `default-mysql-client`, já que o original não existe mais nas versões atuais do Debian usadas pela imagem `node:14`.

## O que o projeto demonstra

- **API REST gerada com LoopBack 4**: model, datasource, repository e controller CRUD (veja o passo a passo em [docs/api.md](docs/api.md)).
- **Arquitetura em camadas**: Controller → Repository → DataSource → MySQL.
- **Documentação OpenAPI** e **API Explorer** (Swagger UI) gerados automaticamente.
- **Ambiente Docker** com containers separados para a API e o banco.
- **Script de inicialização** que espera o MySQL ficar disponível, compila o projeto, roda as **migrations** e sobe a API com **PM2**.
- Configuração por **variáveis de ambiente** ([docker/loopback/docker.env](docker/loopback/docker.env)).

## Arquitetura

```
┌────────────────────────────────┐          ┌──────────────────────┐
│ cursoaws_api  (node:14 + PM2)  │  :3306   │ cursoaws_mysql       │
│ LoopBack 4 :3001               │ ───────► │ MySQL 5.7            │
│ • ProductController (CRUD)     │          │ db: dev_cursoaws     │
│ • ProductRepository            │          └──────────────────────┘
│ • MysqlDataSource              │
└────────────────────────────────┘
```

## Estrutura

```
.
├── docker-compose.yml
├── docker
│   ├── dev-init.sh            # Primeira execução: instala deps, builda e sobe
│   ├── dev-build.sh           # Builda as imagens
│   ├── dev-up.sh              # Sobe os containers
│   ├── loopback/              # Dockerfile, start.sh, PM2 e variáveis da API
│   └── mysql/                 # Dockerfile do MySQL
├── docs
│   ├── api.md                 # Como a API foi gerada com o LoopBack CLI
│   └── docker.md              # Detalhes do ambiente Docker
└── www/api                    # Código da API (LoopBack 4)
    └── src
        ├── controllers/       # ping e product
        ├── datasources/       # Conexão MySQL
        ├── models/            # Product
        └── repositories/      # ProductRepository
```

## Model `Product`

| Campo      | Tipo   | Obrigatório | Observação          |
| ---------- | ------ | ----------- | ------------------- |
| `id`       | number | auto        | Gerado pelo banco   |
| `name`     | string | sim         |                     |
| `category` | string | sim         |                     |
| `cost`     | number | não         | Padrão `0`          |
| `price`    | number | sim         |                     |

## Endpoints

| Método | Rota              | Descrição                              |
| ------ | ----------------- | -------------------------------------- |
| GET    | `/ping`           | Health check                           |
| POST   | `/products`       | Cadastra um produto                    |
| GET    | `/products`       | Lista produtos (aceita filtros)        |
| GET    | `/products/count` | Conta os produtos                      |
| PATCH  | `/products`       | Atualiza produtos em lote (por filtro) |
| GET    | `/products/{id}`  | Busca um produto                       |
| PATCH  | `/products/{id}`  | Atualiza parcialmente um produto       |
| PUT    | `/products/{id}`  | Substitui um produto                   |
| DELETE | `/products/{id}`  | Remove um produto                      |

## Como executar

### Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) e Docker Compose
- [Node.js](https://nodejs.org/) e npm (o script de inicialização instala as dependências da API pela máquina host)

### Primeira execução (Linux / macOS)

```bash
git clone https://github.com/JoaoLucasXavier/curso-aws-pratico-api-90-segundos.git
cd curso-aws-pratico-api-90-segundos

./docker/dev-init.sh
```

O script instala as dependências da API, builda as imagens `cursoaws_api` e `cursoaws_mysql` e sobe os containers.

### Execuções seguintes

```bash
./docker/dev-up.sh
```

### Windows

```bash
cd www/api && npm install && cd ../..
docker build -t cursoaws_api -f docker/loopback/Dockerfile .
docker build -t cursoaws_mysql -f docker/mysql/Dockerfile .
docker-compose up
```

### Acessar

| Recurso       | URL                                  |
| ------------- | ------------------------------------ |
| API           | http://localhost:3001                |
| API Explorer  | http://localhost:3001/explorer       |
| OpenAPI spec  | http://localhost:3001/openapi.json   |
| MySQL         | `localhost:3306` (root / root)       |

Exemplo:

```bash
curl -X POST http://localhost:3001/products \
  -H "Content-Type: application/json" \
  -d '{"name": "Notebook", "category": "Eletrônicos", "cost": 2500, "price": 3500}'
```

Para abrir um terminal dentro do container da API: `./docker/loopback/ssh.sh`.

Mais detalhes em [docs/docker.md](docs/docker.md) e [docs/api.md](docs/api.md).

## Tecnologias

- Node.js / TypeScript
- LoopBack 4
- MySQL 5.7
- Docker / Docker Compose
- PM2
- OpenAPI / Swagger (API Explorer)
- Mocha, ESLint e Prettier

## Créditos

- Projeto original: [Um Inventor Qualquer](https://github.com/UmInventorQualquer), curso AWS na Prática (Wesley Milan).
- Fork e ajustes: **João Lucas Xavier Gonçalves**, [LinkedIn](https://www.linkedin.com/in/joaolucasxaviergoncalves/) · [GitHub](https://github.com/JoaoLucasXavier)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
