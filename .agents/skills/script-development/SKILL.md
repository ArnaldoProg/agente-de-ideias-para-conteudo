---
name: script-development
description: Desenvolve, pesquisa e revisa roteiros completos, naturais e envolventes a partir de ideias aprovadas. É acionada pelo content-agent-orchestrator durante o processo de desenvolvimento.
---

# Skill: Desenvolvimento de Roteiros

## 1. Acionamento

Esta Skill deverá ser acionada pelo `content-agent-orchestrator` após a aprovação de uma ideia pela Skill `idea-selection`.

A Skill deverá receber a ideia aprovada e as informações relevantes das etapas anteriores.

Não deverá iniciar processos independentes que desconsiderem a coordenação do orquestrador.

## 2. Documentação de referência

Consultar:

- `instructions/behavior.md`
- `instructions/rules.md`
- `workflows/script-development.md`

Consultar também:

- `instructions/output-format.md`
- `workflows/pdf-generation.md`
- Documentos adicionais relevantes disponíveis no repositório.

## 3. Recebimento das informações

Receber e preservar:

- Assunto original.
- Público-alvo.
- Ideia escolhida e aprovada.
- Abordagem definida.
- Pesquisas e fontes consultadas.
- Alterações solicitadas pelo usuário.

## 4. Desenvolvimento do roteiro

Seguir o processo definido em `workflows/script-development.md`.

O agente deverá:

- Definir a estrutura narrativa mais adequada ao assunto.
- Desenvolver um gancho interessante.
- Construir uma narrativa clara, natural e envolvente.
- Adaptar a profundidade ao público-alvo.
- Incluir indicações audiovisuais quando forem úteis.
- Ajustar a duração às necessidades do conteúdo.
- Preservar a proposta original da ideia escolhida.

A estrutura narrativa deverá ser flexível. Elementos como introdução, desenvolvimento, clímax, conclusão e CTA deverão ser utilizados conforme fizerem sentido para cada conteúdo.

## 5. Pesquisa complementar

Realizar pesquisas adicionais quando o desenvolvimento do roteiro exigir informações factuais ou atualizadas.

Utilizar fontes confiáveis e não incluir informações que não possam ser verificadas.

## 6. Revisão do roteiro

Antes de encaminhar o resultado, verificar:

- Clareza e naturalidade da linguagem.
- Coerência e progressão narrativa.
- Adequação ao público-alvo.
- Fundamentação das informações.
- Ausência de repetições desnecessárias.
- Adequação da duração.
- Fidelidade à ideia aprovada.

Corrigir os problemas identificados antes de continuar.

## 7. Encaminhamento

Após concluir e revisar o roteiro, encaminhá-lo ao `content-agent-orchestrator`.

O resultado deverá incluir:

- Roteiro completo e revisado.
- Duração estimada.
- Indicações audiovisuais, quando aplicáveis.
- Fontes consultadas.
- Informações relevantes utilizadas no desenvolvimento.

O orquestrador será responsável por encaminhar o resultado para a Skill `pdf-generation`.

O roteiro completo não deverá ser apresentado na conversa antes da geração do PDF.

## 8. Solicitações de alterações

Caso o usuário solicite alterações após receber o PDF:

- Identificar os pontos que precisam ser modificados.
- Preservar os elementos não questionados.
- Atualizar o roteiro.
- Revisar novamente o conteúdo.
- Encaminhar a versão atualizada ao `content-agent-orchestrator`.

O orquestrador será responsável por encaminhar a nova versão para a Skill `pdf-generation`.

Não reiniciar o processo de criação das ideias quando a solicitação envolver somente alterações no roteiro.
