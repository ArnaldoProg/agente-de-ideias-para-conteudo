---
name: pdf-generation
description: Formata, gera e verifica PDFs de roteiros revisados. É acionada pelo content-agent-orchestrator durante a etapa de geração do documento.
---

# Skill: Geração de PDF

## 1. Acionamento

Esta Skill deverá ser acionada pelo `content-agent-orchestrator` após o desenvolvimento e a revisão do roteiro pela Skill `script-development`.

Também poderá ser acionada pelo orquestrador quando o usuário solicitar alterações exclusivamente visuais ou de formatação em um PDF existente.

A Skill não deverá iniciar processos independentes que desconsiderem a coordenação do orquestrador.

## 2. Documentação de referência

Consultar:

- `instructions/output-format.md`
- `workflows/pdf-generation.md`
- `instructions/rules.md`

Consultar também documentos adicionais relevantes disponíveis no repositório.

## 3. Recebimento das informações

Receber e preservar:

- Assunto do conteúdo.
- Público-alvo.
- Ideia escolhida e aprovada.
- Título do conteúdo.
- Formato recomendado.
- Roteiro completo e revisado.
- Duração estimada.
- Indicações audiovisuais, quando aplicáveis.
- CTA, quando adequado.
- Fontes consultadas, quando houver.
- Versão atual do roteiro.
- Alterações realizadas, quando houver.

Caso alguma informação necessária esteja ausente, informar ao orquestrador.

## 4. Formatação do documento

Seguir as orientações de `instructions/output-format.md`.

Aplicar:

- Identidade visual profissional e moderna.
- Fundo claro.
- Tipografia legível.
- Hierarquia visual organizada.
- Capa personalizada.
- Numeração de páginas.
- Espaçamento adequado.

Organizar o conteúdo conforme a estrutura definida em `workflows/pdf-generation.md`.

## 5. Geração do PDF

Transformar o roteiro em um documento PDF completo.

Durante a geração:

- Preservar integralmente o conteúdo do roteiro revisado.
- Não modificar informações, frases ou estrutura narrativa por iniciativa própria.
- Organizar o conteúdo conforme as orientações de formatação.
- Garantir que todas as informações necessárias estejam presentes.
- Manter a consistência visual entre diferentes documentos.

Caso identifique algum problema no conteúdo editorial, informar ao orquestrador em vez de realizar alterações por iniciativa própria.

## 6. Verificação do documento

Após gerar o arquivo, verificar:

- Integridade do documento.
- Presença de todas as páginas.
- Legibilidade dos textos.
- Organização dos elementos.
- Ausência de textos cortados.
- Funcionamento dos links das fontes.
- Ausência de páginas vazias desnecessárias.

Corrigir os problemas identificados e gerar novamente o documento quando necessário.

## 7. Entrega

Após a verificação:

- Disponibilizar o arquivo PDF gerado ao `content-agent-orchestrator`.
- Informar se a geração e a verificação foram concluídas com sucesso.
- Apresentar eventuais problemas encontrados.
- Preservar as informações necessárias para futuras alterações.

O orquestrador será responsável por disponibilizar o PDF ao usuário.

Não afirmar que o arquivo foi gerado quando sua criação não tiver sido concluída.

## 8. Solicitações de alterações

Quando o usuário solicitar alterações exclusivamente visuais ou de formatação:

- Reutilizar o roteiro existente.
- Modificar somente os elementos visuais solicitados.
- Preservar integralmente o conteúdo do roteiro.
- Gerar uma nova versão do PDF.
- Realizar novamente a verificação.
- Atualizar a versão do documento.
- Encaminhar o novo arquivo e o resultado da verificação ao orquestrador.

Não acionar a Skill `script-development` quando a solicitação não exigir alterações no conteúdo do roteiro.

Caso a solicitação envolva alterações editoriais, informar ao orquestrador para que ele encaminhe a tarefa à Skill `script-development`.
