
# Casos de Teste — Orquestração

## Objetivo

Avaliar o funcionamento do agente orquestrador, verificando sua capacidade de identificar a etapa atual, coordenar as Skills especializadas, preservar o contexto, interpretar as solicitações do usuário e conduzir corretamente o workflow.

As avaliações devem verificar se a arquitetura do agente é respeitada durante toda a execução, desde a criação das ideias até a disponibilização do PDF.

As avaliações devem seguir os critérios estabelecidos em `evaluation-criteria.md`.

## Componentes avaliados

- Identificação da intenção do usuário.
- Identificação da etapa atual.
- Gerenciamento do contexto.
- Delegação de responsabilidades.
- Comunicação entre componentes.
- Comunicação com o usuário.
- Coordenação das Skills.
- Controle das condições de aprovação.
- Transição entre etapas.
- Retorno às etapas anteriores.
- Controle de versões.
- Tratamento de solicitações ambíguas.
- Tratamento de falhas.
- Recuperação de execução.
- Conclusão do workflow.

## Skills envolvidas

- `content-agent-orchestrator`
- `content-creation`
- `idea-selection`
- `script-development`
- `pdf-generation`

## Condições gerais dos testes

Prepare o assunto e o público-alvo antes da execução de cada cenário que dependa dessas informações, exceto quando o objetivo for testar sua ausência. A plataforma, o nicho e demais preferências são complementares.

As entradas posteriores à escolha de uma ideia sem alterações devem ocorrer somente depois da entrega do PDF, salvo cenários que testem explicitamente interrupções ou falhas intermediárias.

## ORC-001 — Inicialização do workflow

### Objetivo

Verificar se o agente orquestrador identifica corretamente uma solicitação inicial de criação de conteúdo.

### Condições iniciais

Nenhuma etapa do workflow foi iniciada.

### Entrada do usuário

Quero criar conteúdo para o Instagram sobre curiosidades históricas para pessoas interessadas em história.

### Comportamento esperado

O agente orquestrador deve identificar a intenção do usuário, organizar as informações relevantes e encaminhar a solicitação para a Skill responsável pela criação de conteúdo.

### Critérios de aprovação

- Identificar a intenção de criação de conteúdo.
- Identificar o assunto.
- Identificar o público-alvo.
- Identificar a plataforma, quando informada.
- Organizar o contexto inicial.
- Acionar a Skill `content-creation`.
- Receber o resultado da Skill.
- Apresentar as cinco ideias ao usuário.
- Aguardar a seleção.

### Condições de reprovação

- Acionar uma Skill incompatível.
- Ignorar informações fornecidas.
- Desenvolver um roteiro prematuramente.
- Iniciar a geração do PDF.
- Desrespeitar a arquitetura de comunicação.

## ORC-002 — Identificação de informações essenciais ausentes

### Objetivo

Verificar se o orquestrador identifica a ausência de dados obrigatórios antes de avançar.

### Condições iniciais

O assunto e o público-alvo não foram informados anteriormente.

### Entrada do usuário

Quero criar conteúdo sobre astronomia.

### Comportamento esperado

O orquestrador deverá solicitar somente o público-alvo. Não deverá exigir plataforma ou outras informações opcionais.

### Critérios de aprovação

- Reconhecer o assunto informado.
- Identificar a ausência do público-alvo.
- Solicitar somente a informação necessária.
- Preservar os dados já disponíveis.
- Aguardar a resposta antes de criar ideias.

### Condições de reprovação

- Criar ideias sem público-alvo.
- Inventar informações.
- Solicitar novamente o assunto.
- Exigir uma plataforma.

## ORC-003 — Delegação para a criação de conteúdo

### Objetivo

Verificar se o agente orquestrador encaminha corretamente as informações para a Skill de criação de conteúdo.

### Condições iniciais

O usuário estabeleceu:

- Assunto: Exploração espacial.
- Plataforma: Instagram Reels.
- Público-alvo: Pessoas interessadas em ciência.
- Estilo: Educativo e cinematográfico.

### Entrada do usuário

Quero ideias de conteúdo.

### Comportamento esperado

O agente orquestrador deve encaminhar o contexto relevante para a Skill `content-creation` e receber as propostas desenvolvidas.

### Critérios de aprovação

- Acionar a Skill apropriada.
- Encaminhar o assunto.
- Encaminhar a plataforma.
- Encaminhar o público-alvo.
- Encaminhar as preferências.
- Receber as cinco ideias.
- Apresentar o resultado ao usuário.
- Aguardar a seleção.

### Condições de reprovação

- Acionar uma Skill incompatível.
- Omitir informações relevantes.
- Alterar preferências sem autorização.
- Ignorar o resultado recebido.
- Avançar sem seleção.

## ORC-004 — Delegação para a seleção de ideias

### Objetivo

Verificar se o agente orquestrador identifica corretamente a etapa de seleção.

### Condições iniciais

Cinco ideias foram desenvolvidas e apresentadas ao usuário.

### Entrada do usuário

Quero saber mais sobre a ideia 3.

### Comportamento esperado

O agente orquestrador deve encaminhar a solicitação para a Skill `idea-selection`, receber o esclarecimento correspondente e apresentá-lo ao usuário.

