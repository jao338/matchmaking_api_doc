# ADR-002 — Fila solo e escopo inicial

- **Status:** Aceita
- **Data:** 2026-12-09

## Contexto

O projeto precisa validar o núcleo do matchmaking sem introduzir inicialmente a complexidade de grupos, tamanhos variáveis e regras específicas de jogos.

## Decisão

- Cada jogador entra individualmente na fila.
- Cada partida contém dez jogadores.
- Cada partida contém duas equipes de cinco.
- Todos os participantes devem ser da mesma região.
- ELO inicial padrão de 1.000.
- O algoritmo busca minimizar a diferença entre as médias de ELO das equipes.
- Parâmetros relevantes do algoritmo são configuráveis.

## Consequências

- Não haverá party queue no MVP.
- Não haverá cross-region no MVP.
- A modelagem deve evitar impedir suporte futuro a grupos, mas não implementá-los antecipadamente.
- Regras específicas de mapas, funções e modos de jogo ficam fora do escopo inicial.
- A tolerância de ELO poderá crescer com o tempo de espera, sem relaxar a regra de região.

## Alternativas consideradas

- Party queue desde o início: adiada por adicionar regras de composição e balanceamento.
- Cross-region: rejeitada no escopo atual por contrariar a regra de mesma região.
- Parâmetros fixos no código: rejeitados para facilitar testes e experimentação.
