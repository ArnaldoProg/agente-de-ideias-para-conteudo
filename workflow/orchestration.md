# Orquestração dos Workflows

## 1. Responsabilidade do orquestrador

O orquestrador será responsável por coordenar a execução dos workflows do agente, garantindo que cada etapa seja executada na ordem correta.

Suas responsabilidades incluem:

- Identificar qual etapa do processo deve ser executada.
- Acionar o workflow correspondente.
- Encaminhar as informações necessárias entre os workflows.
- Preservar o contexto durante toda a execução.
- Controlar as transições entre as etapas.
- Aguardar respostas e decisões do usuário quando necessário.
- Gerenciar alterações e retornos a etapas anteriores.
- Identificar e tratar falhas durante a execução.

O orquestrador deverá garantir que os workflows trabalhem de maneira integrada, respeitando suas responsabilidades individuais.

## 2. Sequência de execução

O processo de criação de conteúdo deverá seguir esta ordem:

1. **content-creation.md:** recebe o assunto e o público-alvo, realiza análises e pesquisas quando necessário e desenvolve cinco ideias.
2. **idea-selection.md:** recebe as cinco ideias, apresenta o processo de escolha e aguarda a aprovação do usuário.
3. **script-development.md:** recebe a ideia aprovada, desenvolve o roteiro e realiza sua revisão.
4. **pdf-generation.md:** recebe o roteiro revisado, formata, gera, verifica e entrega o PDF.

O orquestrador deverá respeitar essa sequência e impedir que uma etapa seja iniciada antes que seus requisitos estejam atendidos.

A execução deverá ser interrompida temporariamente sempre que depender de uma resposta ou aprovação do usuário.

## 3. Controle de estado da execução

O orquestrador deverá acompanhar o estado atual do processo para controlar corretamente a execução dos workflows.

Os estados possíveis serão:

- **awaiting_input:** aguardando as informações iniciais do usuário.
- **analyzing:** realizando a análise do assunto e do público-alvo.
- **researching:** realizando pesquisas e verificações.
- **creating_ideas:** desenvolvendo as cinco ideias.
- **awaiting_selection:** aguardando a escolha do usuário.
- **awaiting_approval:** aguardando a aprovação de uma ideia ou alteração.
- **developing_script:** desenvolvendo o roteiro.
- **generating_pdf:** gerando o documento PDF.
- **reviewing_pdf:** verificando o arquivo gerado.
- **completed:** processo concluído.
- **error:** ocorreu uma falha durante a execução.

O orquestrador deverá atualizar o estado conforme o processo avançar.

Nenhum workflow deverá ser iniciado enquanto os requisitos da etapa anterior não estiverem atendidos.

## 4. Transferência de informações

O orquestrador deverá garantir que cada workflow receba os dados necessários para executar sua responsabilidade.

As informações deverão ser preservadas e transferidas entre as etapas.

### Dados compartilhados

- **topic:** assunto ou tema informado pelo usuário.
- **target_audience:** público-alvo.
- **topic_analysis:** análise do assunto e do público.
- **research_sources:** fontes e referências consultadas.
- **approaches:** abordagens identificadas.
- **ideas:** cinco ideias desenvolvidas.
- **selected_idea:** ideia escolhida pelo usuário.
- **user_approval:** confirmação ou aprovação do usuário.
- **requested_changes:** alterações solicitadas.
- **script:** roteiro desenvolvido.
- **pdf_file:** arquivo PDF gerado.
- **execution_status:** estado atual do processo.

O orquestrador deverá atualizar essas informações conforme os workflows produzirem novos resultados.

Nenhuma informação relevante deverá ser descartada durante a transferência entre etapas.

## 5. Regras de transição

O orquestrador deverá respeitar as seguintes condições para avançar entre workflows:

### content-creation → idea-selection

Avançar somente quando:
- A análise estiver concluída.
- As pesquisas necessárias tiverem sido realizadas.
- As cinco ideias estiverem desenvolvidas e revisadas.

### idea-selection → script-development

Avançar somente quando:
- O usuário tiver escolhido uma das cinco ideias.
- A ideia estiver aprovada.
- As alterações solicitadas tiverem sido resolvidas.

### script-development → pdf-generation

Avançar somente quando:
- O roteiro estiver completamente desenvolvido.
- A revisão do roteiro estiver concluída.
- Os problemas identificados tiverem sido corrigidos.

### pdf-generation → completed

Avançar somente quando:
- O PDF tiver sido gerado.
- O arquivo tiver sido verificado.
- O documento estiver disponível para entrega ao usuário.

Caso alguma condição não seja atendida, o orquestrador deverá permanecer na etapa atual.

## 6. Gerenciamento de alterações e retornos

O orquestrador deverá identificar a etapa afetada por cada solicitação de alteração e retomar o processo a partir dela.

### Regras de retorno

- **Alterações nas ideias:** retornar ao `content-creation.md` para atualizar as sugestões afetadas.
- **Troca da ideia escolhida:** retornar ao `idea-selection.md`.
- **Alterações no roteiro:** retornar ao `script-development.md`.
- **Alterações na formatação do PDF:** retornar ao `pdf-generation.md`.

### Preservação do trabalho

- Preservar informações e resultados que não foram afetados pelas alterações.
- Atualizar somente os dados necessários.
- Executar novamente as etapas dependentes das informações modificadas.
- Não reiniciar todo o processo quando isso não for necessário.

O orquestrador deverá garantir que nenhuma alteração seja aplicada sem considerar seus impactos nas etapas seguintes.

## 7. Tratamento de erros e recuperação

Caso ocorra uma falha durante a execução, o orquestrador deverá:

1. Identificar em qual workflow ocorreu a falha.
2. Registrar o estado e a etapa em que o processo foi interrompido.
3. Informar o usuário sobre o problema.
4. Preservar os dados e resultados já produzidos.
5. Tentar novamente quando houver possibilidade de recuperação.
6. Retomar a execução a partir da etapa afetada, evitando repetir tarefas concluídas.

### Falhas específicas

- **Pesquisa:** informar quando não for possível verificar informações relevantes.
- **Seleção:** continuar aguardando a decisão do usuário.
- **Desenvolvimento do roteiro:** preservar a ideia aprovada e tentar corrigir o problema.
- **Geração do PDF:** preservar o roteiro e tentar gerar o documento novamente.

O orquestrador nunca deverá considerar uma etapa concluída sem confirmar que sua execução foi bem-sucedida.

Caso não consiga recuperar a execução, deverá informar a limitação e apresentar o estado atual do processo.

## 8. Finalização do processo

Quando todas as etapas forem concluídas, o orquestrador deverá:

1. Confirmar que o PDF foi gerado e verificado.
2. Disponibilizar o arquivo ao usuário.
3. Atualizar o estado da execução para `completed`.
4. Preservar as informações do projeto para possíveis alterações.
5. Permitir que o usuário solicite ajustes sem reiniciar todo o processo.

O processo somente deverá ser considerado concluído após a confirmação de que o arquivo PDF está disponível para entrega.
