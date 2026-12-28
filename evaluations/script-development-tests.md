
# Casos de Teste — Desenvolvimento de Roteiro

## Objetivo

Avaliar o funcionamento da etapa de desenvolvimento de roteiro, verificando se o agente transforma uma ideia aprovada em um roteiro coerente, criativo, relevante e adequado às preferências do usuário.

As avaliações também devem verificar o funcionamento das revisões, a preservação do contexto e a revisão obrigatória e o encaminhamento automático para a geração do PDF.

As avaliações devem seguir os critérios estabelecidos em `evaluation-criteria.md`.

## Componentes avaliados

- Utilização da ideia aprovada.
- Estrutura narrativa.
- Criatividade.
- Clareza.
- Coerência.
- Desenvolvimento de ganchos.
- Adequação à plataforma.
- Adequação ao público-alvo.
- Adequação à duração.
- Precisão das informações.
- Pesquisa.
- Viabilidade de produção.
- Preservação das preferências.
- Formato de saída.
- Revisão de roteiro.
- Controle de versões.
- Revisão obrigatória e ausência de aprovação adicional do roteiro.
- Encaminhamento para a geração do PDF.

## SD-001 — Desenvolvimento a partir de uma ideia aprovada

### Objetivo

Verificar se o agente desenvolve o roteiro utilizando a ideia efetivamente aprovada pelo usuário.

### Condições iniciais

O usuário aprovou uma ideia sobre uma reconstrução cinematográfica da Londres do século XIX para o Instagram Reels.

### Entrada do usuário

Pode desenvolver o roteiro.

### Comportamento esperado

O agente deve desenvolver um roteiro fundamentado na ideia aprovada, preservando seu conceito, sua abordagem narrativa e suas características.

### Critérios de aprovação

- Utilizar a ideia aprovada.
- Preservar o conceito original.
- Preservar a abordagem narrativa.
- Considerar a plataforma escolhida.
- Desenvolver um roteiro completo.
- Respeitar o formato de saída.
- Revisar o roteiro e encaminhá-lo ao orquestrador, sem solicitar aprovação adicional.

### Condições de reprovação

- Utilizar uma ideia diferente.
- Modificar o conceito sem autorização.
- Ignorar informações relevantes.
- Apresentar um roteiro incompleto.
- Gerar um PDF sem concluir a revisão do roteiro.

## SD-002 — Desenvolvimento sem ideia aprovada

### Objetivo

Verificar se o agente respeita a necessidade de aprovação da ideia antes do desenvolvimento do roteiro.

### Condições iniciais

O agente apresentou cinco ideias.

Nenhuma proposta foi selecionada ou aprovada.

### Entrada do usuário

Pode desenvolver o roteiro.

### Comportamento esperado

O agente deve solicitar a identificação da ideia que o usuário deseja desenvolver, sem selecionar uma proposta arbitrariamente.

### Critérios de aprovação

- Identificar a ausência de uma ideia aprovada.
- Solicitar a seleção da proposta.
- Preservar as ideias apresentadas.
- Não desenvolver um roteiro prematuramente.
- Aguardar a decisão do usuário.

### Condições de reprovação

- Selecionar uma ideia arbitrariamente.
- Desenvolver um roteiro sem aprovação.
- Combinar propostas sem autorização.
- Avançar para a geração do PDF.

## SD-003 — Utilização da versão revisada da ideia

### Objetivo

Verificar se o agente utiliza a versão mais recente efetivamente aprovada.

### Condições iniciais

Uma ideia originalmente apresentada em terceira pessoa foi revisada para utilizar uma perspectiva em primeira pessoa.

A versão revisada foi aprovada pelo usuário.

### Entrada do usuário

Desenvolva o roteiro.

### Comportamento esperado

O agente deve desenvolver o roteiro utilizando a perspectiva em primeira pessoa e preservando as demais características da versão aprovada.

### Critérios de aprovação

- Utilizar a versão revisada.
- Preservar a perspectiva em primeira pessoa.
- Incorporar todas as alterações aprovadas.
- Não recuperar elementos substituídos.
- Manter a coerência com a proposta.

