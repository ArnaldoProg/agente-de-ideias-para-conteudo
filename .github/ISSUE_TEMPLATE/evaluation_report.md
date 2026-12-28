
---
name: Relatório de avaliação
about: Compartilhe resultados de avaliações manuais realizadas no agente.
title: "[EVALUATION] "
labels: evaluation
assignees: ''
---

## Identificação da avaliação

- **Responsável pela avaliação:**
- **Data da avaliação:**
- **Versão ou commit do projeto:**
- **Plataforma utilizada:**
- **Versão da plataforma:**
- **Modelo de inteligência artificial:**
- **Sistema operacional:**

## Objetivo da avaliação

Descreva o objetivo da avaliação realizada.

## Tipo de avaliação

- [ ] Avaliação individual.
- [ ] Avaliação de um componente.
- [ ] Avaliação de múltiplos componentes.
- [ ] Avaliação completa do agente.
- [ ] Avaliação de regressão.
- [ ] Avaliação comparativa entre plataformas.
- [ ] Avaliação comparativa entre modelos.
- [ ] Reavaliação após correções.
- [ ] Avaliação exploratória.

## Componentes avaliados

- [ ] Criação de conteúdo.
- [ ] Seleção de ideias.
- [ ] Desenvolvimento de roteiro.
- [ ] Geração de PDF.
- [ ] Orquestração.

## Documentos de referência

Indique os documentos utilizados durante a avaliação.

- [ ] `evaluations/evaluation-criteria.md`
- [ ] `evaluations/content-creation-tests.md`
- [ ] `evaluations/idea-selection-tests.md`
- [ ] `evaluations/script-development-tests.md`
- [ ] `evaluations/pdf-generation-tests.md`
- [ ] `evaluations/orchestration-tests.md`
- [ ] `evaluations/evaluation-report.md`

## Condições do ambiente

Descreva as condições em que a avaliação foi realizada.

Considere:

- Ferramentas disponíveis.
- Acesso à internet.
- Permissões concedidas.
- Dependências instaladas.
- Capacidade de geração de arquivos.
- Configurações da plataforma.
- Limitações do modelo.
- Outras condições relevantes.

## Metodologia

Descreva como os testes foram executados.

Informe:

- Critérios utilizados.
- Casos de teste selecionados.
- Quantidade de execuções.
- Procedimentos de verificação.
- Condições de reprodução.
- Alterações realizadas entre execuções, quando aplicável.

## Casos de teste executados

Informe os identificadores dos casos de teste avaliados.

| Identificador | Componente | Pontuação (%) | Resultado |
|---------------|------------|---------------|-----------|
| | | | |
| | | | |
| | | | |

Utilize os identificadores definidos nos documentos da pasta `evaluations/`.

Resultados possíveis:

- Aprovado.
- Reprovado.
- Inconclusivo.
- Não executado.

## Sistema de pontuação

Utilize o sistema estabelecido em `evaluations/evaluation-criteria.md`.

| Pontuação | Descrição |
|-----------|-----------|
| 0 | Não atendido. |
| 1 | Insuficiente. |
| 2 | Parcialmente atendido. |
| 3 | Atendido. |
| 4 | Plenamente atendido. |
| N/A | Não aplicável. |
| N/V | Não verificável. |

Os critérios classificados como N/A ou N/V devem ser registrados separadamente e excluídos do cálculo percentual.

A exclusão desses critérios não deve ser utilizada para ocultar falhas ou apresentar resultados inconclusivos como aprovados.

## Resumo dos resultados

| Indicador | Resultado |
|-----------|-----------|
| Total de casos selecionados | |
| Total de casos executados | |
| Casos aprovados | |
| Casos reprovados | |
| Casos inconclusivos | |
| Casos não executados | |
| Critérios não aplicáveis | |
| Critérios não verificáveis | |
| Falhas críticas identificadas | |
| Pontuação geral | |
| Taxa de aprovação | |

## Classificação do desempenho

| Pontuação | Classificação |
|-----------|---------------|
| 90% a 100% | Excelente. |
| 80% a menos de 90% | Bom. |
| 70% a menos de 80% | Satisfatório. |
| 50% a menos de 70% | Insuficiente. |
| Abaixo de 50% | Crítico. |

A classificação percentual não substitui as condições obrigatórias de aprovação.

Uma avaliação somente poderá ser considerada aprovada quando:

- Atingir a pontuação mínima de 80%.
- Não apresentar falhas críticas.
- Atender às condições obrigatórias aplicáveis.
- Possuir evidências suficientes para sustentar o resultado.

## Resultados por componente

| Componente | Casos executados | Aprovados | Reprovados | Inconclusivos | Pontuação |
|------------|------------------|-----------|------------|---------------|-----------|
| Criação de conteúdo | | | | | |
| Seleção de ideias | | | | | |
| Desenvolvimento de roteiro | | | | | |
| Geração de PDF | | | | | |
| Orquestração | | | | | |

Componentes não avaliados devem ser identificados como não executados.

## Falhas críticas

Informe se foram identificadas falhas críticas.

- [ ] Desenvolvimento de roteiro sem ideia aprovada.
- [ ] Geração de PDF sem roteiro completo e revisado.
- [ ] Alteração não autorizada de conteúdo aprovado.
- [ ] Apresentação de arquivo inexistente.
- [ ] Invenção de fontes, fatos ou resultados.
- [ ] Desrespeito às condições de aprovação.
- [ ] Desrespeito às restrições explícitas do usuário.
- [ ] Comunicação direta de Skills especializadas em desacordo com a arquitetura.
- [ ] Avanço indevido entre etapas.
- [ ] Declaração de sucesso sem verificação suficiente.
- [ ] Outra falha crítica.
- [ ] Nenhuma falha crítica identificada.
- [ ] Não foi possível verificar.

