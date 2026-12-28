
# Guia de Contribuição

Obrigado pelo interesse em contribuir com o Agente de Ideias para Conteúdo.

Este documento estabelece as orientações para contribuições, melhorias, correções e manutenção do projeto.

## Objetivo

As contribuições devem ajudar a melhorar a qualidade, a confiabilidade, a organização, a compatibilidade e a capacidade de criação de conteúdo do agente, preservando sua arquitetura e suas responsabilidades.

## Formas de contribuição

Você pode contribuir com o projeto por meio de:

- Correções de erros.
- Melhorias nas instruções.
- Melhorias nos workflows.
- Aprimoramento das Skills.
- Expansão da base de conhecimento.
- Criação de novos exemplos.
- Criação de novos casos de teste.
- Melhorias na documentação.
- Melhorias na compatibilidade entre plataformas.
- Identificação de inconsistências.
- Sugestões de funcionalidades.
- Relatos de problemas.
- Avaliações de desempenho.
- Melhorias na geração de documentos PDF.

## Antes de contribuir

Antes de realizar qualquer alteração, recomenda-se consultar os seguintes documentos:

- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [CLAUDE.md](CLAUDE.md)
- [Comportamento do agente](instructions/behavior.md)
- [Regras do agente](instructions/rules.md)
- [Formato de saída](instructions/output-format.md)
- [Workflow de orquestração](workflows/orchestration.md)
- [Critérios de avaliação](evaluations/evaluation-criteria.md)

Esses documentos apresentam os fundamentos, as responsabilidades, as restrições e os procedimentos estabelecidos pelo projeto.

## Estrutura do projeto

As contribuições devem respeitar a organização existente.

| Componente | Responsabilidade |
|------------|------------------|
| `.agents/skills/` | Implementações principais das Skills compartilhadas. |
| `.claude/skills/` | Adaptadores específicos para o Claude Code. |
| `instructions/` | Instruções, comportamento, regras e formatos de saída. |
| `workflows/` | Procedimentos de execução e orquestração. |
| `knowledge/` | Base de conhecimento complementar. |
| `examples/` | Exemplos de utilização e resultados esperados. |
| `evaluations/` | Critérios, casos de teste e relatórios de avaliação. |
| `AGENTS.md` | Orientações gerais do agente. |
| `CLAUDE.md` | Orientações específicas para o Claude Code. |
| `README.md` | Apresentação e documentação geral do projeto. |

Novos componentes podem ser adicionados quando houver uma necessidade concreta e devidamente justificada.

## Como contribuir

### 1. Faça um fork do repositório

Acesse o repositório oficial:

[Agente de Ideias para Conteúdo](https://github.com/ArnaldoProg/agente-de-ideias-para-conteudo)

Utilize a opção Fork do GitHub para criar uma cópia do repositório em sua conta.

### 2. Clone seu fork

Execute o seguinte comando, substituindo SEU-USUARIO pelo seu nome de usuário no GitHub:

```bash
git clone https://github.com/SEU-USUARIO/agente-de-ideias-para-conteudo.git
```

Acesse o diretório do projeto:

```bash
cd agente-de-ideias-para-conteudo
```

### 3. Crie uma branch

Crie uma branch específica para a contribuição:

```bash
git switch -c feature/nome-da-contribuicao
```

Utilize nomes claros e relacionados ao objetivo da alteração.

Exemplos:

```text
feature/new-storytelling-strategy
fix/idea-selection-approval
docs/improve-installation-guide
test/add-pdf-validation-cases
refactor/improve-orchestration
```

### 4. Realize as alterações

Desenvolva as alterações respeitando a arquitetura, as instruções e os padrões estabelecidos pelo projeto.

Evite modificar arquivos que não estejam relacionados ao objetivo da contribuição.

### 5. Revise as alterações

Antes de registrar as modificações, verifique:

- Se as alterações estão completas.
- Se existem inconsistências.
- Se os caminhos dos arquivos estão corretos.
- Se os links internos funcionam.
- Se a formatação Markdown está adequada.
- Se as responsabilidades das Skills foram preservadas.
- Se as regras de aprovação foram respeitadas.
- Se os documentos relacionados permanecem consistentes.

Utilize os seguintes comandos para verificar as alterações:

```bash
git status
git diff
```

### 6. Execute as avaliações aplicáveis

Consulte os casos de teste disponíveis na pasta `evaluations/`.

Execute manualmente os testes relacionados à contribuição.

Quando necessário, adicione novos casos de teste para avaliar comportamentos introduzidos ou modificados.

Registre os resultados e as limitações identificadas.

Não declare que um teste foi aprovado quando ele não tiver sido executado.

### 7. Registre as alterações

Adicione os arquivos modificados:

```bash
git add .
```

Crie um commit com uma mensagem clara:

```bash
git commit -m "feat: improve content creation strategies"
```

### 8. Envie a branch

Envie a branch para seu fork:

```bash
git push -u origin feature/nome-da-contribuicao
```

### 9. Abra um Pull Request

No GitHub, abra um Pull Request direcionado à branch principal do repositório oficial.

Descreva:

- O objetivo da contribuição.
- O problema identificado.
- As alterações realizadas.
- Os arquivos modificados.
- Os impactos esperados.
- As plataformas avaliadas.
- Os testes executados.
- Os resultados obtidos.
- As limitações existentes.

A contribuição poderá passar por revisão antes de ser incorporada ao projeto.

## Padrões de documentação

Os documentos devem utilizar Markdown e preservar uma estrutura clara, organizada e consistente.

Recomenda-se:

- Utilizar títulos descritivos.
- Organizar o conteúdo em seções.
- Utilizar listas quando necessário.
- Utilizar tabelas para informações comparativas.
- Utilizar caminhos relativos para referências internas.
- Evitar informações redundantes.
- Evitar instruções contraditórias.
- Preservar a terminologia utilizada pelo projeto.
- Utilizar exemplos claros e representativos.
- Identificar limitações quando necessário.

O idioma principal da documentação é o português brasileiro.

Nomes de arquivos, diretórios, Skills e identificadores técnicos podem permanecer em inglês, conforme o padrão existente.

## Padrões de nomenclatura

Preserve os padrões de nomenclatura estabelecidos pelo projeto.

### Arquivos e diretórios

Utilize nomes descritivos, preferencialmente em letras minúsculas e separados por hífens.

Exemplos:

```text
content-creation.md
script-development.md
audience-engagement.md
evaluation-criteria.md
```

Arquivos convencionais reconhecidos pelas plataformas devem preservar sua nomenclatura correspondente.

Exemplos:

```text
README.md
AGENTS.md
CLAUDE.md
SKILL.md
LICENSE
CONTRIBUTING.md
```

### Skills

As Skills devem possuir nomes consistentes com suas responsabilidades.

Os arquivos `SKILL.md` devem preservar os metadados necessários para reconhecimento pelas plataformas compatíveis.

Não remova ou modifique esses metadados sem avaliar os impactos sobre a integração.

## Contribuições para as instruções

Alterações na pasta `instructions/` devem preservar:

- O objetivo principal do agente.
- O comportamento estabelecido.
- As regras gerais.
- Os formatos de saída.
- As responsabilidades das etapas.
- As condições de aprovação.
- As restrições operacionais.
- A integridade das informações.

Não introduza instruções conflitantes com outros documentos.

Alterações que afetem o comportamento geral devem considerar seus impactos sobre os workflows, as Skills, os exemplos e as avaliações.

## Contribuições para os workflows

Alterações na pasta `workflows/` devem preservar:

- A organização das etapas.
- A responsabilidade do agente orquestrador.
- O encaminhamento das informações.
- As condições de execução.
- As condições de aprovação.
- O controle de contexto.
- O controle de versões.
- O tratamento de falhas.
- A comunicação dos resultados.

Não introduza avanços indevidos entre etapas.

Não elimine condições de aprovação sem uma justificativa e uma revisão correspondente da arquitetura.

## Contribuições para as Skills

As Skills devem manter responsabilidades claramente definidas.

Cada Skill deve:

- Possuir um objetivo específico.
- Receber as informações necessárias.
- Executar suas responsabilidades especializadas.
- Respeitar as instruções compartilhadas.
- Respeitar os workflows correspondentes.
- Retornar resultados ao agente orquestrador.
- Identificar limitações.
- Preservar os limites de sua responsabilidade.

Não atribua responsabilidades de outras Skills sem uma revisão devidamente justificada da arquitetura.

Não introduza comunicação direta com o usuário que contrarie as responsabilidades do agente orquestrador.

## Compatibilidade entre plataformas

O projeto busca manter uma arquitetura compartilhada entre plataformas compatíveis, incluindo:

- OpenCode.
- Antigravity.
- Claude Code.

As implementações principais das Skills estão localizadas em `.agents/skills/`.

Os adaptadores específicos do Claude Code estão localizados em `.claude/skills/`.

Alterações específicas de uma plataforma devem permanecer separadas das instruções compartilhadas sempre que possível.

Evite duplicar integralmente as implementações principais.

Não introduza dependências obrigatórias de uma plataforma nas instruções compartilhadas sem uma necessidade devidamente justificada.

Não declare compatibilidade com uma plataforma sem evidências de avaliação.

## Contribuições para a base de conhecimento

Os documentos da pasta `knowledge/` devem fornecer informações complementares que auxiliem a execução das Skills.

As contribuições podem incluir:

- Estratégias de criação de conteúdo.
- Técnicas narrativas.
- Estratégias de storytelling.
- Técnicas de desenvolvimento de ganchos.
- Informações sobre plataformas.
- Estratégias de engajamento.
- Boas práticas de comunicação.
- Orientações de produção.

A base de conhecimento não deve substituir as regras, instruções ou workflows do projeto.

Informações sujeitas a mudanças devem ser apresentadas com o contexto adequado.

Não inclua dados, fontes ou referências inventadas.

## Contribuições para os exemplos

Os documentos da pasta `examples/` devem demonstrar comportamentos compatíveis com as instruções do projeto.

Os exemplos devem:

- Apresentar situações representativas.
- Demonstrar resultados esperados.
- Respeitar os formatos estabelecidos.
- Respeitar as responsabilidades das Skills.
- Respeitar as condições de aprovação.
- Demonstrar o tratamento de solicitações e limitações.

Exemplos ilustrativos ou simulados devem ser identificados adequadamente.

Não apresente exemplos simulados como resultados de execuções reais.

## Contribuições para as avaliações

Os documentos da pasta `evaluations/` devem permitir a avaliação manual do comportamento e da qualidade do agente.

Novos casos de teste devem apresentar, quando aplicável:

- Identificador único.
- Objetivo.
- Contexto inicial.
- Entrada de teste.
- Procedimento de execução.
- Comportamento esperado.
- Critérios de aprovação.
- Critérios de falha.
- Observações relevantes.

Os resultados das avaliações devem refletir exclusivamente verificações efetivamente realizadas.

Diferencie:

- Testes aprovados.
- Testes reprovados.
- Testes não executados.
- Testes inconclusivos.
- Limitações do ambiente.

Alterações relevantes devem considerar a execução de testes de regressão.

O projeto utiliza avaliações manuais. A introdução de uma infraestrutura automatizada deve ser discutida previamente.

## Padrão de mensagens de commit

Recomenda-se utilizar mensagens de commit inspiradas no padrão Conventional Commits.

| Prefixo | Finalidade |
|---------|------------|
| `feat` | Adição de funcionalidades. |
| `fix` | Correção de problemas. |
| `docs` | Alterações na documentação. |
| `refactor` | Reorganização sem alteração intencional de comportamento. |
| `test` | Adição ou modificação de avaliações. |
| `style` | Alterações exclusivamente de formatação. |
| `chore` | Tarefas gerais de manutenção. |
| `perf` | Melhorias de desempenho ou eficiência. |

Exemplos:

```text
feat: add new content creation strategies
fix: correct script approval workflow
docs: update Claude Code installation guide
test: add orchestration regression cases
refactor: reorganize shared skill instructions
style: improve Markdown formatting
chore: update repository documentation
```

As mensagens devem ser claras, objetivas e relacionadas às alterações realizadas.

## Relato de problemas

Problemas podem ser relatados por meio da seção Issues do GitHub:

[Issues do projeto](https://github.com/ArnaldoProg/agente-de-ideias-para-conteudo/issues)

Ao relatar um problema, inclua, quando possível:

- Descrição do problema.
- Plataforma utilizada.
- Modelo de inteligência artificial utilizado.
- Versão ou commit do projeto.
- Contexto da execução.
- Solicitação apresentada ao agente.
- Comportamento observado.
- Comportamento esperado.
- Etapas para reproduzir o problema.
- Mensagens de erro.
- Evidências relevantes.
- Limitações identificadas.

Não inclua informações pessoais, credenciais, tokens de acesso, chaves de API ou outros dados confidenciais.

## Sugestões de funcionalidades

Sugestões de novas funcionalidades devem apresentar:

- Descrição da proposta.
- Problema ou necessidade identificada.
- Objetivo da funcionalidade.
- Benefícios esperados.
- Componentes potencialmente afetados.
- Impactos sobre os workflows.
- Impactos sobre as Skills.
- Possíveis limitações.
- Exemplos de utilização.

Funcionalidades que modifiquem substancialmente a arquitetura devem ser discutidas antes de sua implementação.

## Critérios para revisão de contribuições

Durante a revisão, poderão ser considerados:

- Relevância da contribuição.
- Clareza das alterações.
- Qualidade da documentação.
- Consistência com a arquitetura.
- Preservação das responsabilidades.
- Preservação das condições de aprovação.
- Compatibilidade entre plataformas.
- Resultados das avaliações.
- Impactos sobre comportamentos existentes.
- Facilidade de manutenção.
- Segurança e integridade das informações.

Uma contribuição poderá receber solicitações de ajustes antes de sua aprovação.

A abertura de um Pull Request não garante sua incorporação ao projeto.

## Checklist antes de abrir um Pull Request

- [ ] Consultei as instruções e os workflows relacionados.
- [ ] Preservei a arquitetura do projeto.
- [ ] Preservei as responsabilidades das Skills.
- [ ] Respeitei as condições de aprovação.
- [ ] Mantive a consistência da documentação.
- [ ] Verifiquei os caminhos e links internos.
- [ ] Revisei a formatação Markdown.
- [ ] Executei as avaliações aplicáveis ou informei por que não foi possível executá-las.
- [ ] Registrei os resultados reais das avaliações realizadas.
- [ ] Identifiquei as limitações existentes.
- [ ] Atualizei os documentos relacionados, quando necessário.
- [ ] Não incluí informações confidenciais.
- [ ] Descrevi adequadamente as alterações realizadas.

## Licença

As contribuições incorporadas ao projeto serão disponibilizadas sob os termos da licença MIT.

Ao enviar uma contribuição, certifique-se de possuir os direitos necessários para disponibilizar o conteúdo sob essa licença.

Não inclua materiais de terceiros que possuam restrições incompatíveis com a licença do projeto.

Consulte o arquivo [LICENSE](LICENSE) para obter mais informações.

## Considerações finais

Todas as contribuições devem buscar melhorar o projeto de maneira organizada, transparente e consistente.

A preservação da arquitetura, da qualidade das instruções, da integridade das informações e da experiência do usuário deve permanecer como prioridade durante o desenvolvimento e a manutenção do agente.
