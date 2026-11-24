# Stack de desenvolvimento — ESPFOR SMS

## Decisões atuais

| Camada | Tecnologia | Uso |
|---|---|---|
| Backend | Java 21 + Spring Boot | API e regras de negócio |
| Build do backend | Maven Wrapper | Build reproduzível sem Maven global |
| Banco de dados | PostgreSQL 17 | Banco relacional local |
| Frontend | React + TypeScript | Interface web |
| Runtime e pacotes do frontend | Node.js 26.13.1 + npm 11.20.0 + pnpm 12.23.0 | Desenvolvimento e dependências do frontend |
| Ambiente local | Docker Compose + VS Code Dev Containers | PostgreSQL e ferramentas de desenvolvimento |
| Hospedagem | Nenhuma por enquanto | Execução somente local |

## Organização prevista

- `backend/`: aplicação Spring Boot.
- `frontend/`: aplicação React com TypeScript.
- `.devcontainer/`: configuração e imagem do ambiente de desenvolvimento.
- `compose.yaml`: serviços locais do PostgreSQL e do contêiner de desenvolvimento.
- `.env.example`: nomes e placeholders das configurações locais; valores reais ficam em `.env`, ignorado pelo Git.

## Componentes recomendados

- API REST para comunicação entre React e Spring Boot.
- Spring Data JPA e driver PostgreSQL para persistência.
- Flyway para versionamento do esquema do banco.
- Spring Security para autenticação e autorização por perfil.
- OpenAPI para documentação da API.
- Armazenamento privado local de arquivos durante o desenvolvimento, mantendo metadados no PostgreSQL; permitir substituir esse armazenamento futuramente.
- Biblioteca Java para criação de PDFs de declarações e certificados, escolhida durante a implementação.

As dependências do backend devem ser declaradas no `pom.xml`; as do frontend, no `package.json`, com `pnpm-lock.yaml` versionado. As configurações desta stack são para desenvolvimento local e não representam configuração de produção.
