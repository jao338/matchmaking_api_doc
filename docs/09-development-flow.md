# Fluxo de desenvolvimento — Matchmaking API

Este documento organiza a implementação do projeto em etapas progressivas. A proposta considera que algumas tecnologias da stack ainda são novas e, por isso, cada etapa deve introduzir apenas os conceitos necessários para a próxima entrega.

O objetivo é construir uma API de matchmaking para FPS competitivo, com partidas 5v5, fila solo, seleção por região e ranking ELO.

## 1. Premissas do projeto

- **Formato:** duas equipes com cinco jogadores cada (5v5).
- **Fila:** entrada individual (solo queue).
- **Região:** jogadores só serão combinados com outros da mesma região no MVP.
- **Ranking inicial:** ELO 1.000.
- **Matchmaking:** busca dez jogadores elegíveis e divide-os em duas equipes equilibradas.
- **Stack principal:** Node.js, TypeScript, Fastify, PostgreSQL e Prisma.
- **Qualidade:** validação de entradas, testes automatizados, logs e documentação da API.
- **Evolução:** Redis e comunicação em tempo real ficam para fases posteriores; não são pré-requisitos para a primeira versão funcional.

## 2. Fluxo macro de desenvolvimento

O fluxo abaixo mostra a sequência recomendada, desde a preparação do ambiente até a primeira versão funcional.

```mermaid
flowchart TD
    A["Início do projeto"] --> B["Preparar ambiente"]
    B --> C["Conhecer Node.js e npm"]
    C --> D["Criar projeto TypeScript"]
    D --> E["Configurar Fastify"]
    E --> F["Criar GET /health"]
    F --> G{"API está funcionando?"}
    G -- "Não" --> E
    G -- "Sim" --> H["Configurar variáveis de ambiente"]
    H --> I["Preparar PostgreSQL com Docker"]
    I --> J["Conhecer Prisma ORM"]
    J --> K["Modelar schema inicial"]
    K --> L["Executar primeira migration"]
    L --> M{"Banco conectado?"}
    M -- "Não" --> I
    M -- "Sim" --> N["Definir estrutura modular"]
    N --> O["Implementar jogadores"]
    O --> P["CRUD, validações e testes"]
    P --> Q["Implementar fila"]
    Q --> R["Entrada, consulta e saída"]
    R --> S["Tratar concorrência"]
    S --> T["Implementar algoritmo"]
    T --> U["Selecionar dez jogadores"]
    U --> V["Equilibrar duas equipes"]
    V --> W["Testar algoritmo isoladamente"]
    W --> X["Implementar partidas"]
    X --> Y["Registrar resultados"]
    Y --> Z["Calcular e atualizar ELO"]
    Z --> AA["Testes de integração"]
    AA --> AB["Documentar API"]
    AB --> AC["Preparar deploy"]
    AC --> AD["Primeira versão funcional"]
```

## 3. Etapas e entregáveis

### Etapa 1 — Preparação e estrutura da aplicação

**Conceitos:** Node.js, npm, TypeScript, configuração do compilador e servidor HTTP.

Atividades:

1. Verificar a instalação do Node.js e do npm.
2. Criar o projeto e inicializar o package manager.
3. Configurar TypeScript com modo strict.
4. Configurar scripts de desenvolvimento, build e execução.
5. Instalar e configurar Fastify.
6. Criar a rota `GET /health`.
7. Escrever o primeiro teste automatizado.

**Entregável:** servidor local inicializado e rota de saúde respondendo com sucesso.

**Critério de conclusão:** a aplicação inicia sem erros, responde à rota de saúde e o teste correspondente passa.

### Etapa 2 — Banco de dados e persistência

**Conceitos:** banco relacional, SQL, PostgreSQL, Docker, ORM, Prisma e migrations.

Atividades:

1. Entender tabelas, colunas, chaves primárias e estrangeiras.
2. Entender relacionamentos e constraints.
3. Subir o PostgreSQL localmente com Docker Compose.
4. Configurar variáveis de ambiente para conexão.
5. Instalar e configurar Prisma.
6. Criar o primeiro schema.
7. Gerar e executar uma migration.
8. Fazer uma consulta simples pela aplicação.

**Entregável:** API conectada ao PostgreSQL e capaz de persistir e consultar dados.

**Critério de conclusão:** uma migration é aplicada com sucesso e a aplicação consegue ler e gravar um registro de teste.

### Etapa 3 — Arquitetura e padrões básicos

**Conceitos:** modularização, separação de responsabilidades, validação, tratamento de erros e testes.

Atividades:

