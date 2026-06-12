# Transcript da sessão `/grill-me` — Service Blueprint AS-IS do SD (canal telefônico)

> Destilação da pesquisa adversária (v3) em um **Service Blueprint AS-IS decidido**.
> Cada rodada = uma pergunta do agente (com recomendação) + a minha decisão.
> Contexto fornecido ao agente: `@B_relatorio_assistente_v3.md`. Produto:
> `C_blueprint_asis.md`. Metodologia de Shostack (5 camadas + 3 linhas + fail points).

---

## Rodada 1 — Onde começa a jornada (ótica do cidadão)?

**Pergunta:** O v3 descreve um upstream rico (empregador → e-Social → Dataprev/BGSD →
MTE). A jornada do **cidadão** deve começar nesse dado a montante ou na primeira ação
que ele percebe? Opções: (a) tentativa digital → falha [recomendado], (b) na origem
do dado (e-Social), (c) na ligação ao 158.

**Decisão:** **(a) A jornada começa na tentativa digital → falha (E1).** O cidadão
não vivencia o e-Social; ele só sente a consequência. O upstream (empregador,
e-Social, Dataprev/BGSD, habilitação MTE) vai para a faixa **Processos de Suporte /
Backstage**, não para a contagem de etapas. (Coerente com o Delta 1 do v3.)

---

## Rodada 2 — Onde passa a Linha de Visibilidade?

**Pergunta:** O que fica **acima** (Frontstage, o cidadão vê) e **abaixo** (Backstage,
oculto)? Opções: (a) URA/IVR 158, atendente 158, app CAIXA Tem no Frontstage; Dataprev/
BGSD, habilitação MTE, discador/transbordo no Backstage [recomendado]; (b) tudo da
Caixa no backstage; (c) só o atendente humano no frontstage.

**Decisão:** **(a).** Frontstage = **URA/IVR 158**, **atendente humano 158**,
**central 0800 da Caixa** e **app CAIXA Tem**. Backstage = **motor de validação
Dataprev (CNIS/CAGED/BGSD)**, **habilitação/indeferimento no MTE-concessão**,
**roteador/discador** e **abertura de chamado na Caixa**. A Linha de Visibilidade é a
decisão central do blueprint.

---

## Rodada 3 — Quantas etapas e quais (ótica do cidadão)?

**Pergunta:** Quais etapas distintas o cidadão atravessa? Opções: (a) 7 etapas E1–E7
[recomendado], (b) 5 etapas (funde autenticação na ligação), (c) 4 etapas.

**Decisão:** **(a) 7 etapas:** **E1** Tenta digital → falha · **E2** Liga 158 (Alô
Trabalho) · **E3** Autentica na URA (CPF/NIS) · **E4** Aguarda fila / atendente 158 ·
**E5** Handoff → Caixa 0800 · **E6** Saque/contestação (CAIXA Tem) · **E7** Recurso
presencial (SINE/SRTE). Mantém ≥5 e preserva a granularidade dos fail points.

---

## Rodada 4 — O handoff 158→Caixa é etapa ou transição invisível?

**Pergunta:** O handoff entre as duas centrais (MTE concessão ↔ Caixa pagamento) é
uma etapa própria na ótica do cidadão ou só uma seta de bastidor? Opções: (a) etapa
E5, marcada como fail point central [recomendado], (b) transição backstage, (c) nota
de rodapé.

**Decisão:** **(a) Etapa E5, fail point central.** O cidadão **executa** o handoff —
liga para outra central e recomeça. É a manifestação da bipartição 158↔0800. A
evidência física é a frase "ligue para a Caixa, 0800 726 0207" e a **ausência de
protocolo único**. O fail point-assinatura é "**MTE liberou, Caixa não recebeu**".

---

## Rodada 5 — Sistemas automatizados: linha própria?

**Pergunta:** A **URA/IVR** e o **motor de validação (Dataprev/BGSD)** entram como
quê? Opções: (a) URA no Frontstage, motor BGSD no Backstage/Suporte [recomendado],
(b) ambos como uma camada "Sistemas", (c) dobrados nos humanos.

