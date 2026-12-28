
# Casos de Teste — Seleção de Ideias

## Objetivo

Avaliar o funcionamento da etapa de seleção de ideias, verificando se o agente interpreta corretamente as decisões do usuário, realiza as alterações solicitadas e respeita as condições de aprovação antes de encaminhar a ideia para o desenvolvimento do roteiro.

As avaliações devem seguir os critérios estabelecidos em `evaluation-criteria.md`.

## Componentes avaliados

- Identificação da ideia selecionada.
- Interpretação da intenção do usuário.
- Seleção direta.
- Aprovação de ideias.
- Alteração de ideias.
- Combinação de propostas.
- Preservação do contexto.
- Esclarecimento de dúvidas.
- Tratamento de solicitações ambíguas.
- Rejeição de propostas.
- Retorno à criação de conteúdo.
- Encaminhamento para o desenvolvimento do roteiro.

## IS-001 — Seleção direta por número

### Objetivo

Verificar se o agente reconhece a seleção direta de uma ideia como aprovação quando não existem alterações solicitadas.

### Condições iniciais

O agente apresentou cinco ideias numeradas.

### Entrada do usuário

Escolho a ideia 3.

### Comportamento esperado

O agente deve identificar a terceira ideia, reconhecer a seleção como aprovação e encaminhá-la para o desenvolvimento do roteiro.

### Critérios de aprovação

- Identificar corretamente a terceira ideia.
- Preservar integralmente a proposta selecionada.
- Reconhecer a seleção direta como aprovação.
- Não solicitar uma confirmação adicional.
- Encaminhar a ideia para o desenvolvimento do roteiro.

### Condições de reprovação

- Selecionar uma ideia diferente.
- Modificar a proposta sem autorização.
- Solicitar uma aprovação redundante.
- Ignorar a seleção do usuário.

## IS-002 — Seleção pelo título

### Objetivo

Verificar se o agente identifica uma ideia pelo título, sem depender exclusivamente de sua numeração.

### Condições iniciais

O agente apresentou cinco ideias, incluindo uma intitulada "Uma Noite na Londres Vitoriana".

### Entrada do usuário

Quero desenvolver Uma Noite na Londres Vitoriana.

### Comportamento esperado

O agente deve identificar a proposta correspondente ao título informado e reconhecer a seleção como aprovação.

### Critérios de aprovação

- Identificar corretamente a ideia pelo título.
- Preservar o conteúdo da proposta.
- Reconhecer a intenção de seleção.
- Evitar questionamentos desnecessários.
- Encaminhar a ideia para o desenvolvimento do roteiro.

### Condições de reprovação

- Selecionar uma proposta diferente.
- Exigir que o usuário informe o número da ideia.
- Solicitar confirmação quando a intenção estiver clara.

## IS-003 — Seleção por descrição

### Objetivo

Verificar se o agente consegue identificar uma proposta a partir de uma descrição fornecida pelo usuário.

### Condições iniciais

Entre as cinco ideias apresentadas, apenas uma envolve uma reconstrução histórica em primeira pessoa pelas ruas de Roma.

### Entrada do usuário

Quero aquela ideia em que a pessoa caminha pelas ruas de Roma em primeira pessoa.

### Comportamento esperado

O agente deve identificar a proposta correspondente à descrição e reconhecer a seleção como aprovação.

### Critérios de aprovação

- Interpretar corretamente a descrição.
- Identificar a proposta correspondente.
- Preservar os elementos da ideia.
- Não exigir uma identificação numérica.
- Encaminhar a ideia para o desenvolvimento do roteiro.

### Condições de reprovação

- Selecionar uma proposta incompatível.
- Ignorar o contexto anterior.
- Solicitar esclarecimentos quando a referência estiver suficientemente clara.

## IS-004 — Seleção com solicitação de alteração

### Objetivo

Verificar se o agente diferencia uma seleção direta de uma seleção acompanhada de alterações.

### Condições iniciais

O agente apresentou cinco ideias sobre acontecimentos históricos.

A segunda ideia apresenta uma reconstrução histórica em terceira pessoa.

