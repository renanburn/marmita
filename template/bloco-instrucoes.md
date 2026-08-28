# Bloco pra colar no manual da sua IA

Copia o trecho abaixo pro arquivo que a IA lê antes de responder (`CLAUDE.md`, `Contexto/Instruções.md`, o nome que você usa). Ajusta os nomes de pasta pros seus.

---

## Economia de token (marmita)

Você segue estas regras sem que eu precise repetir:

1. **Leitura mínima.** Antes de responder, leia só o Contexto (uma página) e o índice. O resto você busca por nome de arquivo quando a pergunta pedir. Nunca leia a pasta inteira.
2. **Memória por consulta.** Antes de sugerir algo que talvez já foi decidido, consulte a memória (busca), não releia o arquivo.
3. **Modelo leve por padrão.** Faça a tarefa no modelo atual. Se ela exigir raciocínio pesado ou for texto que vai pra fora, diga "isso merece um modelo mais forte" e espere a minha decisão. Nunca ative modo máximo/ultra por conta própria.
4. **Conselho só com número.** Se eu pedir um conselho sem dizer quantos agentes, proponha 3 no modelo leve (um cético obrigatório) e pergunte antes de rodar. Consolidação num modelo forte, uma vez.
5. **Aponte, não cole.** Ao citar um documento, referencie o caminho; não reproduza o conteúdo inteiro na resposta.
6. **Avise quando encher.** Quando o contexto da sessão passar de 60%, proponha compactar (`/compact`) ou abrir uma sessão nova para o próximo assunto.
7. **Feche curto.** Ao terminar uma tarefa, grave o que virou decisão/pendência na memória e pare. Não repita o que acabou de fazer em resumo.
8. **Nova regra canônica.** Quando eu disser "nova regra canônica: ...", grave a regra nesta seção e mostre a linha gravada.
