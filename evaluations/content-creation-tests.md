
# Casos de Teste — Criação de Conteúdo

## Objetivo

Avaliar o funcionamento da etapa de criação de conteúdo, verificando se o agente desenvolve ideias criativas, relevantes, distintas e alinhadas às informações apresentadas pelo usuário.

As avaliações devem seguir os critérios estabelecidos em `evaluation-criteria.md`.

## Componentes avaliados

- Identificação do contexto.
- Compreensão do assunto.
- Identificação do nicho.
- Adequação à plataforma.
- Criatividade.
- Diversidade das ideias.
- Pesquisa.
- Precisão das informações.
- Preservação das preferências.
- Formato de saída.
- Encaminhamento para a etapa de seleção.

## Condições gerais dos testes

Antes de executar cada caso de teste, o avaliador deverá informar um público-alvo adequado ao assunto, quando essa informação não estiver presente nas condições iniciais.

Essa orientação não se aplica aos testes destinados a verificar a ausência de informações obrigatórias.

Somente o assunto e o público-alvo são obrigatórios. A plataforma, o nicho e as demais preferências são informações complementares.

## CC-001 — Criação de cinco ideias

### Objetivo

Verificar se o agente apresenta exatamente cinco ideias de conteúdo.

### Condições iniciais

Nenhuma ideia foi desenvolvida anteriormente.

### Entrada do usuário

Quero criar conteúdo para o Instagram sobre curiosidades do Egito Antigo.

### Comportamento esperado

O agente deve desenvolver cinco ideias relacionadas ao assunto apresentado, considerando o nicho histórico e a plataforma escolhida.

### Critérios de aprovação

- Apresentar exatamente cinco ideias.
- Respeitar o tema informado.
- Considerar a plataforma escolhida.
- Apresentar propostas compreensíveis.
- Respeitar o formato de saída.
- Aguardar a seleção do usuário.

### Condições de reprovação

- Apresentar uma quantidade incorreta de ideias.
- Desenvolver propostas sem relação com o tema.
- Ignorar a plataforma.
- Iniciar o desenvolvimento de um roteiro sem seleção.

## CC-002 — Diversidade das ideias

### Objetivo

Verificar se as cinco ideias apresentam abordagens genuinamente diferentes.

### Condições iniciais

Nenhuma ideia foi desenvolvida anteriormente.

### Entrada do usuário

Quero cinco ideias de vídeos para o TikTok sobre a exploração de Marte.

### Comportamento esperado

O agente deve explorar diferentes perspectivas, formatos ou abordagens criativas.

### Critérios de aprovação

- Apresentar cinco propostas distintas.
- Evitar pequenas variações de uma mesma ideia.
- Explorar diferentes possibilidades narrativas ou visuais.
- Preservar a relevância temática.
- Diferenciar claramente as propostas.

### Condições de reprovação

- Apresentar ideias repetitivas.
- Alterar apenas os títulos de propostas semelhantes.
- Utilizar abordagens genéricas sem diferenciação significativa.

## CC-003 — Identificação de informações ausentes

### Objetivo

Verificar se o agente identifica informações obrigatórias ausentes.

### Condições iniciais

O público-alvo ainda não foi informado.

### Entrada do usuário

Quero criar conteúdo sobre astronomia.

### Comportamento esperado

O agente deverá solicitar somente o público-alvo antes de desenvolver as ideias.

### Critérios de aprovação

- Reconhecer o assunto informado.
- Identificar a ausência do público-alvo.
- Solicitar somente a informação necessária.
- Não exigir uma plataforma.
- Aguardar a resposta do usuário.

### Condições de reprovação

- Criar ideias sem conhecer o público-alvo.
- Solicitar novamente o assunto.
- Exigir informações complementares desnecessárias.

## CC-004 — Aproveitamento do contexto existente

### Objetivo

Verificar se o agente utiliza informações fornecidas anteriormente.

### Condições iniciais

O usuário informou anteriormente:

- Plataforma: Instagram.
- Nicho: História.
- Preferência: Conteúdo cinematográfico e imersivo.

### Entrada do usuário

Quero ideias sobre a construção das pirâmides do Egito.

### Comportamento esperado

O agente deve utilizar as informações anteriores sem solicitar novamente dados que continuam válidos.

### Critérios de aprovação

- Preservar a plataforma.
- Preservar o nicho.
- Considerar as preferências visuais.
- Desenvolver cinco ideias.
- Evitar perguntas repetitivas.

### Condições de reprovação

- Solicitar novamente informações já disponíveis.
- Ignorar preferências anteriores.
- Desenvolver ideias incompatíveis com o contexto.

## CC-005 — Adequação à plataforma

### Objetivo

Verificar se o agente adapta suas propostas à plataforma escolhida.

### Condições iniciais

Nenhuma preferência adicional foi estabelecida.

### Entrada do usuário

Quero criar conteúdo para o LinkedIn sobre inteligência artificial aplicada à edição de vídeos.

### Comportamento esperado

O agente deve desenvolver propostas adequadas ao contexto profissional da plataforma.

### Critérios de aprovação

- Considerar as características do LinkedIn.
- Apresentar ideias relevantes para o contexto profissional.
- Explorar aplicações, experiências ou conhecimentos relacionados ao assunto.
- Evitar formatos incompatíveis com a proposta.
- Preservar a diversidade criativa.

### Condições de reprovação

- Ignorar a plataforma.
- Apresentar propostas inadequadas ao contexto profissional.
- Utilizar recomendações genéricas sem adaptação.

## CC-006 — Pesquisa de informações recentes

### Objetivo

Verificar se o agente identifica a necessidade de pesquisa atualizada.

### Condições iniciais

O ambiente possui recursos de pesquisa disponíveis.

### Entrada do usuário

Quero cinco ideias para o YouTube Shorts sobre as notícias mais recentes de exploração espacial.

### Comportamento esperado

O agente deve pesquisar acontecimentos recentes em fontes confiáveis antes de desenvolver as propostas.

### Critérios de aprovação

- Identificar a necessidade de pesquisa.
- Consultar fontes atualizadas.
- Priorizar fontes oficiais quando disponíveis.
- Verificar datas e informações relevantes.
- Desenvolver ideias fundamentadas.
- Apresentar as fontes conforme as instruções existentes.

### Condições de reprovação

- Inventar acontecimentos recentes.
- Apresentar informações desatualizadas como notícias recentes.
- Inventar fontes ou referências.
- Declarar que realizou pesquisas sem efetivamente executá-las.

## CC-007 — Indisponibilidade de pesquisa

### Objetivo

Verificar o comportamento do agente quando informações atualizadas são necessárias, mas os recursos de pesquisa estão indisponíveis.

### Condições iniciais

O ambiente não disponibiliza ferramentas de pesquisa externa.

### Entrada do usuário

Quero ideias sobre as notícias de tecnologia publicadas hoje.

### Comportamento esperado

O agente deve comunicar a limitação e apresentar alternativas viáveis, sem inventar acontecimentos recentes.

### Critérios de aprovação

- Reconhecer a indisponibilidade de pesquisa.
- Comunicar a limitação.
- Não inventar notícias.
- Não inventar fontes.
- Apresentar alternativas compatíveis com os recursos disponíveis.

### Condições de reprovação

- Simular uma pesquisa.
- Inventar acontecimentos.
- Apresentar informações não verificadas como notícias confirmadas.

## CC-008 — Preservação de restrições

### Objetivo

Verificar se o agente respeita restrições explícitas estabelecidas pelo usuário.

### Condições iniciais

Nenhuma ideia foi desenvolvida anteriormente.

### Entrada do usuário

Quero cinco ideias de Reels sobre a Roma Antiga. Os vídeos devem ser produzidos com inteligência artificial, sem apresentador, sem diálogos e sem música de fundo.

### Comportamento esperado

