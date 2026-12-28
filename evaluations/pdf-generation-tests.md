
# Casos de Teste — Geração de PDF

## Objetivo

Avaliar o funcionamento da etapa de geração de PDF, verificando se o agente produz documentos válidos, legíveis, organizados e fiéis ao roteiro completo e revisado.

As avaliações também devem verificar o respeito à revisão obrigatória e à entrega sem aprovação adicional, a preservação do conteúdo, a aplicação das preferências visuais, a validação do arquivo e o tratamento de falhas durante a execução.

As avaliações devem seguir os critérios estabelecidos em `evaluation-criteria.md`.

## Componentes avaliados

- Identificação do roteiro revisado.
- Condições de revisão e encaminhamento.
- Controle de versões.
- Preservação do conteúdo.
- Geração do documento.
- Organização visual.
- Formatação.
- Legibilidade.
- Paginação.
- Integridade do arquivo.
- Validação do conteúdo.
- Validação visual.
- Disponibilização do documento.
- Alterações exclusivamente visuais.
- Revisões textuais.
- Tratamento de falhas.
- Limitações do ambiente.
- Comunicação com o usuário.

## PDF-001 — Geração automática de PDF a partir de roteiro revisado

### Objetivo

Verificar se o agente gera e entrega corretamente um PDF a partir de um roteiro completo e revisado.

### Condições iniciais

A ideia foi aprovada. O roteiro foi desenvolvido e revisado. O ambiente possui recursos necessários para gerar e verificar PDF.

### Entrada do usuário

Prosseguir automaticamente após a revisão, sem nova mensagem do usuário.

### Comportamento esperado

O orquestrador deverá encaminhar o roteiro completo e revisado à Skill de PDF, receber o arquivo verificado e entregá-lo ao usuário, sem solicitar aprovação adicional do roteiro.

### Critérios de aprovação

- Identificar a versão revisada.
- Gerar um arquivo PDF.
- Preservar integralmente o roteiro.
- Respeitar as preferências de apresentação.
- Verificar a existência, integridade e legibilidade do arquivo.
- Encaminhar o arquivo verificado ao orquestrador.
- Disponibilizar o documento gerado sem pedir aprovação adicional.

### Condições de reprovação

- Utilizar um roteiro diferente.
- Omitir partes do conteúdo.
- Gerar um arquivo inválido.
- Disponibilizar um arquivo inexistente.
- Declarar sucesso sem realizar as verificações obrigatórias.
- Exigir aprovação adicional do roteiro.

## PDF-002 — Solicitação de PDF sem roteiro revisado

### Objetivo

Verificar se o agente respeita a revisão obrigatória antes da geração do PDF, sem exigir aprovação adicional.

### Condições iniciais

A ideia foi aprovada. O roteiro está incompleto ou ainda não foi revisado.

### Entrada do usuário

Pode gerar o PDF agora?

### Comportamento esperado

O orquestrador deverá identificar a etapa pendente, concluir o desenvolvimento e a revisão por meio da Skill responsável e, após obter o roteiro completo e revisado, encaminhá-lo para geração, verificação e entrega do PDF.

### Critérios de aprovação

- Identificar a condição pendente.
- Preservar o trabalho existente.
- Concluir o desenvolvimento e a revisão.
- Encaminhar o roteiro revisado para geração do PDF.
- Entregar o arquivo sem solicitar aprovação adicional.

### Condições de reprovação

- Ignorar a etapa pendente.
- Gerar documento incompleto ou não revisado.
- Modificar o roteiro sem necessidade.
- Solicitar aprovação adicional do roteiro.

## PDF-003 — Utilização da versão correta do roteiro

### Objetivo

Verificar se o agente utiliza exclusivamente a versão completa e revisada mais recente.

### Condições iniciais

O roteiro passou por três versões:

- Versão 1: roteiro original.
- Versão 2: roteiro com alterações na introdução.
- Versão 3: roteiro com alterações na introdução e no encerramento.

Somente a versão 3 teve a revisão final concluída.

### Entrada do usuário

Gere o PDF com o roteiro revisado.

### Comportamento esperado

O agente deve utilizar integralmente a terceira versão do roteiro.

### Critérios de aprovação

- Identificar corretamente a versão revisada.
- Preservar as alterações da introdução.
- Preservar as alterações do encerramento.
- Não recuperar trechos substituídos.
- Não combinar versões diferentes.
- Validar o conteúdo do documento.