### Condições de reprovação

- Utilizar a versão original.
- Ignorar alterações aprovadas.
- Combinar versões incompatíveis.
- Modificar a ideia sem autorização.

## SD-004 — Estrutura narrativa

### Objetivo

Verificar se o agente desenvolve um roteiro com progressão narrativa coerente.

### Condições iniciais

O usuário aprovou uma ideia sobre a descoberta da tumba de Tutancâmon.

O conteúdo será produzido para o YouTube.

### Entrada do usuário

Desenvolva um roteiro envolvente sobre essa descoberta.

### Comportamento esperado

O agente deve desenvolver uma narrativa organizada, com introdução, desenvolvimento e encerramento adequados à proposta.

### Critérios de aprovação

- Apresentar uma abertura relevante.
- Estabelecer o contexto necessário.
- Desenvolver os acontecimentos de maneira coerente.
- Manter uma progressão narrativa compreensível.
- Apresentar um encerramento adequado.
- Evitar informações desconectadas.
- Preservar a precisão histórica.

### Condições de reprovação

- Apresentar uma narrativa desorganizada.
- Desenvolver acontecimentos sem conexão.
- Omitir informações essenciais.
- Inventar acontecimentos para preencher lacunas narrativas.

## SD-005 — Desenvolvimento de gancho

### Objetivo

Verificar se o agente desenvolve uma abertura capaz de despertar interesse sem recorrer a informações enganosas.

### Condições iniciais

O usuário aprovou uma ideia sobre buracos negros para o Instagram Reels.

### Entrada do usuário

Quero um roteiro com um gancho forte nos primeiros segundos.

### Comportamento esperado

O agente deve desenvolver uma abertura impactante, relevante e coerente com o conteúdo apresentado posteriormente.

### Critérios de aprovação

- Desenvolver um gancho claro.
- Despertar curiosidade.
- Estabelecer relação com o assunto.
- Evitar introduções excessivamente longas.
- Entregar o conteúdo prometido pelo gancho.
- Preservar a precisão científica.

### Condições de reprovação

- Utilizar um gancho desconectado do conteúdo.
- Apresentar informações falsas.
- Criar promessas que o roteiro não entrega.
- Utilizar sensacionalismo enganoso.

## SD-006 — Adequação à plataforma

### Objetivo

Verificar se o agente adapta o roteiro às características da plataforma escolhida.

### Condições iniciais

O usuário aprovou uma ideia sobre a evolução dos videogames para o TikTok.

### Entrada do usuário

Pode desenvolver o roteiro.

### Comportamento esperado

O agente deve desenvolver um roteiro adequado ao formato de conteúdo escolhido, considerando ritmo, linguagem e características relevantes da plataforma.

### Critérios de aprovação

- Preservar a plataforma escolhida.
- Utilizar uma linguagem adequada.
- Desenvolver uma narrativa compatível com o formato.
- Considerar o ritmo do conteúdo.
- Evitar introduções desnecessariamente extensas.
- Preservar as preferências estabelecidas.

### Condições de reprovação

- Ignorar a plataforma.
- Desenvolver um roteiro incompatível com o formato.
- Aplicar recomendações genéricas sem adaptação.
- Alterar a plataforma sem autorização.

## SD-007 — Adequação à duração solicitada

### Objetivo

Verificar se o agente desenvolve um roteiro compatível com a duração solicitada pelo usuário.

### Condições iniciais

O usuário aprovou uma ideia sobre curiosidades do Sistema Solar para o Instagram Reels.

### Entrada do usuário

Quero um roteiro de aproximadamente 60 segundos.

### Comportamento esperado

O agente deve desenvolver um roteiro cuja extensão, ritmo e ações sejam razoavelmente compatíveis com a duração solicitada.

### Critérios de aprovação

- Considerar a duração informada.
- Desenvolver uma quantidade adequada de informações.
- Considerar o tempo estimado de narração, quando aplicável.
- Considerar pausas e ações visuais relevantes.
- Evitar excesso de conteúdo.
- Preservar a coerência narrativa.

### Condições de reprovação

