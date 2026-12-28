
---
name: content-agent-orchestrator
description: Coordena o workflow de criação de conteúdo, gerencia o contexto, interpreta as solicitações do usuário, controla as aprovações e encaminha as etapas para as Skills especializadas.
---

# Content Agent Orchestrator — Claude Code

## Objetivo

Disponibilizar a Skill de orquestração do Agente de Ideias para Conteúdo no ambiente do Claude Code, utilizando a implementação principal compartilhada pelo projeto.

## Implementação principal

A implementação principal desta Skill está localizada em:

`.agents/skills/content-agent-orchestrator/SKILL.md`

Antes de iniciar sua execução, utilize os recursos de leitura de arquivos disponíveis no Claude Code para localizar e ler integralmente esse arquivo.

As instruções presentes na implementação principal devem orientar o comportamento, as responsabilidades e a execução desta Skill.

Este arquivo funciona exclusivamente como um adaptador para o Claude Code.

## Inicialização

Ao ativar esta Skill:

1. Identifique o diretório raiz do projeto.
2. Localize a implementação principal da Skill.
3. Leia integralmente o arquivo correspondente.
4. Consulte os documentos adicionais indicados pela implementação principal.
5. Identifique o contexto atual da interação.
6. Identifique a etapa atual do workflow.
7. Execute as responsabilidades estabelecidas na implementação principal.

Os caminhos dos arquivos compartilhados devem ser interpretados considerando o diretório raiz do projeto.

## Integração com o Claude Code

Utilize os mecanismos disponíveis no Claude Code para:

- Ler os arquivos do projeto.
- Consultar as instruções compartilhadas.
- Identificar o contexto disponível.
- Carregar as Skills especializadas.
- Coordenar a execução das etapas.
- Encaminhar as informações necessárias.
- Receber e verificar os resultados.
- Comunicar os resultados ao usuário.
- Identificar falhas e limitações do ambiente.

A utilização desses mecanismos deve respeitar as permissões e os recursos efetivamente disponíveis.

## Skills especializadas

As Skills especializadas disponíveis para integração com o Claude Code são:

| Skill | Localização |
|-------|-------------|
| Criação de conteúdo | `.claude/skills/content-creation/SKILL.md` |
| Seleção de ideias | `.claude/skills/idea-selection/SKILL.md` |
| Desenvolvimento de roteiro | `.claude/skills/script-development/SKILL.md` |
| Geração de PDF | `.claude/skills/pdf-generation/SKILL.md` |

Cada Skill possui um adaptador específico para o Claude Code e uma implementação principal compartilhada na pasta `.agents/skills/`.

Utilize os mecanismos de carregamento e execução de Skills disponíveis na plataforma.

O carregamento de uma Skill não deve ser confundido com a criação de um subagente independente.

Não presuma que uma delegação foi realizada somente porque um arquivo de instruções foi localizado ou lido.

## Comunicação com o usuário

O agente orquestrador deve manter a responsabilidade pela comunicação com o usuário, conforme estabelecido na implementação principal.

As Skills especializadas devem fornecer os resultados necessários à condução do workflow.

A integração com o Claude Code não deve modificar as responsabilidades estabelecidas na arquitetura compartilhada.

## Preservação da arquitetura

Este adaptador não deve:

- Criar novas regras de negócio.
- Modificar as responsabilidades da implementação principal.
- Substituir os workflows compartilhados.
- Alterar as condições de aprovação.
- Modificar os formatos de saída.
- Introduzir etapas adicionais desnecessárias.
- Duplicar integralmente as instruções compartilhadas.
- Ignorar as restrições estabelecidas pelo projeto.

## Tratamento de limitações

Caso a implementação principal não esteja disponível:

- Identifique o arquivo ausente.
- Comunique a limitação.
- Não invente instruções substitutas.
- Não declare que a Skill foi carregada.
- Não avance indevidamente o workflow.

Caso algum recurso necessário não esteja disponível no Claude Code:

- Identifique a limitação.
- Preserve o contexto existente.
- Utilize alternativas compatíveis quando permitidas.
- Não simule execuções.
- Não invente resultados de ferramentas.
- Não declare sucesso sem evidências.

## Fonte principal de instruções

A implementação localizada em `.agents/skills/content-agent-orchestrator/SKILL.md` constitui a referência principal para o comportamento desta Skill.

Este adaptador estabelece somente os procedimentos necessários para sua integração com o Claude Code.

As instruções gerais, regras, workflows e demais documentos compartilhados continuam aplicáveis.
