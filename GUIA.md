# Guia: as 6 regras, o porquê e o que fazer

Tudo aqui vale pra qualquer IA de chat ou de terminal. Os comandos entre crases são do Claude Code, que é onde eu uso; se a sua ferramenta tiver outro nome pro mesmo botão, é o mesmo botão.

## 1. Modelo certo pra tarefa

**Por quê.** O modelo mais forte custa muitas vezes o preço do mais leve, e pra 80% das tarefas do dia ele não responde melhor, só mais caro. A diferença aparece em decisão difícil, texto que vai pra fora, e julgamento sobre o trabalho dos outros.

**O que fazer.**
- Começa no degrau do meio (Sonnet, hoje). Se errar em algo que importa, sobe um degrau só naquela conversa. Volta depois.
- Tarefa em lote (classificar 200 linhas, extrair dados de 30 PDFs) desce um degrau (Haiku).
- Esforço/raciocínio: deixa no padrão. O modo "máximo" é pra quando você já tentou no padrão e não deu.
- No Claude Code: `/model` troca o modelo da conversa. O seletor de esforço fica ao lado.

**A régua.** Erra e alguém percebe? Sobe. Ninguém percebe? Desce.

## 2. Contexto é o que pesa

**Por quê.** Cada mensagem que você manda reenvia a conversa inteira pro servidor. Uma pergunta de dez palavras numa conversa de duas horas custa duas horas, não dez palavras. É daí que vem a maior parte da conta.

**O que fazer.**
- **Sessão por assunto.** Contrato num chat, financeiro em outro, post em outro. Terminou o assunto, fecha.
- **Compacta quando encher.** No Claude Code, `/compact` resume a conversa e libera espaço; dá pra deixar automático (auto compact). Quando o medidor de contexto passar de 60%, compacta ou abre sessão nova.
- **Aponta, não cola.** "Lê `Contratos/minuta-torduz.md`" custa uma linha. Colar a minuta custa a minuta a cada mensagem até o fim da sessão.
- **Imagem custa.** Uma foto vale centenas de linhas de texto. Manda a imagem quando a imagem é o assunto, não como enfeite.

## 3. Índice antes de conteúdo

**Por quê.** "Antes de responder, leia todo o meu contexto" faz a IA reler a pasta inteira a cada pergunta. É o oposto de economia. Ela precisa de uma página curta sempre, e de um mapa pra achar o resto quando precisar.

**O que fazer.**
- Um arquivo de uma página que a IA lê sempre: quem somos, o que vendemos, como trabalhamos, o que nunca fazemos, projetos vivos. Denso, não longo.
- O resto em arquivos nomeados pelo assunto, linkados a partir dessa página. A IA só abre o que a pergunta pede.
- No manual da IA, a instrução é "leia o Contexto e o índice; busque o resto por nome de arquivo", nunca "leia tudo".

**Teste.** Faz uma pergunta real. Se a IA abriu dez arquivos pra responder uma coisa que estava em um, o índice está ruim.

## 4. Memória em banco, não em prosa

**Por quê.** Decisão guardada em texto corrido só é achada relendo o texto. Guardada num banco com busca, é achada por uma consulta que devolve uma linha. Cem fatos num arquivo de prosa custam o arquivo inteiro toda vez; cem fatos num banco custam a linha que casou com a busca.

**O que fazer.**
- Instala o [saudade](https://github.com/renanburn/saudade): memória que só cresce (append-only), com busca por texto, e com `supersede` pra matar fato que deixou de ser verdade sem apagar a história.
- No manual da IA: "antes de sugerir algo que talvez já foi decidido, consulte a memória". Consulta, não leitura.
- Um fato por linha, com data e autor. Dois fatos numa linha não podem ser superados um sem o outro.

## 5. Conselho com número

**Por quê.** "Roda um conselho pra avaliar isso" sem número deixa a IA escolher, e ela escolhe grande. Cinquenta agentes num assunto que três resolviam é o jeito mais rápido de acabar com a cota do dia.

**O que fazer.**
- Sempre diz **quantos** e **em que modelo**: "3 agentes no modelo leve; um cético, um comercial, um de produção". O cético é obrigatório: é o que mais poupa depois.
- Fan-out leve, julgamento forte: os agentes rodam no degrau do meio; quem consolida e decide roda no forte, uma vez.
- Cresce só se o assunto merecer: começa em 3, vai a 5 ou 7 quando a decisão for grande. Nunca começa em 10.

## 6. Mede antes de reclamar

**Por quê.** Sem medir, todo mundo acha que gastou "na conversa longa", e quase sempre foi noutro lugar: numa imagem, num arquivo colado, num conselho sem número.

**O que fazer.**
- Olha o medidor de contexto antes de mandar a próxima mensagem. No Claude Code ele fica na base da tela; `/context` mostra o que está ocupando espaço e `/cost` o consumo da sessão.
- Uma vez por semana, roda a auditoria de gasto (prompt em [`template/rituais-economia.md`](template/rituais-economia.md)): onde foi o token, o que muda na semana que vem.
- Quando a cota acabar no meio do dia, a pergunta certa não é "como ter mais", é "onde foi".

## Regra canônica: como gravar uma regra nova

Toda vez que descobrir uma regra que vale pra sempre, não repete na conversa: grava no manual. O prompt é curto:

> Nova regra canônica: [a regra]. Grave no manual da IA, na seção de economia, e confirme mostrando a linha.

A IA passa a seguir sem você lembrar. É assim que a marmita cresce: uma linha de cada vez, nunca reescrevendo o que já funciona.
