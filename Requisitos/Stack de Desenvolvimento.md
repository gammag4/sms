# Stack de desenvolvimento — ESPFOR SMS

## Decisões atuais

| Camada | Tecnologia | Uso |
|---|---|---|
| Backend | Java 21 + Spring Boot | API e regras de negócio |
| Build do backend | Maven no container `maven:3.9-eclipse-temurin-21` | Maven e Java ficam no container; o wrapper do projeto também está disponível |
| Banco de dados | PostgreSQL 17 | Banco relacional local |
| Frontend | React + TypeScript | Interface web |
| Runtime e pacotes do frontend | Node.js 26.13.1 + npm 11.20.0 + pnpm 12.23.0 | Desenvolvimento e dependências do frontend |
| Ambiente local | Docker Compose + VS Code Dev Containers opcional | Containers separados para PostgreSQL, backend e frontend |
| Hospedagem | Nenhuma por enquanto | Execução somente local |

## Organização prevista

- `backend/`: aplicação Spring Boot.
- `frontend/`: aplicação React com TypeScript.
- `.devcontainer/`: configuração opcional para abrir o serviço backend no VS Code.
- `compose.yaml`: serviços locais do PostgreSQL, backend e frontend, com volumes para banco e caches de dependências.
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
