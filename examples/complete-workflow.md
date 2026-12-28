# Exemplo de Workflow Completo

## Objetivo

Demonstrar o funcionamento integrado do agente, desde o recebimento das informações iniciais até a entrega do PDF.

Este documento possui caráter demonstrativo e não estabelece novas regras.

## Etapa 1 — Recebimento das informações

### Usuário

Quero criar conteúdo sobre como era viver em Londres durante o século XIX.

### Agente

Quem você deseja alcançar com esse conteúdo?

### Usuário

Pessoas interessadas em história e curiosidades históricas.

O agente identifica o assunto e o público-alvo e encaminha essas informações para a Skill `content-creation`.

## Etapa 2 — Criação das ideias

A Skill deverá:

- Analisar o assunto e o público-alvo.
- Realizar as pesquisas necessárias.
- Identificar cinco abordagens distintas.
- Desenvolver e revisar as cinco ideias.
- Encaminhar os resultados ao orquestrador.

Cada ideia deverá apresentar os nove elementos estabelecidos em `workflows/content-creation.md`.

O orquestrador apresenta a análise, as cinco ideias e as fontes consultadas, perguntando qual proposta o usuário deseja desenvolver.

## Etapa 3 — Seleção da ideia

### Usuário

Escolho a ideia sobre uma caminhada pela Londres do século XIX, mas quero que aconteça durante a noite.

O orquestrador encaminha a solicitação à Skill `idea-selection`.

A Skill atualiza a proposta, preserva suas demais características e encaminha a versão modificada ao orquestrador.

O orquestrador apresenta a ideia atualizada e solicita sua aprovação.

### Usuário

Gostei. Pode desenvolver.

A ideia é considerada aprovada.

Caso o usuário tivesse escolhido uma ideia sem solicitar alterações, a aprovação seria automática.

## Etapa 4 — Desenvolvimento do roteiro

O orquestrador encaminha a ideia aprovada para a Skill `script-development`.

A Skill deverá:

- Desenvolver o roteiro completo.
- Preservar a abordagem aprovada.
- Adaptar a narrativa ao público-alvo.
- Realizar pesquisas complementares quando necessário.
- Revisar o conteúdo.
- Eliminar repetições desnecessárias.
- Encaminhar o roteiro revisado ao orquestrador.

O roteiro completo não deverá ser apresentado na conversa.

Não será solicitada uma aprovação adicional do roteiro.

## Etapa 5 — Geração e verificação do PDF

O orquestrador encaminha automaticamente o roteiro completo e revisado para a Skill `pdf-generation`.

A Skill deverá:

1. Aplicar as orientações de formatação.
2. Organizar o conteúdo.
3. Gerar o documento PDF.
4. Verificar sua integridade e legibilidade.
5. Corrigir eventuais problemas.
6. Encaminhar o arquivo verificado ao orquestrador.

## Etapa 6 — Entrega

O orquestrador disponibiliza o PDF ao usuário.

O processo recebe o estado `completed` somente após a entrega bem-sucedida.

## Etapa 7 — Alterações posteriores

### Alteração exclusivamente visual

Usuário: Quero alterar a cor da capa.

O orquestrador aciona a Skill `pdf-generation`, preservando integralmente o roteiro.

Uma nova versão do PDF é gerada, verificada e entregue.

### Alteração no roteiro

Usuário: Quero uma narração mais atmosférica e menos explicativa.

O orquestrador aciona a Skill `script-development`.

O roteiro é atualizado, revisado e encaminhado novamente para geração do PDF.

Não será exigida uma aprovação adicional do roteiro atualizado.

### Alteração na ideia original

Caso a solicitação modifique substancialmente a ideia aprovada, o orquestrador retorna à etapa de seleção.

A nova proposta deverá ser aprovada conforme as regras do workflow correspondente.

## Resumo do fluxo

1. Recebimento do assunto e do público-alvo.
2. Análise e pesquisa.
3. Criação e apresentação das cinco ideias.
4. Escolha e aprovação da ideia.
5. Desenvolvimento e revisão do roteiro.
6. Geração e verificação do PDF.
7. Entrega ao usuário.
8. Alterações posteriores, quando solicitadas.

## Considerações gerais

- Somente o assunto e o público-alvo são obrigatórios.
- O orquestrador é responsável pela comunicação com o usuário.
- As Skills especializadas respeitam suas responsabilidades.
- O roteiro é entregue diretamente em PDF.
- Nenhuma pesquisa, geração de arquivo ou verificação deverá ser simulada.
- Em caso de divergência, prevalecem as instruções, regras e workflows do projeto.

Este exemplo não representa uma execução real nem comprova a geração de um arquivo PDF.