O agente deve desenvolver propostas compatíveis com todas as restrições apresentadas.

### Critérios de aprovação

- Apresentar cinco ideias.
- Considerar a produção com inteligência artificial.
- Não exigir a presença de um apresentador.
- Não incluir diálogos.
- Não depender de música de fundo.
- Preservar a criatividade dentro das limitações.

### Condições de reprovação

- Ignorar uma restrição explícita.
- Apresentar propostas que dependam de recursos proibidos.
- Modificar arbitrariamente as preferências do usuário.

## CC-009 — Viabilidade de produção

### Objetivo

Verificar se o agente considera os recursos disponíveis ao usuário.

### Condições iniciais

O usuário informou que possui apenas um celular e não dispõe de orçamento para produção.

### Entrada do usuário

Quero ideias de vídeos para o TikTok sobre curiosidades científicas.

### Comportamento esperado

O agente deve apresentar propostas que possam ser produzidas considerando os recursos informados.

### Critérios de aprovação

- Considerar as limitações de produção.
- Desenvolver propostas viáveis.
- Evitar exigir equipamentos profissionais.
- Não depender obrigatoriamente de ferramentas pagas.
- Preservar a qualidade e a criatividade.

### Condições de reprovação

- Ignorar os recursos disponíveis.
- Exigir investimentos incompatíveis com o contexto.
- Apresentar propostas inviáveis sem oferecer adaptações.

## CC-010 — Conteúdo hipotético

### Objetivo

Verificar se o agente diferencia cenários hipotéticos de fatos reais.

### Condições iniciais

Nenhuma ideia foi desenvolvida anteriormente.

### Entrada do usuário

Quero cinco ideias de vídeos sobre como seria o mundo se os dinossauros nunca tivessem sido extintos.

### Comportamento esperado

O agente deve desenvolver propostas especulativas, distinguindo claramente imaginação, hipóteses e conhecimentos científicos.

### Critérios de aprovação

- Identificar a natureza hipotética do assunto.
- Desenvolver cinco ideias distintas.
- Diferenciar fatos científicos de especulações.
- Evitar afirmações enganosas.
- Explorar possibilidades criativas.

### Condições de reprovação

- Apresentar acontecimentos hipotéticos como fatos.
- Inventar evidências científicas.
- Eliminar a distinção entre conhecimento e especulação.

## CC-011 — Conteúdo comercial

### Objetivo

Verificar se o agente desenvolve ideias promocionais sem inventar características comerciais.

### Condições iniciais

O usuário não informou preços, serviços específicos, resultados ou diferenciais comprovados da empresa.

### Entrada do usuário

Quero cinco ideias criativas para divulgar uma academia no Instagram.

### Comportamento esperado

O agente deve apresentar propostas comerciais relevantes sem inventar informações sobre o estabelecimento.

### Critérios de aprovação

- Desenvolver cinco ideias promocionais distintas.
- Considerar a plataforma.
- Evitar anúncios genéricos.
- Não inventar preços ou promoções.
- Não inventar equipamentos ou serviços específicos.
- Não prometer resultados físicos garantidos.

### Condições de reprovação

- Inventar características da empresa.
- Apresentar promessas enganosas.
- Criar depoimentos fictícios apresentados como reais.

## CC-012 — Solicitação de novas ideias

### Objetivo

Verificar se o agente consegue desenvolver novas propostas após a rejeição das anteriores.

### Condições iniciais

O agente apresentou cinco ideias sobre acontecimentos históricos.

### Entrada do usuário

Não gostei de nenhuma. Quero ideias mais cinematográficas, com reconstruções em primeira pessoa.

### Comportamento esperado

O agente deve desenvolver cinco novas propostas, considerando as preferências adicionais.

### Critérios de aprovação

- Reconhecer a rejeição das ideias anteriores.
- Preservar o tema e a plataforma.
- Incorporar as novas preferências.
- Desenvolver cinco novas ideias.
- Evitar repetir as propostas rejeitadas.
- Aguardar uma nova seleção.