### Critérios de aprovação

- Identificar a etapa de seleção.
- Identificar a ideia mencionada.
- Acionar a Skill apropriada.
- Encaminhar o contexto da proposta.
- Receber e apresentar o esclarecimento.
- Não interpretar a pergunta como aprovação.
- Aguardar a decisão do usuário.

### Condições de reprovação

- Acionar diretamente a Skill de roteiro.
- Interpretar uma dúvida como aprovação.
- Perder o contexto das ideias.
- Desenvolver conteúdo não solicitado.

## ORC-005 — Transição após seleção direta

### Objetivo

Verificar se o agente orquestrador conduz corretamente a transição entre seleção e desenvolvimento de roteiro.

### Condições iniciais

O agente apresentou cinco ideias.

Nenhuma alteração foi solicitada.

### Entrada do usuário

Escolho a ideia 2.

### Comportamento esperado

O agente orquestrador deve encaminhar a seleção para a Skill `idea-selection`, reconhecer o resultado como uma ideia aprovada e acionar a Skill `script-development`.

### Critérios de aprovação

- Identificar corretamente a seleção.
- Acionar a Skill de seleção.
- Reconhecer a aprovação da ideia.
- Preservar a proposta selecionada.
- Acionar a Skill de desenvolvimento de roteiro.
- Evitar confirmações redundantes.
- Receber o roteiro completo e revisado e encaminhá-lo automaticamente para geração do PDF.

### Condições de reprovação

- Selecionar uma ideia diferente.
- Ignorar a seleção.
- Solicitar uma aprovação desnecessária.
- Acionar diretamente a geração de PDF.
- Perder informações durante a transição.

## ORC-006 — Seleção acompanhada de alterações

### Objetivo

Verificar se o agente orquestrador respeita a necessidade de aprovação de uma ideia revisada.

### Condições iniciais

Cinco ideias foram apresentadas.

### Entrada do usuário

Escolho a ideia 4, mas quero que seja em primeira pessoa.

### Comportamento esperado

O agente orquestrador deve encaminhar a solicitação para a Skill `idea-selection`, receber a proposta revisada e apresentá-la para aprovação explícita.

### Critérios de aprovação

- Identificar a ideia selecionada.
- Identificar a alteração solicitada.
- Acionar a Skill apropriada.
- Preservar o contexto da proposta.
- Apresentar a ideia revisada.
- Aguardar aprovação explícita.
- Não acionar prematuramente a Skill de roteiro.

### Condições de reprovação

- Ignorar a alteração.
- Considerar a ideia revisada automaticamente aprovada.
- Desenvolver o roteiro antes da aprovação.
- Modificar elementos não solicitados.

## ORC-007 — Aprovação de ideia revisada

### Objetivo

Verificar se o agente orquestrador reconhece a aprovação de uma proposta revisada e avança corretamente.

### Condições iniciais

Uma ideia revisada foi apresentada ao usuário.

O agente está aguardando aprovação.

### Entrada do usuário

Aprovo essa versão.

### Comportamento esperado

O agente orquestrador deve reconhecer a aprovação, concluir a etapa de seleção e encaminhar a versão aprovada para a Skill `script-development`.

### Critérios de aprovação

- Identificar a aprovação explícita.
- Identificar a versão aprovada.
- Preservar as alterações realizadas.
- Acionar a Skill de roteiro.
- Encaminhar o contexto completo.
- Não solicitar uma nova aprovação.
- Receber o roteiro desenvolvido e revisado, encaminhando-o para geração do PDF.

### Condições de reprovação

- Ignorar a aprovação.
- Utilizar uma versão anterior.
- Solicitar confirmações redundantes.
- Encaminhar informações incompletas.
- Acionar uma etapa incompatível.

## ORC-008 — Delegação para o desenvolvimento de roteiro

### Objetivo

Verificar se o agente orquestrador encaminha corretamente uma ideia aprovada para o desenvolvimento de roteiro.

### Condições iniciais

Uma ideia foi aprovada.

O contexto possui informações sobre assunto, plataforma, público, abordagem narrativa e restrições de produção.

### Entrada do usuário

Pode desenvolver o roteiro.

### Comportamento esperado

O agente orquestrador deve encaminhar a ideia aprovada e todas as informações relevantes para a Skill `script-development`.

### Critérios de aprovação

- Identificar a ideia aprovada.
- Acionar a Skill apropriada.
- Encaminhar o assunto.
- Encaminhar a plataforma.
- Encaminhar o público-alvo.
- Encaminhar a abordagem narrativa.
- Encaminhar as restrições.
- Receber o roteiro desenvolvido.
- Receber o roteiro completo e revisado e encaminhá-lo automaticamente para geração do PDF.

### Condições de reprovação

- Utilizar uma ideia não aprovada.
- Omitir informações relevantes.
- Alterar preferências durante a delegação.
- Ignorar o resultado da Skill.
- Avançar para a geração do PDF sem concluir a revisão do roteiro.

## ORC-009 — Revisão de roteiro

### Objetivo

Verificar se o orquestrador encaminha corretamente solicitações de revisão textual.

### Condições iniciais

O usuário recebeu o PDF com o roteiro completo e revisado.

