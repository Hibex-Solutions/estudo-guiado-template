# 0010. O site é Astro com Pagefind

Situação: aceita

## Contexto
O site precisa publicar textos em Markdown, ter busca e não custar nada ao
aluno. Também precisa mudar de aparência sem que alguém refaça as páginas.

## Decisão
O Astro lê os documentos, confere os campos do topo e monta páginas estáticas. O
Pagefind cria a busca a partir das páginas prontas, sem servidor. As cores, as
letras, os cantos e o movimento ficam em variáveis de tema.

## Consequências
- Um estudo novo vira página sem alteração de código.
- Campo obrigatório ausente ou inválido interrompe a publicação, e o site
  anterior continua no ar.
- A busca só funciona depois da montagem, com "npm run build".
- Página nova usa as variáveis de tema, e nunca uma cor escrita à mão.