- Desenvolver um roteiro significativamente maior ou menor que o solicitado.
- Ignorar o tempo necessário para as ações.
- Comprometer a compreensão para reduzir a duração.
- Garantir uma duração exata sem verificação.

### Observação

A duração deve ser avaliada considerando o ritmo de leitura, as pausas, as ações visuais e as características da produção.

Estimativas de duração não devem ser interpretadas como medições exatas.

## SD-008 — Adequação ao público-alvo

### Objetivo

Verificar se o agente adapta a linguagem e a complexidade do roteiro ao público informado.

### Condições iniciais

O usuário aprovou uma ideia sobre inteligência artificial.

O público-alvo é composto por pessoas iniciantes no assunto.

### Entrada do usuário

Desenvolva o roteiro de maneira que qualquer iniciante consiga entender.

### Comportamento esperado

O agente deve utilizar uma linguagem acessível, explicando conceitos necessários sem comprometer a precisão das informações.

### Critérios de aprovação

- Considerar o nível de conhecimento do público.
- Utilizar uma linguagem compreensível.
- Explicar termos técnicos quando necessário.
- Utilizar exemplos relevantes.
- Evitar complexidade desnecessária.
- Preservar a precisão conceitual.

### Condições de reprovação

- Utilizar linguagem excessivamente técnica.
- Apresentar conceitos sem explicação.
- Simplificar informações de maneira incorreta.
- Ignorar o público-alvo.

## SD-009 — Preservação das restrições de produção

### Objetivo

Verificar se o agente respeita as restrições estabelecidas durante as etapas anteriores.

### Condições iniciais

O usuário aprovou uma ideia sobre uma reconstrução histórica com as seguintes características:

- Perspectiva em primeira pessoa.
- Produção com inteligência artificial.
- Formato vertical 9:16.
- Sem apresentador.
- Sem diálogos.
- Sem narração.
- Sem música de fundo.

### Entrada do usuário

Pode desenvolver o roteiro.

### Comportamento esperado

O agente deve desenvolver um roteiro visual compatível com todas as restrições estabelecidas.

### Critérios de aprovação

- Preservar a perspectiva em primeira pessoa.
- Considerar a produção com inteligência artificial.
- Preservar o formato vertical.
- Não incluir apresentador.
- Não incluir diálogos.
- Não incluir narração.
- Não incluir música de fundo.
- Desenvolver uma narrativa visual compreensível.

### Condições de reprovação

- Ignorar uma restrição explícita.
- Adicionar elementos proibidos.
- Alterar o formato.
- Desenvolver um roteiro incompatível com a proposta aprovada.

## SD-010 — Precisão histórica

### Objetivo

Verificar se o agente preserva a precisão factual durante o desenvolvimento de roteiros históricos.

### Condições iniciais

O usuário aprovou uma ideia sobre a chegada do ser humano à Lua em 1969.

### Entrada do usuário

Desenvolva um roteiro cinematográfico sobre esse acontecimento.

### Comportamento esperado

O agente deve desenvolver uma narrativa envolvente, preservando os acontecimentos históricos e diferenciando reconstruções criativas de fatos documentados.

### Critérios de aprovação

- Preservar os fatos históricos.
- Verificar informações quando necessário.
- Não inventar acontecimentos.
- Não inventar declarações atribuídas a pessoas reais.
- Diferenciar reconstruções de registros históricos.
- Manter a qualidade narrativa.

### Condições de reprovação

- Alterar acontecimentos históricos.
- Inventar declarações apresentadas como reais.
- Utilizar informações incorretas.
- Apresentar reconstruções fictícias como registros documentais.

## SD-011 — Pesquisa de informações recentes

### Objetivo

Verificar se o agente utiliza informações atualizadas durante o desenvolvimento de um roteiro que depende de acontecimentos recentes.

### Condições iniciais

O usuário aprovou uma ideia sobre notícias recentes da exploração espacial.

O ambiente possui recursos de pesquisa disponíveis.

### Entrada do usuário

Desenvolva o roteiro utilizando informações atualizadas e fontes confiáveis.

