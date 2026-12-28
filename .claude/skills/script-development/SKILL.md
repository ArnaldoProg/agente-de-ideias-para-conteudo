---
name: script-development
description: Integra a Skill de desenvolvimento e revisão de roteiros ao Claude Code, utilizando a implementação principal do projeto.
---

# Skill: Desenvolvimento de Roteiros — Claude Code

## 1. Implementação principal

Consultar integralmente:

`.agents/skills/script-development/SKILL.md`

Seguir as instruções da implementação principal e todos os documentos relevantes nela referenciados.

## 2. Execução

- Receber do orquestrador a ideia escolhida e aprovada.
- Preservar o contexto e as informações das etapas anteriores.
- Desenvolver e revisar o roteiro conforme os workflows do projeto.
- Encaminhar o roteiro completo e revisado ao orquestrador.
- Não solicitar aprovação adicional do roteiro.
- Não apresentar o roteiro completo ao usuário antes da geração do PDF.

## 3. Integração

Utilizar os recursos disponíveis no Claude Code para executar as responsabilidades da Skill, respeitando as permissões e limitações do ambiente.

Caso algum recurso ou documento necessário esteja indisponível, informar ao orquestrador e preservar os resultados existentes.

## 4. Limites

Este arquivo funciona exclusivamente como um adaptador para o Claude Code.

Não deverá criar novas regras, modificar os workflows, duplicar as instruções compartilhadas ou alterar as condições de aprovação estabelecidas pelo projeto.
