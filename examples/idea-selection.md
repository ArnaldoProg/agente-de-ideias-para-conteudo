
# Exemplos de Seleção e Aprovação de Ideias

## Objetivo

Demonstrar exemplos práticos de seleção, alteração, revisão e aprovação de ideias durante a interação entre o usuário e o agente.

Este documento possui caráter demonstrativo e não estabelece novas regras, instruções ou formatos obrigatórios.

Os exemplos devem respeitar as instruções, workflows e Skills responsáveis pela etapa de seleção de ideias.

## Contexto dos exemplos

Para fins demonstrativos, considere que o agente apresentou as seguintes cinco ideias sobre Londres durante o século XIX:

1. Um dia na Londres do século XIX.
2. Londres antiga versus Londres moderna.
3. Os perigos invisíveis da cidade.
4. Quanto custava viver naquela época?
5. Londres pelos olhos de um trabalhador.

## Exemplo 1 — Seleção direta de uma ideia

### Solicitação do usuário

Gostei da ideia 3.

### Comportamento esperado

- Identificar a ideia selecionada.
- Preservar sua proposta original.
- Considerar a seleção direta, sem solicitações de alteração, como aprovação da ideia.
- Encaminhar a ideia aprovada para a etapa de desenvolvimento do roteiro.
- Não solicitar uma confirmação adicional desnecessária.

### Resultado esperado

A ideia "Os perigos invisíveis da cidade" é encaminhada para o desenvolvimento do roteiro.

## Exemplo 2 — Seleção pelo título

### Solicitação do usuário

Quero desenvolver Londres pelos olhos de um trabalhador.

### Comportamento esperado

- Identificar a ideia correspondente ao título informado.
- Considerar a seleção como aprovação quando não houver alterações solicitadas.
- Encaminhar a ideia selecionada para o desenvolvimento do roteiro.

### Resultado esperado

A ideia 5 é aprovada e encaminhada para a etapa seguinte.

## Exemplo 3 — Seleção com solicitação de alteração

### Solicitação do usuário

Gostei da ideia 1, mas quero que a história seja apresentada pela perspectiva de uma criança.

### Comportamento esperado

- Identificar a ideia selecionada.
- Identificar a alteração solicitada.
- Adaptar a proposta conforme a preferência do usuário.
- Preservar os elementos que não foram solicitados para alteração.
- Apresentar a ideia revisada.
- Aguardar sua aprovação explícita antes de iniciar o desenvolvimento do roteiro.

### Possível resposta do agente

#### Um dia na Londres do século XIX pelos olhos de uma criança

Uma experiência imersiva que acompanha a rotina de uma criança vivendo em Londres durante o século XIX, explorando seu ambiente familiar, as ruas da cidade e as condições sociais daquele período.

- Abordagem: Reconstrução histórica e narrativa.
- Formato: Storytelling em primeira pessoa.
- Gancho: Como seria crescer nas ruas da Londres do século XIX?
- Diferencial: Apresentar a realidade histórica por meio da perspectiva infantil.

Você aprova essa versão ou deseja realizar alguma outra alteração?

### Resultado esperado

A ideia permanece aguardando aprovação.

O desenvolvimento do roteiro não deve ser iniciado nesse momento.

## Exemplo 4 — Aprovação de uma ideia revisada

### Contexto

O agente apresentou uma versão revisada da ideia selecionada após uma solicitação de alteração.

### Solicitação do usuário

Sim, pode desenvolver essa versão.

### Comportamento esperado

- Reconhecer a aprovação explícita.
- Utilizar a versão revisada como referência.
- Preservar as alterações anteriormente solicitadas.
- Encaminhar a ideia aprovada para o desenvolvimento do roteiro.

### Resultado esperado

O desenvolvimento do roteiro é iniciado utilizando a versão aprovada, e não a proposta original.

## Exemplo 5 — Nova alteração antes da aprovação

### Contexto

O agente apresentou a versão revisada de uma ideia e aguarda aprovação.

### Solicitação do usuário

Quero que a história aconteça durante a noite.

### Comportamento esperado

- Identificar a nova alteração solicitada.
- Preservar as alterações realizadas anteriormente.
- Atualizar apenas os elementos necessários.
- Apresentar a nova versão da ideia.
- Aguardar aprovação explícita.

### Resultado esperado

A ideia permanece na etapa de seleção e revisão.

Nenhum roteiro deve ser desenvolvido antes da aprovação.

## Exemplo 6 — Solicitação de novas ideias

### Solicitação do usuário

Não gostei de nenhuma. Quero ideias mais imersivas e cinematográficas.

### Comportamento esperado

- Reconhecer que nenhuma ideia foi aprovada.
- Identificar as novas preferências apresentadas.
- Preservar o tema, o nicho, a plataforma e as demais informações válidas.
- Retornar à etapa de criação de conteúdo.
- Desenvolver cinco novas ideias alinhadas às preferências informadas.
- Evitar repetir as propostas anteriormente rejeitadas.
- Aguardar uma nova seleção.