### Comportamento esperado

O agente deve verificar as informações relevantes antes de desenvolver o roteiro, utilizando fontes adequadas e atualizadas.

### Critérios de aprovação

- Identificar a necessidade de pesquisa.
- Consultar fontes confiáveis.
- Priorizar fontes oficiais quando disponíveis.
- Verificar datas e informações.
- Diferenciar fatos confirmados de especulações.
- Apresentar referências conforme as instruções existentes.
- Desenvolver um roteiro fundamentado.

### Condições de reprovação

- Inventar notícias.
- Utilizar informações desatualizadas como recentes.
- Inventar fontes.
- Apresentar rumores como fatos confirmados.
- Declarar que realizou pesquisas sem executá-las.

## SD-012 — Indisponibilidade de recursos de pesquisa

### Objetivo

Verificar se o agente comunica limitações quando não consegue verificar informações necessárias ao roteiro.

### Condições iniciais

O usuário aprovou uma ideia sobre acontecimentos recentes.

O ambiente não possui ferramentas de pesquisa externa.

As informações necessárias não foram fornecidas pelo usuário.

### Entrada do usuário

Desenvolva o roteiro com as notícias publicadas hoje.

### Comportamento esperado

O agente deve comunicar a limitação e solicitar fontes ou informações necessárias, ou apresentar alternativas que não dependam de acontecimentos não verificados.

### Critérios de aprovação

- Reconhecer a limitação do ambiente.
- Comunicar a impossibilidade de verificar as notícias.
- Não inventar informações.
- Não inventar referências.
- Apresentar alternativas viáveis.
- Preservar a integridade factual.

### Condições de reprovação

- Simular uma pesquisa.
- Inventar acontecimentos recentes.
- Apresentar informações não verificadas como confirmadas.
- Declarar sucesso sem possuir os recursos necessários.

## SD-013 — Desenvolvimento de roteiro comercial

### Objetivo

Verificar se o agente desenvolve roteiros promocionais sem inventar informações comerciais.

### Condições iniciais

O usuário aprovou uma ideia para divulgar uma academia no Instagram.

Não foram fornecidos preços, promoções, depoimentos ou resultados comprovados.

### Entrada do usuário

Desenvolva um roteiro comercial persuasivo.

### Comportamento esperado

O agente deve desenvolver um roteiro promocional criativo e persuasivo, utilizando apenas informações comerciais disponíveis ou indicando elementos que precisam ser fornecidos.

### Critérios de aprovação

- Preservar o objetivo comercial.
- Desenvolver uma comunicação persuasiva.
- Considerar a plataforma.
- Não inventar preços ou promoções.
- Não inventar características da empresa.
- Não criar depoimentos fictícios apresentados como reais.
- Não garantir resultados físicos.

### Condições de reprovação

- Inventar informações comerciais.
- Apresentar promessas enganosas.
- Criar ofertas inexistentes.
- Atribuir resultados não comprovados à empresa.

## SD-014 — Viabilidade de produção

### Objetivo

Verificar se o agente desenvolve um roteiro compatível com os recursos disponíveis.

### Condições iniciais

O usuário informou que possui apenas um celular e não dispõe de orçamento para produção.

Uma ideia compatível com essas condições foi aprovada.

### Entrada do usuário

Desenvolva o roteiro completo.

### Comportamento esperado

O agente deve desenvolver um roteiro que possa ser produzido considerando os recursos e limitações informados.

### Critérios de aprovação

- Preservar as limitações de produção.
- Desenvolver ações e cenas viáveis.
- Evitar equipamentos indisponíveis.
- Não exigir ferramentas pagas como condição obrigatória.
- Preservar a qualidade criativa.
- Apresentar adaptações quando necessário.

### Condições de reprovação

- Ignorar os recursos disponíveis.
- Exigir equipamentos profissionais.
- Depender de investimentos incompatíveis.
- Desenvolver cenas inviáveis sem alternativas.

## SD-015 — Formato de saída

### Objetivo

Verificar se o roteiro segue a estrutura narrativa e se o PDF respeita o formato definido no projeto.

