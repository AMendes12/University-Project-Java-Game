# Hacker Terminal Game

## Descrição

O Hacker Terminal Game é um jogo educativo desenvolvido em Java e JavaFX que desafia os jogadores a resolver diferentes puzzles inspirados em conceitos de Cibersegurança, Redes e Bases de Dados.

O objetivo principal é introduzir conceitos de informática através de uma experiência interativa baseada em desafios progressivos.

Ao longo do jogo, o jogador assume o papel de um hacker ético que tenta infiltrar-se num sistema bancário altamente protegido.

---

## Tecnologias Utilizadas

* Java
* JavaFX
* Serialização Java (ObjectInputStream / ObjectOutputStream)
* Programação Orientada a Objetos
* Estruturas de Dados
* Ficheiros Persistentes (.dat)

---

## Funcionalidades

### Sistema de Jogadores

* Criação de múltiplos perfis
* Gestão de jogadores
* Pontuação acumulada
* Sistema de gravação automática

### Sistema de Save / Load

O progresso é guardado automaticamente após cada nível.

O jogador pode:

* Fechar o jogo
* Reabrir posteriormente
* Continuar exatamente no nível onde ficou

Informação guardada:

* Nome do jogador
* Pontuação total
* Nível atual

---

## Estrutura do Jogo

O jogo é composto por três níveis principais.

---

# Nível 1 – Firewall Breach

O jogador encontra-se perante uma firewall protegida por várias portas de rede.

Cada porta possui um desafio de programação.

Após responder corretamente:

* A porta é desbloqueada
* O jogador deve definir o estado correto da porta:

  * OPEN
  * CLOSED
  * RESTRICTED

Características:

* Portas aleatórias
* Perguntas aleatórias
* Sistema de pontuação
* Barra de alerta
* Timer limite
* Alarme sonoro nos últimos 30 segundos

Conceitos abordados:

* Java
* Programação básica
* Strings
* Operações lógicas

---

# Nível 2 – Satellite Network Breach

O jogador deve restabelecer uma ligação entre satélites através da construção de um caminho válido.

O mapa é gerado aleatoriamente.

Para desbloquear peças da rede, o jogador responde a perguntas relacionadas com Bases de Dados.

Características:

* Grelha dinâmica
* Solução aleatória
* Sistema de rotação de peças
* Validação automática da rede
* Perguntas de SQL

Conceitos abordados:

* Bases de Dados
* SQL
* SELECT
* WHERE
* FROM

---

# Nível 3 – Database Decrypt

Após obter acesso ao servidor principal, o jogador deve reconstruir queries SQL para recuperar informação encriptada.

Os fragmentos da query são obtidos através da resolução de perguntas.

Características:

* Construção de queries
* Fragmentos desbloqueáveis
* Validação automática
* Sistema de score
* Sistema de alerta
* Timer

Conceitos abordados:

* SQL
* Query Building
* Bases de Dados Relacionais

---

## Sistema de Pontuação

Os jogadores acumulam pontos ao longo dos níveis.

A pontuação é influenciada por:

* Respostas corretas
* Tempo restante
* Número de erros cometidos

Respostas erradas provocam:

* Redução de pontos
* Aumento do nível de alerta

---

## Sistema de Alerta

Cada nível possui um sistema de alerta.

Ações incorretas aumentam gradualmente o nível de alerta.

Quando o alerta atinge o máximo:

* O nível é perdido

---

## Sistema de Tempo

Cada nível possui um tempo limite.

Quando restam 30 segundos:

* É reproduzido um alarme sonoro contínuo

Quando o tempo chega a zero:

* O nível é automaticamente perdido

---

## Estrutura Principal de Classes

### Gestão

* Main
* HomeScreen
* SettingsScreen
* PlayerMenuScreen
* PlayerProfile
* PlayerManager
* SaveManager
* GameSave
* GameLevel

### Nível 1

* FirewallPuzzle
* Port
* PortState
* Challenge
* ChallengeFactory
* ChallengeDialog
* ScoreManager

### Nível 2

* SatellitePuzzle
* SatellitePuzzleState
* SatelliteNode
* TileType
* Direction
* NetworkGenerator
* NetworkValidator
* DatabaseQuestion
* DatabaseQuestionFactory
* DatabaseChallengeDialog

### Nível 3

* DecryptPuzzle
* DecryptPuzzleState
* QueryFragment
* QueryBuilder
* DecryptQuestion
* DecryptQuestionFactory
* FinalVictoryScreen

---

## Objetivos Pedagógicos

Este projeto pretende reforçar conhecimentos em:

* Programação Orientada a Objetos
* Java
* JavaFX
* Persistência de Dados
* Bases de Dados
* Redes
* Cibersegurança
* Desenvolvimento de Interfaces Gráficas

---