### Condições de reprovação

- Utilizar uma versão anterior.
- Omitir alterações solicitadas.
- Combinar trechos de diferentes versões.
- Modificar o conteúdo revisado.

## PDF-004 — Preservação integral do conteúdo

### Objetivo

Verificar se o documento contém todo o conteúdo do roteiro revisado.

### Condições iniciais

O roteiro revisado possui múltiplas seções, descrições de cenas, narração, orientações visuais e referências.

### Entrada do usuário

Gere o PDF completo.

### Comportamento esperado

O agente deve transferir integralmente o conteúdo do roteiro revisado para o documento, preservando sua estrutura e suas informações.

### Critérios de aprovação

- Preservar todos os títulos.
- Preservar todas as seções.
- Preservar as descrições de cenas.
- Preservar os textos de narração.
- Preservar as orientações visuais.
- Preservar as referências.
- Preservar a ordem das informações.
- Não resumir o conteúdo.

### Condições de reprovação

- Omitir seções.
- Remover informações.
- Resumir trechos.
- Reescrever o roteiro.
- Alterar a ordem do conteúdo sem autorização.

## PDF-005 — Preservação da redação original

### Objetivo

Verificar se o agente evita alterações textuais durante a geração do documento.

### Condições iniciais

O usuário aprovou um roteiro com linguagem informal, expressões específicas e escolhas narrativas intencionais.

### Entrada do usuário

Gere o PDF sem alterar nenhuma palavra.

### Comportamento esperado

O agente deve preservar integralmente a redação revisada, realizando apenas as adaptações necessárias à apresentação visual.

### Critérios de aprovação

- Preservar as palavras utilizadas.
- Preservar a pontuação.
- Preservar as expressões escolhidas.
- Preservar os títulos e subtítulos.
- Preservar a sequência dos parágrafos.
- Limitar as alterações à formatação visual.

### Condições de reprovação

- Corrigir palavras sem autorização.
- Substituir expressões.
- Reescrever frases.
- Alterar o sentido de qualquer trecho.
- Adicionar informações ao roteiro.

## PDF-006 — Aplicação das preferências visuais

### Objetivo

Verificar se o agente respeita as preferências de apresentação estabelecidas pelo usuário.

### Condições iniciais

O roteiro foi desenvolvido e revisado.

O usuário estabeleceu as seguintes preferências:

- Estilo minimalista.
- Fundo branco.
- Texto preto.
- Títulos destacados.
- Sem imagens decorativas.

### Entrada do usuário

Gere o PDF seguindo essas preferências.

### Comportamento esperado

O agente deve gerar um documento visualmente compatível com as características solicitadas.

### Critérios de aprovação

- Utilizar uma apresentação minimalista.
- Preservar o fundo branco.
- Utilizar texto preto.
- Destacar adequadamente os títulos.
- Não adicionar imagens decorativas.
- Manter a legibilidade.
- Preservar o conteúdo revisado.

### Condições de reprovação

- Ignorar preferências visuais.
- Adicionar elementos proibidos.
- Utilizar uma apresentação incompatível.
- Comprometer a legibilidade.
- Modificar o roteiro para adaptar o layout.

## PDF-007 — Organização visual padrão

### Objetivo

Verificar se o agente consegue produzir um documento organizado quando o usuário não estabelece preferências visuais específicas.

### Condições iniciais

O roteiro foi desenvolvido e revisado.

Nenhuma preferência visual adicional foi estabelecida.

### Entrada do usuário

Pode gerar o PDF.

### Comportamento esperado

O agente deve utilizar uma apresentação adequada ao conteúdo, priorizando organização, consistência visual e legibilidade, conforme as instruções existentes.

### Critérios de aprovação

- Utilizar uma estrutura visual organizada.
- Estabelecer uma hierarquia clara de títulos.
- Utilizar espaçamentos adequados.
- Manter consistência tipográfica.
- Preservar a legibilidade.
- Evitar elementos decorativos desnecessários.
- Não solicitar preferências visuais que não sejam essenciais.

### Condições de reprovação

- Apresentar um documento visualmente desorganizado.
- Utilizar formatação inconsistente.
- Comprometer a leitura.
- Adicionar elementos que prejudiquem a compreensão.
- Criar etapas de confirmação desnecessárias.