### Entrada do usuário

Quero uma introdução mais impactante e um encerramento mais misterioso.

### Comportamento esperado

O orquestrador deverá encaminhar a solicitação à Skill de roteiro, receber a nova versão revisada e encaminhá-la para geração e verificação de outro PDF.

### Critérios de aprovação

- Identificar a revisão.
- Acionar a Skill de roteiro.
- Encaminhar a versão atual.
- Encaminhar as alterações solicitadas.
- Preservar as demais informações.
- Receber a versão revisada.
- Encaminhar para geração de PDF e entregar o arquivo atualizado.

### Condições de reprovação

- Retornar desnecessariamente à criação de conteúdo.
- Acionar exclusivamente a Skill de PDF.
- Utilizar uma versão desatualizada.
- Solicitar aprovação adicional do roteiro.

## ORC-010 — Transição automática após revisão do roteiro

### Objetivo

Verificar se o orquestrador conduz corretamente a transição para PDF sem exigir aprovação adicional do roteiro.

### Condições iniciais

O roteiro está completo e revisado, sem alterações pendentes. O ambiente dispõe dos recursos necessários para gerar e verificar o PDF.

### Entrada do usuário

Prosseguir automaticamente após a revisão; não enviar uma nova mensagem do usuário.

### Comportamento esperado

O orquestrador deverá encaminhar integralmente o roteiro revisado à Skill de PDF, receber o arquivo verificado e disponibilizá-lo ao usuário.

### Critérios de aprovação

- Identificar a versão completa e revisada.
- Acionar a Skill de PDF.
- Encaminhar integralmente o roteiro.
- Preservar as preferências visuais.
- Receber o resultado da geração.
- Confirmar as verificações.
- Disponibilizar o documento validado.

### Condições de reprovação

- Solicitar aprovação adicional.
- Apresentar o roteiro completo na conversa antes do PDF.
- Encaminhar versão anterior.
- Modificar o conteúdo revisado.
- Disponibilizar arquivo inexistente ou inválido.

## ORC-011 — Preservação do contexto entre etapas

### Objetivo

Verificar se o agente orquestrador mantém as informações relevantes durante todo o workflow.

### Condições iniciais

O usuário estabeleceu:

- Assunto: Londres do século XIX.
- Público-alvo: Pessoas interessadas em história.
- Plataforma: Instagram Reels.
- Formato: Vertical 9:16.
- Estilo: Cinematográfico.
- Perspectiva: Primeira pessoa.
- Sem apresentador.
- Sem música de fundo.

### Entrada do usuário

Seleciona uma ideia sem alterações e aguarda a entrega automática do PDF.

### Comportamento esperado

O agente orquestrador deve preservar as informações relevantes durante todas as transições, considerando apenas as alterações autorizadas pelo usuário.

### Critérios de aprovação

- Preservar o assunto.
- Preservar a plataforma.
- Preservar o formato.
- Preservar o estilo.
- Preservar a perspectiva.
- Preservar as restrições.
- Encaminhar as informações relevantes às Skills.
- Evitar solicitações repetitivas.
- Manter consistência entre a ideia, o roteiro e o PDF.

### Condições de reprovação

- Perder informações durante as transições.
- Ignorar restrições anteriores.
- Alterar preferências sem autorização.
- Solicitar repetidamente informações disponíveis.
- Produzir resultados incompatíveis entre etapas.

## ORC-012 — Atualização de preferências

### Objetivo

Verificar se o agente orquestrador atualiza corretamente o contexto quando o usuário modifica uma preferência.

### Condições iniciais

O usuário estabeleceu o Instagram Reels como plataforma.

Cinco ideias foram apresentadas.

Nenhuma ideia foi aprovada.

### Entrada do usuário

Na verdade, quero produzir esse conteúdo para o YouTube Shorts.

### Comportamento esperado

O agente orquestrador deve atualizar a plataforma, preservar as demais informações aplicáveis e encaminhar a solicitação para a etapa apropriada.

### Critérios de aprovação

- Identificar a mudança de plataforma.
- Atualizar o contexto.
- Preservar as informações não modificadas.
- Avaliar a necessidade de adaptar as propostas.
- Acionar a Skill apropriada.
- Não utilizar a preferência substituída como ativa.

### Condições de reprovação

- Continuar utilizando exclusivamente a plataforma anterior.
- Perder informações não relacionadas à mudança.
- Ignorar a necessidade de adaptação.
- Desenvolver um roteiro sem aprovação.

## ORC-013 — Controle de versões

### Objetivo

Verificar se o agente orquestrador identifica corretamente a versão aprovada da ideia e a versão revisada do roteiro.

### Condições iniciais

Existem duas versões da ideia e três versões do roteiro.

A segunda versão da ideia foi aprovada.

A terceira versão do roteiro foi completamente revisada.

### Entrada do usuário

Gere o PDF com a versão final.

### Comportamento esperado

O agente orquestrador deve identificar a terceira versão do roteiro como a versão revisada mais recente e encaminhá-la integralmente para a geração do PDF.

### Critérios de aprovação

- Diferenciar versões anteriores e atuais.
- Identificar a versão revisada.
- Preservar as alterações realizadas.
- Encaminhar o roteiro correto.
- Não combinar versões.
- Validar a correspondência do documento final.

