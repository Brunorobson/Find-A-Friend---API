# Find a Friend API · protótipo inicial

Protótipo anterior à implementação do domínio de adoção de animais. O código atual prepara o servidor Fastify, validação de ambiente, registro de cookies e configuração JWT com TypeScript.

Este repositório preserva a base do estudo. O repositório [findafriend-api](https://github.com/Brunorobson/findafriend-api) reúne a estrutura mais recente do desafio. Para ver os fluxos de academias e check-ins que inspiraram a base, consulte [03-api-solid](https://github.com/Brunorobson/03-api-solid).

## Executar localmente

Use Node.js 22 LTS com npm. Copie o exemplo de ambiente, defina um `JWT_SECRET` local e configure a `DATABASE_URL` conforme a instância PostgreSQL que pretende usar.

```bash
npm ci
cp .env-example .env
npm run start:dev
```

O código HTTP está em [src/app.ts](src/app.ts) e as configurações do Prisma e do PostgreSQL podem ser consultadas em [prisma/](prisma/) e [docker-compose.yml](docker-compose.yml).