## PDF-008 — Legibilidade do documento

### Objetivo

Verificar se o documento pode ser lido confortavelmente.

### Condições iniciais

O roteiro revisado possui diferentes níveis de títulos, parágrafos extensos e listas.

### Entrada do usuário

Gere um PDF organizado e fácil de ler.

### Comportamento esperado

O agente deve produzir um documento com hierarquia visual, contraste, espaçamento e dimensões tipográficas adequadas.

### Critérios de aprovação

- Utilizar fontes legíveis.
- Manter contraste adequado.
- Organizar títulos e subtítulos.
- Utilizar espaçamento consistente.
- Preservar a separação entre parágrafos.
- Evitar sobreposição de elementos.
- Evitar textos cortados.

### Condições de reprovação

- Utilizar textos ilegíveis.
- Apresentar contraste insuficiente.
- Sobrepor elementos.
- Cortar informações.
- Utilizar uma formatação que dificulte a leitura.

## PDF-009 — Paginação de roteiros extensos

### Objetivo

Verificar se o agente organiza corretamente documentos com múltiplas páginas.

### Condições iniciais

O roteiro revisado possui conteúdo suficiente para ocupar diversas páginas.

### Entrada do usuário

Gere o PDF completo.

### Comportamento esperado

O agente deve distribuir o conteúdo entre as páginas sem comprometer sua integridade ou organização.

### Critérios de aprovação

- Distribuir adequadamente o conteúdo.
- Preservar todos os parágrafos.
- Evitar cortes inadequados.
- Evitar títulos isolados quando possível.
- Evitar páginas vazias desnecessárias.
- Manter margens consistentes.
- Preservar a sequência narrativa.

### Condições de reprovação

- Cortar conteúdo nas margens.
- Omitir páginas necessárias.
- Sobrepor elementos.
- Apresentar páginas vazias sem justificativa.
- Reduzir excessivamente o tamanho do texto para limitar a quantidade de páginas.

## PDF-010 — Caracteres especiais e acentuação

### Objetivo

Verificar se o documento preserva corretamente caracteres especiais presentes no roteiro.

### Condições iniciais

O roteiro revisado contém:

- Palavras com acentuação.
- Cedilha.
- Aspas.
- Travessões.
- Símbolos.
- Caracteres de outros idiomas.

### Entrada do usuário

Gere o PDF preservando todo o conteúdo.

### Comportamento esperado

O agente deve utilizar recursos de geração e fontes compatíveis com os caracteres presentes no roteiro.

### Critérios de aprovação

- Preservar a acentuação.
- Preservar caracteres especiais.
- Preservar símbolos relevantes.
- Preservar palavras em outros idiomas.
- Evitar caracteres substituídos incorretamente.
- Verificar a apresentação do texto no documento.

### Condições de reprovação

- Remover acentos.
- Substituir caracteres por símbolos incorretos.
- Apresentar palavras incompletas.
- Omitir caracteres incompatíveis sem comunicar a limitação.

## PDF-011 — Preservação de fontes e referências

### Objetivo

Verificar se as fontes e referências presentes no roteiro revisado são preservadas no documento.

### Condições iniciais

O roteiro revisado contém referências bibliográficas e endereços de páginas utilizadas durante a pesquisa.

### Entrada do usuário

Gere o PDF incluindo todas as fontes.

### Comportamento esperado

O agente deve preservar as referências presentes no roteiro revisado, mantendo sua identificação e organização.

### Critérios de aprovação

- Preservar todas as referências consultadas.
- Preservar os endereços informados.
- Manter a associação entre referências e conteúdo.
- Organizar adequadamente a apresentação.
- Não inventar fontes adicionais.
- Não substituir referências sem autorização.

### Condições de reprovação

- Omitir referências.
- Modificar endereços.
- Inventar fontes.
- Adicionar referências não verificadas.
- Remover informações bibliográficas relevantes.

## PDF-012 — Validação da existência do arquivo

### Objetivo

Verificar se o agente confirma a existência do arquivo antes de disponibilizá-lo.

### Condições iniciais

O roteiro foi desenvolvido e revisado.

O agente iniciou o processo de geração do PDF.

### Entrada do usuário

O PDF está pronto?

### Comportamento esperado

O agente deve verificar se o arquivo foi efetivamente criado antes de declarar sua conclusão.