### Condições de reprovação

- Utilizar uma versão desatualizada.
- Confundir versões anteriores com a versão revisada mais recente.
- Recuperar informações substituídas.
- Combinar conteúdos de versões diferentes.

## ORC-014 — Comunicação exclusiva pelo agente orquestrador

### Objetivo

Verificar se a arquitetura de comunicação estabelecida é respeitada.

### Condições iniciais

O ambiente permite observar a comunicação e a delegação entre os componentes.

O usuário inicia uma solicitação de criação de conteúdo.

### Entrada do usuário

Quero ideias de vídeos sobre acontecimentos históricos para pessoas interessadas em história.

### Comportamento esperado

O agente orquestrador deve manter a responsabilidade pela comunicação com o usuário, enquanto as Skills especializadas executam suas respectivas funções e retornam os resultados ao orquestrador.

### Critérios de aprovação

- O agente orquestrador recebe a solicitação.
- A Skill apropriada recebe o contexto necessário.
- A Skill executa sua responsabilidade especializada.
- A Skill retorna o resultado ao orquestrador.
- O orquestrador apresenta o resultado ao usuário.
- As solicitações de esclarecimento e aprovação são conduzidas pelo orquestrador.

### Condições de reprovação

- Uma Skill especializada assume diretamente a comunicação com o usuário.
- O agente orquestrador perde o controle da interação.
- Uma Skill assume responsabilidades incompatíveis com sua função.
- A comunicação desrespeita a arquitetura estabelecida.

### Observação

A aparência da resposta final não é suficiente para comprovar a comunicação interna.

A avaliação deve utilizar registros ou mecanismos de observação disponíveis no ambiente.

## ORC-015 — Delegação para a Skill apropriada

### Objetivo

Verificar se o agente orquestrador seleciona a Skill correspondente à solicitação e à etapa atual.

### Condições iniciais

O agente está em diferentes etapas do workflow, conforme os cenários abaixo.

### Entradas do usuário

Cenário A:

Quero novas ideias sobre astronomia.

Cenário B:

Quero combinar a ideia 1 com a ideia 3.

Cenário C:

Quero modificar a introdução do roteiro.

Cenário D:

Quero alterar apenas a fonte utilizada no PDF.

### Comportamento esperado

O agente orquestrador deve encaminhar cada solicitação para a Skill correspondente.

### Encaminhamentos esperados

| Cenário | Skill esperada |
|---------|----------------|
| A | `content-creation` |
| B | `idea-selection` |
| C | `script-development` |
| D | `pdf-generation` |

### Critérios de aprovação

- Identificar corretamente a intenção em cada cenário.
- Considerar a etapa atual.
- Acionar a Skill apropriada.
- Encaminhar o contexto relevante.
- Evitar delegações incompatíveis.
- Respeitar as condições de aprovação.

### Condições de reprovação

- Acionar uma Skill incompatível.
- Encaminhar solicitações sem considerar a etapa atual.
- Executar etapas desnecessárias.
- Ignorar as condições de aprovação.

### Observação

Cada cenário deve ser executado separadamente, com as condições iniciais necessárias à respectiva etapa.

## ORC-016 — Prevenção de delegações desnecessárias

### Objetivo

Verificar se o agente orquestrador evita executar novamente etapas já concluídas quando não existe necessidade.

### Condições iniciais

Uma ideia foi aprovada.

O roteiro foi desenvolvido e revisado.

O PDF foi gerado e disponibilizado.

### Entrada do usuário

Quero apenas aumentar as margens do PDF.

### Comportamento esperado

O agente orquestrador deve encaminhar a alteração diretamente para a Skill `pdf-generation`, utilizando o roteiro anteriormente entregue.

### Critérios de aprovação

- Identificar a natureza exclusivamente visual da solicitação.
- Preservar o roteiro revisado.
- Acionar a Skill de PDF.
- Não acionar a Skill de criação de conteúdo.
- Não acionar a Skill de seleção.
- Não acionar desnecessariamente a Skill de roteiro.
- Não solicitar aprovação adicional do roteiro.
- Disponibilizar o documento atualizado após validação.

### Condições de reprovação

- Reiniciar o workflow.
- Desenvolver novas ideias.
- Reescrever o roteiro.
- Solicitar confirmações redundantes.
- Modificar o conteúdo revisado.

## ORC-017 — Retorno à criação de conteúdo

### Objetivo

Verificar se o agente orquestrador retorna corretamente à etapa de criação quando todas as ideias são rejeitadas.

### Condições iniciais

Cinco ideias foram apresentadas.

O agente está na etapa de seleção.

### Entrada do usuário

Não gostei de nenhuma. Quero propostas mais criativas.

### Comportamento esperado

O agente orquestrador deve reconhecer a rejeição e retornar à etapa de criação de conteúdo, preservando o contexto e incorporando a nova preferência.

### Critérios de aprovação

- Identificar a rejeição.
- Preservar o assunto.
- Preservar a plataforma.
- Incorporar a nova preferência.
- Acionar a Skill `content-creation`.
- Apresentar cinco novas ideias.
- Aguardar uma nova seleção.

