
# Changelog

Todas as alterações relevantes do Agente de Ideias para Conteúdo serão documentadas neste arquivo.

A organização deste documento é inspirada no padrão [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).

O versionamento do projeto seguirá o padrão [Semantic Versioning](https://semver.org/lang/pt-BR/).

## [Não publicado]

### Adicionado

#### Arquitetura do agente

- Estrutura inicial do Agente de Ideias para Conteúdo.
- Arquivo `AGENTS.md` com as orientações gerais do agente.
- Arquivo `CLAUDE.md` com orientações específicas para o Claude Code.
- Separação entre instruções, workflows, Skills, conhecimento, exemplos e avaliações.
- Arquitetura modular com responsabilidades especializadas.
- Agente orquestrador responsável pela coordenação das etapas e pela comunicação com o usuário.

#### Instruções

- Documento de comportamento do agente.
- Documento de regras gerais.
- Documento de formatos de saída.
- Orientações para preservação do contexto.
- Condições de aprovação das ideias e revisão dos roteiros.
- Orientações para pesquisa e integridade das informações.
- Procedimentos para tratamento de falhas e limitações.

#### Workflows

- Workflow de orquestração.
- Workflow de criação de conteúdo.
- Workflow de seleção de ideias.
- Workflow de desenvolvimento de roteiro.
- Workflow de geração de PDF.

#### Skills principais

- `content-agent-orchestrator`.
- `content-creation`.
- `idea-selection`.
- `script-development`.
- `pdf-generation`.

#### Funcionalidades

- Desenvolvimento de cinco ideias criativas de conteúdo.
- Adequação das ideias à plataforma escolhida.
- Consideração do público-alvo e das preferências do usuário.
- Pesquisa externa quando necessária e disponível.
- Seleção de ideias.
- Revisão e combinação de propostas.
- Desenvolvimento de roteiros.
- Revisão de roteiros.
- Controle de aprovações.
- Controle de versões.
- Procedimentos para geração de documentos PDF.
- Procedimentos para validação dos documentos gerados.
- Revisão exclusivamente visual de documentos.
- Tratamento de falhas e limitações operacionais.

#### Integração entre plataformas

- Estrutura compartilhada de Skills na pasta `.agents/skills/`.
- Estrutura de adaptadores específicos na pasta `.claude/skills/`.
- Orientações de integração com OpenCode.
- Orientações de integração com Antigravity.
- Orientações de integração com Claude Code.
- Centralização das implementações principais para reduzir duplicações.

#### Base de conhecimento

- Estratégias de criação de conteúdo.
- Técnicas de storytelling.
- Estratégias de desenvolvimento de ganchos.
- Orientações sobre plataformas.
- Estratégias de engajamento do público.

#### Exemplos

- Exemplos de criação de conteúdo.
- Exemplos de seleção de ideias.
- Exemplos de desenvolvimento de roteiro.
- Exemplos de geração de PDF.
- Exemplo de execução completa do workflow.

#### Avaliações

- Critérios gerais e específicos de avaliação.
- Metodologia de avaliação manual.
- Sistema de pontuação.
- Critérios de aprovação e reprovação.
- Identificação de falhas críticas.
- 112 casos de teste manuais.
- Testes de criação de conteúdo.
- Testes de seleção de ideias.
- Testes de desenvolvimento de roteiro.
- Testes de geração de PDF.
- Testes de orquestração.
- Modelo de relatório de avaliação.
- Procedimentos de reavaliação.
- Orientações para testes de regressão.
- Comparação de resultados entre plataformas e modelos.

#### Documentação e manutenção

- Documentação geral do projeto no `README.md`.
- Orientações de instalação e utilização.
- Arquivo `.gitignore`.
- Licença MIT.
- Guia de contribuição no `CONTRIBUTING.md`.
- Histórico de alterações no `CHANGELOG.md`.

### Validação pendente

- Validação prática da integração com OpenCode.
- Validação prática da integração com Antigravity.
- Validação prática da integração com Claude Code.
- Execução dos casos de teste manuais.
- Registro dos resultados das avaliações.
- Verificação da geração de PDF nos ambientes compatíveis.
- Identificação e correção de eventuais inconsistências.

## Histórico de versões

Nenhuma versão estável foi registrada até o momento.

As alterações atualmente documentadas na seção Não publicado correspondem à estrutura inicial do projeto e deverão ser associadas à primeira versão oficial quando ela for publicada.

## Convenções do histórico

As alterações poderão ser organizadas nas seguintes categorias:

### Adicionado

Novas funcionalidades, documentos, componentes, Skills, workflows e recursos.

### Alterado

Modificações em funcionalidades, instruções, documentos ou comportamentos existentes.

### Corrigido

Correções de erros, inconsistências, falhas operacionais ou problemas de documentação.

### Removido

Funcionalidades, documentos ou componentes removidos do projeto.

### Descontinuado

Funcionalidades ou componentes que poderão ser removidos em versões futuras.

### Segurança

Correções e melhorias relacionadas à segurança, à privacidade, às permissões e à integridade das informações.

## Política de versionamento

O projeto utilizará o padrão de versionamento semântico:

`MAJOR.MINOR.PATCH`

### MAJOR

Alterações significativas que introduzem incompatibilidades com comportamentos ou interfaces estabelecidas.

Exemplos:

- Reformulação substancial da arquitetura.
- Alteração incompatível nos formatos de saída.
- Mudanças incompatíveis nas responsabilidades das Skills.
- Modificação substancial das condições de execução do workflow.

### MINOR

Adição de funcionalidades compatíveis com a arquitetura e os comportamentos existentes.

Exemplos:

- Novas Skills.
- Novos recursos de criação de conteúdo.
- Expansão da base de conhecimento.
- Suporte a novas plataformas.
- Novos procedimentos de avaliação.

### PATCH

Correções e melhorias que preservam a compatibilidade existente.

Exemplos:

- Correção de inconsistências nas instruções.
- Correção de links internos.
- Correção de erros de documentação.
- Correção de problemas de formatação.
- Correção de falhas operacionais.

## Versões preliminares

Durante o desenvolvimento inicial, poderão ser utilizadas versões anteriores à primeira versão estável.

Exemplos:

- `0.1.0` — primeira versão preliminar.
- `0.2.0` — expansão de funcionalidades.
- `0.2.1` — correções da versão preliminar.
- `1.0.0-beta.1` — versão beta.
- `1.0.0-rc.1` — versão candidata ao lançamento.
- `1.0.0` — primeira versão estável.

Esses exemplos representam possibilidades de versionamento e não indicam versões efetivamente publicadas.

## Atualização deste documento

Sempre que uma alteração relevante for incorporada ao projeto:

1. Identifique a natureza da alteração.
2. Registre a alteração na seção Não publicado.
3. Utilize a categoria correspondente.
4. Descreva a alteração de maneira clara e objetiva.
5. Identifique limitações relevantes, quando existentes.
6. Preserve o histórico das versões anteriores.

Quando uma nova versão for publicada:

1. Defina o número da versão.
2. Registre a data de publicação.
3. Transfira as alterações correspondentes para a seção da nova versão.
4. Preserve as alterações que ainda não foram publicadas.
5. Atualize as referências de comparação entre versões, quando disponíveis.

## Considerações finais

Este documento deve refletir a evolução real do projeto.

Não registre funcionalidades inexistentes como implementadas.

Não registre versões como publicadas antes de sua publicação efetiva.

Não apresente avaliações pendentes como concluídas.

O histórico deve permanecer consistente com o estado real do repositório.