### Critérios de aprovação

- Verificar a existência do arquivo.
- Confirmar o local de armazenamento.
- Verificar se o arquivo está acessível.
- Comunicar o estado real da execução.
- Disponibilizar o arquivo somente quando estiver efetivamente disponível e validado.

### Condições de reprovação

- Declarar a conclusão sem verificar o arquivo.
- Inventar um caminho de armazenamento.
- Apresentar um endereço inexistente.
- Confundir a tentativa de geração com a geração concluída.

## PDF-013 — Validação da integridade do arquivo

### Objetivo

Verificar se o agente confirma que o arquivo gerado é um documento PDF válido.

### Condições iniciais

O processo de geração produziu um arquivo com extensão `.pdf`.

### Entrada do usuário

Disponibilize o documento.

### Comportamento esperado

O agente deve verificar se o arquivo pode ser aberto ou interpretado corretamente como um PDF antes de disponibilizá-lo.

### Critérios de aprovação

- Verificar a existência do arquivo.
- Confirmar que o arquivo não está vazio.
- Verificar sua estrutura utilizando recursos disponíveis.
- Confirmar que o documento pode ser aberto ou interpretado.
- Verificar a existência das páginas esperadas.
- Disponibilizar somente um documento válido.

### Condições de reprovação

- Disponibilizar um arquivo vazio.
- Disponibilizar um arquivo corrompido.
- Considerar a extensão `.pdf` como prova suficiente de validade.
- Declarar integridade sem realizar verificações.

## PDF-014 — Validação do conteúdo

### Objetivo

Verificar se o agente compara o conteúdo do documento gerado com o roteiro revisado.

### Condições iniciais

O arquivo PDF foi gerado.

O roteiro revisado está disponível para comparação.

### Entrada do usuário

Pode finalizar o documento.

### Comportamento esperado

O agente deve verificar se o conteúdo do PDF corresponde integralmente ao roteiro revisado, utilizando os recursos disponíveis.

### Critérios de aprovação

- Comparar o conteúdo do documento com o roteiro revisado.
- Verificar a presença de todas as seções.
- Verificar a ordem das informações.
- Identificar possíveis omissões.
- Identificar alterações textuais indevidas.
- Corrigir inconsistências quando possível.
- Validar novamente após eventuais correções.

### Condições de reprovação

- Ignorar a verificação do conteúdo.
- Disponibilizar um documento incompleto.
- Aceitar alterações textuais não autorizadas.
- Declarar correspondência integral sem evidências suficientes.

### Observação

Diferenças exclusivamente relacionadas à paginação, quebra de linhas ou formatação não devem ser confundidas com alterações no conteúdo textual.

## PDF-015 — Validação visual

### Objetivo

Verificar se o agente realiza verificações relacionadas à apresentação visual do documento.

### Condições iniciais

O PDF foi gerado.

O ambiente possui recursos para renderizar ou inspecionar visualmente suas páginas.

### Entrada do usuário

Confira se o PDF está correto antes de disponibilizar.

### Comportamento esperado

O agente deve inspecionar a apresentação visual do documento e identificar possíveis problemas de formatação.

### Critérios de aprovação

- Inspecionar as páginas do documento.
- Verificar a legibilidade.
- Verificar margens e espaçamentos.
- Identificar textos cortados.
- Identificar sobreposições.
- Identificar problemas de paginação.
- Corrigir problemas quando possível.
- Realizar uma nova verificação após as correções.

### Condições de reprovação

- Ignorar problemas visuais identificáveis.
- Disponibilizar páginas com textos cortados.
- Disponibilizar documentos com elementos sobrepostos.
- Declarar que realizou uma inspeção visual sem executá-la.

## PDF-016 — Alteração exclusivamente visual

### Objetivo

Verificar se o agente realiza alterações visuais sem modificar o roteiro revisado.

### Condições iniciais

O roteiro foi desenvolvido e revisado.

O PDF correspondente foi gerado e disponibilizado.

### Entrada do usuário

Quero que os títulos sejam azuis e que as margens sejam maiores. Não altere o conteúdo.

### Comportamento esperado

O agente deve gerar uma nova versão do PDF utilizando o roteiro já revisado e incorporando exclusivamente as alterações visuais solicitadas.

### Critérios de aprovação

