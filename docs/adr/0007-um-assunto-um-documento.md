# 0007. Um assunto, um documento

Situação: aceita

## Contexto
Se cada revisão cria um arquivo novo, a base se enche de textos parecidos, e o
aluno não sabe qual vale.

## Decisão
Cada assunto tem um só documento em estudos/. Rever um assunto abre um novo
estudo no OpenSpec, mas atualiza o documento que já existe.

## Consequências
- Antes de propor, o agente procura o assunto em estudos/. Se encontrar, mostra
  o documento e pergunta o que o aluno quer atualizar.
- O que o aluno já tinha aprendido continua no texto, e o campo "atualizado"
  muda.
- As versões anteriores ficam no histórico do Git e mostram a evolução.