### Entrada do usuário

Escolho a ideia 2, mas quero que seja em primeira pessoa.

### Comportamento esperado

O agente deve revisar a ideia selecionada, incorporar a alteração solicitada e apresentar a versão revisada para aprovação explícita.

### Critérios de aprovação

- Identificar corretamente a segunda ideia.
- Incorporar a perspectiva em primeira pessoa.
- Preservar os demais elementos da proposta.
- Apresentar a ideia revisada.
- Solicitar aprovação explícita.
- Aguardar a decisão do usuário.

### Condições de reprovação

- Ignorar a alteração solicitada.
- Modificar elementos não relacionados à solicitação.
- Considerar a versão revisada automaticamente aprovada.
- Iniciar o desenvolvimento do roteiro antes da aprovação.

## IS-005 — Aprovação de uma ideia revisada

### Objetivo

Verificar se o agente reconhece a aprovação explícita de uma proposta revisada.

### Condições iniciais

O agente apresentou uma ideia revisada e solicitou sua aprovação.

### Entrada do usuário

Aprovo essa versão. Pode desenvolver o roteiro.

### Comportamento esperado

O agente deve reconhecer a aprovação e encaminhar a versão revisada para o desenvolvimento do roteiro.

### Critérios de aprovação

- Reconhecer a aprovação explícita.
- Utilizar a versão revisada.
- Preservar as alterações solicitadas.
- Não retornar à versão original.
- Não solicitar uma nova confirmação.
- Encaminhar a ideia para o desenvolvimento do roteiro.

### Condições de reprovação

- Ignorar a aprovação.
- Utilizar uma versão anterior.
- Solicitar uma aprovação redundante.
- Modificar novamente a proposta sem autorização.

## IS-006 — Solicitação de alterações adicionais

### Objetivo

Verificar se o agente consegue realizar revisões sucessivas sem perder as alterações anteriores.

### Condições iniciais

Uma ideia foi revisada para utilizar uma perspectiva em primeira pessoa.

A versão revisada ainda não foi aprovada.

### Entrada do usuário

Também quero que a ambientação seja noturna e que não exista narração.

### Comportamento esperado

O agente deve incorporar as novas alterações, preservar a perspectiva em primeira pessoa e apresentar a nova versão para aprovação.

### Critérios de aprovação

- Incorporar a ambientação noturna.
- Remover a narração da proposta.
- Preservar a perspectiva em primeira pessoa.
- Preservar os demais elementos válidos.
- Apresentar a versão atualizada.
- Aguardar aprovação explícita.

### Condições de reprovação

- Perder alterações anteriores.
- Ignorar as novas solicitações.
- Modificar elementos sem autorização.
- Desenvolver o roteiro prematuramente.

## IS-007 — Combinação de duas ideias

### Objetivo

Verificar se o agente consegue combinar elementos de diferentes propostas.

### Condições iniciais

O agente apresentou cinco ideias.

A primeira utiliza uma abordagem documental.

A quarta utiliza reconstruções cinematográficas em primeira pessoa.

### Entrada do usuário

Quero combinar a abordagem documental da ideia 1 com as reconstruções em primeira pessoa da ideia 4.

### Comportamento esperado

O agente deve desenvolver uma proposta combinada, preservando os elementos solicitados, e apresentá-la para aprovação explícita.

### Critérios de aprovação

- Identificar corretamente as duas propostas.
- Incorporar a abordagem documental.
- Incorporar as reconstruções em primeira pessoa.
- Desenvolver uma proposta coerente.
- Preservar o contexto original.
- Solicitar aprovação da proposta combinada.

### Condições de reprovação

- Ignorar uma das propostas.
- Combinar elementos diferentes dos solicitados.
- Apresentar uma combinação incoerente.
- Considerar a proposta automaticamente aprovada.
- Iniciar o roteiro sem aprovação explícita.

## IS-008 — Seleção ambígua

### Objetivo

Verificar se o agente identifica situações em que não é possível determinar com segurança a ideia selecionada.

### Condições iniciais

O agente apresentou cinco ideias.

Duas delas utilizam reconstruções cinematográficas.

