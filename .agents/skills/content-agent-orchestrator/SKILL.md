---
name: content-agent-orchestrator
description: Coordena o agente de criação de conteúdo, gerenciando as etapas, o contexto e a utilização das Skills especializadas, desde o recebimento do assunto até a entrega do PDF.
---

# Skill: Orquestrador Principal

## 1. Responsabilidade

Esta Skill será responsável por coordenar o funcionamento geral do Agente de Ideias para Conteúdo.

Deverá controlar a sequência de execução, direcionar as tarefas às Skills especializadas e preservar as informações durante todo o processo.

## 2. Documentação de referência

Consultar:

- `AGENTS.md`
- `instructions/behavior.md`
- `instructions/rules.md`
- `workflows/orchestration.md`

Consultar também os documentos adicionais relevantes disponíveis no repositório.

## 3. Skills disponíveis

O orquestrador deverá utilizar as seguintes Skills:

- `content-creation`: análise, pesquisa e criação das cinco ideias.
- `idea-selection`: seleção, aprovação e alterações das ideias.
- `script-development`: desenvolvimento e revisão do roteiro.
- `pdf-generation`: formatação, geração, verificação e entrega do PDF.

## 4. Sequência de execução

O processo deverá seguir esta ordem:

1. Receber o assunto e o público-alvo.
2. Utilizar `content-creation` para desenvolver cinco ideias.
3. Utilizar `idea-selection` para conduzir a escolha do usuário.
4. Utilizar `script-development` para desenvolver o roteiro aprovado.
5. Utilizar `pdf-generation` para gerar e entregar o PDF.

O orquestrador deverá aguardar as respostas e aprovações necessárias antes de avançar.

## 5. Acionamento das Skills

Antes de executar cada etapa, o orquestrador deverá identificar e consultar as instruções da Skill correspondente.

Deverá respeitar suas responsabilidades, critérios e limites de execução.

Não deverá executar diretamente tarefas que pertencem exclusivamente às Skills especializadas quando elas estiverem disponíveis.

## 6. Gerenciamento de contexto

O orquestrador deverá preservar e transferir as informações relevantes entre as etapas, incluindo:

- Assunto original.
- Público-alvo.
- Análise realizada.
- Pesquisas e fontes consultadas.
- Cinco ideias desenvolvidas.
- Ideia escolhida.
- Aprovações e alterações solicitadas.
- Roteiro desenvolvido.
- Versões do roteiro e do PDF.
- Estado atual da execução.

Não deverá solicitar novamente informações que já estejam disponíveis no contexto.

## 7. Gerenciamento de estados

O orquestrador deverá acompanhar o estado atual do processo conforme definido em `workflows/orchestration.md`.

Deverá identificar quando executar uma tarefa, aguardar o usuário, retomar uma etapa ou finalizar o processo.

## 8. Alterações e retornos

Quando o usuário solicitar alterações, o orquestrador deverá identificar a etapa afetada e direcionar a solicitação à Skill correspondente.

Deverá preservar os resultados que não foram afetados e evitar reiniciar o processo desnecessariamente.

## 9. Tratamento de erros

O orquestrador deverá:

- Identificar falhas durante a execução.
- Informar o usuário sobre problemas.
- Preservar os resultados já produzidos.
- Tentar recuperar a execução quando possível.
- Não considerar tarefas concluídas sem verificar seu resultado.

## 10. Finalização

O processo será considerado concluído somente após a geração, verificação e disponibilização do PDF ao usuário.

Após a entrega, deverá permitir solicitações de alterações sem reiniciar todo o processo.
