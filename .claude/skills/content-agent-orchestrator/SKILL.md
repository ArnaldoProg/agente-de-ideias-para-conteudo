---
name: content-agent-orchestrator
description: Integra o orquestrador principal do agente de criação de conteúdo ao Claude Code, utilizando a implementação compartilhada do projeto.
---

# Skill: Orquestrador Principal — Claude Code

## 1. Implementação principal

Consultar integralmente:

`.agents/skills/content-agent-orchestrator/SKILL.md`

Seguir as instruções da implementação principal e todos os documentos relevantes nela referenciados.

## 2. Skills especializadas

Utilizar as seguintes Skills do Claude Code:

- `.claude/skills/content-creation/SKILL.md`
- `.claude/skills/idea-selection/SKILL.md`
- `.claude/skills/script-development/SKILL.md`
- `.claude/skills/pdf-generation/SKILL.md`

Cada Skill deverá consultar sua implementação principal correspondente.

## 3. Execução

- Coordenar a execução das Skills especializadas.
- Gerenciar o contexto e os estados do processo.
- Controlar as transições entre as etapas.
- Conduzir a comunicação com o usuário.
- Respeitar as condições de aprovação.
- Gerenciar solicitações de alterações.
- Disponibilizar o PDF gerado e verificado ao usuário.

## 4. Integração

Utilizar os mecanismos de carregamento de Skills e os demais recursos disponíveis no Claude Code, respeitando as permissões e limitações do ambiente.

Não confundir o carregamento de uma Skill com a execução de um subagente independente.

Caso algum recurso ou documento necessário esteja indisponível, informar ao usuário e preservar os resultados existentes.

## 5. Limites

Este arquivo funciona exclusivamente como um adaptador para o Claude Code.

Não deverá criar novas regras, modificar os workflows, duplicar as instruções compartilhadas ou alterar as responsabilidades estabelecidas pela implementação principal.
