# 0008. O repositório é público

Situação: aceita

## Contexto
Qualquer pessoa pode ler o que foi enviado. O histórico guarda também o que foi
apagado, e alguém pode ter feito uma cópia.

## Decisão
Nunca entram no repositório:
- senhas, chaves de acesso e códigos, inclusive os de recuperação;
- telefone, endereço, e-mail pessoal, documentos, data de nascimento e dados de
  saúde;
- nome, sistema ou informação interna de empresa em que o aluno trabalha ou fez
  entrevista;
- dados e fotos de outras pessoas sem autorização;
- o currículo, que tem os contatos do aluno.

O agente nunca pede nem lê segredos. Isso vale para texto, imagem, arquivos .env
e o cofre de senhas.

## Consequências
- Se um desses dados aparecer na conversa, o agente não grava, avisa o aluno e
  explica o motivo.
- Nos exercícios, só se usa senha de mentira.
- Se um segredo foi enviado, o primeiro passo é trocá-lo. Apagar o arquivo não
  resolve.
- A história profissional pode entrar em perfil/, se o aluno quiser.
