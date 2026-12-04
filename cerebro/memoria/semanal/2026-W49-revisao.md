# Revisão semanal 2026-W49 (sexta, 04/12/2026)

Feita pela tarefa agendada do Claude às 11:40 UTC. Fontes: relatório `2026-W49` (gerado localmente às 11:36 UTC,
porque o job de sexta 07:41 ainda não tinha rodado), `execucoes.jsonl`, `data/editais.db`, logs do GitHub Actions,
PRs #1 a #3 e Gmail (7 dias).

## As 3 coisas que precisam do Bruno (ordem de urgência)

1. **A coleta está parada desde 30/11: 4 dias sem editais novos.** 01/12: o GitHub não disparou o job. 02/12: falhou
   em 7 min (`PNCP não respondeu após 6 tentativas`, Concorrência SP, página 12). 03/12: rodou 90 min e foi cortado
   pelo limite do job. 04/12: até 11:36 UTC o job das 06h17 não tinha começado. A base está congelada em 30/11 e os
   editais abertos de eventos/AV já caíram de 320 para 211 só porque ninguém repõe os que encerram.
   O que fazer agora: (i) em Actions → `radar-diario` → *Run workflow* (etapa `tudo`) para tentar uma coleta manual;
   (ii) rodar `diagnostico-rede` para ver se a API do PNCP responde e em quanto tempo (daqui não consigo: a rede desta
   sessão não alcança o pncp.gov.br).
   **O relatório não enxerga essas falhas.** Ele mostra "4 execuções · 0 erros", porque o passo "Salvar base e memória"
   é pulado quando a coleta falha e a linha de erro nunca chega ao repositório. Um timeout não grava nada.
   Com seu ok, abro um PR que mexe no workflow: `if: always()` no passo de salvar e `git pull --rebase` antes do
   `git push`. Esse segundo ajuste resolve outra coisa: o relatório W48 (sexta 27/11) **se perdeu** porque o push foi
   rejeitado. A coleta atrasada tinha acabado de gravar na `main`.
2. **Quarta semana sem nenhum e-mail enviado. A decisão de LGPD continua pendente.** Tabela `envios` com 0 linhas e
   segredos `SMTP_*`/`ASSINANTES_JSON` ainda vazios. A escolha é a mesma das semanas W46 a W48:
   **(a) repositório privado** ou **(b) hash do e-mail em `envios`** (PR de código). Responda "a" ou "b" em qualquer
   PR de revisão. Depois é cadastrar os segredos.
3. **3 PRs de revisão abertos sem resposta (#1, #2, #3) e duas perguntas paradas:** o PR do filtro "evento" (na W48,
   33% dos novos de eventos/AV eram ruído: buffet, marmitex, brinquedos, uniformes, ambulância) e o gatilho externo
   para a coleta sair perto das 06h17 (início nesta semana: 15h59, 14h33, 14h52, 19h35, 03h55 e 08h36 de Brasília).
   Pode fazer o merge ou fechar os PRs antigos. Diga "sim" no que quiser e eu preparo.

## Números da semana

| | W48 (27/11) | W49 (04/12) |
| --- | --- | --- |
| Coletas (7d) · com erro | 7 · 0 | 4 ok · 2 falhas não registradas · 1 dia sem job |
| Eventos/AV abertos | 320 | 211 |
| Eventos/AV novos SP / MG | 51 / 68 | 33 / 17 |
| Software/TI abertos | 349 | 250 |
| Software/TI novos SP / MG | 69 / 43 | 27 / 14 |
| E-mails enviados | 0 | 0 |

Novos por dia (todos os nichos): 76 (27/11) · 80 · 1 · 17 · sem coleta (01, 02, 03 e 04/12).
A queda nos números **não é mercado**. É só a coleta parada. Duração da coleta nos dias que funcionaram: 43, 22, 14 e
29 min. Até 30/11 não houve nada perto do limite de 90 min. O corte de 03/12 sugere que a API do PNCP ficou lenta
ou instável a partir de 02/12.

## Erros de coleta e o que fazer

- 02/12 `RuntimeError` em `pncp.propostas_abertas` (6 tentativas sem resposta). 03/12 timeout de 90 min. 01/12 sem
  disparo do agendador do GitHub. 27/11 push do relatório rejeitado (corrida com a coleta atrasada).
- Próximo passo seguro: coleta manual e diagnóstico (item 1). Se o PNCP continuar instável, a pergunta é se você topa
  um PR de código (sem mexer em workflow) para a coleta salvar o progresso por UF/modalidade e não perder tudo
  quando uma página falha.
- O relatório W49 (gerado aqui às 11:36 UTC) entrou neste PR para não se perder como o W48. Se o bot gravar a própria
  versão na `main` antes do merge, fique com a do bot.

## O que ficou em rascunho / PR

- Gmail: nenhuma resposta de assinante a e-mails "Radar:" (ninguém recebeu nada ainda). Só os avisos do GitHub de
  falha (27/11 e 02/12). **0 rascunhos.**
- `feedback.md`: sem linhas novas, então não há PR de filtro.
- PR desta semana: só esta página (`revisao/2026-W49`).
