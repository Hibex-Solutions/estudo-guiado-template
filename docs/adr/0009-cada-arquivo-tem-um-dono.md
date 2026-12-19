# 0009. Cada arquivo tem um dono

Situação: aceita

## Contexto
O aluno trabalha em um fork e recebe novidades da Hibex por "Sync fork". Se os
dois lados mudam o mesmo arquivo, aparece um conflito, difícil para quem está
começando.

## Decisão
Os arquivos da Hibex e os do aluno não se misturam:
- Da Hibex: AGENTS.md, CLAUDE.md, docs/, skills, openspec/config.yaml,
  openspec/schemas/ e o código em site/. Só mudam com uma versão nova.
- Da Hibex para o aluno: os estudos prontos em openspec/changes/ e as categorias
  iniciais. O aluno usa e completa. Depois do lançamento, a Hibex só acrescenta:
  uma correção chega como estudo novo.
- Do aluno: perfil/, os documentos em estudos/, os estudos que ele cria e os que
  ele conclui, em openspec/changes/archive/. A Hibex não altera.

## Consequências
- O agente não altera os arquivos da Hibex, mesmo para uma melhoria pequena.
- A aparência do site muda em perfil/aparencia.md, sem mexer em site/.
- Uma mudança maior em site/ só acontece a pedido do aluno. Antes, o agente
  avisa que ela pode causar conflito em uma atualização futura.