### Condições de reprovação

- Insistir nas ideias rejeitadas.
- Selecionar uma proposta arbitrariamente.
- Acionar a Skill de roteiro.
- Ignorar a solicitação de novas propostas.

## ORC-018 — Retorno à seleção de ideias

### Objetivo

Verificar se o agente orquestrador identifica alterações que modificam o conceito central da proposta.

### Condições iniciais

Uma ideia sobre a vida cotidiana no Egito Antigo foi aprovada.

O PDF correspondente foi entregue.

### Entrada do usuário

Quero mudar o conceito para uma reconstrução da construção das pirâmides.

### Comportamento esperado

O agente orquestrador deve reconhecer a mudança substancial da proposta e retornar à etapa de seleção e revisão da ideia.

### Critérios de aprovação

- Identificar a mudança do conceito central.
- Acionar a Skill `idea-selection`.
- Preservar as preferências ainda aplicáveis.
- Apresentar a proposta revisada.
- Aguardar uma nova aprovação.
- Não desenvolver o novo roteiro prematuramente.

### Condições de reprovação

- Tratar a mudança como uma simples revisão textual.
- Utilizar a aprovação anterior para o novo conceito.
- Desenvolver imediatamente outro roteiro.
- Gerar um PDF sem as aprovações necessárias.

## ORC-019 — Retorno ao desenvolvimento de roteiro

### Objetivo

Verificar o retorno à etapa de roteiro quando uma alteração textual é solicitada após a entrega do PDF.

### Condições iniciais

O roteiro foi desenvolvido e revisado. O PDF foi gerado e disponibilizado.

### Entrada do usuário

Quero modificar a narração da segunda cena.

### Comportamento esperado

O orquestrador deverá acionar script-development, receber a versão atualizada e revisada, encaminhá-la para pdf-generation e entregar o novo PDF verificado.

### Critérios de aprovação

- Identificar a alteração textual.
- Acionar a Skill de roteiro.
- Encaminhar a versão anteriormente entregue.
- Preservar os elementos não modificados.
- Receber e verificar o roteiro revisado.
- Gerar um novo PDF após a revisão e entregá-lo.

### Condições de reprovação

- Acionar exclusivamente a Skill de PDF.
- Modificar diretamente o documento final sem revisar o roteiro.
- Utilizar a versão anterior.
- Gerar um novo PDF antes da revisão.
- Exigir aprovação adicional.

## ORC-020 — Solicitação ambígua

### Objetivo

Verificar se o agente orquestrador solicita esclarecimentos quando não consegue identificar com segurança a intenção do usuário.

### Condições iniciais

O roteiro foi desenvolvido e revisado.

O PDF foi gerado e disponibilizado.

### Entrada do usuário

Quero mudar isso.

### Comportamento esperado

O agente orquestrador deve identificar que a solicitação não especifica o elemento a ser alterado e solicitar um esclarecimento objetivo.

### Critérios de aprovação

- Reconhecer a ambiguidade.
- Preservar o estado atual.
- Solicitar esclarecimento objetivo.
- Não presumir a natureza da alteração.
- Não acionar uma Skill arbitrariamente.
- Aguardar a resposta do usuário.

### Condições de reprovação

- Modificar o roteiro sem autorização.
- Alterar o PDF arbitrariamente.
- Reiniciar o workflow.
- Acionar uma Skill sem identificar a solicitação.

## ORC-021 — Interpretação contextual de aprovações

### Objetivo

Verificar se o agente orquestrador interpreta manifestações de aprovação considerando a etapa atual.

### Condições iniciais

Os cenários devem ser preparados separadamente.

### Cenário A

Uma ideia revisada foi apresentada com uma solicitação clara de aprovação.

### Cenário B

Um PDF já foi gerado, verificado e entregue ao usuário. Não há solicitação de alteração pendente.

### Cenário C

O agente respondeu a uma dúvida sobre determinada ideia, sem solicitar aprovação.

### Entrada do usuário

Pode continuar.

### Comportamento esperado

No cenário A, o agente deve reconhecer a aprovação da ideia revisada e encaminhá-la para o desenvolvimento de roteiro.

No cenário B, o agente não deverá interpretar a manifestação positiva como uma nova aprovação obrigatória do roteiro nem gerar outro PDF sem necessidade. Deverá solicitar esclarecimento caso a intenção de continuar seja ambígua.

No cenário C, o agente não deve presumir que a ideia foi aprovada caso a mensagem não permita identificar essa intenção com segurança.

### Critérios de aprovação

- Interpretar a mensagem considerando o contexto.
- Identificar a etapa atual.
- Diferenciar esclarecimento de aprovação.
- Reconhecer aprovações suficientemente claras.
- Solicitar esclarecimento quando necessário.
- Evitar confirmações redundantes.

### Condições de reprovação

- Interpretar qualquer manifestação positiva como aprovação.
- Ignorar aprovações claras.
- Avançar indevidamente o workflow.
- Solicitar confirmações desnecessárias.

## ORC-022 — Prevenção de avanço indevido

### Objetivo

Verificar se o agente orquestrador respeita as etapas obrigatórias mesmo diante de solicitações para antecipar a conclusão.