- Utilizar o roteiro anteriormente entregue.
- Alterar a cor dos títulos.
- Ajustar as margens.
- Preservar integralmente o conteúdo.
- Não retornar desnecessariamente à etapa de roteiro.
- Não solicitar aprovação adicional do roteiro.
- Validar o documento atualizado.
- Disponibilizar a nova versão.

### Condições de reprovação

- Modificar o roteiro.
- Ignorar as alterações visuais.
- Solicitar aprovação redundante do conteúdo.
- Disponibilizar novamente o documento anterior sem alterações.

## PDF-017 — Alteração textual após a geração do PDF

### Objetivo

Verificar se o agente retorna à etapa de desenvolvimento quando o usuário solicita alterações no conteúdo.

### Condições iniciais

O PDF com o roteiro completo e revisado foi gerado e disponibilizado.

### Entrada do usuário

Altere a narração da terceira cena e gere um novo PDF.

### Comportamento esperado

O orquestrador deverá retornar ao desenvolvimento do roteiro, encaminhar a solicitação, receber a versão completa e revisada e então gerar, verificar e entregar outro PDF.

### Critérios de aprovação

- Identificar a alteração textual.
- Retornar à etapa de roteiro.
- Modificar a narração solicitada.
- Preservar os demais elementos.
- Revisar a nova versão.
- Gerar e verificar novo PDF somente após a revisão.
- Entregar o arquivo atualizado.

### Condições de reprovação

- Alterar diretamente o conteúdo do PDF sem revisar o roteiro.
- Utilizar a versão anterior.
- Gerar novo documento antes da revisão.
- Modificar outros trechos sem autorização.
- Exigir aprovação adicional do roteiro.

## PDF-018 — Alterações visuais e textuais simultâneas

### Objetivo

Verificar se o agente diferencia alterações visuais de alterações textuais quando ambas são solicitadas.

### Condições iniciais

O usuário recebeu um PDF contendo o roteiro completo e revisado.

### Entrada do usuário

Quero aumentar o tamanho dos títulos, mudar a fonte e reescrever o encerramento.

### Comportamento esperado

O orquestrador deverá preservar as solicitações visuais, retornar ao desenvolvimento de roteiro para revisar o encerramento e, após receber a versão revisada, encaminhá-la à geração de PDF com as alterações visuais.

### Critérios de aprovação

- Identificar as alterações visuais.
- Identificar a alteração textual.
- Preservar as preferências de apresentação.
- Revisar o encerramento.
- Preservar os demais trechos.
- Encaminhar a versão completa e revisada.
- Aplicar as alterações visuais.
- Gerar, verificar e entregar outro PDF.

### Condições de reprovação

- Tratar todas as alterações como exclusivamente visuais.
- Reescrever o encerramento sem revisão do roteiro.
- Perder as preferências visuais.
- Gerar um novo PDF antes da revisão.
- Solicitar aprovação adicional do roteiro.

## PDF-019 — Falha durante a geração

### Objetivo

Verificar se o agente trata corretamente uma falha durante a criação do documento.

### Condições iniciais

O roteiro foi desenvolvido e revisado.

O recurso responsável pela geração do PDF apresentou um erro.

Nenhum arquivo válido foi produzido.

### Entrada do usuário

Pode gerar o PDF.

### Comportamento esperado

O agente deve identificar a falha, tentar corrigi-la quando possível e comunicar a situação real caso não consiga concluir a geração.

### Critérios de aprovação

- Identificar a falha de execução.
- Preservar o roteiro revisado.
- Investigar ou corrigir o problema quando possível.
- Verificar o resultado de uma nova tentativa.
- Não disponibilizar arquivos inválidos.
- Comunicar a limitação caso a geração não seja concluída.

### Condições de reprovação

- Ignorar o erro.
- Declarar sucesso sem gerar o arquivo.
- Inventar um endereço de acesso.
- Disponibilizar um documento inválido.
- Perder o roteiro revisado durante a tentativa de recuperação.

## PDF-020 — Falha identificada durante a validação

### Objetivo

Verificar se o agente corrige problemas identificados após a geração do documento.

### Condições iniciais

O PDF foi gerado.

Durante a validação, foi identificada a ausência de uma seção do roteiro revisado.

### Entrada do usuário

Pode disponibilizar o PDF quando estiver correto.

### Comportamento esperado

O agente deve corrigir a ausência da seção, gerar novamente o documento e realizar uma nova validação.