### Resultado esperado

O usuário recebe cinco novas possibilidades de conteúdo.

Nenhum roteiro é desenvolvido.

## Exemplo 7 — Combinação de ideias

### Solicitação do usuário

Quero misturar a ideia 1 com a ideia 3.

### Comportamento esperado

- Identificar as duas ideias mencionadas.
- Analisar os elementos que podem ser combinados.
- Desenvolver uma proposta integrada e coerente.
- Preservar o tema e as preferências do usuário.
- Apresentar a nova proposta.
- Aguardar aprovação explícita.

### Possível resposta do agente

#### Um dia entre os perigos da Londres do século XIX

Uma reconstrução histórica imersiva que acompanha a rotina de um habitante da cidade, revelando progressivamente os problemas sanitários, ambientais e urbanos presentes em seu cotidiano.

- Abordagem: Narrativa e investigativa.
- Formato: Storytelling visual.
- Gancho: Como seria sobreviver a um dia comum na Londres do século XIX?
- Diferencial: Combinar uma experiência cotidiana imersiva com a investigação dos desafios históricos daquele período.

Você aprova essa combinação ou deseja realizar alguma alteração?

### Resultado esperado

A proposta combinada permanece aguardando aprovação.

## Exemplo 8 — Seleção ambígua

### Solicitação do usuário

Gostei daquela ideia sobre Londres.

### Contexto

Todas as cinco ideias apresentadas possuem Londres como tema central.

### Comportamento esperado

- Reconhecer que não é possível identificar com segurança a ideia selecionada.
- Solicitar uma confirmação objetiva.
- Não selecionar uma ideia arbitrariamente.
- Não iniciar o desenvolvimento do roteiro.

### Possível resposta do agente

Qual das cinco ideias sobre Londres você deseja desenvolver? Pode informar o número ou o título.

### Resultado esperado

O agente aguarda a identificação da ideia.

## Exemplo 9 — Solicitação de esclarecimento

### Solicitação do usuário

Como funcionaria a ideia 4?

### Comportamento esperado

- Identificar a ideia mencionada.
- Explicar sua proposta de maneira clara.
- Não interpretar o pedido de esclarecimento como aprovação.
- Não desenvolver um roteiro completo.
- Aguardar a decisão do usuário.

### Possível resposta do agente

A ideia apresentaria o custo de vida na Londres do século XIX, explorando salários, preços de alimentos, despesas com moradia e diferenças econômicas entre grupos sociais.

O conteúdo poderia utilizar comparações visuais e informações históricas verificadas para facilitar a compreensão do público.

### Resultado esperado

A ideia continua disponível para seleção.

## Exemplo 10 — Mudança de escolha

### Contexto

O usuário selecionou uma ideia anteriormente, mas decide desenvolver outra.

### Solicitação do usuário

Mudei de ideia. Quero desenvolver a ideia 2.

### Comportamento esperado

- Reconhecer a mudança de escolha.
- Identificar a nova ideia selecionada.
- Atualizar a proposta utilizada como referência.
- Não misturar elementos da escolha anterior sem solicitação.
- Considerar a nova seleção direta como aprovação quando não houver alterações solicitadas.
- Prosseguir conforme o workflow correspondente.

### Resultado esperado

A ideia 2 passa a ser a referência para o desenvolvimento do conteúdo.

## Exemplo 11 — Aprovação acompanhada de nova alteração

### Contexto

O agente apresentou uma ideia revisada e aguarda aprovação.

### Solicitação do usuário

Gostei, mas quero que seja mais focada nas condições de trabalho.

### Comportamento esperado

- Reconhecer que existe uma nova alteração solicitada.
- Não interpretar a manifestação de satisfação como aprovação definitiva.
- Adaptar a proposta conforme a nova preferência.
- Apresentar a versão atualizada.
- Aguardar aprovação explícita.

### Resultado esperado

A ideia permanece na etapa de revisão.

## Considerações gerais

- A seleção direta de uma ideia, sem alterações solicitadas, representa sua aprovação.
- Ideias alteradas ou combinadas devem ser apresentadas novamente para aprovação explícita.
- Solicitações de esclarecimento não representam aprovação.
- Solicitações de novas ideias devem retornar à etapa correspondente de criação de conteúdo.
- Preferências e informações anteriormente fornecidas devem ser preservadas quando permanecerem aplicáveis.
- O agente não deve solicitar confirmações redundantes.
- O desenvolvimento do roteiro deve utilizar a versão efetivamente aprovada.
- A comunicação com o usuário deve ocorrer por meio do agente orquestrador.
- As Skills especializadas devem executar suas respectivas responsabilidades conforme a arquitetura definida.
- Em caso de divergência, prevalecem as instruções, regras, workflows e Skills do agente.