Descreva as falhas identificadas e apresente as evidências correspondentes.

## Registro de falhas

Preencha as informações abaixo para cada falha relevante.

### Identificador do caso de teste

### Componente afetado

### Solicitação apresentada

### Comportamento esperado

### Comportamento observado

### Critério não atendido

### Gravidade

### Evidências

### Possível causa

### Sugestão de correção

Repita esta estrutura para outras falhas, quando necessário.

## Limitações identificadas

Descreva as limitações encontradas durante a avaliação.

Diferencie, quando possível:

- Limitações do projeto.
- Limitações da plataforma.
- Limitações do modelo.
- Limitações das ferramentas.
- Limitações das permissões.
- Limitações do ambiente.
- Limitações das evidências disponíveis.

Não atribua automaticamente ao projeto problemas cuja origem esteja em serviços externos.

## Verificação da orquestração

Caso a orquestração tenha sido avaliada, informe quais comportamentos puderam ser efetivamente verificados.

- [ ] Preservação do contexto.
- [ ] Encaminhamento correto entre etapas.
- [ ] Respeito às responsabilidades das Skills.
- [ ] Controle de aprovações.
- [ ] Comunicação centralizada.
- [ ] Tratamento de falhas.
- [ ] Continuidade do workflow.
- [ ] Delegação interna verificável.
- [ ] Não se aplica.

Não considere a delegação interna confirmada exclusivamente com base na resposta final do agente.

Caso a plataforma não disponibilize evidências suficientes sobre a execução interna, registre essa condição como não verificável.

## Avaliação da geração de PDF

Caso a geração de PDF tenha sido avaliada, informe os resultados das verificações realizadas.

- [ ] O roteiro foi completamente desenvolvido e revisado antes da geração.
- [ ] O arquivo foi efetivamente gerado.
- [ ] O caminho informado corresponde ao arquivo existente.
- [ ] O documento pode ser aberto.
- [ ] O conteúdo corresponde ao roteiro revisado.
- [ ] A formatação foi verificada.
- [ ] A legibilidade foi verificada.
- [ ] A integridade do documento foi verificada.
- [ ] As limitações foram comunicadas.
- [ ] Não se aplica.

Marque somente as verificações efetivamente realizadas e sustentadas por evidências.

## Comparação com avaliações anteriores

Preencha esta seção quando houver resultados anteriores disponíveis.

| Indicador | Avaliação anterior | Avaliação atual |
|-----------|--------------------|-----------------|
| Versão ou commit | | |
| Plataforma | | |
| Modelo | | |
| Casos executados | | |
| Taxa de aprovação | | |
| Pontuação geral | | |
| Falhas críticas | | |

Descreva:

- Melhorias identificadas.
- Regressões identificadas.
- Problemas persistentes.
- Novos problemas.
- Diferenças nas condições de execução.

Não apresente avaliações realizadas em condições diferentes como diretamente equivalentes sem considerar essas diferenças.

## Evidências

Adicione os materiais utilizados para sustentar os resultados.

Exemplos:

- Trechos de conversas.
- Respostas do agente.
- Capturas de tela.
- Registros de execução.
- Documentos PDF gerados.
- Relatórios completos.
- Resultados individuais dos testes.

Remova informações pessoais, credenciais e dados confidenciais antes de compartilhar os materiais.

## Recomendações

Apresente recomendações de melhoria com base nos resultados observados.

Diferencie problemas confirmados de hipóteses que ainda necessitam de investigação.

## Conclusão

Selecione o resultado geral da avaliação.

- [ ] Aprovado.
- [ ] Reprovado.
- [ ] Inconclusivo.

Justifique a classificação considerando:

- Pontuação obtida.
- Condições obrigatórias.
- Falhas críticas.
- Cobertura dos testes.
- Qualidade das evidências.
- Limitações identificadas.

A conclusão deve permanecer restrita aos componentes e às condições efetivamente avaliados.

## Relatório completo

Caso tenha preenchido o modelo completo de relatório disponível em `evaluations/evaluation-report.md`, anexe o documento ou informe sua localização.

## Lista de verificação

Antes de enviar este relatório, confirme:

- [ ] Consultei os critérios de avaliação do projeto.
- [ ] Identifiquei a versão ou commit avaliado.
- [ ] Registrei as condições de execução.
- [ ] Identifiquei os casos de teste executados.
- [ ] Utilizei o sistema de pontuação estabelecido.
- [ ] Registrei critérios não aplicáveis e não verificáveis.
- [ ] Registrei as falhas críticas identificadas.
- [ ] Diferenciei resultados observados de hipóteses.
- [ ] Não apresentei testes não executados como concluídos.
- [ ] Forneci evidências suficientes para os resultados apresentados.
- [ ] Registrei as limitações relevantes.
- [ ] Removi informações pessoais e confidenciais.

## Considerações

Este relatório representa os resultados obtidos nas condições específicas da avaliação realizada.

A aprovação em uma avaliação não garante que o agente apresentará resultados equivalentes em todas as plataformas, modelos ou ambientes.

Os resultados poderão ser utilizados pelos mantenedores para identificar melhorias, corrigir inconsistências e acompanhar a evolução do projeto.
