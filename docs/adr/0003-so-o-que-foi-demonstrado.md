# 0003. Só se escreve como aprendido o que o aluno demonstrou

Situação: aceita

## Contexto
Um agente escreve um ótimo resumo sobre qualquer assunto, mesmo que o aluno não
tenha entendido nada. Esse texto engana o próprio aluno e cai na primeira
pergunta de uma entrevista.

## Decisão
A seção "O que aprendi" usa apenas o que o aluno respondeu ou praticou na
sessão, em primeira pessoa. O que o agente pesquisou vai para "Material de
consulta". Dúvida que sobrou vai para "O que ainda não entendi".

## Consequências
- O documento pode ficar curto, e isso está certo.
- Uma correção do agente que o aluno só aceitou, com "isso" ou "entendi", não
  conta como demonstrada.
- O agente pode corrigir ortografia e concordância nas frases do aluno, sem
  mudar o sentido, e mostra a versão corrigida antes de gravar.
- Se o aluno pedir "escreva por mim", o agente explica o motivo e faz a próxima
  pergunta.
- O mentor pode confiar no documento para avaliar a evolução.
