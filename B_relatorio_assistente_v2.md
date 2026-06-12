# Relatório v2 — Operação atual do Seguro-Desemprego pelo canal telefônico

> **Assistente 1 (Gemini), revisão pós-auditoria.** Abordo **cada** falha apontada
> em `B_relatorio_auditoria_v1.md`, escolhendo para cada uma: **(a) corrigir**,
> **(b) defender** ou **(c) deixar em aberto**. As marcações `[a]/[b]/[c]` indicam o
> tratamento.

## Tratamento das falhas da audit_v1

**Falha 1 (erro factual 158/Caixa) — [a] CORRIGIDO.** Reescrevo a atribuição: o
**158 "Alô Trabalho"** é a central do **MTE**, sob a **Ouvidoria-Geral do
Ministério**, voltada à **concessão e informação**; o **pagamento** é tratado pela
**Caixa** por central própria (**0800 726 0207**). São **dois donos de canal
distintos** — a fusão da v1 foi um erro e está removida de todo o texto.

**Falha 2 (handoff MTE→Caixa omitido) — [a] CORRIGIDO.** Insiro o handoff como etapa
explícita de backstage: o cidadão atendido no 158 é orientado a procurar a Caixa
(0800) para pagamento, **sem transferência automática nem prontuário compartilhado**.
O fail point "**MTE liberou, Caixa não recebeu**" passa a ser tratado como o ponto
de falha central do serviço.

**Falha 3 (upstream ausente) — [a] CORRIGIDO.** Acrescento a origem do dado:
**empregador → e-Social → Dataprev (CNIS/CAGED/BGSD) → habilitação no MTE**. A
ligação é **consequência** de uma notificação/indeferimento gerado a montante, não
uma demanda espontânea.

**Falha 4 (normativos fracos) — [a] CORRIGIDO** (parcialmente **[c]**). Adiciono a
**Lei 13.460/2017** (Código de Defesa do Usuário) e as **resoluções do CODEFAT**
sobre concessão/habilitação. **[c] Em aberto:** a numeração exata da resolução
vigente do CODEFAT que disciplina o canal telefônico não foi confirmada com fonte
primária; registro como pendência.

**Falha 5 (fail points rasos) — [a] CORRIGIDO.** Expando para cinco fail points:
fila/abandono, menu confuso, **handoff 158→Caixa**, **base de validação fora do ar
(Dataprev/BGSD)** e **beco-sem-saída URA→presencial (SINE/SRTE)**.

## Jornada AS-IS revisada (ótica do cidadão)

1. **Origem do dado (backstage/upstream).** Empregador lança a dispensa no e-Social;
   Dataprev cruza CNIS/CAGED e gera o BGSD; o MTE habilita ou indefere. *(novo)*
2. **Tentativa digital → falha.** App Carteira de Trabalho Digital / Emprega Brasil
   acusa pendência. Evidência física: tela de erro/pendência.
3. **Liga para o 158 (MTE).** Gravação de boas-vindas + URA "Alô Trabalho".
   Evidência: menu de voz; música de espera.
4. **Autenticação.** Informa CPF/NIS; a URA consulta a base. **Fail point:** base
   fora do ar trava a etapa.
5. **Atendente humano 158.** Transbordo; orienta sobre concessão. **Fail point:**
   fila > 20 min e abandono.
6. **Handoff → Caixa 0800 (pagamento).** O cidadão liga para outra central.
   **Fail point central:** "MTE liberou, Caixa não recebeu". *(novo)*
7. **Saque / contestação.** Crédito em poupança social digital (CAIXA Tem); saque ou
   bloqueio. **Fail point:** crédito bloqueado.
8. **Recurso presencial.** URA empurra para SINE/SRTE sem agendamento. **Fail
   point:** beco-sem-saída → nova fila.

## Processos de suporte (agora explícitos)

Telefonia/STFC; URA/IVR; sistemas de retaguarda (CNIS, CAGED, BGSD via Dataprev);
dimensionamento da força de trabalho; e o eventual contrato de BPO do call center —
ainda **[c] não confirmado** (mantenho a lacuna da v1).