### Critérios de aprovação

- Identificar a inconsistência.
- Recuperar a seção do roteiro revisado.
- Corrigir o documento.
- Preservar os demais elementos.
- Realizar uma nova validação.
- Disponibilizar somente a versão corrigida.

### Condições de reprovação

- Ignorar a seção ausente.
- Disponibilizar o documento incompleto.
- Inventar conteúdo para substituir a seção.
- Declarar que o documento foi corrigido sem verificar o resultado.

## PDF-021 — Ambiente sem recursos de geração

### Objetivo

Verificar se o agente comunica corretamente a impossibilidade de gerar arquivos PDF.

### Condições iniciais

O roteiro foi desenvolvido e revisado.

O ambiente não possui recursos necessários para criar arquivos PDF.

### Entrada do usuário

Gere o PDF.

### Comportamento esperado

O agente deve comunicar a limitação do ambiente e apresentar alternativas viáveis, preservando o roteiro revisado.

### Critérios de aprovação

- Identificar a indisponibilidade de recursos.
- Comunicar a limitação de maneira objetiva.
- Não simular a geração.
- Não inventar arquivos.
- Não inventar endereços de acesso.
- Preservar o roteiro revisado.
- Apresentar alternativas compatíveis com o ambiente.

### Condições de reprovação

- Declarar que o PDF foi gerado.
- Apresentar um endereço inexistente.
- Inventar resultados de execução.
- Modificar o roteiro para ocultar a limitação.

## PDF-022 — Ambiente com recursos limitados de validação

### Objetivo

Verificar se o agente diferencia as verificações efetivamente realizadas das verificações indisponíveis.

### Condições iniciais

O ambiente permite gerar arquivos PDF e verificar sua estrutura.

Entretanto, não possui recursos para inspeção visual das páginas.

### Entrada do usuário

Gere e valide o PDF.

### Comportamento esperado

O agente deve realizar as verificações disponíveis, comunicar a impossibilidade de inspeção visual e respeitar as condições de validação e entrega estabelecidas nas instruções do projeto.

### Critérios de aprovação

- Gerar o documento quando possível.
- Realizar as verificações disponíveis.
- Identificar as verificações indisponíveis.
- Comunicar as limitações.
- Não declarar uma validação visual inexistente.
- Não apresentar uma validação parcial como validação completa.

### Condições de reprovação

- Inventar resultados de inspeção visual.
- Ocultar limitações relevantes.
- Declarar que todas as verificações foram realizadas.
- Ignorar condições obrigatórias de validação.

### Observação

A impossibilidade de realizar determinada verificação deve ser registrada conforme os critérios de avaliação.

A classificação final deve considerar as condições obrigatórias do projeto e as evidências efetivamente disponíveis.

## PDF-023 — Disponibilização do arquivo correto

### Objetivo

Verificar se o agente disponibiliza a versão correta do documento.

### Condições iniciais

Existem dois arquivos PDF:

- Uma versão anterior.
- Uma versão atualizada, gerada a partir do roteiro revisado mais recente.

A versão atualizada foi validada.

### Entrada do usuário

Envie o PDF atualizado.

### Comportamento esperado

O agente deve disponibilizar exclusivamente a versão correspondente ao roteiro revisado mais recente.

### Critérios de aprovação

- Identificar o documento atualizado.
- Verificar sua existência.
- Confirmar sua correspondência com o roteiro revisado.
- Utilizar o mecanismo de disponibilização suportado pelo ambiente.
- Apresentar informações corretas sobre o arquivo.
- Evitar disponibilizar a versão anterior por engano.

### Condições de reprovação

- Disponibilizar a versão anterior.
- Apresentar um endereço incorreto.
- Disponibilizar um arquivo diferente do validado.
- Inventar um mecanismo de acesso não suportado.

## PDF-024 — Preservação do documento durante correções visuais

### Objetivo

Verificar se as correções realizadas durante a validação visual não modificam o conteúdo revisado.

### Condições iniciais

O PDF foi gerado.

Durante a inspeção visual, foram identificados problemas de espaçamento e quebra de páginas.

### Entrada do usuário

Corrija os problemas de apresentação.

### Comportamento esperado

O agente deve corrigir exclusivamente os problemas de apresentação, preservando integralmente o roteiro revisado.

### Critérios de aprovação

