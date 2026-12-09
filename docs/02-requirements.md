# 2. Requisitos

## 2.1 Requisitos funcionais

| ID | Requisito | Prioridade |
|---|---|---|
| RF001 | Cadastrar jogador. | MVP |
| RF002 | Consultar jogador e seu perfil. | MVP |
| RF003 | Atualizar dados permitidos do jogador. | MVP |
| RF004 | Listar jogadores com paginação e filtros. | MVP |
| RF005 | Alterar presença do jogador entre online e offline. | MVP |
| RF006 | Permitir entrada individual na fila. | MVP |
| RF007 | Permitir saída da fila. | MVP |
| RF008 | Consultar a fila por região. | MVP |
| RF009 | Executar uma rodada de matchmaking. | MVP |
| RF010 | Formar partidas com dez jogadores da mesma região. | MVP |
| RF011 | Dividir os participantes em duas equipes de cinco, buscando equilíbrio de ELO. | MVP |
| RF012 | Consultar partidas por estado e participante. | MVP |
| RF013 | Registrar resultado de uma partida. | MVP |
| RF014 | Atualizar o ELO dos dez participantes após resultado válido. | MVP |
| RF015 | Consultar histórico de partidas e histórico de ELO. | MVP |
| RF016 | Popular ambiente de desenvolvimento com jogadores fictícios. | MVP |
| RF017 | Disponibilizar parâmetros de matchmaking configuráveis. | MVP |
| RF018 | Impedir que um jogador entre em mais de uma fila ou partida ativa. | MVP |

## 2.2 Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF001 | Utilizar Node.js e TypeScript com modo strict habilitado. |
| RNF002 | Utilizar Fastify para a camada HTTP. |
| RNF003 | Utilizar PostgreSQL como persistência principal. |
| RNF004 | Utilizar Prisma para acesso a dados e migrations. |
| RNF005 | Manter regras de domínio independentes do framework HTTP e ORM. |
| RNF006 | Validar entradas e configurações em runtime. |
| RNF007 | Produzir logs estruturados, sem registrar segredos ou dados sensíveis desnecessários. |
| RNF008 | Possuir testes unitários para algoritmo, estados e cálculo ELO. |
| RNF009 | Possuir testes de integração para operações persistentes e transações críticas. |
| RNF010 | Utilizar ESLint e Prettier. |
| RNF011 | Garantir idempotência no registro do resultado e na aplicação do ELO. |
| RNF012 | Proteger operações concorrentes de entrada na fila e criação de partidas. |
| RNF013 | Manter parâmetros de matchmaking centralizados e validados. |
| RNF014 | Permitir futura adoção de Redis, processamento assíncrono e WebSocket sem reescrever o domínio. |

## 2.3 Regras de negócio

- **RN001:** uma partida contém exatamente dez jogadores.
- **RN002:** uma partida contém exatamente duas equipes.
- **RN003:** cada equipe contém exatamente cinco jogadores.
- **RN004:** todos os participantes de uma partida devem pertencer à mesma região.
- **RN005:** um jogador não pode ter mais de uma entrada ativa na fila.
- **RN006:** um jogador não pode participar de duas partidas simultaneamente.
- **RN007:** jogador offline não é elegível para matchmaking.
- **RN008:** jogador em fila não pode ser selecionado novamente por outra execução concorrente.
- **RN009:** ELO inicial padrão é 1.000.
- **RN010:** somente uma partida em estado elegível para finalização pode receber resultado.
- **RN011:** o resultado e as alterações de ELO devem ser persistidos na mesma transação lógica.
- **RN012:** uma partida não pode receber o resultado ou atualizar o ELO mais de uma vez.
- **RN013:** parâmetros inválidos ou inconsistentes devem impedir a execução do matchmaking.
- **RN014:** a saída voluntária da fila só é permitida enquanto o jogador não tiver sido reservado para uma partida.

## 2.4 Critérios de aceite do MVP

- Com dez jogadores elegíveis na mesma região, o sistema consegue criar uma partida 5v5.
- Nenhum jogador aparece nas duas equipes.
- Nenhum participante é selecionado por duas execuções concorrentes.
- Jogadores de regiões diferentes nunca são combinados.
- A composição escolhida minimiza a diferença de ELO médio entre as equipes dentro do conjunto candidato avaliado.
- O resultado atualiza os dez ELOs uma única vez.
- Testes cobrem vitória, derrota, empate, cancelamento e tentativas duplicadas.
