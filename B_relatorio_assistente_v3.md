# Relatório v3 (final) — Operação atual do Seguro-Desemprego pelo canal telefônico

> **Assistente 1 (Gemini), versão final.** Cada *delta* abaixo cita o **gatilho da
> `B_relatorio_auditoria_v2.md`** que o motivou. Esta é a matéria-prima do Service
> Blueprint AS-IS (Parte C).

## Deltas em relação à v2 (com gatilho da audit_v2)

**Delta 1 — Upstream sai da contagem de etapas do cidadão.** *Gatilho: audit_v2,
Nova-1 (inconsistência de altitude).* O fluxo **empregador → e-Social → Dataprev
(CNIS/CAGED/BGSD) → habilitação MTE** deixa de ser "Etapa 1" e passa a viver na
faixa **Processos de Suporte / Backstage**. A **jornada na ótica do cidadão** agora
começa onde ele de fato age: a **tentativa digital → falha**. Isso preserva o
princípio "comece por quem consome".

**Delta 2 — Evidência física do handoff descrita.** *Gatilho: audit_v2, Nova-2.* Na
transição 158→Caixa, a evidência física que o cidadão percebe é: a **frase do
atendente** ("o senhor precisa ligar para a Caixa, 0800 726 0207"), a **ausência de
um número de protocolo único** que atravesse as duas centrais, e a necessidade de
**repetir CPF/NIS do zero** na nova ligação. A falta de evidência de continuidade é,
ela mesma, o sintoma do fail point.

**Delta 3 — Lacunas consolidadas.** *Gatilho: audit_v2, item (c).* Reúno em uma só
seção: (i) numeração exata da resolução vigente do CODEFAT sobre o canal; (ii)
operadora/BPO do 158 e seu SLA contratual. Ambas permanecem **não confirmadas por
fonte primária** — e a opacidade do contrato do 158 é tratada como **achado**, não
como simples ausência.

## Jornada AS-IS final (ótica do cidadão — 7 etapas)

1. **Tentativa digital → falha.** App Carteira de Trabalho Digital / Emprega Brasil
   acusa pendência. *Ev. física:* tela de erro/pendência.
2. **Liga para o 158 (MTE / Alô Trabalho).** *Ev. física:* gravação de boas-vindas,
   menu de voz. *Fail point:* menu confuso.
3. **Autentica na URA.** Informa CPF/NIS; a URA consulta a base. *Fail point:* base
   de validação (Dataprev/BGSD) fora do ar trava a etapa.
4. **Aguarda fila / atendente humano 158.** Transbordo; orientação sobre concessão.
   *Ev. física:* música de espera, voz do atendente. *Fail point:* fila > 20 min,
   "todos os atendentes ocupados", abandono.
5. **Handoff → Caixa 0800 (pagamento).** O cidadão liga para outra central e recomeça.
   *Ev. física:* frase "ligue para a Caixa", sem protocolo único (Delta 2).
   *Fail point central:* "MTE liberou, Caixa não recebeu".
6. **Saque / contestação.** Crédito em poupança social digital (CAIXA Tem). *Ev.
   física:* SMS, telas do app, comprovante. *Fail point:* crédito bloqueado.
7. **Recurso presencial (SINE/SRTE).** A URA empurra para o presencial sem
   agendamento. *Fail point:* beco-sem-saída → nova fila.

## Camadas de bastidor e suporte (invisíveis ao cidadão)

- **Backstage:** roteamento da URA; validação de vínculo (Dataprev: CNIS/CAGED/BGSD);
  habilitação/indeferimento no MTE; discador/transbordo; abertura de chamado na Caixa.
- **Processos de suporte:** **upstream e-Social** (Delta 1); telefonia/STFC; sistemas
  de retaguarda; dimensionamento da força de trabalho; CRM/retaguarda da Caixa.

## Normativos por etapa

Lei nº 7.998/1990 (instituição do benefício e do FAT); Lei nº 13.460/2017 (Código de
Defesa do Usuário — ouvidoria/carta de serviços, etapas 2–4); resoluções do CODEFAT
(concessão/habilitação, etapas 1 e 5 — numeração **em aberto**, ver lacunas);
e-Social (origem do dado, suporte).

## Lacunas declaradas (consolidadas)

1. Resolução vigente do CODEFAT que disciplina o canal telefônico — **não confirmada**.
2. Operadora/BPO do 158 e SLA contratual — **não confirmados**; a opacidade é o achado.

## Fail points priorizados (insumo do blueprint)

P1 **Handoff 158→Caixa** (sem protocolo único) · P2 **Base de validação fora do ar**
· P3 **Fila/abandono no 158** · P4 **Beco-sem-saída URA→presencial** · P5 **Menu
confuso** · P6 **Crédito bloqueado no CAIXA Tem**.
