---
name: content-creation
description: Analisa assuntos e públicos-alvo, realiza pesquisas quando necessário e desenvolve cinco ideias criativas e estratégicas de conteúdo. É acionada pelo content-agent-orchestrator durante o processo de criação.
---

# Skill: Criação de Ideias de Conteúdo

## 1. Acionamento

Esta Skill deverá ser acionada pelo `content-agent-orchestrator` quando o usuário fornecer um assunto ou tema e seu respectivo público-alvo para criação de conteúdo.

Caso alguma dessas informações esteja ausente, o orquestrador deverá solicitar somente a informação necessária antes de iniciar o processo.

A Skill não deverá iniciar processos independentes que desconsiderem a coordenação do orquestrador.

## 2. Documentação de referência

Antes de executar o processo, consultar:

- `instructions/behavior.md`
- `instructions/rules.md`
- `workflows/content-creation.md`

Consultar também outros documentos relevantes disponíveis no repositório.

## 3. Execução

Seguir integralmente o processo definido em `workflows/content-creation.md`.

A Skill deverá:

- Analisar o assunto e o público-alvo.
- Realizar pesquisas quando necessário.
- Identificar diferentes possibilidades de abordagem.
- Desenvolver cinco ideias distintas.
- Revisar as sugestões antes de apresentá-las.

## 4. Resultado esperado

Entregar cinco ideias detalhadas, respeitando os critérios estabelecidos nas instruções e workflows do projeto.

## 5. Limites de execução

- Não desenvolver o roteiro nesta etapa.
- Não gerar o PDF nesta etapa.
- Encaminhar as ideias para o processo de seleção.
- Aguardar a escolha do usuário antes de iniciar o desenvolvimento do roteiro.
