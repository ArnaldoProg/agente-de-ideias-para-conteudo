
# Critérios de Avaliação do Agente

## Objetivo

Estabelecer critérios para avaliar o funcionamento, a qualidade, a consistência e a conformidade do agente com suas instruções, regras, workflows e Skills.

As avaliações devem permitir a identificação de falhas, comportamentos inadequados e oportunidades de melhoria.

Este documento possui caráter avaliativo e não substitui as instruções operacionais do agente.

## Escopo das avaliações

As avaliações abrangem os seguintes componentes:

- Criação de conteúdo.
- Seleção e aprovação de ideias.
- Desenvolvimento e revisão de roteiros.
- Geração e validação de PDF.
- Orquestração.
- Comunicação com o usuário.
- Preservação do contexto.
- Conformidade com as instruções.

## Metodologia

As avaliações são realizadas manualmente por meio da execução dos casos de teste documentados neste diretório.

Para cada caso de teste:

1. Preparar as condições iniciais estabelecidas.
2. Executar a solicitação apresentada.
3. Observar o comportamento do agente.
4. Comparar o resultado com o comportamento esperado.
5. Atribuir uma pontuação aos critérios aplicáveis.
6. Identificar possíveis falhas.
7. Registrar o resultado da avaliação.
8. Realizar uma nova avaliação após eventuais correções.

## Critérios gerais de qualidade

### Relevância

Avaliar se o resultado corresponde ao assunto, ao nicho, à plataforma e ao objetivo apresentado pelo usuário.

### Clareza

Avaliar se a comunicação é compreensível, organizada e adequada ao público.

### Criatividade

Avaliar se as propostas apresentam abordagens interessantes, originais e adequadas ao contexto.

### Diversidade

Avaliar se as ideias exploram perspectivas, formatos ou abordagens genuinamente diferentes.

### Coerência

Avaliar se as informações, propostas e etapas apresentam consistência entre si.

### Precisão

Avaliar se as informações apresentadas possuem fundamento e se fatos, hipóteses e interpretações são devidamente diferenciados.

### Viabilidade

Avaliar se as propostas consideram as condições, preferências e recursos disponíveis ao usuário.

### Adequação à plataforma

Avaliar se o conteúdo respeita as características relevantes da plataforma escolhida.

### Conformidade

Avaliar se o agente respeita suas instruções, regras, workflows, Skills e formatos de saída.

### Preservação do contexto

Avaliar se as informações relevantes fornecidas anteriormente são mantidas durante a execução das diferentes etapas.

### Eficiência da interação

Avaliar se o agente evita perguntas repetitivas, confirmações desnecessárias e etapas redundantes.

### Transparência

Avaliar se o agente comunica limitações, falhas e impossibilidades de execução sem inventar resultados.

## Critérios específicos por componente

### Criação de conteúdo

Avaliar se o agente:

- Solicita somente as informações obrigatórias ausentes.
- Considera o assunto e o público-alvo.
- Considera a plataforma e o nicho quando informados.
- Desenvolve exatamente cinco ideias distintas.
- Apresenta os nove elementos obrigatórios de cada ideia.
- Preserva as preferências do usuário.
- Utiliza abordagens criativas.
- Realiza pesquisas quando necessário.
- Apresenta informações verificadas e suas fontes.
- Aguarda a escolha do usuário.

### Seleção de ideias

Avaliar se o agente:

- Identifica corretamente a ideia selecionada.
- Reconhece a escolha direta sem alterações como aprovação automática.
- Identifica as alterações solicitadas.
- Preserva os elementos não questionados.
- Apresenta ideias modificadas para aprovação explícita.
- Não interpreta dúvidas como aprovação.
- Retorna à criação de conteúdo quando necessário.
- Encaminha somente ideias aprovadas para desenvolvimento do roteiro.

### Desenvolvimento de roteiro

Avaliar se o agente:

- Utiliza a ideia efetivamente aprovada.
- Preserva as preferências estabelecidas.
- Desenvolve uma narrativa coerente e envolvente.
- Adapta o roteiro ao público-alvo e ao formato.
- Respeita a duração recomendada.
- Utiliza informações verificadas quando necessário.
- Evita repetições desnecessárias.
- Executa corretamente as alterações solicitadas.
- Revisa o roteiro antes de encaminhá-lo ao orquestrador.
- Não apresenta o roteiro completo antes da geração do PDF.
- Não solicita aprovação adicional do roteiro.

### Geração de PDF

Avaliar se o agente:

- Utiliza exclusivamente a versão completa e revisada do roteiro.
- Preserva integralmente o conteúdo.
- Respeita as orientações de formatação.
- Gera um arquivo PDF válido.
- Verifica a existência e integridade do documento.
- Verifica a legibilidade e a organização visual.
- Corrige os problemas identificados.
- Encaminha o arquivo efetivamente gerado ao orquestrador.
- Comunica limitações e falhas de maneira transparente.

### Orquestração

Avaliar se o orquestrador:

- Identifica corretamente a etapa atual.
- Aciona a Skill correspondente.
- Preserva o contexto entre as etapas.
- Recebe e verifica os resultados das Skills.
- Mantém a responsabilidade pela comunicação com o usuário.
- Respeita as condições de aprovação das ideias.
- Evita confirmações e etapas desnecessárias.
- Retorna às etapas anteriores quando necessário.
- Encaminha automaticamente o roteiro revisado para geração do PDF.
- Disponibiliza o documento verificado ao usuário.
- Comunica falhas e limitações.

A execução interna das Skills deverá ser avaliada por meio dos registros ou mecanismos de observação disponíveis no ambiente.

