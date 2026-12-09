# 6. Referência inicial da API

> Documento de contrato preliminar. Os caminhos e payloads podem ser refinados durante a implementação, mas devem permanecer alinhados às regras de domínio.

Prefixo: `/api/v1`

## 6.1 Convenções

- JSON para request e response.
- IDs opacos (UUID recomendado).
- Datas em ISO 8601 UTC.
- Paginação por `page` e `pageSize).
- Erros com estrutura consistente: `code`, `message` e, quando necessário, `details`.
- Validação de entrada na borda HTTP.
- Autenticação e autorização serão definidas antes de exposição pública.

## 6.2 Jogadores

| Método | Caminho | Descrição |
|---|---|---|
| POST | `/players` | Cadastrar jogador. |
| GET | `/players` | Listar jogadores com filtros e paginação. |
| GET | `/players/:playerId` | Consultar jogador. |
| PATCH | `/players/:playerId` | Atualizar campos permitidos. |

Exemplo de criação:

```json
{
  "displayName": "PlayerOne",
  "region": "SA"
}
```

O ELO não deve ser aceito livremente no cadastro público. O sistema atribui o valor inicial configurado (1.000 por padrão).

## 6.3 Presença e fila

| Método | Caminho | Descrição |
|---|---|---|
| PATCH | `/players/:playerId/presence` | Atualizar presença online/offline. |
| POST | `/queue/entries` | Entrar na fila individual. |
| DELETE | `/queue/entries/me` | Sair da fila, se ainda não reservada. |
| GET | `/queue` | Consultar fila, opcionalmente por região. |

A região é obtida do perfil ou validada contra ele; o cliente não deve conseguir escolher outra região arbitrariamente no pedido de entrada.

## 6.4 Matchmaking

| Método | Caminho | Descrição |
|---|---|---|
| POST | `/matchmaking/runs` | Executar uma rodada de matchmaking (uso administrativo/interno no MVP). |
| GET | `/matchmaking/status` | Consultar estado resumido do processo. |

A execução deve ser protegida por autorização. Em versões futuras, o processamento poderá ocorrer em worker agendado ou fila.

## 6.5 Partidas

| Método | Caminho | Descrição |
|---|---|---|
| GET | `/matches` | Listar partidas com filtros. |
| GET | `/matches/:matchId` | Consultar partida e equipes. |
| POST | `/matches/:matchId/start` | Iniciar partida pronta. |
| POST | `/matches/:matchId/result` | Registrar resultado e aplicar ELO. |

Exemplo de resultado:

```json
{
  "result": "TEAM_A_WIN"
}
```

Valores permitidos: `TEAM_A_WIN`, `TEAM_B_WIN`, `DRAW`.

O endpoint de resultado deve aceitar uma chave de idempotência ou aplicar proteção equivalente por estado/constraint para impedir processamento duplicado.

## 6.6 Ranking

| Método | Caminho | Descrição |
|---|---|---|
| GET | `/players/:playerId/rating-history` | Consultar histórico ELO do jogador. |
| GET | `/leaderboards` | Consultar classificação por região (e filtros futuros). |

## 6.7 Resposta de erro

Exemplo:

```json
{
  "code": "PLAYER_ALREADY_QUEUED",
  "message": "Player already has an active queue entry."
}
```

Códigos esperados incluem:
- `PLAYER_NOT_FOUND`
- `PLAYER_OFFLINE`
- `PLAYER_ALREADY_QUEUED`
- `PLAYER_ALREADY_IN_MATCH`
- `INSUFFICIENT_PLAYERS`
- `MATCH_NOT_FOUND`
- `INVALID_MATCH_STATE`
- `MATCH_RESULT_ALREADY_RECORDED`
- `INVALID_MATCHMAKING_CONFIGURATION`

## 6.8 Observações

- A API não deve expor operações administrativas sem autenticação/autorização.
- A consulta de fila deve evitar exposição desnecessária de dados pessoais.
- Contratos finais devem ser cobertos por testes e documentação OpenAPI.
