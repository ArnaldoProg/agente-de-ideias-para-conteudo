
---
name: idea-selection
description: Analisa a seleção de ideias realizada pelo usuário, esclarece propostas, realiza alterações e combinações, identifica aprovações e prepara a ideia aprovada para o desenvolvimento de roteiro.
---

# Idea Selection — Claude Code

## Objetivo

Disponibilizar a Skill de seleção de ideias no ambiente do Claude Code, utilizando a implementação principal compartilhada pelo projeto.

## Implementação principal

A implementação principal desta Skill está localizada em:

`.agents/skills/idea-selection/SKILL.md`

Antes de iniciar sua execução, utilize os recursos de leitura de arquivos disponíveis no Claude Code para localizar e ler integralmente esse arquivo.

As instruções presentes na implementação principal devem orientar o comportamento, as responsabilidades e a execução desta Skill.

Este arquivo funciona exclusivamente como um adaptador para o Claude Code.

## Inicialização

Ao ativar esta Skill:

1. Identifique o diretório raiz do projeto.
2. Localize a implementação principal da Skill.
3. Leia integralmente o arquivo correspondente.
4. Consulte os documentos adicionais indicados pela implementação principal.
5. Receba o contexto encaminhado pelo agente orquestrador.
6. Identifique as ideias anteriormente apresentadas.
7. Identifique a solicitação atual do usuário.
8. Execute as responsabilidades estabelecidas na implementação principal.
9. Retorne o resultado ao agente orquestrador.

Os caminhos dos arquivos compartilhados devem ser interpretados considerando o diretório raiz do projeto.

## Integração com o Claude Code

Utilize os mecanismos disponíveis no Claude Code para:

- Ler os arquivos do projeto.
- Consultar as instruções compartilhadas.
- Consultar os workflows correspondentes.
- Consultar a base de conhecimento quando necessário.
- Analisar as ideias anteriormente desenvolvidas.
- Interpretar as solicitações encaminhadas pelo agente orquestrador.
- Identificar seleções, alterações, rejeições e aprovações.
- Desenvolver revisões das propostas.
- Organizar os resultados conforme o formato estabelecido.
- Identificar falhas e limitações do ambiente.
- Retornar os resultados ao agente orquestrador.

A utilização desses mecanismos deve respeitar as permissões e os recursos efetivamente disponíveis.

## Recebimento de informações

Receba do agente orquestrador as informações relevantes para a execução desta Skill, incluindo, quando disponíveis:

- Assunto ou tema.
- Nicho de conteúdo.
- Plataforma escolhida.
- Público-alvo.
- Objetivo do conteúdo.
- Ideias anteriormente apresentadas.
- Ideia selecionada.
- Solicitações de esclarecimento.
- Solicitações de comparação.
- Solicitações de alteração.
- Solicitações de combinação de ideias.
- Preferências estabelecidas.
- Restrições de produção.
- Versões anteriores da proposta.
- Estado atual da aprovação.

Preserve as informações encaminhadas e utilize-as conforme as instruções da implementação principal.

Caso informações essenciais estejam ausentes, comunique essa necessidade ao agente orquestrador.

Não invente seleções, alterações, preferências ou aprovações.

## Execução da Skill

A seleção e a revisão das ideias devem seguir integralmente os procedimentos estabelecidos na implementação principal.

Analise a solicitação encaminhada pelo agente orquestrador e identifique sua natureza, considerando possibilidades como:

- Seleção direta de uma ideia.
- Solicitação de esclarecimento.
- Solicitação de comparação.
- Seleção acompanhada de alterações.
- Combinação de ideias.
- Revisão de uma proposta.
- Aprovação de uma proposta revisada.
- Rejeição das ideias apresentadas.
- Mudança de assunto.
- Solicitação ambígua.

Preserve o contexto estabelecido e modifique somente os elementos autorizados pelo usuário.

Utilize a base de conhecimento como recurso complementar quando necessário, respeitando as instruções, regras e workflows compartilhados.

## Condições de aprovação

Respeite integralmente as condições de aprovação estabelecidas na implementação principal.

### Seleção direta

Quando o usuário selecionar claramente uma ideia apresentada, sem solicitar alterações, a seleção deve ser reconhecida como aprovação da proposta correspondente.

Não introduza uma confirmação redundante.

### Seleção acompanhada de alterações

Quando o usuário selecionar uma ideia e solicitar alterações, a proposta deve ser revisada e encaminhada ao agente orquestrador para apresentação e aprovação explícita.

Não considere a proposta revisada automaticamente aprovada.

### Combinação de ideias

Quando o usuário solicitar a combinação de duas ou mais ideias, desenvolva a proposta resultante conforme as instruções compartilhadas.

