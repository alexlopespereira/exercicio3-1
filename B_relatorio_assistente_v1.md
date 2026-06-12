# Relatório v1 — Operação atual do Seguro-Desemprego pelo canal telefônico

> **Assistente 1 (Gemini).** Resposta ao meta-prompt de `A_meta_prompt.md`.
> Pesquisa da operação AS-IS para sustentar o Service Blueprint.

## Visão geral do serviço

O Seguro-Desemprego é um benefício temporário pago ao trabalhador formal demitido
sem justa causa, instituído pela Lei nº 7.998/1990 e custeado pelo Fundo de Amparo
ao Trabalhador (FAT). O canal telefônico de atendimento é a central **158 ("Alô
Trabalho")**, que o cidadão aciona quando não consegue resolver pelos canais
digitais (app Carteira de Trabalho Digital, portal gov.br / Emprega Brasil) ou
quando tem dúvida sobre o pagamento. A central 158 é operada pela Caixa Econômica
Federal, que também é responsável pelo pagamento do benefício.

## Jornada na ótica do cidadão

1. **Tentativa digital.** Após a demissão, o trabalhador tenta requerer o benefício
   pelo aplicativo Carteira de Trabalho Digital ou pelo portal Emprega Brasil. Se o
   sistema apresenta pendência (vínculo não reconhecido, requerimento indeferido), ele
   recorre ao telefone.
2. **Liga para a central.** Disca o 158, ouve uma gravação de boas-vindas e navega um
   menu de voz (URA) com opções por tema (requerimento, parcelas, dúvidas).
3. **Autenticação.** Informa CPF e/ou número do NIS para que o sistema localize o
   cadastro.
4. **Atendimento humano.** Quando a URA não resolve, a ligação transborda para um
   atendente, que consulta a situação do benefício e orienta o cidadão.
5. **Pagamento.** O benefício é creditado em conta poupança social digital (CAIXA Tem)
   e o trabalhador saca pelo aplicativo ou em terminais.

## Evidências físicas

O cidadão percebe o serviço por: tom de chamada e gravação de abertura; menu de voz
da URA; música de espera; voz do atendente; SMS de confirmação; e as telas do app
CAIXA Tem no momento do saque.

## Normativos

A concessão segue a Lei nº 7.998/1990. O atendimento ao usuário do serviço público,
em tese, observa princípios de qualidade e cortesia.

## Fail points conhecidos

O principal ponto de falha é a **fila de espera**: relatos recorrentes de "todos os
atendentes estão ocupados" e de abandono da ligação após longos minutos em espera.
O menu da URA também é apontado como confuso por parte dos usuários. Quando o
sistema digital está indisponível, o volume de ligações cresce e a fila piora.

## Lacunas declaradas

Não foi possível confirmar com fonte primária qual empresa opera o call center, nem
os parâmetros contratuais de nível de serviço (SLA) do atendimento telefônico.
