# Projeto: Simulador de Estação de Bombeamento

## Descrição do Problema


O projeto visa criar uma aplicação capaz de representar o comportamento de sensores bombas e alarmes em tempo real.

---

## Objetivo da Primeira Sprint

Desenvolver a estrutura básica do sistema contendo:

- Sensores
- Bombas
- Atualização dos valores simulados
- Interface inicial para visualização

---

## Equipe

### Product Owner
Desenvolvedores

Responsável pela priorização das demandas.

### Scrum Master
Equipe de Teste

Responsável por facilitar o processo de desenvolvimento.


---

## Product Backlog

| ID | Issue | Prioridade |
|----|--------|------------|
| #1 | Criar classe Sensor | Alta |
| #2 | Criar classe Bomba | Alta |
| #3 | Implementar atualização dos sensores | Alta |
| #4 | Criar interface Streamlit | Média |
| #5 | Implementar sistema de alarmes | Média |

---

## Critérios de Aceite

### Issue #1 - Criar classe Sensor

- Deve possuir nome
- Deve possuir valor atual
- Deve possuir método de leitura

### Issue #2 - Criar classe Bomba

- Deve possuir potência
- Deve permitir ligar e desligar
- Deve retornar seu estado atual

### Issue #4 - Criar Interface Streamlit

- Exibir sensores
- Atualizar informações
- Interface acessível pelo navegador

### Issue #5 - Implementar Sistema de Alarmes

- Funcinar dentro dos limites pre-determinador
- Ter relação de Alarme com os Atuadores

---

## Kanban

|  Demanda |  Issue |  Board |  Branch + PR |  Done |
|------------|----------|-----------|----------------|---------|
| Nova funcionalidade | Identificada | Planejada | Em revisão | Concluída |

### Limite de WIP

- Board: máximo 5 tarefas
- Branch + PR: máximo 2 tarefas simultâneas

---

## Git Flow Adaptado

### Branch Principal

main

### Branch de Desenvolvimento

develop

### Padrão para Features



feature/sensor-temperatura

feature/interface-streamlit

### Padrão para Correções


bugfix/leitura-sensor

### Padrão para Correções Urgentes
    

hotfix/erro-critico

### Regras para Pull Request

- Código revisado por outro membro
- Sem conflitos
- Testes executados
- Merge apenas para develop

---

## Definition of Done

Uma tarefa será considerada concluída quando:

- Código implementado
- Código testado
- Sem erros conhecidos
- Documentação atualizada
- Pull Request aprovado
- Merge realizado

---

## Riscos e Gargalos

### Riscos

- Falta de conhecimento da equipe sobre Streamlit
- Integração entre sensores e interface

### Gargalos

- Dependência entre classes
- Tempo para testes

---

## Fluxo de Trabalho

```mermaid
flowchart LR
A[Demanda] --> B[Issue]
B --> C[Board]
C --> D[Branch + PR]
D --> E[Done]