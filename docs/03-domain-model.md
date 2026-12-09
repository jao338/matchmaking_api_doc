# 3. Modelo de domínio

## 3.1 Entidades

### Player

Representa uma conta de jogador.

Campos conceituais:
- `id`
- `displayName`
- `region`
- `presenceStatus`: `ONLINE` ou `OFFLINE`
- `matchmakingStatus`: `IDLE`, `QUEUED` ou `IN_MATCH`
- `rating`: ELO atual, inicialmente 1.000
- `createdAt` e `updatedAt`

A separação entre presença e matchmaking evita confundir estar conectado com estar aguardando uma partida.

### QueueEntry

Representa a entrada de um jogador na fila.

Campos conceituais:
- `id`
- `playerId`
- `region`
- `ratingAtEntry`
- `joinedAt`
- `status`: `WAITING`, `RESERVED`, `MATCHED` ou `CANCELLED`

A entrada registra o ELO no momento em que o jogador entrou na fila para permitir auditoria e previsibilidade da rodada. A implementação deve definir se mudanças de ELO externas invalidam ou atualizam essa entrada.

### Match

Representa uma partida.

Campos conceituais:
- `id`
- `region`
- `status`
- `result`: `TEAM_A_WIN`, `TEAM_B_WIN`, `DRAW` ou nulo enquanto não finalizada
- `createdAt`, `startedAt`, `finishedAt`

### Team

Representa uma das duas equipes de uma partida.

Campos conceituais:
- `id`
- `matchId`
- `side`: `A` ou `B`

Uma partida deve possuir exatamente duas equipes.

### MatchPlayer

Entidade associativa entre partida, equipe e jogador.

Campos conceituais:
- `id`
- `matchId`
- `teamId`
- `playerId`
- `ratingBefore`
- `ratingAfter`
- `ratingChange`

Guardar o ELO antes e depois permite explicar o resultado sem depender de reconstruções posteriores.

### RatingHistory

Registra cada alteração de ranking.

Campos conceituais:
- `id`
- `playerId`
- `matchId`
- `ratingBefore`
- `ratingAfter`
- `ratingChange`
- `createdAt`

A relação com a partida deve ser única por jogador e partida para impedir aplicação duplicada.

## 3.2 Relacionamentos

- Player possui várias QueueEntry ao longo do tempo.
- Player participa de várias partidas por meio de MatchPlayer.
- Match possui duas Teams.
- Team possui cinco MatchPlayer.
- MatchPlayer referencia um Player.
- Player possui vários RatingHistory.
- RatingHistory referencia a partida que originou a alteração.

## 3.3 Estados

### Presença do jogador

- `ONLINE`
- `OFFLINE`

### Estado de matchmaking do jogador

- `IDLE`: não está na fila nem em partida.
- `QUEUED`: aguardando seleção.
- `IN_MATCH`: vinculado a uma partida ativa.

### Estado da entrada na fila

- `WAITING`: aguardando seleção.
- `RESERVED`: selecionada temporariamente por uma execução de matchmaking.
- `MATCHED`: vinculada a uma partida criada.
- `CANCELLED`: removida sem formar partida.

### Estado da partida

- `PENDING`: criada, ainda não iniciada.
- `READY`: composição confirmada e pronta.
- `IN_PROGRESS`: em andamento.
- `COMPLETED`: finalizada com resultado.
- `CANCELLED`: cancelada sem resultado competitivo.

Transições permitidas devem ser implementadas explicitamente. Exemplo: `PENDING -> READY -> IN_PROGRESS -> COMPLETED`. Uma partida cancelada ou concluída é terminal no MVP.

## 3.4 Invariantes

- Uma partida possui exatamente duas equipes.
- Cada equipe possui exatamente cinco participantes.
- Um jogador aparece no máximo uma vez na mesma partida.
- Um jogador não pode estar em duas partidas não finalizadas.
- Uma entrada de fila ativa por jogador, no máximo.
- A região da partida corresponde à região de todos os participantes.
- Uma partida concluída possui resultado e horário de finalização.
- Uma partida não concluída não possui alterações de ELO aplicadas.
- Uma alteração de ELO por jogador e partida, no máximo.

## 3.5 Persistência e integridade

Usar constraints e índices no banco sempre que possível, além das validações da aplicação. Operações que reservam jogadores e criam a partida devem ocorrer em transação, com estratégia explícita de concorrência. A aplicação não deve depender apenas de uma consulta prévia para garantir exclusividade.