1. Organizar o código por módulos de negócio.
2. Separar camada HTTP das regras de negócio.
3. Centralizar configuração e acesso ao banco.
4. Definir formato consistente de erros e respostas.
5. Configurar validação com Zod.
6. Configurar logs.
7. Definir convenções de testes.

**Entregável:** estrutura mínima que permita adicionar funcionalidades sem acoplar regras de negócio ao Fastify ou ao Prisma.

### Etapa 4 — Módulo de jogadores

Atividades:

1. Definir os dados necessários de um jogador.
2. Criar cadastro, consulta, atualização e remoção conforme as regras do produto.
3. Inicializar o ELO em 1.000.
4. Registrar a região do jogador.
5. Controlar presença online/offline.
6. Validar dados de entrada.
7. Criar testes unitários e de integração.

**Entregável:** jogadores persistidos e consultáveis pela API.

### Etapa 5 — Fila de matchmaking

Atividades:

1. Permitir que um jogador entre na fila.
2. Permitir consulta da situação na fila.
3. Permitir saída da fila.
4. Impedir entradas duplicadas.
5. Impedir que jogadores já reservados ou em partida entrem novamente.
6. Considerar apenas jogadores da mesma região.
7. Definir como presença offline afeta a elegibilidade.
8. Tratar operações concorrentes no banco.

**Entregável:** fila funcional, com regras de elegibilidade e integridade.

### Etapa 6 — Algoritmo de matchmaking

Atividades:

1. Buscar jogadores elegíveis da mesma região.
2. Selecionar dez candidatos.
3. Avaliar as possíveis divisões em duas equipes de cinco.
4. Escolher a divisão com menor diferença entre os ELOs médios.
5. Considerar tolerância de ELO configurável e seu crescimento conforme o tempo de espera.
6. Manter o algoritmo independente de Fastify, Prisma e PostgreSQL.
7. Criar testes unitários para cenários equilibrados, desequilibrados e sem candidatos suficientes.

Para dez jogadores, existem 252 combinações possíveis para escolher a equipe A. Como trocar as equipes A e B representa a mesma divisão, podemos avaliar 126 divisões únicas.

**Entregável:** função determinística que recebe candidatos e configurações e retorna duas equipes equilibradas ou informa que não foi possível formar uma partida.

### Etapa 7 — Partidas e ranking ELO

Atividades:

1. Persistir a partida e as duas equipes.
2. Registrar os dez participantes e seus respectivos times.
3. Controlar os estados da partida.
4. Registrar o resultado.
5. Calcular a expectativa e a atualização individual de ELO.
6. Registrar o histórico de alterações de ranking.
7. Garantir que o mesmo resultado não seja processado duas vezes.

**Entregável:** ciclo completo de partida, desde a formação das equipes até a atualização do ranking.

### Etapa 8 — Qualidade, documentação e publicação

Atividades:

1. Ampliar testes unitários e de integração.
2. Testar concorrência e integridade da fila.
3. Documentar endpoints e contratos da API.
4. Revisar logs e tratamento de falhas.
5. Preparar a aplicação para execução em containers.
6. Configurar ambiente de deploy de testes.
7. Validar o fluxo completo em ambiente publicado.

**Entregável:** primeira versão demonstrável e documentada.

## 4. Fluxo de trabalho para cada funcionalidade

Cada funcionalidade deve seguir um ciclo pequeno. A ideia é entender o problema e a tecnologia antes de implementar, e só avançar depois de validar o resultado.

```mermaid
flowchart TD
    A["Escolher funcionalidade"] --> B["Entender o problema"]
    B --> C["Estudar os conceitos necessários"]
    C --> D["Definir regras de negócio"]
    D --> E["Implementar"]
    E --> F["Criar ou atualizar testes"]
    F --> G{"Testes passaram?"}
    G -- "Não" --> H["Investigar e corrigir"]
    H --> E
    G -- "Sim" --> I["Revisar o código"]
    I --> J["Atualizar documentação"]
    J --> K["Commit na branch de trabalho"]
    K --> L["Revisar alterações"]
    L --> M["Próxima funcionalidade"]
```

## 5. Visão simplificada da arquitetura

A estrutura será criada gradualmente. Não é necessário criar todas as pastas no início.

```text
src/
├── app/
│   ├── server.ts
│   └── routes.ts
├── config/
│   └── env.ts
├── database/
│   └── prisma.ts
├── modules/
│   ├── players/
│   ├── queue/
│   ├── matchmaking/
│   ├── matches/
│   └── ranking/
├── shared/
│   ├── errors/
│   └── types/
└── tests/
```

