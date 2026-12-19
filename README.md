# Estudo Guiado

Estude com IA um assunto por vez e publique o que aprendeu como um site.

Você traz a curiosidade. O agente pergunta, propõe a prática e ajuda a organizar.
No fim, fica um documento com o que **você** aprendeu, com as suas palavras.

> **Em construção.** As regras do agente já estão aqui. Os estudos prontos e o
> site chegam nas próximas etapas.

## Como funciona

1. **Explorar:** você conta a sua dúvida, e o agente pergunta até ela ficar clara.
2. **Propor:** a dúvida vira uma pergunta e um roteiro curto.
3. **Aplicar:** você estuda, pratica e responde, um passo por vez.
4. **Arquivar:** com o texto aprovado por você, o estudo é concluído.

## Começo rápido

Você precisa de uma conta no GitHub, do Git, do Node.js 22.23.4 ou mais novo e do
Claude com um plano que inclua o Claude Code.

1. Clique em **Fork** e dê um nome curto à sua cópia, como `meus-estudos`.
2. Instale o OpenSpec na versão usada aqui:

   ```bash
   npm install -g @fission-ai/openspec@2.4.1
   ```

3. Clone o **seu** fork e abra a pasta no Claude.
4. Conte a ele o que você quer aprender:

   ```text
   /openspec-explore quero entender como o computador encontra um site
   ```

O repositório é público, e o seu fork também. Nunca grave senha, telefone,
endereço, documento ou dado de empresa.

## O que há em cada pasta

| Pasta | O que tem |
|---|---|
| `perfil/` | Quem você é, como aprende e a aparência do seu site |
| `estudos/` | Os seus documentos, por categoria |
| `openspec/` | Os estudos abertos, os concluídos e o motor do método |
| `docs/` | As regras do agente e os modelos de documento |
| `site/` | O código do seu site |

## Licença

O código e a configuração estão sob a licença MIT ([LICENSE](LICENSE)). Os textos
e as imagens da Hibex Solutions estão sob a CC BY 4.0
([LICENSE-CONTEUDO.md](LICENSE-CONTEUDO.md)). O que você escreve em `perfil/` e
`estudos/` é seu.

As skills em `.agents/skills/` e `.claude/skills/` são geradas pelo
[OpenSpec](https://github.com/Fission-AI/OpenSpec), da Fission AI, sob a licença
MIT.
