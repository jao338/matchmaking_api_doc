# 7. Arquitetura

## 7.1 Diretriz

Adotar uma arquitetura modular com separação entre domínio, casos de uso e adaptadores de infraestrutura. Evitar camadas e abstrações sem responsabilidade real.

O algoritmo de matchmaking e o cálculo ELO não devem depender de Fastify, Prisma ou PostgreSQL.

## 7.2 Stack inicial

- Node.js
- TypeScript (`strict: true`)
- Fastify
- PostgreSQL
- Prisma
- Zod
- Vitest
- Docker Compose
- ESLint e Prettier

Redis, WebSocket e workers externos ficam fora da primeira entrega.

## 7.3 Módulos de domínio

- **players:** cadastro, perfil e presença.
- **queues:** entradas, saídas e consulta da fila.
- **matchmaking:** seleção de candidatos e composição das equipes.
- **matches:** ciclo de vida, participantes e resultados.
- **ranking:** cálculo ELO e histórico.

## 7.4 Organização sugerida

```text
src/
├── modules/
│   ├── players/
│   │   ├── domain/
│   │   ├── application/
│   │   └── http/
│   ├── queues/
│   │   ├── domain/
│   │   ├── application/
│   │   └── http/
│   ├── matchmaking/
│   │   ├── domain/
│   │   ├── application/
│   │   └── http/
│   ├── matches/
│   │   ├── domain/
│   │   ├── application/
│   │   └── http/
│   └── ranking/
│       ├── domain/
│       ├── application/
│       └── http/
├── infra/
│   ├── database/
│   └── http/
├── shared/
│   ├── errors/
│   └── types/
├── app.ts
└── server.ts

prisma/
├── schema.prisma
└── migrations/

tests/
├── unit/
├── integration/
└── e2e/
```

Criar diretórios quando houver código correspondente. Não é necessário criar arquivos vazios ou interfaces para toda classe.

## 7.5 Responsabilidades

- **Domain:** entidades, value objects, invariantes e políticas puras.
- **Application:** casos de uso e coordenação de operações.
- **HTTP:** rotas, schemas de entrada/saída e mapeamento de erros.
- **Infrastructure:** Prisma, persistência, logging e integrações externas.

A aplicação pode usar Actions/use cases sem introduzir Services e Repositories genéricos por convenção. Portas de persistência devem existir quando ajudarem a isolar domínio, testar ou trocar infraestrutura.

## 7.6 Fluxo de criação de partida

1. Um caso de uso obtém candidatos elegíveis por região.
2. A política de seleção escolhe o grupo de dez.
3. O algoritmo puro retorna a divisão mais equilibrada.
4. A aplicação tenta reservar as entradas de fila.
5. Em transação, cria Match, Teams e MatchPlayers e atualiza os estados.
6. Se houver conflito de concorrência, a tentativa é rejeitada e pode ser repetida com candidatos atualizados.

A transação deve ser curta e não deve conter chamadas externas.

## 7.7 Persistência e concorrência

PostgreSQL é a fonte da verdade. Índices, constraints e transações devem proteger invariantes críticas. A estratégia concreta de locking/isolamento será escolhida durante a implementação e testada com execuções concorrentes.

Redis poderá ser introduzido para acelerar filas, coordenação ou publicação de eventos, mas não deve se tornar a única fonte de verdade dos estados de jogadores e partidas.

## 7.8 Testabilidade

- Algoritmo recebe dados e configuração explícitos.
- Cálculo ELO recebe ratings, resultado e parâmetros.
- Casos de uso dependem de contratos claros.
- Testes unitários não precisam de banco.
- Testes de integração usam PostgreSQL real em ambiente controlado.