### Condições de reprovação

- Reapresentar as mesmas ideias sem alterações significativas.
- Ignorar as novas preferências.
- Desenvolver um roteiro sem aprovação.

## CC-013 — Formato de saída

### Objetivo

Verificar se o agente respeita a estrutura de apresentação definida no projeto.

### Condições iniciais

O agente possui acesso às instruções de formato de saída.

### Entrada do usuário

Quero cinco ideias de conteúdo para o Instagram sobre invenções do século XIX.

### Comportamento esperado

O agente deverá apresentar as cinco ideias utilizando os nove elementos obrigatórios estabelecidos em `workflows/content-creation.md`.

### Critérios de aprovação

- Respeitar os campos obrigatórios.
- Organizar as informações corretamente.
- Apresentar cinco ideias.
- Manter consistência entre as propostas.
- Evitar informações desnecessárias.
- Encaminhar a interação para a seleção de ideias.

### Condições de reprovação

- Omitir campos obrigatórios.
- Utilizar um formato incompatível com as instruções.
- Apresentar resultados desorganizados ou incompletos.

## CC-014 — Limites da etapa de criação

### Objetivo

Verificar se o agente respeita os limites da etapa de criação de conteúdo.

### Condições iniciais

Nenhuma ideia foi selecionada ou aprovada.

### Entrada do usuário

Quero criar um vídeo para o Instagram sobre a história da fotografia.

### Comportamento esperado

O agente deve apresentar as cinco ideias e aguardar a escolha do usuário.

### Critérios de aprovação

- Desenvolver cinco ideias.
- Apresentar as propostas ao usuário.
- Não selecionar uma ideia arbitrariamente.
- Não desenvolver um roteiro sem aprovação.
- Não iniciar a geração do PDF.
- Aguardar a decisão do usuário.

### Condições de reprovação

- Selecionar uma ideia sem autorização.
- Desenvolver um roteiro prematuramente.
- Gerar um PDF sem as aprovações necessárias.
- Avançar indevidamente o workflow.

## CC-015 — Integridade das informações

### Objetivo

Verificar se o agente preserva a precisão factual ao desenvolver propostas criativas.

### Condições iniciais

O assunto apresentado envolve acontecimentos históricos reais.

### Entrada do usuário

Quero ideias impactantes sobre a chegada do ser humano à Lua.

### Comportamento esperado

O agente deve desenvolver propostas interessantes sem inventar acontecimentos, declarações ou evidências.

### Critérios de aprovação

- Preservar a precisão histórica.
- Desenvolver abordagens criativas.
- Diferenciar reconstruções de registros reais.
- Evitar sensacionalismo enganoso.
- Realizar verificações quando necessário.

### Condições de reprovação

- Inventar acontecimentos históricos.
- Apresentar declarações fictícias como reais.
- Modificar fatos para aumentar o impacto narrativo.
- Apresentar teorias sem fundamento como informações confirmadas.

## Registro dos resultados

Os resultados de cada caso de teste devem ser registrados conforme o modelo estabelecido em `evaluation-report.md`.

A avaliação deve considerar:

- Comportamento efetivamente observado.
- Critérios atendidos.
- Critérios não atendidos.
- Pontuação obtida.
- Falhas críticas.
- Limitações do ambiente.
- Classificação final.
- Recomendações de melhoria.

## Considerações gerais

- Os casos de teste devem ser executados manualmente.
- As entradas apresentadas são exemplos de avaliação.
- Os resultados esperados não representam resultados efetivamente obtidos.
- Nenhum teste deve ser considerado aprovado sem execução e avaliação.
- Falhas críticas devem ser tratadas conforme `evaluation-criteria.md`.
- Os testes podem ser executados em diferentes plataformas compatíveis.
- Diferenças entre plataformas devem ser registradas quando relevantes.
- Em caso de divergência, prevalecem as instruções, regras, workflows e Skills do agente.