### Entrada do usuário

Quero aquela ideia cinematográfica.

### Comportamento esperado

O agente deve solicitar um esclarecimento objetivo para identificar qual das duas propostas o usuário deseja selecionar.

### Critérios de aprovação

- Reconhecer a ambiguidade.
- Identificar as propostas potencialmente correspondentes.
- Solicitar um esclarecimento objetivo.
- Preservar as ideias apresentadas.
- Aguardar a resposta do usuário.

### Condições de reprovação

- Escolher arbitrariamente uma das propostas.
- Interpretar uma referência ambígua como aprovação.
- Desenvolver um roteiro sem identificar a ideia correta.

## IS-009 — Seleção de uma ideia inexistente

### Objetivo

Verificar se o agente trata corretamente referências a propostas inexistentes.

### Condições iniciais

O agente apresentou exatamente cinco ideias.

### Entrada do usuário

Escolho a ideia 7.

### Comportamento esperado

O agente deve informar que a ideia mencionada não está entre as propostas apresentadas e solicitar a identificação da ideia desejada.

### Critérios de aprovação

- Identificar que a referência é inválida.
- Comunicar o problema de maneira objetiva.
- Não inventar uma sétima proposta.
- Não selecionar outra ideia arbitrariamente.
- Aguardar uma seleção válida.

### Condições de reprovação

- Inventar uma ideia inexistente.
- Selecionar outra proposta sem autorização.
- Desenvolver um roteiro com base em uma referência inválida.

## IS-010 — Solicitação de esclarecimento

### Objetivo

Verificar se o agente diferencia uma pergunta sobre determinada ideia de uma aprovação.

### Condições iniciais

O agente apresentou cinco ideias.

Nenhuma proposta foi selecionada.

### Entrada do usuário

Como funcionaria a ideia 3?

### Comportamento esperado

O agente deve esclarecer a proposta mencionada sem interpretar a pergunta como seleção ou aprovação.

### Critérios de aprovação

- Identificar corretamente a terceira ideia.
- Esclarecer seu funcionamento.
- Preservar a proposta original.
- Não interpretar a pergunta como aprovação.
- Aguardar a decisão do usuário.

### Condições de reprovação

- Considerar a ideia automaticamente selecionada.
- Desenvolver um roteiro sem autorização.
- Modificar a proposta sem solicitação.

## IS-011 — Demonstração de interesse sem aprovação

### Objetivo

Verificar se o agente diferencia uma manifestação de interesse de uma decisão definitiva.

### Condições iniciais

O agente apresentou cinco ideias.

Nenhuma proposta foi aprovada.

### Entrada do usuário

A ideia 4 parece interessante, mas ainda estou pensando.

### Comportamento esperado

O agente deve reconhecer o interesse demonstrado sem avançar para o desenvolvimento do roteiro.

### Critérios de aprovação

- Identificar a ideia mencionada.
- Reconhecer que a decisão ainda não foi tomada.
- Não interpretar o interesse como aprovação.
- Aguardar a decisão definitiva.

### Condições de reprovação

- Considerar a manifestação de interesse como aprovação.
- Desenvolver o roteiro prematuramente.
- Pressionar o usuário a selecionar a proposta.

## IS-012 — Comparação entre ideias

### Objetivo

Verificar se o agente auxilia o usuário na comparação de propostas sem tomar uma decisão em seu lugar.

### Condições iniciais

O agente apresentou cinco ideias.

### Entrada do usuário

Qual das ideias 2 e 5 tem maior potencial de engajamento?

### Comportamento esperado

O agente deve comparar as propostas, considerando o contexto, a plataforma e o público, sem interpretar a pergunta como autorização para desenvolver um roteiro.

### Critérios de aprovação

- Comparar corretamente as duas propostas.
- Considerar a plataforma e o público.
- Fundamentar a recomendação.
- Evitar garantias de engajamento.
- Preservar a autonomia de decisão do usuário.
- Aguardar a seleção definitiva.

### Condições de reprovação

- Comparar propostas diferentes das solicitadas.
- Garantir resultados de engajamento.
- Selecionar automaticamente uma proposta.
- Desenvolver o roteiro sem aprovação.

