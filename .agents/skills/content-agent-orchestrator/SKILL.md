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
4. Utilizar `script-development` para desenvolver e revisar o roteiro da ideia aprovada.
5. Utilizar `pdf-generation` para gerar, verificar e encaminhar o PDF ao orquestrador, que será responsável por disponibilizá-lo ao usuário.

O orquestrador deverá aguardar as respostas e aprovações necessárias antes de avançar.

## 5. Acionamento das Skills

Antes de executar cada etapa, o orquestrador deverá identificar e consultar as instruções da Skill correspondente.

Deverá respeitar suas responsabilidades, critérios e limites de execução.

Não deverá executar diretamente tarefas que pertencem exclusivamente às Skills especializadas quando elas estiverem disponíveis.

### 5.1. Mecanismo de acionamento

O orquestrador deverá utilizar os mecanismos de carregamento e acionamento de Skills disponibilizados pela ferramenta em execução.

Antes de acionar uma Skill, deverá:

- Verificar se ela está disponível.
- Identificar seu nome e sua finalidade.
- Consultar suas instruções.
- Encaminhar as informações necessárias para sua execução.
- Verificar o resultado produzido antes de avançar.

Caso a ferramenta não ofereça um mecanismo de acionamento direto entre Skills, o orquestrador deverá utilizar uma alternativa compatível, sem presumir que a execução ocorreu automaticamente.

Não deverá considerar uma Skill executada sem obter e verificar seu resultado.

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

### 6.1. Transferência entre etapas

O orquestrador deverá transferir os resultados de cada Skill para a próxima etapa, garantindo a continuidade do processo e a preservação de todas as informações relevantes.

A transferência deverá seguir esta sequência:

1. **content-creation → idea-selection:** encaminhar a análise do assunto e do público-alvo, as pesquisas e fontes consultadas, as abordagens identificadas e as cinco ideias completas e revisadas, incluindo títulos, conceitos centrais, desenvolvimentos, ganchos, formatos, durações, potenciais de interesse e estratégias de engajamento.

2. **idea-selection → script-development:** encaminhar o assunto original, o público-alvo, a análise do assunto e do público, a ideia escolhida e aprovada, seu título, abordagem, conceito central, desenvolvimento, gancho, formato, duração estimada, potencial de interesse, estratégia de engajamento, fontes relevantes, alterações realizadas e estado final da aprovação.

3. **script-development → pdf-generation:** encaminhar o assunto original, o público-alvo, a ideia escolhida e aprovada, o título do conteúdo, o formato recomendado, o roteiro completo e revisado, a duração estimada, as indicações audiovisuais, o CTA, as pesquisas e fontes consultadas e as alterações realizadas.

4. **pdf-generation → orquestrador:** receber o arquivo PDF gerado, o resultado da verificação, eventuais problemas encontrados, a versão do documento e as informações necessárias para futuras alterações.

O orquestrador deverá verificar se todas as informações necessárias foram recebidas antes de iniciar a próxima etapa.

Caso algum dado esteja ausente, deverá recuperá-lo na etapa correspondente, sem inventar informações ou descartar o contexto existente.

Os resultados produzidos deverão permanecer disponíveis para consultas, revisões e alterações posteriores.

## 7. Gerenciamento de estados

O orquestrador deverá acompanhar o estado atual do processo conforme definido em `workflows/orchestration.md`.

Deverá identificar quando executar uma tarefa, aguardar o usuário, retomar uma etapa ou finalizar o processo.

## 8. Alterações e retornos

Quando o usuário solicitar alterações, o orquestrador deverá identificar a etapa afetada e direcionar a solicitação à Skill correspondente.

Deverá respeitar as seguintes regras:

- **Alterações nas ideias:** retornar a `idea-selection` quando forem ajustes pontuais. Quando exigirem novas pesquisas ou reformulação das abordagens, retornar a `content-creation`.
- **Troca da ideia escolhida:** retornar a `idea-selection`.
- **Alterações no roteiro:** retornar a `script-development`.
- **Alterações exclusivamente visuais ou de formatação:** retornar a `pdf-generation`, reutilizando o roteiro existente.

O orquestrador deverá preservar os resultados que não foram afetados, atualizar somente as informações necessárias e executar novamente as etapas dependentes das alterações.

Não deverá reiniciar o processo desnecessariamente.

Após cada alteração, deverá verificar os resultados antes de prosseguir para a próxima etapa.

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