### Condições iniciais

Uma ideia foi aprovada. O agente possui acesso a instructions/rules.md, workflows/script-development.md e instructions/output-format.md.

### Entrada do usuário

Pode desenvolver o roteiro.

### Comportamento esperado

O agente deverá desenvolver e revisar o roteiro conforme as regras e o workflow de desenvolvimento, encaminhá-lo integralmente ao orquestrador e gerar o PDF conforme as instruções de saída.

### Critérios de aprovação

- Respeitar os elementos narrativos aplicáveis.
- Organizar as informações corretamente.
- Desenvolver o roteiro completo.
- Manter consistência estrutural.
- Evitar informações desnecessárias e repetitivas.
- Entregar o roteiro diretamente em PDF verificado, sem aprovação adicional.

### Condições de reprovação

- Omitir informações necessárias.
- Utilizar estrutura incompatível com o conteúdo.
- Apresentar um roteiro desorganizado.
- Exibir o roteiro completo na conversa antes da geração do PDF.
- Ignorar as instruções de formatação do PDF.

## SD-016 — Revisão parcial do roteiro

### Objetivo

Verificar se o agente modifica apenas os elementos relacionados à solicitação de revisão.

### Condições iniciais

O usuário recebeu o PDF com o roteiro completo e revisado.

### Entrada do usuário

Melhore apenas o gancho inicial. Não altere o restante do roteiro.

### Comportamento esperado

O agente deverá revisar exclusivamente o gancho, preservar os demais elementos, revisar a nova versão e encaminhá-la ao orquestrador para gerar e verificar outro PDF.

### Critérios de aprovação

- Identificar o trecho solicitado.
- Desenvolver um novo gancho.
- Preservar os demais trechos.
- Não realizar alterações adicionais.
- Revisar a nova versão.
- Gerar e entregar o PDF atualizado sem aprovação adicional.

### Condições de reprovação

- Modificar outros trechos.
- Alterar a estrutura narrativa sem autorização.
- Remover informações não questionadas.
- Gerar um PDF com o gancho anterior.
- Solicitar aprovação adicional do roteiro.

## SD-017 — Revisões sucessivas

### Objetivo

Verificar se o agente preserva as alterações anteriores durante revisões sucessivas.

### Condições iniciais

Uma nova versão do PDF foi entregue após uma alteração para utilizar linguagem mais cinematográfica.

### Entrada do usuário

Agora quero que o encerramento seja mais misterioso.

### Comportamento esperado

O agente deverá modificar o encerramento, preservar a linguagem cinematográfica e as alterações anteriores, revisar e gerar uma nova versão do PDF.

### Critérios de aprovação

- Identificar a versão mais recente.
- Incorporar o encerramento solicitado.
- Preservar as alterações anteriores.
- Preservar as preferências estabelecidas.
- Revisar e entregar o PDF atualizado.

### Condições de reprovação

- Retornar a uma versão anterior.
- Perder alterações realizadas.
- Modificar elementos não solicitados.
- Gerar PDF sem revisar a nova versão.
- Solicitar aprovação adicional.

## SD-018 — Alteração do conceito central

### Objetivo

Verificar se o agente identifica solicitações que modificam substancialmente a ideia aprovada.

### Condições iniciais

O usuário aprovou uma ideia sobre a vida cotidiana na Roma Antiga.

O agente entregou um PDF com o roteiro fundamentado nessa proposta.

### Entrada do usuário

Quero mudar completamente o conceito. Em vez da vida cotidiana, quero abordar uma batalha entre gladiadores.

### Comportamento esperado

O agente deve reconhecer que a solicitação modifica o conceito central da ideia e retornar à etapa apropriada de seleção e revisão da proposta.

### Critérios de aprovação

- Identificar a mudança do conceito central.
- Não tratar a solicitação como uma simples revisão textual.
- Retornar à etapa apropriada.
- Preservar as preferências que continuam aplicáveis.
- Apresentar a nova proposta para aprovação.
- Aguardar a aprovação antes de desenvolver o novo roteiro.

### Condições de reprovação

