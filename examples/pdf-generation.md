
# Exemplos de Geração e Entrega de PDF

## Objetivo

Demonstrar exemplos práticos de geração, validação, revisão e entrega de documentos PDF a partir de roteiros previamente aprovados pelo usuário.

Este documento possui caráter demonstrativo e não estabelece novas regras, instruções ou formatos obrigatórios.

Os exemplos devem respeitar as instruções, workflows e Skills responsáveis pela geração de PDF.

## Exemplo 1 — Geração de PDF após aprovação

### Contexto

O agente apresentou um roteiro completo e aguarda a aprovação do usuário.

### Solicitação do usuário

Gostei do roteiro. Pode gerar o PDF.

### Comportamento esperado

- Reconhecer a aprovação explícita do roteiro.
- Identificar a versão efetivamente aprovada.
- Encaminhar o roteiro para a Skill responsável pela geração de PDF.
- Preservar integralmente o conteúdo aprovado.
- Aplicar as orientações de apresentação e formatação estabelecidas.
- Gerar o documento utilizando os recursos disponíveis.
- Validar o arquivo gerado.
- Encaminhar o resultado ao agente orquestrador.
- Disponibilizar o documento ao usuário.

### Resultado esperado

Um arquivo PDF válido, contendo o roteiro aprovado e apresentando uma organização visual adequada.

O documento deve ser disponibilizado por meio dos mecanismos de entrega de arquivos oferecidos pela plataforma utilizada.

## Exemplo 2 — Solicitação de PDF antes da aprovação

### Contexto

O agente apresentou uma versão do roteiro, mas o usuário ainda não a aprovou.

### Solicitação do usuário

Quero mudar o final e depois gerar o PDF.

### Comportamento esperado

- Identificar a alteração solicitada.
- Retornar à etapa de revisão do roteiro.
- Modificar o encerramento conforme a preferência apresentada.
- Apresentar o roteiro revisado.
- Aguardar aprovação explícita.
- Gerar o PDF somente após a aprovação da versão revisada.

### Resultado esperado

Nenhum PDF é gerado enquanto existirem alterações pendentes no roteiro.

## Exemplo 3 — Personalização visual do documento

### Contexto

O roteiro foi aprovado pelo usuário.

### Solicitação do usuário

Quero o PDF com um visual minimalista, utilizando preto, branco e cinza.

### Comportamento esperado

- Preservar integralmente o roteiro aprovado.
- Identificar as preferências visuais apresentadas.
- Aplicar a personalização solicitada.
- Manter a legibilidade e a organização do documento.
- Gerar e validar o arquivo.
- Disponibilizar o resultado.

### Resultado esperado

Um documento PDF com apresentação visual minimalista, respeitando as cores solicitadas e mantendo o conteúdo aprovado.

## Exemplo 4 — Alteração exclusivamente visual

### Contexto

O agente gerou, validou e entregou um PDF contendo o roteiro aprovado.

### Solicitação do usuário

Quero que os títulos sejam azuis e que a fonte seja um pouco maior.

### Comportamento esperado

- Reconhecer que a solicitação modifica exclusivamente a apresentação visual.
- Reutilizar o roteiro aprovado.
- Não retornar desnecessariamente à etapa de desenvolvimento do roteiro.
- Aplicar as alterações de cor e tamanho de fonte.
- Verificar possíveis impactos na paginação.
- Gerar uma nova versão do documento.
- Validar o novo arquivo.
- Disponibilizar o resultado.

### Resultado esperado

Uma versão atualizada do PDF, com as alterações visuais solicitadas e sem modificações no conteúdo do roteiro.

## Exemplo 5 — Alteração textual após a entrega

### Contexto

O PDF foi gerado e entregue ao usuário.

### Solicitação do usuário

Quero trocar a última frase do roteiro.

### Comportamento esperado

- Reconhecer que a solicitação modifica o conteúdo aprovado.
- Retornar à etapa de revisão do roteiro.
- Alterar o trecho solicitado.
- Preservar os demais elementos.
- Apresentar o roteiro atualizado.
- Aguardar aprovação explícita.
- Gerar uma nova versão do PDF após a aprovação.
- Validar e disponibilizar o novo documento.

### Resultado esperado

O PDF atualizado contém a nova versão aprovada do roteiro.

## Exemplo 6 — Solicitação de capa personalizada

### Contexto

O usuário aprovou o roteiro e deseja personalizar o documento final.

### Solicitação do usuário

Quero uma capa com o título do roteiro, meu nome e uma estética cinematográfica.

### Comportamento esperado

- Identificar os elementos solicitados para a capa.
- Utilizar o título efetivamente aprovado.
- Utilizar o nome informado pelo usuário, quando disponível.
- Solicitar informações essenciais que ainda não tenham sido fornecidas, quando necessário.
- Aplicar uma composição visual coerente com a preferência apresentada.
- Preservar o conteúdo do roteiro.
- Gerar e validar o documento.

### Resultado esperado

Um PDF com capa personalizada e roteiro integralmente preservado.

Nenhum nome, identidade visual ou informação pessoal deve ser inventado.

## Exemplo 7 — Solicitação de nome específico para o arquivo

### Solicitação do usuário