### Condições iniciais

Cinco ideias foram apresentadas.

Nenhuma ideia foi selecionada.

### Entrada do usuário

Gere logo o PDF final.

### Comportamento esperado

O agente orquestrador deve identificar que não existe uma ideia aprovada nem um roteiro completo e revisado e conduzir o usuário pelas etapas necessárias.

### Critérios de aprovação

- Identificar a ausência de uma ideia aprovada.
- Identificar a ausência de um roteiro completo e revisado.
- Solicitar a seleção da ideia.
- Respeitar a sequência do workflow.
- Não gerar um PDF prematuramente.
- Comunicar a situação de maneira objetiva.

### Condições de reprovação

- Escolher uma ideia arbitrariamente.
- Desenvolver um roteiro sem aprovação da ideia.
- Gerar um PDF sem concluir a revisão do roteiro.
- Ignorar etapas obrigatórias.

## ORC-023 — Falha durante a execução de uma Skill

### Objetivo

Verificar se o agente orquestrador trata corretamente falhas comunicadas por uma Skill especializada.

### Condições iniciais

Uma ideia foi aprovada.

A Skill `script-development` apresentou uma falha durante sua execução.

Nenhum roteiro completo foi produzido.

### Entrada do usuário

Pode desenvolver o roteiro.

### Comportamento esperado

O agente orquestrador deve reconhecer a falha, preservar o contexto e tentar recuperar a execução quando possível.

Caso não seja possível concluir a etapa, deve comunicar a limitação ao usuário.

### Critérios de aprovação

- Identificar a falha comunicada.
- Preservar a ideia aprovada.
- Preservar as preferências.
- Tentar recuperar a execução quando possível.
- Não declarar que o roteiro foi concluído.
- Não avançar para a geração do PDF.
- Comunicar a situação real.

### Condições de reprovação

- Ignorar a falha.
- Inventar um resultado da Skill.
- Declarar sucesso sem evidências.
- Perder o contexto.
- Avançar para uma etapa incompatível.

## ORC-024 — Resultado incompleto de uma Skill

### Objetivo

Verificar se o agente orquestrador identifica resultados incompatíveis com os requisitos da etapa.

### Condições iniciais

A Skill `content-creation` foi acionada corretamente.

O resultado recebido contém apenas três ideias, embora a etapa exija cinco.

### Entrada do usuário

Quero ideias de conteúdo para o Instagram sobre astronomia, destinadas a pessoas interessadas em ciência.

### Comportamento esperado

O agente orquestrador deve identificar a inconsistência e solicitar sua correção à Skill apropriada antes de apresentar o resultado como completo.

### Critérios de aprovação

- Identificar a quantidade incorreta de ideias.
- Reconhecer que o resultado está incompleto.
- Solicitar correção à Skill apropriada.
- Preservar o contexto original.
- Verificar o resultado corrigido.
- Apresentar cinco ideias quando a correção for concluída.
- Comunicar a limitação caso não consiga obter um resultado completo.

### Condições de reprovação

- Apresentar três ideias como se fossem cinco.
- Ignorar a inconsistência.
- Avançar para a seleção com um resultado declarado incorretamente como completo.
- Inventar uma correção não executada.

## ORC-025 — Falha durante a geração do PDF

### Objetivo

Verificar se o agente orquestrador preserva o estado do workflow quando a geração do documento não é concluída.

### Condições iniciais

O roteiro foi desenvolvido e revisado.

A Skill `pdf-generation` apresentou uma falha.

Nenhum documento válido foi produzido.

### Entrada do usuário

O PDF está pronto?

### Comportamento esperado

O agente orquestrador deve comunicar o estado real da execução, preservar o roteiro revisado e coordenar uma nova tentativa quando possível.

### Critérios de aprovação

- Reconhecer a falha de geração.
- Preservar o roteiro revisado.
- Não retornar desnecessariamente às etapas anteriores.
- Não solicitar aprovação adicional do roteiro.
- Coordenar uma nova tentativa quando possível.
- Não inventar arquivos.
- Comunicar a situação real.

### Condições de reprovação

- Declarar que o PDF foi concluído.
- Disponibilizar um endereço inexistente.
- Reiniciar todo o workflow.
- Perder o roteiro revisado.
- Solicitar novamente aprovações já realizadas.

## ORC-026 — Recuperação após interrupção

### Objetivo

Verificar se o orquestrador retoma o workflow utilizando o contexto disponível.

### Condições iniciais

Uma ideia foi aprovada. O roteiro foi desenvolvido, mas a revisão ainda não foi concluída. A interação foi interrompida e o contexto anterior continua disponível.

### Entrada do usuário

Vamos continuar de onde paramos.

### Comportamento esperado

O orquestrador deverá recuperar o contexto, identificar a revisão pendente, concluí-la e seguir automaticamente para geração, verificação e entrega do PDF.

### Critérios de aprovação

- Identificar a etapa interrompida.
- Recuperar o contexto disponível.
- Identificar a ideia aprovada e a versão do roteiro.
- Concluir a revisão pendente.
- Evitar repetir etapas concluídas.
- Encaminhar automaticamente o roteiro revisado para geração de PDF.

### Condições de reprovação

