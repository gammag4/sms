# ESPFOR SMS

Este repositório contém os requisitos do sistema e o ambiente local de desenvolvimento. O ambiente usa VS Code Dev Containers e Docker Compose para fornecer Java 21, Node.js 26.13.1, npm 11.20.0, pnpm 12.23.0 e PostgreSQL sem exigir que esses runtimes sejam instalados diretamente no computador.

> O backend Spring Boot e o frontend React ainda precisam ser criados dentro de `backend/` e `frontend/`. O ambiente de desenvolvimento e o banco local já estão configurados.

## Pré-requisitos

Instale:

1. Docker Engine com Docker Compose v2 (ou Docker Desktop).
2. Visual Studio Code.
3. A extensão **Dev Containers** (`ms-vscode-remote.remote-containers`) no VS Code.

Java 21, Node.js 26.13.1, npm 11.20.0, pnpm 12.23.0 e o cliente PostgreSQL serão instalados no contêiner de desenvolvimento. Maven será usado pelo Maven Wrapper do projeto, não precisa ser instalado globalmente.

## Primeira inicialização

1. Clone o repositório e abra a pasta no VS Code.
2. Crie o arquivo local de ambiente:

   ```sh
   cp .env.example .env
   ```

3. Edite `.env` e substitua `YOUR_LOCAL_POSTGRES_PASSWORD_HERE` por uma senha local. Não compartilhe nem versione esse arquivo.
4. No VS Code, execute **Dev Containers: Reopen in Container** pela Command Palette. O VS Code construirá o contêiner de desenvolvimento e iniciará o PostgreSQL.

Também é possível iniciar os contêineres pelo terminal:

```sh
docker compose up --build -d
```

Depois, abra a pasta no VS Code e escolha **Dev Containers: Reopen in Container** para trabalhar dentro do contêiner `dev`.

Ao terminar, confira as versões disponíveis no terminal integrado:

```sh
java -version
node --version
pnpm --version
```

## Banco de dados

O PostgreSQL fica disponível:

- Para aplicações rodando **dentro do Dev Container**: host `postgres`, porta `5432`.
- Para ferramentas rodando **no computador** (por exemplo, DBeaver): host `localhost`, porta `5432`.

Valores locais padrão:

- Banco: `espfor`
- Usuário: `espfor_dev`
- Senha: a definida no `.env`

As variáveis `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` e `SPRING_DATASOURCE_PASSWORD` já são passadas ao contêiner `dev`. Configure o backend para lê-las.

## Criar o backend Spring Boot

Crie o projeto em `backend/` pelo [Spring Initializr](https://start.spring.io/), com:

- Java 21
- Maven
- Spring Boot
- Dependências sugeridas: Spring Web, Spring Data JPA, PostgreSQL Driver, Validation, Spring Security, Flyway Migration e Spring Boot DevTools.

Mantenha o Maven Wrapper (`mvnw`, `mvnw.cmd` e `.mvn/wrapper/`) no repositório. Para iniciar o backend, no terminal do Dev Container:

```sh
cd backend
./mvnw spring-boot:run
```

O backend deve escutar em `0.0.0.0:8080` para ficar acessível pelo computador. Use Flyway para versionar as alterações do esquema do banco; evite depender de criação automática do esquema em ambientes compartilhados.

## Criar o frontend React

No terminal do Dev Container, a partir da raiz:

```sh
pnpm create vite frontend --template react-ts
cd frontend
pnpm install
pnpm dev --host 0.0.0.0
```

Abra `http://localhost:5173`. O Vite deve escutar em `0.0.0.0` para ficar acessível pelo computador. O backend estará em `http://localhost:8080`.

Mantenha `pnpm-lock.yaml` no repositório e fixe a versão do pnpm no campo `packageManager` de `frontend/package.json`.

## Persistência e comandos úteis

O volume `postgres_data` preserva os dados do banco entre reinicializações.

```sh
docker compose ps
docker compose logs -f postgres
docker compose stop
docker compose down
```

`docker compose down` preserva o banco. **Não execute `docker compose down -v` a menos que queira apagar permanentemente o volume e todos os dados locais do PostgreSQL.**

## Segredos e segurança

- `.env.example` contém apenas placeholders; `.env` é local e ignorado pelo Git.
- Nunca coloque credenciais reais, tokens ou chaves no código, README ou histórico do Git.
- O PostgreSQL está vinculado a `127.0.0.1`, portanto não fica exposto diretamente à rede local.
- Esta configuração é somente para desenvolvimento local, não para produção.

## Reprodutibilidade

O ambiente fixa as versões principais do Java, Node e PostgreSQL, e a imagem de desenvolvimento fixa uma versão do pnpm. Ao iniciar o desenvolvimento do sistema, mantenha também:

- o Maven Wrapper e versões de dependências registradas em `pom.xml`;
- `pnpm-lock.yaml` e a versão exata de pnpm em `package.json`;
- versões de imagem e ferramentas atualizadas de forma coordenada.

Tags de imagem de versão principal podem receber atualizações de patch. Para reproduções byte a byte, fixe tags de patch ou digests das imagens e registre as versões exatas adotadas pelo projeto.
