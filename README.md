<p align="center">
  <img src="assets/hero.png" alt="Em pixel art, um prato de restaurante quase vazio com uma conta comprida e moedas voando embora, uma seta pontilhada, e do outro lado uma marmita de alumínio aberta e cheia: arroz, feijão, ovo frito, farofa, salada e laranja, com moedas guardadas ao lado" width="820">
</p>

<h1 align="center">marmita</h1>

<p align="center">
  Kit pra gastar menos token com IA sem ficar mais burro: modelo certo, contexto enxuto, memória em banco, conselho com número.
</p>

<p align="center">
  <strong>Marmita é a comida boa que você leva de casa pra não pagar restaurante todo dia. Aqui é a mesma coisa, com token.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/licen%C3%A7a-MIT-blue" alt="Licença MIT">
  <img src="https://img.shields.io/badge/pt--BR-009c3b" alt="pt-BR">
  <a href="https://github.com/renanburn/saudade"><img src="https://img.shields.io/badge/mem%C3%B3ria%20com-saudade-f9a825" alt="Memória com saudade"></a>
  <a href="https://github.com/renanburn/gororoba"><img src="https://img.shields.io/badge/voz%20com-gororoba%20%2B%20tempero-8a6f52" alt="Voz com gororoba e tempero"></a>
</p>

---

**marmita** é o que sobra no fim do mês quando você para de pagar restaurante. Com IA é igual: a conta não vem da pergunta, vem do que você manda junto com ela. Contexto inteiro reenviado a cada mensagem, modelo pesado pra tarefa boba, arquivo colado inteiro quando bastava o nome, conselho de 50 agentes quando 3 resolviam.

Aqui você não recebe um truque de prompt. Recebe seis regras, um bloco pra colar no manual da sua IA e quatro rituais. Foi o que fez a conta de uma operação com seis frentes caber num plano só.

**Não é jailbreak, nem "prompt mágico", nem cortar qualidade onde qualidade importa.** É parar de pagar caro pelo que não precisava ser caro.

## Pra onde o token vai

| Ralo | O que acontece | Quanto pesa |
|---|---|---|
| **Contexto reenviado** | cada mensagem manda a conversa inteira de novo pro servidor | o maior de todos: numa sessão longa, 80% da conta |
| **Modelo pesado em tarefa boba** | o modelo mais forte lendo uma tabela, renomeando arquivo, resumindo pauta | você paga o preço da Ferrari pra ir na padaria |
| **Arquivo inteiro colado** | 40 páginas no chat quando a IA precisava de 2 linhas | e ele fica lá, reenviado a cada pergunta |
| **Conselho sem número** | "roda um conselho" sem dizer quantos agentes nem que modelo | a IA escolhe o máximo, e o estoque some numa pergunta |
| **Sessão que nunca acaba** | um chat só pra tudo, desde segunda | contexto cheio, respostas piores e mais caras |
| **"Modo máximo" ligado por padrão** | esforço/ultra ativado por curiosidade | delícia de ver pensando; caro de manter |

## As 6 regras

| # | Regra | Numa frase |
|---|---|---|
| 1 | **Modelo certo pra tarefa** | barato primeiro; sobe de nível só quando erra e alguém percebe |
| 2 | **Contexto é o que pesa** | compacta quando encher, sessão nova por assunto, aponta o arquivo em vez de colar |
| 3 | **Índice antes de conteúdo** | uma página que a IA lê sempre; o resto ela busca por nome quando precisar |
| 4 | **Memória em banco, não em prosa** | fato guardado numa base pesquisável devolve uma linha, não o arquivo inteiro. É o [saudade](https://github.com/renanburn/saudade) |
| 5 | **Conselho com número** | "3 agentes, modelo leve, um deles cético". Sempre com número, sempre com modelo |
| 6 | **Mede antes de reclamar** | olha o tamanho do contexto e o consumo antes de mandar a próxima. O que não se mede, não se corta |

O detalhe de cada uma, com o porquê e o que fazer, está no [`GUIA.md`](GUIA.md). As travas que impedem a economia de virar burrice estão em [`principios/`](principios/).

## Quanto poupa

<p align="center"><img src="assets/comparativo.png" alt="Três pares de barras comparando tokens enviados sem e com marmita: sessão longa −58%, documento colado −98%, conselho sem número −91%" width="900"></p>

Aritmética, não fatura: as premissas estão em [`comparativo/README.md`](comparativo/README.md), junto com um número medido de verdade (−35% por mensagem só trocando a forma de mandar o contexto).

## Instala em 3 passos

1. **Cola o bloco no manual da sua IA.** O [`template/bloco-instrucoes.md`](template/bloco-instrucoes.md) é um trecho curto pra entrar no arquivo que a IA lê antes de responder (o seu `CLAUDE.md`, `Instruções.md`, o nome que você deu). A partir dali ela mesma segue as regras.
2. **Instala o saudade.** Memória que só cresce, com busca, que devolve o fato e não o arquivo. É a regra 4 rodando sozinha: [github.com/renanburn/saudade](https://github.com/renanburn/saudade).
3. **Adota os rituais.** O [`template/rituais-economia.md`](template/rituais-economia.md) tem quatro prompts prontos: abre a sessão, fecha a sessão, conselho enxuto e auditoria de gasto. Copia, cola, ajusta pra sua língua.

## A escada de modelos

Toda casa de IA tem uma escada. Na da Anthropic, hoje:

| Degrau | Serve pra | Não serve pra |
|---|---|---|
| **Haiku** | coisa simples e repetitiva: classificar, extrair, renomear, responder o óbvio | raciocínio longo, texto que vai pra fora |
| **Sonnet** | o dia a dia: pesquisar, resumir, rascunhar, rodar agentes em paralelo, a maior parte de tudo | a decisão difícil, o texto final que carrega a marca |
| **Opus** | o pesado: arquitetura, contrato, texto que vai pra fora, julgar o que os outros fizeram | tarefa mecânica em lote |
| **O mais forte da casa** | quando o de cima errou e alguém percebeu | tudo o mais. Não é o padrão, é a exceção |

A regra do fan-out: **o trabalho braçal em paralelo roda no degrau leve; o julgamento e a síntese, no forte.** Dez agentes leves e um juiz forte custam menos que dois agentes fortes, e erram menos.

## O combo

O [gororoba](https://github.com/renanburn/gororoba) tira o slop do texto. O [tempero](https://github.com/renanburn/tempero) põe a sua voz. O [saudade](https://github.com/renanburn/saudade) guarda o que a empresa decidiu. O [sobrinho](https://github.com/renanburn/sobrinho) desenha com a cara da sua marca. A **marmita** faz tudo isso caber na conta.

## Licença

MIT. Copia, adapta, usa na sua empresa. Se melhorar uma regra, abre um PR: [`CONTRIBUINDO.md`](CONTRIBUINDO.md).
