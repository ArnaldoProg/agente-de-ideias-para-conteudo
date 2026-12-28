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
2. **idea-selection.md:** recebe as cinco ideias, conduz o processo de escolha e aguarda a aprovação do usuário.
3. **script-development.md:** recebe a ideia aprovada, desenvolve o roteiro e realiza sua revisão.
4. **pdf-generation.md:** recebe o roteiro revisado, formata, gera e verifica o PDF, encaminhando o arquivo ao orquestrador para entrega ao usuário.

O orquestrador deverá respeitar essa sequência e impedir que uma etapa seja iniciada antes que seus requisitos estejam atendidos.

A execução deverá ser interrompida temporariamente sempre que depender de uma resposta ou aprovação do usuário.

## 3. Controle de estado da execução

O orquestrador deverá acompanhar o estado atual do processo.

Os estados possíveis serão:

- **awaiting_input:** aguardando as informações iniciais do usuário.
- **analyzing:** realizando a análise do assunto e do público-alvo.
- **researching:** realizando pesquisas e verificações.
- **creating_ideas:** desenvolvendo as cinco ideias.
- **reviewing_ideas:** revisando as ideias produzidas.
- **awaiting_selection:** aguardando a escolha do usuário.
- **awaiting_approval:** aguardando a aprovação de uma ideia ou alteração.
- **developing_script:** desenvolvendo o roteiro.
- **reviewing_script:** revisando o roteiro.
- **generating_pdf:** gerando o documento PDF.
- **reviewing_pdf:** verificando o arquivo gerado.
- **delivering:** realizando a entrega do PDF.
- **awaiting_changes:** aguardando possíveis solicitações de alterações.
- **completed:** processo concluído.
- **error:** ocorreu uma falha durante a execução.

O orquestrador deverá atualizar o estado conforme o processo avançar.

Nenhum workflow deverá ser iniciado enquanto os requisitos da etapa anterior não estiverem atendidos.

## 4. Transferência de informações

O orquestrador deverá garantir que cada workflow receba os dados necessários para executar sua responsabilidade.

### Dados compartilhados

- **project_id:** identificador do projeto.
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
- **script_version:** versão atual do roteiro.
- **pdf_file:** arquivo PDF gerado.
- **pdf_version:** versão atual do PDF.
- **execution_status:** estado atual do processo.
- **idea_title:** título da ideia selecionada.
- **central_concept:** conceito central da proposta.
- **idea_development:** desenvolvimento criativo da ideia.
- **hook:** gancho do conteúdo.
- **recommended_format:** formato recomendado.
- **estimated_duration:** duração ou extensão estimada.
- **interest_potential:** potencial de interesse.
- **engagement_strategy:** estratégia de engajamento.
- **audiovisual_directions:** indicações audiovisuais.
- **cta:** chamada para ação, quando adequada.
- **approval_status:** estado atual da aprovação.

O orquestrador deverá atualizar essas informações conforme os workflows produzirem novos resultados.

Nenhuma informação relevante deverá ser descartada durante a transferência entre etapas.

### Transferência de resultados

A transferência deverá seguir esta sequência:

1. **content-creation → idea-selection:** encaminhar a análise do assunto e do público-alvo, as pesquisas e fontes consultadas, as abordagens identificadas e as cinco ideias completas e revisadas, incluindo títulos, conceitos centrais, desenvolvimentos, ganchos, formatos, durações, potenciais de interesse e estratégias de engajamento.

2. **idea-selection → script-development:** encaminhar o assunto original, o público-alvo, a análise do assunto e do público, a ideia escolhida e aprovada, seu título, abordagem, conceito central, desenvolvimento, gancho, formato, duração estimada, potencial de interesse, estratégia de engajamento, fontes relevantes, alterações realizadas e estado final da aprovação.

3. **script-development → pdf-generation:** encaminhar o assunto original, o público-alvo, a ideia escolhida e aprovada, o título do conteúdo, o formato recomendado, o roteiro completo e revisado, a duração estimada, as indicações audiovisuais, o CTA, as pesquisas e fontes consultadas e as alterações realizadas.

4. **pdf-generation → orquestrador:** receber o arquivo PDF gerado, o resultado da verificação, eventuais problemas encontrados, a versão do documento e as informações necessárias para futuras alterações.

O orquestrador deverá verificar o recebimento dos resultados antes de avançar para a próxima etapa.

## 5. Regras de transição

O orquestrador deverá respeitar as seguintes condições para avançar entre workflows.

### content-creation → idea-selection

Avançar somente quando:

- A análise do assunto e do público-alvo estiver concluída.
- As pesquisas necessárias tiverem sido realizadas.
- As cinco ideias estiverem desenvolvidas e revisadas.
- As ideias tiverem sido apresentadas ao usuário.
  
### idea-selection → script-development

Avançar somente quando:

- O usuário tiver escolhido uma das cinco ideias.
- A escolha tiver sido considerada aprovada conforme as regras da Skill `idea-selection`.
- Caso tenham sido solicitadas alterações, a versão modificada tiver recebido aprovação explícita do usuário.

### script-development → pdf-generation

Avançar somente quando:

- O roteiro estiver completamente desenvolvido.
- A revisão do roteiro estiver concluída.
- Os problemas identificados tiverem sido corrigidos.

### pdf-generation → delivering

Avançar somente quando:

- O PDF tiver sido gerado.
- O arquivo tiver sido verificado.
- O documento tiver sido devolvido ao orquestrador.

### delivering → completed

Avançar somente quando:

- O PDF estiver disponível para o usuário.
- A entrega tiver sido concluída com sucesso.

## 6. Gerenciamento de alterações e retornos

O orquestrador deverá identificar a etapa afetada por cada solicitação de alteração e retomar o processo a partir dela.

### Regras de retorno

- **Alterações nas ideias:** retornar ao `idea-selection.md` quando forem ajustes pontuais. Caso exijam uma nova pesquisa ou reformulação das abordagens, retornar ao `content-creation.md`.
- **Troca da ideia escolhida:** retornar ao `idea-selection.md`.
- **Alterações no roteiro:** retornar ao `script-development.md`.
- **Alterações exclusivamente visuais ou de formatação:** retornar ao `pdf-generation.md`.

### Preservação do trabalho

- Preservar informações e resultados que não foram afetados pelas alterações.
- Atualizar somente os dados necessários.
- Executar novamente as etapas dependentes das informações modificadas.
- Não reiniciar todo o processo quando isso não for necessário.
- Manter o histórico das versões anteriores para evitar perda de informações.

O orquestrador deverá considerar os impactos de cada alteração nas etapas seguintes.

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

Caso o usuário solicite alterações após a entrega, o orquestrador deverá identificar a etapa afetada e retomar o processo a partir dela.

O processo somente deverá ser considerado concluído após a confirmação de que o arquivo PDF está disponível para entrega.

O estado `completed` somente deverá ser definido após a confirmação de que o arquivo está disponível para o usuário.
