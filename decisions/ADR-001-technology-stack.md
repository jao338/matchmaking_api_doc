# ADR-001 — Stack tecnológica

- **Status:** Aceita
- **Data:** 2026-12-09

## Contexto

O projeto precisa de uma stack backend moderna, tipada e adequada para estudar APIs, persistência relacional, testes e evolução gradual.

## Decisão

- Node.js + TypeScript strict.
- Fastify como framework HTTP.
- PostgreSQL como banco relacional principal.
- Prisma como ORM e ferramenta de migrations.
- Zod para validação em runtime.
- Vitest para testes.
- Docker Compose para ambiente local.

## Consequências

- O domínio não deve depender dos detalhes do Fastify ou Prisma.
- PostgreSQL mantém a fonte persistente da verdade.
- Redis e WebSocket não fazem parte do MVP.
- A escolha poderá ser revisitada caso os requisitos reais mudem.

## Alternativas consideradas

- Express: conhecido e válido, mas Fastify é a escolha deste projeto para explorar uma alternativa moderna e com bom suporte a TypeScript.
- Redis desde o início: adiado para evitar infraestrutura adicional antes de medir necessidade.
