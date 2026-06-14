# Matchmaking API

## Objetivo

Criar uma API responsável por formar partidas automaticamente entre jogadores cadastrados.

O sistema deve ser capaz de gerar jogadores fictícios, criar filas de espera, executar o algoritmo de matchmaking e armazenar o histórico de partidas realizadas.

---

## Como funciona

O sistema possui uma base de jogadores contendo informações como:

* ID
* Nome
* Nível
* Ranking
* Região
* Status

Quando o processo de matchmaking é iniciado, os jogadores disponíveis entram em uma fila.

O algoritmo percorre a fila procurando jogadores compatíveis utilizando critérios como:

* Diferença de ranking
* Diferença de nível
* Região
* Tempo na fila

Ao encontrar jogadores compatíveis, uma partida é criada.

As partidas podem assumir os estados:

* Waiting
* In Progress
* Finished

Todas as partidas criadas são armazenadas para consulta futura.

---

## Funcionalidades

### Jogadores

* Criar jogador
* Listar jogadores
* Atualizar jogador
* Remover jogador

### Matchmaking

* Iniciar matchmaking
* Encerrar matchmaking
* Visualizar fila
* Visualizar partidas em andamento

### Partidas

* Criar partida
* Finalizar partida
* Consultar histórico

### Seeders

* Gerar jogadores aleatórios
* Gerar partidas aleatórias
* Popular banco de dados

---

## Tecnologias

* Node.js
* TypeScript
* Express
* Redis (futuro)
* PostgreSQL
* Docker (futuro)

---

## Próximas melhorias

* Matchmaking em tempo real
* Redis para fila de jogadores
* WebSocket para eventos
* Sistema de ranking ELO
* Métricas de matchmaking