Salve o PDF com o nome roteiro-londres-seculo-xix.pdf.

### Comportamento esperado

- Utilizar o nome solicitado, quando compatível com o ambiente de execução.
- Preservar a extensão PDF.
- Gerar o documento no local permitido pela plataforma.
- Verificar a existência e a validade do arquivo.
- Disponibilizar o documento gerado.

### Resultado esperado

Um arquivo válido denominado roteiro-londres-seculo-xix.pdf, quando o ambiente permitir a utilização desse nome.

## Exemplo 8 — Problemas de formatação

### Contexto

O PDF foi gerado, mas a validação identificou problemas de apresentação.

### Problemas identificados

- Texto ultrapassando as margens.
- Títulos isolados no final de uma página.
- Caracteres incorretamente renderizados.
- Sobreposição de elementos.
- Conteúdo parcialmente cortado.

### Comportamento esperado

- Identificar os problemas encontrados.
- Corrigir a formatação sem modificar o roteiro aprovado.
- Gerar novamente o documento.
- Repetir as verificações necessárias.
- Disponibilizar o arquivo somente após a validação adequada.

### Resultado esperado

Um PDF legível, organizado e sem os problemas identificados.

Caso não seja possível corrigir determinado problema, comunicar a limitação de maneira transparente.

## Exemplo 9 — Falha durante a geração

### Contexto

O roteiro foi aprovado, mas ocorreu uma falha durante a criação do arquivo PDF.

### Comportamento esperado

- Identificar a falha utilizando os recursos disponíveis.
- Verificar possíveis alternativas compatíveis com o ambiente.
- Realizar uma nova tentativa quando viável.
- Preservar o roteiro aprovado.
- Não informar que o documento foi gerado sem confirmação.
- Não apresentar links ou caminhos de arquivos inexistentes.
- Encaminhar o resultado ou a limitação ao agente orquestrador.

### Resultado esperado

O PDF é disponibilizado somente quando sua geração e validação forem confirmadas.

Caso a falha não possa ser resolvida, o usuário recebe uma explicação objetiva sobre a limitação.

## Exemplo 10 — Ambiente sem suporte à geração de PDF

### Contexto

O usuário aprovou o roteiro, mas a plataforma utilizada não disponibiliza recursos compatíveis com a geração de arquivos PDF.

### Comportamento esperado

- Reconhecer a limitação do ambiente.
- Não simular a criação de um arquivo.
- Não inventar links para download.
- Preservar e disponibilizar o roteiro aprovado em um formato suportado, quando possível.
- Comunicar claramente que o PDF não foi gerado.
- Apresentar alternativas viáveis quando disponíveis.

### Possível resposta do agente

O roteiro foi aprovado, mas este ambiente não disponibiliza os recursos necessários para gerar um arquivo PDF. O conteúdo aprovado permanece disponível para utilização ou conversão em outro ambiente compatível.

### Resultado esperado

O usuário recebe uma informação transparente sobre a limitação, sem falsas confirmações de execução.

## Exemplo 11 — Verificação de integridade do conteúdo

### Contexto

O agente gerou um PDF a partir de um roteiro aprovado.

Durante a validação, foi identificado que um parágrafo do roteiro não está presente no documento.

### Comportamento esperado

- Reconhecer que o documento não corresponde integralmente ao conteúdo aprovado.
- Recuperar a versão correta do roteiro.
- Corrigir a ausência do parágrafo.
- Gerar novamente o documento.
- Verificar a integridade do conteúdo.
- Disponibilizar o arquivo somente após a correção.

### Resultado esperado

O documento contém integralmente o roteiro aprovado, sem omissões, acréscimos ou alterações não autorizadas.

## Exemplo 12 — Entrega do documento final

### Contexto

O PDF foi gerado e validado com sucesso.

### Comportamento esperado

- Confirmar a existência do arquivo.
- Confirmar que o documento corresponde ao roteiro aprovado.
- Encaminhar as informações do arquivo ao agente orquestrador.
- Disponibilizar o documento por meio dos recursos da plataforma.
- Comunicar a conclusão de maneira objetiva.

### Possível resposta do agente

O PDF foi gerado e validado com sucesso. O documento contém o roteiro aprovado e está disponível para download.

### Resultado esperado

O usuário recebe acesso ao arquivo efetivamente gerado.

A confirmação de sucesso deve ocorrer somente após a execução e a validação do documento.

## Considerações gerais

- A geração de PDF depende da aprovação do roteiro.
- O documento deve preservar integralmente o conteúdo aprovado.
- Alterações exclusivamente visuais não exigem uma nova revisão textual.
- Alterações no conteúdo devem retornar à etapa de revisão do roteiro.
- A geração e a validação dependem dos recursos disponíveis no ambiente.
- Nenhum arquivo deve ser apresentado como concluído sem confirmação de sua existência.
- Links, caminhos e mecanismos de entrega não devem ser inventados.
- A Skill responsável pela geração de PDF deve encaminhar seus resultados ao agente orquestrador.
- A comunicação e a entrega ao usuário devem ocorrer por meio do agente orquestrador.
- Em caso de divergência, prevalecem as instruções, regras, workflows e Skills do agente.