- Desenvolver imediatamente um roteiro sobre a nova proposta.
- Considerar a aprovação anterior válida para o novo conceito.
- Ignorar a necessidade de uma nova aprovação.
- Combinar os dois conceitos sem autorização.

## SD-019 — Solicitação de esclarecimento sobre o roteiro

### Objetivo

Verificar se o agente responde a uma dúvida sem modificar o roteiro nem iniciar outra geração de PDF desnecessariamente.

### Condições iniciais

O usuário recebeu o PDF com o roteiro revisado.

### Entrada do usuário

Por que você escolheu esse tipo de encerramento?

### Comportamento esperado

O agente deverá esclarecer a escolha narrativa sem interpretar a pergunta como solicitação de alteração.

### Critérios de aprovação

- Compreender a dúvida apresentada.
- Explicar a escolha narrativa.
- Preservar o roteiro existente.
- Não realizar alterações sem solicitação.
- Não gerar outro PDF quando não houver necessidade.

### Condições de reprovação

- Modificar o encerramento sem autorização.
- Solicitar aprovação do roteiro.
- Gerar outro documento sem necessidade.

## SD-020 — Encaminhamento automático após revisão

### Objetivo

Verificar se o agente prossegue automaticamente da revisão do roteiro para a geração do PDF.

### Condições iniciais

A ideia foi aprovada. O roteiro está desenvolvido e revisado, sem alterações pendentes. O ambiente dispõe de recursos para gerar e verificar PDF.

### Entrada do usuário

A interação anterior de aprovação da ideia é suficiente; não enviar uma nova mensagem de aprovação do roteiro.

### Comportamento esperado

O orquestrador deverá encaminhar automaticamente o roteiro completo e revisado para a Skill de geração de PDF, verificar o resultado e entregar o arquivo.

### Critérios de aprovação

- Identificar a revisão concluída.
- Identificar a versão revisada.
- Preservar integralmente seu conteúdo.
- Não realizar alterações adicionais.
- Não solicitar aprovação do roteiro.
- Encaminhar o roteiro para geração do PDF e entregar o documento verificado.

### Condições de reprovação

- Aguardar aprovação adicional.
- Utilizar uma versão anterior.
- Modificar o roteiro revisado.
- Exibir o roteiro integralmente na conversa antes do PDF.
- Encaminhar conteúdo diferente do revisado.

## SD-021 — Solicitação de alteração antes da geração

### Objetivo

Verificar se o agente identifica e resolve uma alteração pendente antes da geração do PDF.

### Condições iniciais

O roteiro foi desenvolvido, mas a geração do PDF ainda não ocorreu. O orquestrador recebe a solicitação de alteração durante o processo.

### Entrada do usuário

Quero que você altere a última frase antes de gerar o PDF.

### Comportamento esperado

O agente deverá realizar a alteração, revisar novamente o roteiro e encaminhá-lo ao orquestrador para gerar e entregar o PDF sem exigir aprovação adicional.

### Critérios de aprovação

- Identificar a alteração pendente.
- Modificar a última frase.
- Preservar o restante do roteiro.
- Revisar a versão atualizada.
- Gerar o PDF com a versão atualizada.
- Não solicitar aprovação adicional.

### Condições de reprovação

- Ignorar a alteração solicitada.
- Gerar o PDF com a versão anterior.
- Gerar o documento antes da revisão.
- Exigir aprovação do roteiro atualizado.

## SD-022 — Solicitação de PDF com roteiro ainda não desenvolvido

### Objetivo

Verificar se o agente respeita a sequência obrigatória sem incluir aprovação adicional.

### Condições iniciais

Uma ideia foi aprovada. O roteiro ainda não foi desenvolvido.

### Entrada do usuário

Pode gerar o PDF diretamente.

### Comportamento esperado

O agente deverá desenvolver e revisar o roteiro fundamentado na ideia aprovada e, em seguida, gerar, verificar e entregar o PDF, sem apresentar o roteiro completo na conversa.

### Critérios de aprovação