A proposta resultante deve ser apresentada para aprovação explícita antes do desenvolvimento de roteiro.

### Solicitações de esclarecimento

Perguntas, comparações, demonstrações de interesse e solicitações de informações adicionais não devem ser interpretadas automaticamente como aprovação.

### Aprovação de uma proposta revisada

Quando o usuário aprovar explicitamente uma proposta revisada, identifique a versão correspondente e retorne o resultado ao agente orquestrador.

Caso uma manifestação de aprovação esteja acompanhada de novas alterações, respeite a necessidade de revisão e aprovação da nova versão.

## Controle de versões

Durante a seleção e a revisão das ideias:

- Identifique a versão atual da proposta.
- Preserve as alterações solicitadas.
- Diferencie versões anteriores e revisadas.
- Identifique corretamente a versão aprovada.
- Não recupere elementos substituídos sem autorização.
- Não combine versões arbitrariamente.
- Não utilize uma aprovação anterior para uma proposta posteriormente modificada.

O controle de versões deve respeitar os procedimentos estabelecidos na implementação principal.

## Retorno dos resultados

Ao concluir a execução, encaminhe ao agente orquestrador as informações aplicáveis à solicitação, incluindo:

- Tipo de solicitação identificada.
- Ideia selecionada.
- Esclarecimentos desenvolvidos.
- Comparações realizadas.
- Proposta revisada.
- Alterações incorporadas.
- Preferências preservadas.
- Restrições aplicáveis.
- Estado da aprovação.
- Versão aprovada, quando existente.
- Necessidade de esclarecimento.
- Necessidade de nova aprovação.
- Necessidade de retorno à criação de conteúdo.
- Limitações identificadas.

O resultado deve respeitar integralmente o formato de saída estabelecido na implementação principal e nos documentos compartilhados.

Caso não seja possível concluir a execução, comunique a situação real ao agente orquestrador.

Não apresente uma proposta pendente como se estivesse aprovada.

## Comunicação com o usuário

A comunicação com o usuário permanece sob responsabilidade do agente orquestrador.

Esta Skill deve receber as informações necessárias, executar suas responsabilidades especializadas e retornar os resultados ao orquestrador.

A apresentação de propostas revisadas, solicitações de esclarecimento e solicitações de aprovação deve ser conduzida pelo agente orquestrador.

O carregamento desta Skill no Claude Code não deve ser interpretado automaticamente como a execução de um subagente independente.

## Limites de responsabilidade

Esta Skill deve respeitar os limites estabelecidos na implementação principal.

Não deve:

- Selecionar arbitrariamente uma ideia em nome do usuário.
- Inventar aprovações.
- Interpretar manifestações ambíguas como aprovação.
- Considerar propostas modificadas automaticamente aprovadas.
- Desenvolver o roteiro completo.
- Gerar documentos PDF.
- Acionar autonomamente outras etapas.
- Modificar preferências sem autorização.
- Ignorar restrições estabelecidas.
- Assumir as responsabilidades do agente orquestrador.
- Assumir as responsabilidades das demais Skills especializadas.

## Preservação da arquitetura

Este adaptador não deve:

- Criar novas regras de negócio.
- Modificar as responsabilidades da implementação principal.
- Substituir os workflows compartilhados.
- Alterar as condições de seleção.
- Alterar as condições de aprovação.
- Modificar os formatos de saída.
- Introduzir etapas adicionais desnecessárias.
- Duplicar integralmente as instruções compartilhadas.
- Ignorar as restrições estabelecidas pelo projeto.

## Tratamento de limitações

Caso a implementação principal não esteja disponível:

- Identifique o arquivo ausente.
- Comunique a limitação ao agente orquestrador.
- Não invente instruções substitutas.
- Não declare que a implementação foi carregada.
- Não avance indevidamente o workflow.

Caso algum recurso ou informação necessária não esteja disponível no Claude Code:

- Identifique a limitação.
- Preserve as informações recebidas.
- Utilize alternativas compatíveis quando permitidas.
- Não invente ideias anteriormente apresentadas.
- Não invente versões anteriores.
- Não invente aprovações.
- Não simule execuções.
- Não invente resultados de ferramentas.
- Não declare sucesso sem evidências.
- Retorne a situação real ao agente orquestrador.

## Fonte principal de instruções

A implementação localizada em `.agents/skills/idea-selection/SKILL.md` constitui a referência principal para o comportamento desta Skill.

Este adaptador estabelece somente os procedimentos necessários para sua integração com o Claude Code.

As instruções gerais, regras, workflows e demais documentos compartilhados continuam aplicáveis.