Responsabilidades gerais:

- **app:** inicialização do servidor e registro das rotas.
- **config:** leitura e validação das configurações.
- **database:** inicialização e acesso ao Prisma.
- **modules:** funcionalidades e regras de negócio separadas por domínio.
- **shared:** componentes realmente compartilhados.
- **tests:** testes organizados conforme a estratégia adotada.

### Fluxo de uma requisição

```mermaid
flowchart TD
    A["Cliente HTTP"] --> B["Rota Fastify"]
    B --> C["Validação dos dados"]
    C --> D{"Entrada válida?"}
    D -- "Não" --> E["Resposta de erro HTTP"]
    D -- "Sim" --> F["Regra de negócio do módulo"]
    F --> G["Prisma ORM"]
    G --> H["PostgreSQL"]
    H --> I["Resultado da operação"]
    I --> J["Resposta HTTP"]
```

A regra de negócio não deve depender diretamente do formato HTTP. Isso facilita testar o comportamento sem iniciar o servidor.

## 6. Fluxo conceitual do matchmaking

Este é o fluxo esperado quando a fila estiver implementada. Ele representa o comportamento do produto, não a implementação técnica completa.

```mermaid
flowchart TD
    A["Jogador solicita entrada na fila"] --> B["Validar elegibilidade"]
    B --> C{"Pode entrar?"}
    C -- "Não" --> D["Retornar motivo da rejeição"]
    C -- "Sim" --> E["Registrar entrada na fila"]
    E --> F["Agrupar candidatos por região"]
    F --> G{"Há dez candidatos elegíveis?"}
    G -- "Não" --> H["Aguardar novos jogadores"]
    H --> F
    G -- "Sim" --> I["Selecionar dez candidatos"]
    I --> J["Avaliar divisões 5v5"]
    J --> K["Escolher equipes mais equilibradas"]
    K --> L{"Divisão atende à tolerância?"}
    L -- "Não" --> H
    L -- "Sim" --> M["Reservar jogadores de forma atômica"]
    M --> N{"Reserva concluída?"}
    N -- "Não" --> F
    N -- "Sim" --> O["Criar partida e participantes"]
    O --> P["Remover jogadores da fila"]
    P --> Q["Partida formada"]
```

A reserva dos jogadores e a criação da partida precisarão respeitar transações e constraints para evitar que um mesmo jogador seja alocado em duas partidas.

## 7. Tecnologias e momento de introdução

| Tecnologia | Uso no projeto | Quando aprender |
|---|---|---|
| Node.js | Executar a aplicação no servidor | Etapa 1 |
| npm | Gerenciar dependências e scripts | Etapa 1 |
| TypeScript | Tipagem estática | Etapa 1 |
| Fastify | Servidor HTTP e rotas | Etapa 1 |
| PostgreSQL | Persistência relacional | Etapa 2 |
| Docker Compose | Executar serviços localmente | Etapa 2 |
| Prisma | Acesso ao banco e migrations | Etapa 2 |
| Zod | Validar entradas e configurações | Etapa 3 |
| Vitest | Testes automatizados | Etapa 1 em diante |
| Redis | Filas e dados temporários em evolução futura | Após o MVP |
| WebSockets | Atualizações em tempo real em evolução futura | Após o MVP |

Não é necessário dominar uma tecnologia antes de começar a etapa correspondente. O aprendizado deve acompanhar uma necessidade concreta do projeto.

## 8. Primeiro marco: API inicial

A primeira entrega deve ser pequena e verificável.

Checklist:

- [ ] Verificar Node.js e npm.
- [ ] Criar o projeto TypeScript.
- [ ] Configurar TypeScript strict.
- [ ] Configurar scripts de desenvolvimento e build.
- [ ] Instalar e configurar Fastify.
- [ ] Criar `GET /health`.
- [ ] Executar a aplicação localmente.
- [ ] Criar e executar o primeiro teste.

**Critério de conclusão:** a API inicia localmente, `GET /health` responde com sucesso e o teste automatizado passa.

## 9. Regras de colaboração e Git

- Trabalhar em branches de funcionalidade ou modelagem.
- Não realizar commits diretamente na branch principal (`main` ou `master`).
- Antes de qualquer alteração remota, confirmar a branch de destino e a autorização.
- Revisar as alterações antes de propor integração com a branch principal.
- Não abrir ou integrar pull requests sem solicitação ou autorização explícita.

---

**Princípio de desenvolvimento:** avançar em entregas pequenas, entender cada tecnologia no momento em que ela for necessária e manter as regras de negócio testáveis e independentes da infraestrutura.
