# ESPFOR SMS

Ambiente local de desenvolvimento com Docker Compose para PostgreSQL, backend Spring Boot e frontend React. Java, Node.js, pnpm e Maven executam nos containers; não é necessário instalá-los no computador.

## Pré-requisitos

- Docker Engine com Docker Compose v2 ou Docker Desktop.
- Git e um editor de código (VS Code é recomendado).

O fluxo padrão usa apenas Docker Compose; a extensão Dev Containers do VS Code é opcional.

## Abrir um módulo no VS Code dentro de um container

Instale a extensão **Dev Containers** e abra somente a pasta do módulo desejado:

- Backend: abra `backend/` e execute **Dev Containers: Reopen in Container**.
- Frontend: abra `frontend/` e execute **Dev Containers: Reopen in Container**.

Cada pasta tem sua própria configuração. A do backend inicia `database` e `backend`; a do frontend inicia os três serviços para que a Vite também alcance a API. Para abrir a raiz do repositório, a configuração raiz continua selecionando o backend.

As configurações dos módulos usam `shutdownAction: none`, então fechar a janela do VS Code não para os serviços. Para pará-los, execute na raiz do repositório:

```sh
docker compose down
```

## Primeira inicialização

1. Clone o repositório e entre na pasta do projeto.
2. Crie o arquivo local de variáveis de ambiente:

   ```sh
   cp .env.example .env
   ```

3. Edite `.env` e substitua `YOUR_LOCAL_POSTGRES_PASSWORD_HERE` por uma senha local. Não versione nem compartilhe esse arquivo.
4. Construa e inicie os serviços:

```sh
docker compose up --build -d
```

O Compose inicia o banco, o backend e o frontend. O frontend instala dependências com `pnpm install --frozen-lockfile` ao iniciar, depois executa o Vite.

## Acessar e verificar

- Frontend: <http://localhost:5173>
- Backend: <http://localhost:8080>
- PostgreSQL no computador: host `localhost`, porta `5432`.

Dentro da rede Docker, o backend conecta ao PostgreSQL pelo host `database:5432`; o proxy da Vite encaminha `/api` para `backend:8080`.

Para conferir os runtimes:

```sh
docker compose exec backend java -version
docker compose exec backend mvn -version
docker compose exec frontend node --version
docker compose exec frontend npm --version
docker compose exec frontend pnpm --version
```

## Desenvolvimento

Os diretórios `backend/` e `frontend/` são montados nos containers. Alterações no código ficam no host e são refletidas nos serviços.

Se preferir abrir o backend dentro do VS Code Dev Container, use **Dev Containers: Reopen in Container**. Essa configuração inicia o banco e o backend; para também iniciar o frontend, execute `docker compose up -d frontend` no terminal do host.

Comandos úteis:

```sh
docker compose logs -f                 # logs de todos os serviços
docker compose logs -f backend         # logs do Spring Boot
docker compose logs -f frontend        # logs do Vite
docker compose exec backend mvn test   # testes do backend
docker compose exec frontend pnpm lint # lint do frontend
docker compose exec frontend pnpm build
```

O volume `frontend_node_modules` mantém as dependências do frontend no container, separadas das dependências instaladas no host. Se alterar `package.json` ou `pnpm-lock.yaml`, o serviço executa novamente `pnpm install` ao iniciar; também é possível instalar manualmente:

```sh
docker compose exec frontend pnpm install --frozen-lockfile
```

O volume `maven_cache` conserva downloads do Maven em `/root/.m2` e evita baixá-los novamente a cada recriação do container.

## Parar e persistência

```sh
docker compose stop
docker compose down
```

Os comandos acima preservam os volumes. `postgres_data` contém o banco; `frontend_node_modules` e `maven_cache` contêm dependências/cache. **`docker compose down -v` apaga todos esses volumes**, incluindo os dados locais do banco.

## Stack e versões

- Backend: Java 21, Spring Boot e Maven.
- Banco: PostgreSQL 17.
- Frontend: Node.js 26.13.1, npm da imagem Node e pnpm 12.23.0.

As portas publicadas ficam limitadas a `127.0.0.1`, portanto os serviços destinam-se ao uso local. Esta configuração não é de produção.

## Segredos

- `.env.example` contém placeholders; `.env` contém as credenciais locais e é ignorado pelo Git.
- Nunca grave senhas reais, tokens ou chaves no código ou nos arquivos versionados.
