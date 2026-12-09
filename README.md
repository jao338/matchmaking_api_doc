# FPS Matchmaking API

API de matchmaking competitivo para partidas FPS no formato **5v5**, com fila individual (solo queue), separação por região e ranking ELO.

O projeto tem foco em aprendizado e portfólio: explorar modelagem de domínio, algoritmos, consistência de dados, testes e arquitetura backend.

## Visão geral

- Dez jogadores formam uma partida: duas equipes de cinco.
- Cada jogador entra individualmente na fila.
- Uma partida só pode reunir jogadores da mesma região.
- O algoritmo procura compor equipes com médias de ELO equilibradas.
- Todos começam com 1.000 pontos de ELO.
- Parâmetros do matchmaking são configuráveis para facilitar experimentos e evolução.

## Fluxo principal

1. O jogador fica online e entra na fila de sua região.
2. O matchmaking seleciona dez jogadores elegíveis da mesma região.
3. O algoritmo avalia as divisões possíveis em duas equipes de cinco.
4. Uma partida é criada e os jogadores deixam de estar disponíveis na fila.
5. O resultado é registrado e validado.
6. O ELO dos participantes é atualizado e seu histórico é persistido.

## Documentação

- [Visão do produto](docs/01-product-overview.md)
- [Requisitos](docs/02-requirements.md)
- [Modelo de domínio](docs/03-domain-model.md)
- [Algoritmo de matchmaking](docs/04-matchmaking-algorithm.md)
- [Sistema ELO](docs/05-elo-rating.md)
- [Referência da API](docs/06-api-reference.md)
- [Arquitetura](docs/07-architecture.md)
- [Roadmap](docs/08-roadmap.md)
- [ADR-001: Stack tecnológica](decisions/ADR-001-technology-stack.md)
- [ADR-002: Fila solo e escopo inicial](decisions/ADR-002-solo-queue.md)

## Stack proposta

- Node.js e TypeScript (strict)
- Fastify
- PostgreSQL
- Prisma
- Zod
- Vitest
- Docker Compose

Redis e WebSocket ficam para etapas futuras. O PostgreSQL é a fonte persistente da verdade desde o início.

## Status

**Fase atual: especificação inicial.** As regras documentadas são a primeira versão do escopo e poderão ser ajustadas conforme os testes e a implementação revelarem necessidades.

## Princípios do projeto

- Regras de negócio independentes do framework e do banco.
- Algoritmo determinístico e testável.
- Configurações explícitas, validadas e documentadas.
- Persistência consistente em operações críticas.
- Complexidade adicionada conforme necessidade real, não por antecipação.

## Desenvolvimento

Os comandos de instalação, execução, migrations e testes serão documentados quando a estrutura da aplicação for criada.