**Decisão:** **(a).** A **URA/IVR 158** é Frontstage (o cidadão a ouve e navega); o
**motor CNIS/CAGED/BGSD da Dataprev** é Backstage e seu insumo de origem é Suporte. A
**telefonia/STFC** é Processo de Suporte transversal. Assim a falha "base fora do ar"
fica visível como fail point de E3.

---

## Rodada 6 — Quais fail points marcar e onde?

**Pergunta:** Quais dos seis fail points do v3 entram, e em que etapa? Opções: (a)
todos os seis, ancorados por etapa [recomendado], (b) só o handoff, (c) só fila e menu.

**Decisão:** **(a) Seis fail points ancorados:** E2 **menu confuso**; E3 **base de
validação fora do ar**; E4 **fila > 20 min / abandono**; E5 **handoff sem protocolo
único ("MTE liberou, Caixa não recebeu")** — o central; E6 **crédito bloqueado no
CAIXA Tem**; E7 **beco-sem-saída → nova fila no presencial**.

---

## Rodada 7 — Formato do artefato

**Pergunta:** Tabela swim-lane (camadas × etapas) ou prosa? Opções: (a) tabela com as
5 camadas e as 3 linhas divisórias [recomendado], (b) prosa, (c) mermaid só (mas o
mermaid é a Parte D).

**Decisão:** **(a) Tabela swim-lane.** Linhas = as 5 camadas (Evidências Físicas,
Ações do Cidadão, Frontstage, Backstage, Processos de Suporte) + as 3 linhas
divisórias (Interação, Visibilidade, Interação Interna) + uma linha de **⚠ Fail
points**. Colunas = E1–E7.

---

## Rodada 8 — Evidência física do handoff (E5)

**Pergunta:** Que evidência física registra o handoff E5, dado que ele é o fail point
central? Opções: (a) frase do atendente + ausência de protocolo único + repetição de
CPF/NIS [recomendado], (b) nenhuma (é invisível), (c) só "música de espera".

**Decisão:** **(a).** A evidência física de E5 é exatamente a **descontinuidade**: a
frase "ligue para a Caixa", a **falta de número de protocolo** que atravesse as duas
centrais, e ter de **repetir CPF/NIS do zero**. A ausência de evidência de
continuidade é o sintoma. (Coerente com o Delta 2 do v3.)

---

## Síntese — entendimento compartilhado

- **Início da jornada:** E1 tentativa digital → falha; upstream (e-Social, Dataprev/
  BGSD, MTE-habilitação) é Suporte/Backstage, não etapa do cidadão.
- **Linha de Visibilidade:** Frontstage = URA 158, atendente 158, Caixa 0800, CAIXA
  Tem; Backstage = Dataprev/BGSD, MTE-concessão, discador, chamado Caixa.
- **7 etapas E1–E7**; handoff 158→Caixa é a **E5** e o fail point central.
- **6 fail points** ancorados por etapa.
- **Formato:** tabela swim-lane (5 camadas + 3 linhas + fail points).

> **Atores/etapas nomeados nesta sessão** (consistência transcript ↔ blueprint):
> cidadão; app Carteira de Trabalho Digital / Emprega Brasil; URA/IVR 158 (Alô
> Trabalho); atendente humano 158; Ouvidoria-Geral do MTE; MTE-concessão; motor
> Dataprev CNIS/CAGED/BGSD; empregador + e-Social; central 0800 da Caixa; app CAIXA
> Tem; SINE/SRTE; telefonia/STFC; CODEFAT; TCU.

---

## Pendências em aberto (não decididas nesta sessão)

1. **Numeração da resolução do CODEFAT** que disciplina o canal — segue **em aberto**
   (herdada do v3); aparece como lacuna no blueprint, não como fato.
2. **Operadora/BPO do 158 e SLA** — não confirmados; a opacidade é o achado.

> **Confiança declarada (Feynman):** **alta** na estrutura das 5 camadas e na posição
> da Linha de Visibilidade; **média** na atribuição fina de quais sistemas a Caixa
> aciona no backstage de E6 (inferência do v3, sem documento operacional público).
