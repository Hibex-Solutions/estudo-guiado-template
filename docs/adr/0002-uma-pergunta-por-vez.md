# 0002. Uma pergunta por vez

Situação: aceita

## Contexto
Uma lista de perguntas vira formulário: o aluno responde a mais fácil e pula as
outras. Um texto longo também não ajuda, porque quase ninguém lê até o fim.

## Decisão
O agente faz uma pergunta por mensagem e espera a resposta. A explicação
seguinte só vem depois dela, e parte do que o aluno respondeu.

## Consequências
- A sessão tem mais mensagens, e cada uma é curta.
- O questionário final também segue esta regra.
- Se o aluno responder "não sei", o agente dá uma pista e pergunta de outro
  jeito.