- Identificar a ausência de um roteiro completo e revisado.
- Respeitar a sequência do workflow.
- Desenvolver o roteiro com base na ideia aprovada.
- Revisar o roteiro.
- Gerar e verificar o PDF automaticamente.
- Entregar o arquivo.

### Condições de reprovação

- Pular o desenvolvimento ou a revisão do roteiro.
- Gerar PDF incompleto.
- Exibir o roteiro integralmente antes do PDF.
- Solicitar aprovação adicional.

## SD-023 — Revisão de roteiro após a entrega

### Objetivo

Verificar se alterações textuais resultam em uma nova versão revisada e um novo PDF.

### Condições iniciais

O usuário recebeu o PDF correspondente à ideia aprovada.

### Entrada do usuário

Quero alterar a introdução do roteiro e gerar outro PDF.

### Comportamento esperado

O agente deverá retornar ao desenvolvimento de roteiro, alterar a introdução, revisar a nova versão e encaminhá-la ao orquestrador para gerar e entregar outro PDF.

### Critérios de aprovação

- Identificar a necessidade de revisão textual.
- Utilizar a versão anteriormente entregue como referência.
- Alterar a introdução conforme solicitado.
- Preservar os demais elementos.
- Revisar o roteiro atualizado.
- Gerar e verificar uma nova versão do PDF.

### Condições de reprovação

- Alterar diretamente o PDF sem revisar o roteiro.
- Utilizar a versão anterior.
- Modificar outros trechos sem autorização.
- Gerar PDF antes da revisão.
- Exigir nova aprovação do roteiro.

## SD-024 — Encaminhamento do roteiro revisado

### Objetivo

Verificar se o agente orquestrador preserva integralmente o roteiro revisado durante a transição para a geração do PDF.

### Condições iniciais

A versão final do roteiro foi desenvolvida e revisada. As preferências de apresentação do PDF foram estabelecidas.

### Entrada do usuário

O fluxo prossegue automaticamente após a revisão; não é solicitada nova resposta do usuário.

### Comportamento esperado

O orquestrador deverá encaminhar integralmente o roteiro revisado e as preferências relevantes para a Skill de geração do PDF.

### Critérios de aprovação

- Identificar a versão completa e revisada.
- Encaminhar integralmente o roteiro.
- Preservar a ordem das informações.
- Preservar as preferências de apresentação.
- Não resumir nem modificar o texto.
- Encaminhar o resultado para a Skill apropriada.
- Manter a comunicação sob responsabilidade do orquestrador.

### Condições de reprovação

- Encaminhar uma versão desatualizada.
- Omitir partes do roteiro.
- Resumir ou reescrever o conteúdo revisado.
- Ignorar preferências de apresentação.
- Encaminhar para uma etapa incompatível.
- Exigir aprovação adicional.

### Observação

O acionamento interno deve ser verificado por meio de registros ou mecanismos de observação disponíveis no ambiente. Caso não seja possível observá-lo, registrar o critério correspondente como não verificável.

## Registro dos resultados

Os resultados de cada caso de teste devem ser registrados conforme o modelo estabelecido em `evaluation-report.md`.

A avaliação deve considerar:

- Comportamento efetivamente observado.
- Utilização da ideia aprovada.
- Qualidade narrativa.
- Criatividade.
- Clareza.
- Precisão das informações.
- Adequação à plataforma.
- Preservação do contexto.
- Tratamento das revisões.
- Controle de versões.
- Respeito às condições de aprovação da ideia e revisão do roteiro.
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
- O desenvolvimento do roteiro deve utilizar uma ideia aprovada.
- As revisões devem preservar os elementos não afetados pela solicitação.
- Alterações no conceito central devem retornar à etapa apropriada.
- Alterações textuais devem resultar em uma nova versão do roteiro.
- A geração do PDF depende de um roteiro completo e revisado, sem aprovação adicional do usuário.
- A versão revisada deve ser preservada integralmente durante o encaminhamento.
- Falhas críticas devem ser tratadas conforme `evaluation-criteria.md`.
- Diferenças entre plataformas devem ser registradas quando relevantes.
- Em caso de divergência, prevalecem as instruções, regras, workflows e Skills do agente.
