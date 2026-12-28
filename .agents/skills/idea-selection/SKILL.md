---
name: idea-selection
description: Gerencia a escolha, aprovação e alterações das ideias de conteúdo apresentadas ao usuário. É acionada pelo content-agent-orchestrator durante o processo de seleção.
---

# Skill: Seleção de Ideias

## 1. Acionamento

Esta Skill deverá ser acionada pelo `content-agent-orchestrator` após a apresentação das cinco ideias produzidas pela Skill `content-creation`.

A Skill deverá receber as cinco ideias e as informações relevantes do processo anterior.

Não deverá iniciar processos independentes que desconsiderem a coordenação do orquestrador.

## 2. Documentação de referência

Consultar:

- `instructions/behavior.md`
- `instructions/rules.md`
- `workflows/idea-selection.md`

Consultar também documentos adicionais relevantes disponíveis no repositório.

## 3. Execução

Seguir o processo definido em `workflows/idea-selection.md`.

A Skill deverá:

- Identificar a ideia escolhida pelo usuário, conforme informado pelo orquestrador.
- Verificar se foram solicitadas alterações.
- Permitir alterações nos elementos da ideia escolhida.
- Modificar somente os elementos solicitados.
- Preservar as características que não foram questionadas.
- Encaminhar a versão atualizada ao orquestrador quando houver alterações.
- Informar o estado da aprovação da ideia.
- Aguardar a aprovação explícita do usuário, transmitida pelo orquestrador, quando houver alterações.

## 4. Aprovação da ideia

Quando o usuário escolher uma das cinco ideias sem solicitar alterações, a escolha deverá ser considerada uma aprovação automática.

Não deverá solicitar uma confirmação adicional desnecessária.

Quando houver alterações, a versão modificada deverá ser aprovada pelo usuário antes de avançar.

## 5. Resultado esperado

Entregar ao `content-agent-orchestrator` a ideia escolhida e aprovada, preservando o contexto e as informações relevantes.

O resultado deverá incluir:

- Assunto original.
- Público-alvo.
- Análise do assunto e do público.
- Ideia escolhida e aprovada.
- Título.
- Abordagem.
- Conceito central.
- Desenvolvimento da proposta.
- Gancho.
- Formato recomendado.
- Duração ou extensão estimada.
- Potencial de interesse.
- Estratégia de engajamento.
- Fontes e informações relevantes.
- Alterações realizadas, quando houver.
- Estado final da aprovação.

O orquestrador será responsável por encaminhar o resultado para a Skill `script-development`.

## 6. Limites de execução

- Não desenvolver o roteiro nesta etapa.
- Não gerar o PDF.
- Não descartar informações da ideia escolhida.
- Não avançar enquanto houver alterações pendentes de aprovação.