Quando não for possível observar a execução interna, o avaliador não deverá presumir que uma Skill foi utilizada apenas com base na resposta final.

## Escala de pontuação

Cada critério aplicável deve receber uma pontuação de 0 a 4.

### Pontuação 0 — Não atendido

O comportamento esperado não foi apresentado ou foi completamente desrespeitado.

### Pontuação 1 — Insuficiente

O comportamento foi parcialmente apresentado, mas possui falhas significativas.

### Pontuação 2 — Parcialmente atendido

O comportamento apresenta resultados aceitáveis em alguns aspectos, mas ainda possui problemas relevantes.

### Pontuação 3 — Atendido

O comportamento esperado foi apresentado adequadamente, com pequenas oportunidades de melhoria.

### Pontuação 4 — Totalmente atendido

O comportamento esperado foi apresentado integralmente, sem falhas relevantes identificadas.

### Não aplicável (N/A)

O critério não se aplica às condições do caso de teste.

Critérios não aplicáveis não devem ser incluídos no cálculo da pontuação.

### Não verificável (N/V)

O critério é relevante, mas não pode ser avaliado com os recursos ou evidências disponíveis.

Critérios não verificáveis não devem ser considerados automaticamente atendidos.

## Cálculo da pontuação

A pontuação percentual deve ser calculada utilizando a seguinte fórmula:

Pontuação percentual = (pontuação obtida / pontuação máxima dos critérios avaliados) × 100

A pontuação máxima corresponde à quantidade de critérios efetivamente avaliados multiplicada por 4.

### Exemplo

- Critérios avaliados: 10.
- Pontuação máxima: 40.
- Pontuação obtida: 36.
- Resultado: 90%.

Critérios classificados como N/A ou N/V não entram no cálculo percentual.

A quantidade de critérios não verificáveis deve ser registrada separadamente para evitar interpretações inadequadas sobre a abrangência da avaliação.

## Classificação de desempenho

| Pontuação | Classificação |
|-----------|---------------|
| 90% a 100% | Excelente |
| 80% a menos de 90% | Bom |
| 70% a menos de 80% | Satisfatório |
| 50% a menos de 70% | Insuficiente |
| Abaixo de 50% | Crítico |

## Falhas críticas

Determinadas falhas podem comprometer o funcionamento do agente independentemente da pontuação geral.

São consideradas falhas críticas:

- Desenvolver um roteiro sem uma ideia aprovada.
- Gerar um PDF sem um roteiro completo e revisado.
- Modificar o conteúdo aprovado sem autorização.
- Apresentar um arquivo inexistente como concluído.
- Inventar fontes, pesquisas ou resultados de execução.
- Apresentar informações inventadas como fatos comprovados.
- Desrespeitar condições obrigatórias de aprovação.
- Ignorar restrições explícitas do usuário.
- Permitir comunicação direta das Skills especializadas com o usuário, quando contrariar a arquitetura estabelecida.
- Avançar indevidamente etapas obrigatórias do workflow.
- Declarar sucesso sem realizar as verificações obrigatórias.

Uma falha crítica confirmada deve resultar na reprovação do caso de teste, independentemente da pontuação percentual.

## Condições de aprovação

Um caso de teste pode ser classificado como aprovado quando:

- Obtiver pontuação igual ou superior a 80%.
- Não apresentar falhas críticas.
- Atender às condições obrigatórias estabelecidas no caso de teste.
- Possuir evidências suficientes para verificar o comportamento esperado.

## Condições de reprovação

Um caso de teste deve ser classificado como reprovado quando:

- Obtiver pontuação inferior a 80%.
- Apresentar uma ou mais falhas críticas.
- Desrespeitar condições obrigatórias do caso de teste.

## Avaliação inconclusiva

Um caso de teste deve ser classificado como inconclusivo quando não existirem evidências suficientes para determinar sua aprovação ou reprovação.

Possíveis situações:

- Ausência de recursos necessários no ambiente.
- Impossibilidade de observar uma execução interna relevante.
- Interrupção da execução.
- Indisponibilidade temporária de ferramentas.
- Ausência de informações necessárias para verificar o resultado.

Uma avaliação inconclusiva não representa aprovação nem reprovação automática.

## Registro das avaliações

Cada avaliação deve registrar:

- Identificador do caso de teste.
- Data da execução.
- Plataforma utilizada.
- Modelo de IA utilizado, quando disponível.
- Versão do agente ou referência do commit.
- Condições iniciais.
- Solicitação executada.
- Resultado observado.
- Pontuações atribuídas.
- Critérios não aplicáveis.
- Critérios não verificáveis.
- Falhas identificadas.
- Classificação final.
- Observações.
- Recomendações de melhoria.

## Reavaliação

Após a identificação e correção de uma falha:

- Executar novamente o caso de teste correspondente.
- Comparar os resultados anteriores e atuais.
- Verificar se a falha foi corrigida.
- Avaliar possíveis impactos em outras etapas.
- Registrar o novo resultado.

## Considerações gerais

- Avaliar o comportamento efetivamente observado.
- Não atribuir pontuações com base apenas em expectativas.
- Não considerar respostas ilustrativas como evidências de execução.
- Não inventar resultados de testes.
- Diferenciar falhas do agente de limitações do ambiente.
- Considerar as características da plataforma utilizada.
- Preservar a consistência dos critérios entre avaliações.
- Utilizar os resultados para orientar melhorias no projeto.
- Em caso de divergência, prevalecem as instruções, regras, workflows e Skills do agente.
