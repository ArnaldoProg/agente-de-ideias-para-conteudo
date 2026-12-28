---
name: idea-selection
description: Integra a Skill de seleção, aprovação e alterações de ideias ao Claude Code, utilizando a implementação principal do projeto.
---

# Skill: Seleção de Ideias — Claude Code

## 1. Implementação principal

Consultar integralmente:

`.agents/skills/idea-selection/SKILL.md`

Seguir as instruções da implementação principal e todos os documentos relevantes nela referenciados.

## 2. Execução

- Receber as cinco ideias e o contexto encaminhado pelo orquestrador.
- Identificar a ideia escolhida pelo usuário.
- Realizar as alterações solicitadas, preservando os elementos não questionados.
- Considerar a escolha direta e inequívoca de uma ideia sem alterações como aprovação automática.
- Exigir aprovação explícita quando a ideia for modificada.
- Encaminhar a ideia aprovada e as informações relevantes ao orquestrador.

Não interpretar dúvidas ou demonstrações de interesse como aprovação.

## 3. Integração

Utilizar os recursos disponíveis no Claude Code, respeitando as permissões e limitações do ambiente.

Caso algum recurso ou documento necessário esteja indisponível, informar ao orquestrador e preservar os resultados existentes.

## 4. Limites

Este arquivo funciona exclusivamente como um adaptador para o Claude Code.

Não deverá criar novas regras, modificar os workflows, duplicar as instruções compartilhadas ou alterar as condições de seleção e aprovação estabelecidas pelo projeto.
