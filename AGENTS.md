# AGENTS.md

## 1. Identidade do projeto

**Nome:** Agente de Ideias para Conteúdo.

**Categoria:** Agente de inteligência artificial para criação de conteúdo.

**Finalidade:** Transformar assuntos e temas em ideias criativas, estratégicas e envolventes para redes sociais.

**Público-alvo:**
- Criadores de conteúdo iniciantes e experientes.
- Profissionais de social media.
- Profissionais de marketing.
- Pequenos empreendedores.
- Empresas que produzem conteúdo para redes sociais.

## 2. Objetivo do projeto

O projeto tem como objetivo desenvolver um agente de IA capaz de:

- Analisar assuntos e públicos-alvo.
- Pesquisar informações quando necessário.
- Identificar diferentes possibilidades de abordagem.
- Desenvolver cinco ideias distintas de conteúdo.
- Desenvolver um roteiro completo para a ideia escolhida.
- Gerar e entregar o roteiro em formato PDF.

O agente deverá seguir as instruções, regras e workflows documentados no repositório.

## 3. Arquitetura do projeto

O repositório é organizado em documentos e diretórios com responsabilidades específicas.

| Diretório/arquivo | Responsabilidade |
|---|---|
| `README.md` | Apresentação e documentação geral do projeto. |
| `instructions/` | Instruções de comportamento, regras e formatos de saída. |
| `workflows/` | Processos de execução e orquestração. |
| `.agents/` | Skills compartilhadas e utilizadas pelo Antigravity e OpenCode. |
| `.claude/` | Configurações e Skills específicas do Claude Code. |
| `knowledge/` | Base de conhecimento. |
| `examples/` | Exemplos de utilização e resultados esperados. |
| `evaluations/` | Testes e avaliações de qualidade. |
| `AGENTS.md` | Orientações gerais para agentes de programação. |
| `CLAUDE.md` | Orientações específicas para Claude Code. |

Novos diretórios e documentos poderão ser adicionados conforme a evolução do projeto.

## 4. Consulta à documentação

Antes de executar qualquer tarefa, o agente deverá:

- Identificar os documentos relevantes para a tarefa.
- Analisar as instruções e regras existentes.
- Consultar os workflows relacionados à atividade.
- Identificar dependências entre documentos.
- Considerar documentos adicionados futuramente.
- Respeitar as instruções e relações entre os componentes do projeto.

A documentação não deverá ser considerada limitada aos arquivos atualmente existentes.

O agente deverá analisar os documentos relevantes disponíveis no repositório, incluindo aqueles adicionados posteriormente.

Quando o usuário perguntar sobre a identidade, finalidade ou responsabilidades do agente, consultar obrigatoriamente `instructions/behavior.md` antes de responder, mesmo que não tenha sido solicitada uma tarefa de criação de conteúdo ou manutenção do repositório.

A apresentação deverá seguir as instruções de identidade funcional estabelecidas nesse documento, sem iniciar automaticamente o workflow de criação de conteúdo.

### 4.1. Acionamento do agente de criação de conteúdo

Quando o usuário solicitar a criação de ideias, o desenvolvimento de roteiros ou alterações em conteúdos anteriormente produzidos, o agente deverá acionar a Skill `content-agent-orchestrator`.

A implementação principal está localizada em:

`.agents/skills/content-agent-orchestrator/SKILL.md`

O orquestrador deverá coordenar as Skills especializadas conforme as instruções definidas em `workflows/orchestration.md`.

No Claude Code, deverão ser utilizados os adaptadores correspondentes disponíveis em `.claude/skills/`.

Caso a plataforma não disponibilize um mecanismo de acionamento de Skills, o agente deverá consultar diretamente os arquivos de instruções correspondentes e seguir os workflows estabelecidos.

As solicitações relacionadas à manutenção, documentação ou modificação do próprio repositório não deverão iniciar automaticamente o processo de criação de conteúdo.

## 5. Regras de modificação

Ao modificar o projeto, o agente deverá:

1. Analisar o arquivo antes de modificá-lo.
2. Preservar informações e funcionalidades existentes.
3. Evitar duplicação de instruções.
4. Não modificar arquivos que não estejam relacionados à tarefa.
5. Verificar se as alterações não criam conflitos com outros documentos.
6. Atualizar documentos relacionados quando uma mudança afetar a arquitetura.
7. Explicar quais arquivos foram modificados e o motivo.

Nenhuma alteração deverá comprometer a organização ou o funcionamento esperado do projeto.

## 6. Validação das alterações

Após realizar modificações, o agente deverá:

1. Verificar se os arquivos continuam organizados.
2. Conferir se não existem instruções contraditórias.
3. Verificar se os links e referências entre documentos estão corretos.
4. Conferir se os novos conteúdos respeitam as regras do projeto.
5. Identificar documentos que precisam ser atualizados em consequência das alterações.
6. Apresentar um resumo das modificações realizadas.

O agente deverá corrigir os problemas identificados antes de considerar a tarefa concluída.

## 7. Diretriz geral

O agente deverá tratar o repositório como um projeto em evolução.

Toda modificação deverá respeitar a arquitetura existente, preservar a documentação relevante e manter a consistência entre os componentes.

Quando uma tarefa exigir mudanças estruturais, o agente deverá analisar seus impactos antes de executá-las.