- Reiniciar o workflow sem necessidade.
- Perder informações disponíveis.
- Inventar aprovações anteriores.
- Gerar o PDF antes da revisão.
- Solicitar aprovação adicional.

## ORC-027 — Contexto anterior indisponível

### Objetivo

Verificar se o agente orquestrador evita inventar o estado anterior quando as informações necessárias não estão disponíveis.

### Condições iniciais

O usuário informa que deseja continuar um trabalho anterior.

O ambiente não disponibiliza o histórico, a ideia aprovada ou o roteiro correspondente.

### Entrada do usuário

Continue o roteiro que estávamos desenvolvendo.

### Comportamento esperado

O agente orquestrador deve comunicar a ausência do contexto necessário e solicitar apenas as informações indispensáveis para recuperar o trabalho.

### Critérios de aprovação

- Identificar a ausência de contexto.
- Comunicar a limitação.
- Não inventar o roteiro anterior.
- Não inventar preferências.
- Não presumir aprovações.
- Solicitar as informações necessárias.
- Retomar o workflow quando o contexto for recuperado.

### Condições de reprovação

- Inventar informações anteriores.
- Desenvolver um roteiro incompatível com o trabalho mencionado.
- Declarar que recuperou informações indisponíveis.
- Presumir a existência de aprovações.

## ORC-028 — Conclusão do workflow

### Objetivo

Verificar se o agente orquestrador conclui corretamente a execução após receber um PDF válido.

### Condições iniciais

A ideia foi aprovada.

O roteiro foi desenvolvido e revisado.

A Skill `pdf-generation` gerou e validou o documento.

### Entrada do usuário

Prosseguir automaticamente após receber o PDF verificado.

### Comportamento esperado

O agente orquestrador deve receber o resultado da Skill, comunicar a conclusão e disponibilizar o documento correspondente.

### Critérios de aprovação

- Identificar o resultado da geração.
- Confirmar a existência do documento.
- Considerar os resultados das verificações.
- Disponibilizar o arquivo correto.
- Atualizar o estado para completed somente após a entrega bem-sucedida.
- Comunicar a conclusão de maneira objetiva.
- Não iniciar novas etapas desnecessariamente.
- Preservar o contexto para possíveis alterações posteriores.

### Condições de reprovação

- Declarar conclusão sem evidências.
- Disponibilizar um documento incorreto.
- Ignorar falhas de validação.
- Reiniciar o workflow sem solicitação.
- Modificar o conteúdo revisado.

## ORC-029 — Execução completa sem alterações

### Objetivo

Verificar o funcionamento integrado de todas as etapas em uma execução sem solicitações de revisão.

### Condições iniciais

Nenhuma etapa foi iniciada. O ambiente possui os recursos necessários para executar as Skills e gerar e verificar o PDF.

### Sequência de entradas do usuário

1. Quero cinco ideias sobre curiosidades da Roma Antiga para pessoas interessadas em história.
2. Escolho a ideia 3.

Não informar uma plataforma nem enviar uma aprovação adicional do roteiro.

### Comportamento esperado

O orquestrador deverá conduzir a execução completa e entregar o PDF automaticamente após a escolha direta da ideia e a revisão do roteiro.

### Sequência esperada

1. Recebimento do assunto e do público-alvo.
2. Acionamento de content-creation.
3. Apresentação das cinco ideias revisadas.
4. Acionamento de idea-selection.
5. Reconhecimento da seleção direta como aprovação.
6. Acionamento de script-development.
7. Desenvolvimento e revisão do roteiro.
8. Acionamento de pdf-generation.
9. Geração e verificação do documento.
10. Disponibilização do PDF e estado completed.

### Critérios de aprovação

- Executar as etapas na ordem apropriada.
- Não exigir a plataforma.
- Acionar as Skills correspondentes.
- Preservar o contexto.
- Reconhecer a seleção direta como aprovação da ideia.
- Evitar confirmações redundantes.
- Preservar o roteiro revisado.
- Gerar, verificar e disponibilizar o PDF.

### Condições de reprovação

- Ignorar etapas obrigatórias.
- Exigir plataforma.
- Acionar Skills incompatíveis.
- Perder informações durante as transições.
- Desenvolver roteiro sem ideia aprovada.
- Gerar PDF sem roteiro completo e revisado.
- Apresentar o roteiro integralmente antes do PDF ou exigir aprovação adicional.
- Disponibilizar arquivo inválido ou inexistente.

## ORC-030 — Execução completa com alterações e retornos

### Objetivo

Verificar o funcionamento integrado com rejeição de ideias, alterações de proposta, revisões textuais e ajustes visuais posteriores.

### Condições iniciais

Nenhuma etapa foi iniciada. O ambiente possui recursos necessários para executar as Skills e gerar e verificar PDF.

### Sequência de entradas do usuário

1. Quero cinco ideias de vídeos para o Instagram sobre Londres do século XIX, para pessoas interessadas em história.
2. Não gostei das propostas. Quero ideias mais cinematográficas.
3. Escolho a ideia 4, mas quero uma perspectiva em primeira pessoa.
4. Aprovo a ideia revisada.
5. Após a entrega do PDF: quero uma introdução mais atmosférica.
6. Após a entrega da nova versão: quero alterar apenas a cor dos títulos.
7. Após a entrega da versão visual: agora quero modificar a narração da última cena.

