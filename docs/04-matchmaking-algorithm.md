# 4. Algoritmo de matchmaking

## 4.1 Objetivo

Selecionar dez jogadores elegíveis de uma mesma região e dividi-los em duas equipes de cinco, minimizando a diferença entre os ELOs médios das equipes.

O algoritmo deve ser uma unidade de domínio pura: recebe candidatos e configuração, retorna uma proposta de composição ou informa que não há jogadores suficientes. Não acessa banco, Redis, HTTP ou relógio do sistema diretamente.

## 4.2 Elegibilidade

Um jogador é elegível quando:
- está online;
- possui estado de matchmaking `QUEUED`;
- possui entrada de fila ativa em `WAITING`;
- pertence à região processada;
- não está vinculado a uma partida ativa.

Região é uma restrição rígida no MVP: jogadores de regiões diferentes não podem ser combinados.

## 4.3 Estratégia inicial

1. Agrupar entradas por região.
2. Ordenar por horário de entrada, priorizando os mais antigos.
3. Considerar uma janela configurável de candidatos.
4. Verificar se há pelo menos dez jogadores elegíveis.
5. Aplicar a regra configurável de compatibilidade de ELO para selecionar o grupo de dez.
6. Calcular a divisão em duas equipes.
7. Retornar uma proposta determinística, incluindo jogadores, equipes, médias e diferença de ELO.
8. A camada de aplicação tenta reservar os dez jogadores e persistir a partida atomicamente.

A política exata de seleção dos dez candidatos deve ser mantida separada da política de divisão das equipes. Isso permite experimentar estratégias sem misturar responsabilidades.

## 4.4 Balanceamento das equipes

Para dez jogadores, existem `C(10, 5) = 252` combinações possíveis para escolher a equipe A. Como trocar A por B representa a mesma divisão, basta avaliar 126 divisões únicas.

Para cada divisão:
- calcular a média de ELO da equipe A;
- calcular a média de ELO da equipe B;
- calcular o valor absoluto da diferença entre as médias.

Função objetivo inicial:

`score = abs(avgRating(teamA) - avgRating(teamB))`

A divisão com menor score é a preferida. Em caso de empate, aplicar critério determinístico, como ordenação lexicográfica dos IDs, para facilitar testes reproduzíveis.

Essa busca exaustiva é simples e perfeitamente adequada para dez jogadores. Se o tamanho do conjunto candidato aumentar no futuro, avaliar heurísticas ou algoritmos de otimização.

## 4.5 Tempo de espera e tolerância

O tempo de espera pode ampliar a tolerância de ELO para encontrar candidatos, mas não deve relaxar a regra de região.

Parâmetros sugeridos:
- `candidatePoolSize`: quantidade máxima de entradas avaliadas por rodada/região.
- `baseRatingRange`: diferença máxima inicial permitida entre o menor e o maior ELO do grupo candidato.
- `ratingRangeIncreasePerInterval`: quanto ampliar a faixa a cada intervalo de espera.
- `ratingRangeIntervalSeconds`: duração do intervalo.
- `maxRatingRange`: limite superior da tolerância.
- `maxQueueWaitSeconds`: limite operacional para alertas ou política de abandono, não uma promessa de partida.

A tolerância efetiva pode ser calculada como:

`min(baseRatingRange + floor(waitSeconds / intervalSeconds) * increasePerInterval, maxRatingRange)`

O valor de espera usado deve ser definido claramente (por exemplo, o maior tempo de espera entre os candidatos ou o tempo do jogador mais antigo). A primeira versão deve documentar e testar essa escolha.

Os valores numéricos são configuração de ambiente/produto e devem ser calibrados com simulações, não tratados como constantes universais.

## 4.6 Configuração

Exemplo conceitual:

```ts
type MatchmakingConfig = {
  teamSize: 5;
  playersPerMatch: 10;
  candidatePoolSize: number;
  baseRatingRange: number;
  ratingRangeIncreasePerInterval: number;
  ratingRangeIntervalSeconds: number;
  maxRatingRange: number;
};
```

Os parâmetros devem ser validados na inicialização. `playersPerMatch` deve ser igual a `teamSize * 2`. Configuração inválida deve falhar cedo.

## 4.7 Concorrência

O algoritmo puro não garante exclusividade. A camada de aplicação deve:
- reservar entradas de fila de forma atômica;
- impedir que duas rodadas selecionem os mesmos jogadores;
- criar partida, equipes, participantes e atualizar estados em uma transação;
- liberar reservas se a criação falhar;
- usar constraints e/ou locks adequados no PostgreSQL.

Não manter transações abertas durante cálculos demorados ou chamadas externas. Como a avaliação de 126 divisões é pequena, pode ser feita antes da transação de persistência, revalidando os candidatos no momento da reserva.

## 4.8 Testes essenciais

- Menos de dez candidatos: não cria partida.
- Dez candidatos na mesma região: cria uma proposta válida.
- Regiões diferentes: nunca mistura participantes.
- Cada equipe possui cinco jogadores.
- Nenhum jogador aparece duas vezes.
- Escolhe divisão com menor diferença de médias.
- Empates de score produzem resultado determinístico.
- Aumentar espera amplia tolerância conforme configuração.
- Configuração inválida é rejeitada.
- Rodadas concorrentes não duplicam participantes.
