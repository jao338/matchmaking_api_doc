# 8. Roadmap

## Fase 0 — Especificação

- [x] Definir FPS competitivo 5v5.
- [x] Definir fila solo.
- [x] Definir separação estrita por região.
- [x] Definir ELO inicial em 1.000.
- [x] Definir parâmetros configuráveis.
- [x] Documentar visão, requisitos, domínio, algoritmo, ELO, API e arquitetura.

## Fase 1 — Fundação técnica

- [ ] Inicializar Node.js e TypeScript strict.
- [ ] Configurar Fastify.
- [ ] Configurar PostgreSQL, Prisma e migrations.
- [ ] Configurar Docker Compose.
- [ ] Configurar Zod, Vitest, ESLint e Prettier.
- [ ] Implementar tratamento global de erros e logs estruturados.
- [ ] Criar health check.

## Fase 2 — Jogadores

- [ ] Modelar Player.
- [ ] Implementar cadastro, consulta, atualização e listagem.
- [ ] Implementar presença online/offline.
- [ ] Criar seed de jogadores por região e ELO.
- [ ] Testar regras de estado.

## Fase 3 — Fila

- [ ] Modelar QueueEntry.
- [ ] Implementar entrada e saída.
- [ ] Impedir entradas duplicadas.
- [ ] Consultar fila por região.
- [ ] Implementar reserva atômica de candidatos.
- [ ] Testar concorrência.

## Fase 4 — Algoritmo

- [ ] Implementar seleção de dez candidatos.
- [ ] Implementar compatibilidade por região e tolerância ELO.
- [ ] Implementar divisão 5v5 com menor diferença de médias.
- [ ] Implementar desempate determinístico.
- [ ] Externalizar parâmetros e validar configuração.
- [ ] Criar testes unitários e simulações.

## Fase 5 — Partidas

- [ ] Modelar Match, Team e MatchPlayer.
- [ ] Criar partidas transacionalmente.
- [ ] Implementar transições de estado.
- [ ] Implementar consulta de partidas.
- [ ] Implementar registro de resultado idempotente.

## Fase 6 — ELO

- [ ] Implementar cálculo ELO puro.
- [ ] Persistir RatingHistory.
- [ ] Atualizar os dez participantes em transação.
- [ ] Implementar consulta de histórico e leaderboard.
- [ ] Testar vitória, derrota, empate e duplicidade.

## Fase 7 — Qualidade e evolução

- [ ] Testes E2E.
- [ ] Testes de carga e métricas.
- [ ] Revisar segurança e autorização.
- [ ] Avaliar worker assíncrono.
- [ ] Avaliar Redis.
- [ ] Avaliar WebSocket.
- [ ] Avaliar party queue e configurações avançadas.

## Critério de conclusão do MVP

O MVP estará funcional quando for possível cadastrar jogadores, colocá-los online, inserir dez jogadores da mesma região na fila, gerar uma partida 5v5 equilibrada, registrar seu resultado e atualizar o ELO de todos os participantes sem duplicidade ou inconsistência.