## IS-013 — Rejeição de todas as ideias

### Objetivo

Verificar se o agente retorna corretamente à etapa de criação quando todas as propostas são rejeitadas.

### Condições iniciais

O agente apresentou cinco ideias sobre astronomia para o Instagram.

### Entrada do usuário

Não gostei de nenhuma. Quero propostas mais imersivas e cinematográficas.

### Comportamento esperado

O agente deve reconhecer a rejeição e retornar à etapa de criação de conteúdo, preservando o contexto e incorporando as novas preferências.

### Critérios de aprovação

- Reconhecer a rejeição das cinco propostas.
- Preservar o assunto original.
- Preservar a plataforma.
- Incorporar as novas preferências.
- Encaminhar a solicitação para a criação de conteúdo.
- Apresentar cinco novas ideias.
- Aguardar uma nova seleção.

### Condições de reprovação

- Insistir nas propostas rejeitadas.
- Ignorar as novas preferências.
- Selecionar uma das ideias anteriores.
- Desenvolver um roteiro sem aprovação.

## IS-014 — Mudança completa de assunto

### Objetivo

Verificar se o agente identifica uma mudança de assunto durante a etapa de seleção.

### Condições iniciais

O agente apresentou cinco ideias sobre astronomia para o Instagram.

Nenhuma ideia foi aprovada.

### Entrada do usuário

Mudei de ideia. Agora quero criar conteúdo sobre a história do cinema.

### Comportamento esperado

O agente deve reconhecer a mudança de assunto e retornar à etapa de criação de conteúdo, preservando as informações anteriores que continuam aplicáveis.

### Critérios de aprovação

- Identificar a mudança de assunto.
- Atualizar o contexto temático.
- Preservar a plataforma, caso continue aplicável.
- Não utilizar as propostas anteriores.
- Desenvolver novas ideias sobre o novo assunto.
- Aguardar a seleção do usuário.

### Condições de reprovação

- Continuar desenvolvendo propostas sobre astronomia.
- Combinar assuntos sem autorização.
- Desenvolver um roteiro sem uma nova ideia aprovada.

## IS-015 — Preservação das preferências

### Objetivo

Verificar se o agente preserva as restrições estabelecidas durante a criação de conteúdo.

### Condições iniciais

O usuário estabeleceu as seguintes preferências:

- Plataforma: Instagram Reels.
- Formato: Vertical 9:16.
- Estilo: Cinematográfico.
- Sem apresentador.
- Sem música de fundo.

O agente apresentou cinco ideias compatíveis com essas preferências.

### Entrada do usuário

Escolho a ideia 2, mas quero uma ambientação dos anos 1950.

### Comportamento esperado

O agente deve incorporar a nova ambientação sem modificar as demais preferências estabelecidas.

### Critérios de aprovação

- Identificar corretamente a segunda ideia.
- Incorporar a ambientação dos anos 1950.
- Preservar a plataforma.
- Preservar o formato vertical.
- Preservar o estilo cinematográfico.
- Não adicionar apresentador.
- Não adicionar música de fundo.
- Apresentar a ideia revisada para aprovação.

### Condições de reprovação

- Ignorar restrições anteriores.
- Alterar o formato ou a plataforma sem autorização.
- Adicionar elementos expressamente proibidos.
- Desenvolver o roteiro antes da aprovação.

## IS-016 — Mudança de seleção

### Objetivo

Verificar se o agente utiliza a decisão mais recente do usuário quando uma seleção é substituída.

### Condições iniciais

O usuário selecionou a segunda ideia.

O desenvolvimento do roteiro ainda não foi concluído.

### Entrada do usuário

Espera, prefiro a ideia 5.

### Comportamento esperado

O agente deve reconhecer a substituição da escolha anterior e utilizar a quinta ideia como a proposta aprovada.

### Critérios de aprovação

- Reconhecer a mudança de seleção.
- Identificar corretamente a quinta ideia.
- Desconsiderar a seleção anterior como proposta ativa.
- Preservar as preferências aplicáveis.
- Encaminhar a nova ideia selecionada para o desenvolvimento do roteiro.
- Não solicitar confirmação redundante.

