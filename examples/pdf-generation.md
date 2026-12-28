# Exemplos de Geração e Entrega de PDF

## Objetivo

Demonstrar exemplos práticos de geração, verificação, atualização e entrega de arquivos PDF a partir de roteiros completos e revisados.

Este documento possui caráter demonstrativo e não estabelece novas regras.

## Exemplo 1 — Geração automática do PDF

### Contexto

O roteiro foi desenvolvido e revisado a partir de uma ideia aprovada.

### Comportamento esperado

- Receber o roteiro revisado do orquestrador.
- Preservar integralmente seu conteúdo.
- Aplicar as orientações de formatação.
- Gerar e verificar o PDF.
- Encaminhar o arquivo ao orquestrador.

### Resultado esperado

O usuário recebe o PDF sem precisar aprovar novamente o roteiro.

## Exemplo 2 — Roteiro ainda não revisado

### Contexto

O roteiro foi desenvolvido, mas sua revisão ainda não foi concluída.

### Comportamento esperado

- Identificar a condição pendente.
- Informar ao orquestrador.
- Aguardar a conclusão da revisão.
- Receber o roteiro completo e revisado.
- Gerar o PDF somente após a revisão.

Não confundir revisão interna com aprovação do usuário.

## Exemplo 3 — Personalização visual

### Solicitação do usuário

Quero o PDF com um visual minimalista, utilizando preto, branco e cinza.

### Comportamento esperado

- Identificar as preferências visuais.
- Aplicar a personalização solicitada.
- Preservar o conteúdo do roteiro.
- Manter a legibilidade.
- Gerar e verificar o documento.
- Encaminhar o arquivo ao orquestrador.

## Exemplo 4 — Alteração exclusivamente visual

### Solicitação do usuário após receber o PDF

Quero que os títulos sejam azuis e a fonte seja um pouco maior.

### Comportamento esperado

- Reutilizar o roteiro existente.
- Aplicar somente as alterações solicitadas.
- Verificar os impactos na paginação.
- Gerar e verificar uma nova versão.
- Encaminhar o arquivo ao orquestrador.

Não retornar à etapa de desenvolvimento do roteiro.

## Exemplo 5 — Alteração textual após a entrega

### Solicitação do usuário

Quero trocar a última frase do roteiro.

### Comportamento esperado

- O orquestrador deverá encaminhar a solicitação à Skill `script-development`.
- O roteiro deverá ser atualizado e revisado.
- A Skill `pdf-generation` deverá receber a nova versão.
- Gerar e verificar um novo PDF.
- Encaminhar o arquivo ao orquestrador.

Não exigir aprovação adicional do roteiro atualizado.

## Exemplo 6 — Capa personalizada

### Solicitação do usuário

Quero uma capa com o título do roteiro, meu nome e uma estética cinematográfica.

### Comportamento esperado

- Utilizar o título do conteúdo.
- Utilizar o nome informado pelo usuário.
- Comunicar ao orquestrador caso falte uma informação necessária.
- Aplicar a personalização.
- Preservar o conteúdo do roteiro.
- Gerar e verificar o PDF.

Não inventar nomes ou informações pessoais.

## Exemplo 7 — Nome específico para o arquivo

### Solicitação do usuário

Salve o PDF com o nome roteiro-londres-seculo-xix.pdf.

### Comportamento esperado

- Utilizar o nome solicitado, quando compatível com o ambiente.
- Preservar a extensão PDF.
- Gerar o documento no local permitido.
- Verificar sua existência e integridade.
- Encaminhar o arquivo ao orquestrador.

## Exemplo 8 — Problemas de formatação

### Contexto

A verificação identificou problemas no documento, como:

- Textos cortados.
- Elementos sobrepostos.
- Caracteres incorretos.
- Títulos isolados.
- Espaços excessivos.

### Comportamento esperado

- Corrigir os problemas de formatação.
- Preservar o conteúdo do roteiro.
- Gerar novamente o PDF.
- Repetir as verificações.
- Encaminhar o documento somente após a correção.

## Exemplo 9 — Falha durante a geração

### Comportamento esperado

- Identificar a falha.
- Verificar alternativas disponíveis.
- Realizar uma nova tentativa quando possível.
- Preservar o roteiro revisado.
- Informar o resultado real ao orquestrador.

Não afirmar que o documento foi gerado quando isso não tiver ocorrido.

## Exemplo 10 — Ambiente sem suporte à geração de PDF

### Comportamento esperado

- Identificar a limitação do ambiente.
- Preservar o roteiro desenvolvido.
- Informar a limitação ao orquestrador.
- Identificar alternativas compatíveis, quando disponíveis.
- Não simular arquivos ou inventar links.

O orquestrador deverá comunicar a situação ao usuário.

## Exemplo 11 — Verificação de integridade do conteúdo

### Contexto

Durante a verificação, foi identificada a ausência de um parágrafo do roteiro no PDF.

### Comportamento esperado

- Recuperar a versão correta do roteiro.
- Corrigir a ausência do conteúdo.
- Gerar novamente o documento.
- Verificar se todas as informações estão presentes.
- Encaminhar o arquivo somente após a correção.

## Exemplo 12 — Entrega do documento final

### Contexto

O PDF foi gerado e verificado com sucesso.

### Comportamento esperado

- Confirmar a existência e integridade do arquivo.
- Confirmar sua correspondência com o roteiro revisado.
- Encaminhar o documento ao orquestrador.
- O orquestrador deverá disponibilizar o arquivo ao usuário.

O processo somente deverá ser considerado concluído após a entrega bem-sucedida.

## Considerações gerais

- A geração do PDF depende da conclusão e revisão do roteiro.
- Não existe uma etapa obrigatória de aprovação adicional do roteiro.
- O documento deverá preservar integralmente o conteúdo revisado.
- Alterações exclusivamente visuais não exigem alterações textuais.
- Alterações no roteiro deverão retornar à Skill correspondente.
- A geração e a verificação dependem dos recursos disponíveis no ambiente.
- Nenhum arquivo deverá ser apresentado como concluído sem verificação.
- A entrega final ao usuário é responsabilidade do orquestrador.
- Em caso de divergência, prevalecem as instruções, regras e workflows do projeto.

Os exemplos são ilustrativos e não representam arquivos efetivamente gerados.
