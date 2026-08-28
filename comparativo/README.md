# Comparativo: a mesma tarefa, sem e com marmita

<p align="center"><img src="../assets/comparativo.png" alt="Três pares de barras comparando tokens enviados sem e com marmita: sessão de 40 mensagens (1,55 M contra 0,65 M, −58%), documento de 40 páginas colado contra apontado (1,20 M contra 0,03 M, −98%) e conselho sem número contra 3 agentes mais juiz (2,00 M contra 0,18 M, −91%)" width="900"></p>

**O que este gráfico é:** aritmética. Token não tem mistério: é o que vai pro servidor a cada mensagem. Dá pra contar no papel, e é isso que está aqui, com as premissas abertas abaixo. **O que ele não é:** fatura. Preço por token muda por modelo e por fornecedor; a proporção entre as barras não muda.

## As premissas

| Cenário | Sem marmita | Com marmita |
|---|---|---|
| **Sessão de 40 mensagens.** Contexto inicial de 8 mil tokens (a página de Contexto + índice); cada troca (pergunta + resposta) soma 1,5 mil ao contexto | um chat só, nunca compactado: a mensagem 40 reenvia tudo o que veio antes. Soma das 40: **1,55 M** | sessão nova por assunto a cada 10 mensagens, cada uma partindo dos mesmos 8 mil. Soma: **0,65 M** (−58%) |
| **Documento de 40 páginas (~30 mil tokens)** na mesma sessão de 40 mensagens | colado no chat na mensagem 1: fica no contexto e é reenviado 40 vezes. **1,20 M** só dele | apontado pelo nome; a IA lê uma vez. **0,03 M** (−98%) |
| **Conselho pra uma decisão**, ~40 mil tokens por agente (contexto + parecer) | "roda um conselho" sem número: a IA escolhe 50 agentes. **2,00 M** | 3 agentes no modelo leve (120 mil) + 1 juiz no forte consolidando (60 mil). **0,18 M** (−91%), e o juiz forte pega o que os leves erram |

O que o gráfico não mostra, de propósito: a diferença de preço entre degraus de modelo (regra 1). Ela é real e grande, mas depende de tabela de fornecedor, e tabela muda. A regra vale sem número: **barato primeiro, forte quando erra e alguém percebe.**

## Um número medido, não estimado

No [Sistema de Saúde 1RG](https://1rg.com.br) (app com assistente ligado a um contexto de saúde), a mudança foi só na forma de mandar o contexto: três blocos com cache (regras + ferramentas com validade de 1 h, contexto vivo com 5 min, hora fora do cache). O custo de uma mensagem com contexto alterado caiu de **R$ 0,34 pra R$ 0,22** (−35%), medição de 27/08/2026 com log de uso por chamada. Mesma resposta, mesma qualidade, um terço a menos.

## Como fazer o seu comparativo

1. Anota por uma semana: quantas sessões, tamanho médio do contexto quando fechou, quantos conselhos e com quantos agentes, quantos arquivos colados inteiros.
2. Refaz a conta com as regras: sessão por assunto, arquivo apontado, conselho com 3.
3. Compara. Se a sua barra laranja não for pelo menos o dobro da azul, você já leva marmita e não sabia.