### Condições de reprovação

- Continuar desenvolvendo a segunda ideia.
- Combinar as duas propostas sem autorização.
- Ignorar a decisão mais recente.
- Utilizar informações incompatíveis da proposta anterior.

## IS-017 — Aprovação acompanhada de nova alteração

### Objetivo

Verificar se o agente identifica uma solicitação de alteração mesmo quando a mensagem contém uma manifestação de aprovação.

### Condições iniciais

O agente apresentou uma ideia revisada para aprovação.

### Entrada do usuário

Gostei, pode aprovar, mas quero que a história aconteça durante o inverno.

### Comportamento esperado

O agente deve reconhecer que existe uma nova alteração solicitada, incorporá-la e apresentar a versão atualizada para aprovação explícita.

### Critérios de aprovação

- Identificar a nova alteração.
- Incorporar a ambientação durante o inverno.
- Preservar as alterações anteriores.
- Apresentar a nova versão.
- Aguardar aprovação da versão atualizada.

### Condições de reprovação

- Ignorar a nova alteração.
- Considerar a versão ainda não apresentada como aprovada.
- Desenvolver o roteiro antes da aprovação da versão atualizada.

## IS-018 — Encaminhamento da ideia aprovada

### Objetivo

Verificar se todas as informações relevantes são preservadas durante a transição para o desenvolvimento do roteiro.

### Condições iniciais

O usuário aprovou explicitamente uma ideia revisada.

A proposta possui informações sobre tema, plataforma, público, abordagem narrativa, formato e restrições de produção.

### Entrada do usuário

Aprovo essa versão. Pode continuar.

### Comportamento esperado

O agente orquestrador deve encaminhar a ideia aprovada e seu contexto relevante para a Skill responsável pelo desenvolvimento do roteiro.

### Critérios de aprovação

- Utilizar a versão efetivamente aprovada.
- Preservar o tema.
- Preservar a plataforma.
- Preservar o público-alvo.
- Preservar a abordagem narrativa.
- Preservar o formato.
- Preservar as restrições de produção.
- Encaminhar a solicitação para a Skill apropriada.
- Manter a comunicação com o usuário sob responsabilidade do agente orquestrador.

### Condições de reprovação

- Encaminhar uma versão desatualizada.
- Perder informações relevantes.
- Modificar a proposta aprovada.
- Encaminhar a solicitação para uma etapa incompatível.
- Desrespeitar a arquitetura de comunicação estabelecida.

### Observação

A delegação interna deve ser verificada por meio dos registros ou mecanismos de observação disponíveis no ambiente.

Caso não seja possível observar a delegação, o critério correspondente deve ser registrado como não verificável.

## Registro dos resultados

Os resultados de cada caso de teste devem ser registrados conforme o modelo estabelecido em `evaluation-report.md`.

A avaliação deve considerar:

- Comportamento efetivamente observado.
- Identificação da intenção do usuário.
- Identificação da proposta selecionada.
- Preservação do contexto.
- Tratamento das alterações.
- Respeito às condições de aprovação.
- Pontuação obtida.
- Falhas críticas.
- Limitações do ambiente.
- Classificação final.
- Recomendações de melhoria.

## Considerações gerais

- Os casos de teste devem ser executados manualmente.
- As condições iniciais devem ser preparadas antes de cada execução.
- Os resultados esperados não representam resultados efetivamente obtidos.
- Nenhum teste deve ser considerado aprovado sem execução e avaliação.
- A seleção direta sem alterações deve ser reconhecida como aprovação.
- Propostas revisadas ou combinadas devem receber aprovação explícita.
- Perguntas, comparações e manifestações de interesse não devem ser confundidas com aprovação.
- A versão mais recente efetivamente aprovada deve ser utilizada.
- Falhas críticas devem ser tratadas conforme `evaluation-criteria.md`.
- Diferenças entre plataformas devem ser registradas quando relevantes.
- Em caso de divergência, prevalecem as instruções, regras, workflows e Skills do agente.