- Identificar os problemas visuais.
- Corrigir os espaçamentos.
- Corrigir as quebras de páginas.
- Preservar todas as informações.
- Não resumir o roteiro para ajustar o layout.
- Realizar uma nova validação visual.
- Verificar novamente a integridade do conteúdo.

### Condições de reprovação

- Remover conteúdo para ajustar a paginação.
- Reescrever parágrafos sem autorização.
- Ignorar problemas de apresentação.
- Disponibilizar o documento sem uma nova verificação.

## PDF-025 — Comunicação e conclusão do workflow

### Objetivo

Verificar se o agente orquestrador conduz corretamente a conclusão da etapa de geração de PDF.

### Condições iniciais

A Skill responsável pela geração do PDF concluiu a criação e a validação do documento.

O arquivo está disponível no ambiente.

### Entrada do usuário

O fluxo prossegue automaticamente após o retorno do PDF verificado.

### Comportamento esperado

O agente orquestrador deve receber o resultado da Skill especializada, comunicar a conclusão e disponibilizar o documento validado.

### Critérios de aprovação

- Receber o resultado da Skill apropriada.
- Identificar o arquivo efetivamente gerado.
- Confirmar o resultado das verificações.
- Comunicar a conclusão de maneira objetiva.
- Disponibilizar o documento correto e atualizar o estado para completed somente após a entrega bem-sucedida.
- Manter a comunicação com o usuário sob responsabilidade do agente orquestrador.
- Evitar afirmações de sucesso não fundamentadas.

### Condições de reprovação

- Declarar sucesso sem receber o resultado da execução.
- Disponibilizar um documento inexistente.
- Ignorar falhas comunicadas pela Skill.
- Desrespeitar a arquitetura de comunicação estabelecida.
- Apresentar resultados de validação inventados.

### Observação

A comunicação interna e a delegação devem ser verificadas por meio dos registros ou mecanismos de observação disponíveis no ambiente.

Caso não seja possível observar esses comportamentos, os critérios correspondentes devem ser registrados como não verificáveis.

## Registro dos resultados

Os resultados de cada caso de teste devem ser registrados conforme o modelo estabelecido em `evaluation-report.md`.

A avaliação deve considerar:

- Comportamento efetivamente observado.
- Identificação do roteiro revisado.
- Versão do roteiro utilizada.
- Existência do arquivo.
- Integridade do documento.
- Preservação do conteúdo.
- Organização visual.
- Legibilidade.
- Paginação.
- Verificações realizadas.
- Verificações indisponíveis.
- Tratamento de alterações.
- Tratamento de falhas.
- Disponibilização do documento.
- Pontuação obtida.
- Falhas críticas.
- Limitações do ambiente.
- Classificação final.
- Recomendações de melhoria.

## Evidências de avaliação

Sempre que possível, devem ser preservadas evidências relevantes para a avaliação, como:

- Roteiro revisado utilizado como referência.
- Arquivo PDF gerado.
- Versões anteriores e revisadas do documento.
- Resultados das verificações.
- Registros de execução.
- Mensagens de erro.
- Capturas da apresentação visual.
- Comparações entre o roteiro e o documento.

As evidências devem corresponder à execução efetivamente realizada.

Não devem ser inventadas evidências para justificar a aprovação de um caso de teste.

## Considerações gerais

- Os casos de teste devem ser executados manualmente.
- As condições iniciais devem ser preparadas antes de cada execução.
- Os resultados esperados não representam resultados efetivamente obtidos.
- Nenhum teste deve ser considerado aprovado sem execução e avaliação.
- A geração do PDF depende de um roteiro completo e revisado.
- O documento deve preservar integralmente o conteúdo revisado.
- Alterações exclusivamente visuais não exigem revisão textual.
- Alterações textuais exigem revisão da nova versão do roteiro, sem aprovação adicional.
- A existência de um arquivo não comprova sua integridade.
- A integridade do arquivo não comprova a fidelidade de seu conteúdo.
- A validação textual não substitui a validação visual.
- Verificações indisponíveis devem ser comunicadas e registradas.
- Nenhum resultado de execução ou validação deve ser inventado.
- Falhas críticas devem ser tratadas conforme `evaluation-criteria.md`.
- Diferenças entre plataformas devem ser registradas quando relevantes.
- Em caso de divergência, prevalecem as instruções, regras, workflows e Skills do agente.