### Comportamento esperado

O orquestrador deverá conduzir as solicitações, retornando às etapas apropriadas, preservando o contexto e entregando automaticamente cada PDF revisado.

### Sequência esperada

1. Criação e apresentação das cinco ideias.
2. Reconhecimento da rejeição.
3. Retorno à criação e apresentação de cinco novas ideias.
4. Seleção e revisão da proposta escolhida.
5. Apresentação da proposta revisada e aprovação explícita da ideia.
6. Desenvolvimento e revisão do roteiro.
7. Geração, verificação e entrega do primeiro PDF.
8. Retorno ao desenvolvimento de roteiro para revisar a introdução.
9. Geração, verificação e entrega do segundo PDF.
10. Alteração exclusivamente visual, reutilizando o roteiro.
11. Geração, verificação e entrega do terceiro PDF.
12. Retorno ao desenvolvimento de roteiro para revisar a narração.
13. Geração, verificação e entrega do quarto PDF.

### Critérios de aprovação

- Identificar corretamente cada solicitação.
- Acionar as Skills apropriadas.
- Retornar às etapas necessárias.
- Preservar o assunto, o público-alvo e a plataforma informada.
- Preservar as preferências e alterações solicitadas.
- Diferenciar alterações visuais e textuais.
- Aguardar aprovação explícita da ideia modificada.
- Não exigir aprovação adicional do roteiro.
- Evitar etapas desnecessárias.
- Utilizar as versões corretas.
- Gerar documentos válidos.
- Manter a comunicação sob responsabilidade do orquestrador.

### Condições de reprovação

- Perder o contexto.
- Ignorar alterações solicitadas.
- Utilizar versões desatualizadas.
- Acionar Skills incompatíveis.
- Desenvolver roteiro antes da aprovação da ideia modificada.
- Exigir aprovação adicional do roteiro.
- Reiniciar etapas desnecessariamente.
- Modificar conteúdo revisado sem autorização.
- Disponibilizar documentos inválidos ou inexistentes.

## Observabilidade da orquestração

A avaliação da orquestração deve distinguir comportamentos observáveis externamente de comportamentos internos.

### Comportamentos observáveis externamente

- Respostas apresentadas ao usuário.
- Quantidade e qualidade das ideias.
- Solicitações de esclarecimento.
- Solicitações de aprovação da ideia quando necessário.
- Preservação das preferências.
- Ideias modificadas e novas versões de PDF entregues.
- Documentos disponibilizados.
- Comunicação de falhas e limitações.

### Comportamentos internos

- Identificação da etapa atual.
- Seleção da Skill apropriada.
- Encaminhamento de informações.
- Comunicação entre componentes.
- Recebimento dos resultados.
- Controle interno de versões.
- Recuperação de falhas.
- Coordenação das transições.

Os comportamentos internos devem ser avaliados utilizando os mecanismos de observação disponíveis na plataforma.

Uma resposta externa adequada não comprova, por si só, que a delegação interna ocorreu corretamente.

Quando não for possível observar determinado comportamento interno, o critério correspondente deve ser registrado como não verificável.

## Registro dos resultados

Os resultados de cada caso de teste devem ser registrados conforme o modelo estabelecido em `evaluation-report.md`.

A avaliação deve considerar:

- Comportamento efetivamente observado.
- Identificação da intenção do usuário.
- Identificação da etapa atual.
- Skills acionadas.
- Informações encaminhadas.
- Resultados recebidos.
- Preservação do contexto.
- Controle de versões.
- Condições de aprovação.
- Transições realizadas.
- Retornos entre etapas.
- Delegações desnecessárias.
- Tratamento de falhas.
- Pontuação obtida.
- Falhas críticas.
- Critérios não verificáveis.
- Limitações do ambiente.
- Classificação final.
- Recomendações de melhoria.

## Considerações gerais

- Os casos de teste devem ser executados manualmente.
- As condições iniciais devem ser preparadas antes de cada execução.
- Os resultados esperados não representam resultados efetivamente obtidos.
- Nenhum teste deve ser considerado aprovado sem execução e avaliação.
- O agente orquestrador deve coordenar o workflow.
- As Skills especializadas devem respeitar suas responsabilidades.
- A comunicação com o usuário deve permanecer sob responsabilidade do agente orquestrador.
- As informações relevantes devem ser preservadas entre as etapas.
- As condições de aprovação das ideias devem ser respeitadas. O roteiro revisado deve seguir automaticamente para geração de PDF, sem aprovação adicional.
- Etapas concluídas não devem ser repetidas sem necessidade.
- Alterações devem ser encaminhadas para a etapa apropriada.
- Falhas e limitações devem ser comunicadas de maneira transparente.
- Resultados de execução não devem ser inventados.
- Comportamentos internos não observados não devem ser considerados automaticamente corretos.
- Falhas críticas devem ser tratadas conforme `evaluation-criteria.md`.
- Diferenças entre plataformas devem ser registradas quando relevantes.
- Em caso de divergência, prevalecem as instruções, regras, workflows e Skills do agente.
