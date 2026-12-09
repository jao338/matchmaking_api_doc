# 1. Visão do produto

## 1.1 Objetivo

Construir uma API backend que organize jogadores em partidas competitivas de FPS, formando duas equipes de cinco jogadores com forças estimadas tão equilibradas quanto possível.

O projeto é inicialmente educacional e de portfólio. O foco é estudar modelagem de domínio, algoritmos de seleção e balanceamento, persistência, testes e concorrência.

## 1.2 Escopo inicial

- Fila individual (solo queue).
- Dez jogadores por partida.
- Duas equipes com cinco jogadores cada.
- Separação estrita por região.
- Ranking individual baseado em ELO.
- ELO inicial de 1.000 pontos.
- Registro de partidas e resultados.
- Histórico das alterações de ranking.
- Parâmetros de matchmaking configuráveis.

## 1.3 Fora do escopo do MVP

- Grupos de amigos (party queue).
- Formação de equipes com tamanhos diferentes de cinco.
- Cross-region.
- Escolha de mapas, agentes, classes ou funções específicas do FPS.
- Voz, chat e convites.
- Cliente de jogo ou integração com servidores de partidas.
- WebSocket e notificações em tempo real.
- Redis como infraestrutura obrigatória.

Esses itens podem ser avaliados após a validação do fluxo principal.

## 1.4 Atores

- **Jogador:** mantém perfil, fica disponível e entra ou sai da fila.
- **Operador/administração:** consulta partidas e pode executar operações administrativas previstas futuramente.
- **Processo de matchmaking:** seleciona jogadores elegíveis e propõe a composição das equipes.

## 1.5 Fluxo principal

1. Jogador autenticado e online solicita entrada na fila.
2. O sistema registra a entrada com região e horário.
3. O matchmaking considera jogadores aguardando na mesma região.
4. Ao encontrar dez candidatos elegíveis, calcula uma divisão em duas equipes.
5. A partida e seus participantes são persistidos atomicamente.
6. Os jogadores passam a estar em partida e deixam a fila.
7. O resultado é registrado uma única vez.
8. O ELO individual é recalculado e o histórico é salvo.

## 1.6 Premissas

- Cada jogador participa de no máximo uma fila ativa ou uma partida não finalizada.
- A região é requisito de elegibilidade, não apenas um critério de preferência.
- O ELO é individual; o ELO médio da equipe é usado para estimar a força coletiva.
- A composição final precisa conter exatamente cinco jogadores em cada equipe.
- Os parâmetros do algoritmo devem ser configuráveis, validados e ter defaults documentados.
