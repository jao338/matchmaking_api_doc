# 5. Sistema de ranking ELO

## 5.1 Objetivo

Manter um rating individual que estime a força competitiva de cada jogador. O ELO é atualizado após a conclusão válida de uma partida.

ELO não representa nível absoluto: é uma estimativa relativa que evolui conforme os resultados.

## 5.2 Regras iniciais

- ELO inicial padrão: 1.000.
- Rating individual por jogador.
- Resultado da partida é entre Equipe A e Equipe B.
- A expectativa de vitória é calculada com base nos ELOs médios das equipes.
- Todos os jogadores de uma equipe recebem atualização baseada no resultado coletivo e na expectativa daquela equipe.
- Empates são suportados matematicamente.
- O fator K é configurável.

## 5.3 Fórmula

Expectativa de resultado da Equipe A:

`EA = 1 / (1 + 10 ^ ((RB - RA) / 400))`

Onde:
- `RA`: ELO médio da Equipe A.
- `RB`: ELO médio da Equipe B.
- `EA`: expectativa de resultado da Equipe A.

Expectativa da Equipe B:

`EB = 1 - EA`

Atualização individual:

`newRating = oldRating + K * (actualScore - expectedScore)`

Pontuação real:
- vitória: `1`;
- empate: `0.5`;
- derrota: `0`.

Para jogadores da Equipe A, usar `EA` como expectativa; para jogadores da Equipe B, usar `EB`.

## 5.4 Exemplo de parâmetros

- `initialRating = 1000`
- `kFactor = 32`
- `ratingScale = 400`

Esses valores são defaults iniciais para experimentação. Devem ser configuráveis e testados por simulações. Não são uma afirmação de que sejam os melhores parâmetros para todo FPS.

## 5.5 Arredondamento

O cálculo deve preservar precisão decimal durante as operações. Definir uma política única de arredondamento na persistência e nos testes (por exemplo, arredondar o rating final para inteiro). A mesma política deve ser aplicada a todos os participantes.

## 5.6 Resultado e idempotência

A finalização da partida deve:
1. validar estado e resultado;
2. calcular os dez novos ratings;
3. persistir resultado, horário de conclusão, ratings antes/depois e histórico;
4. marcar a partida como `COMPLETED`;
5. concluir tudo em uma transação.

A operação deve ser idempotente. Uma segunda tentativa de registrar resultado não pode gerar uma segunda atualização de ELO. Uma constraint única por `playerId + matchId` em RatingHistory ajuda a proteger essa regra.

## 5.7 Casos de teste

- Vitória da Equipe A.
- Vitória da Equipe B.
- Empate.
- Equipes com ratings iguais.
- Equipe favorita vence.
- Equipe azarona vence.
- K diferente conforme configuração.
- Arredondamento consistente.
- Tentativa duplicada de finalizar partida.
- Falha no meio da transação não deixa ratings parcialmente atualizados.
