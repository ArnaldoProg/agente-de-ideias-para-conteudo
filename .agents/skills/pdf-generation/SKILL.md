---
name: pdf-generation
description: Formata, gera, verifica e entrega arquivos PDF contendo roteiros de conteúdo aprovados e revisados.
---

# Skill: Geração de PDF

## 1. Acionamento

Esta Skill deverá ser acionada após o desenvolvimento e a revisão do roteiro pela Skill `script-development`.

Também poderá ser acionada novamente quando o usuário solicitar alterações exclusivamente visuais ou de formatação em um PDF existente.

## 2. Documentação de referência

Consultar:

- `instructions/output-format.md`
- `workflows/pdf-generation.md`
- `instructions/rules.md`

Consultar também documentos adicionais relevantes disponíveis no repositório.

## 3. Recebimento das informações

Receber:

- Assunto do conteúdo.
- Público-alvo.
- Ideia escolhida.
- Roteiro completo e revisado.
- Duração estimada.
- Indicações audiovisuais, quando aplicáveis.
- Fontes consultadas, quando houver.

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

Garantir que todas as informações necessárias estejam presentes e corretamente organizadas.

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

- Disponibilizar o PDF ao usuário.
- Apresentar uma breve descrição do documento.
- Informar que o arquivo está pronto para utilização.
- Perguntar se o usuário deseja solicitar alterações.

Não afirmar que o arquivo foi gerado quando sua criação não tiver sido concluída.

## 8. Solicitações de alterações

Quando o usuário solicitar alterações exclusivamente visuais ou de formatação:

- Reutilizar o roteiro existente.
- Modificar somente os elementos solicitados.
- Preservar o conteúdo do roteiro.
- Gerar uma nova versão do PDF.
- Verificar novamente o documento.

Não acionar a Skill `script-development` quando a solicitação não exigir alterações no conteúdo do roteiro.
