# Segunda auditoria — sobre a v2 (`B_relatorio_assistente_v2.md`)

> **Assistente 2 (ChatGPT).** Verifico: (a) se cada falha da audit_v1 foi de fato
> endereçada; (b) se a v2 introduziu falhas novas; (c) se restam pontos abertos.
> Mantenho o rigor — sem amenizar por gentileza.

## (a) Cada falha da audit_v1 foi endereçada?

- **Falha 1 (158/Caixa):** ✅ corrigida de forma inequívoca. A fronteira MTE
  (concessão) ↔ Caixa (pagamento) está agora explícita.
- **Falha 2 (handoff):** ✅ endereçada e, corretamente, promovida a fail point
  central.
- **Falha 3 (upstream):** ✅ inserida (e-Social → Dataprev/BGSD → MTE).
- **Falha 4 (normativos):** ⚠️ **parcial.** A v2 adicionou a Lei 13.460/2017 e citou
  "resoluções do CODEFAT", mas deixou a numeração **em aberto [c]**. É um tratamento
  legítimo (marcar pendência), porém ainda **enfraquece a ancoragem normativa** —
  ver ponto novo abaixo.
- **Falha 5 (fail points):** ✅ expandida para cinco.

## (b) Falhas NOVAS introduzidas pela v2

**Nova-1 — INCONSISTÊNCIA DE NUMERAÇÃO DE ETAPAS.** A v2 passou a contar a "Origem
do dado (upstream)" como **Etapa 1 da jornada do cidadão**. Mas o upstream é
**backstage** — o cidadão não o vivencia como etapa. Misturar uma etapa de bastidor
na contagem da **ótica do cidadão** vai confundir o blueprint (que exige etapas na
ótica de quem consome). **Recomendo:** manter o upstream como faixa "Processos de
Suporte / Backstage" e **não** numerá-lo entre as etapas do cidadão. A jornada do
cidadão deve começar na **tentativa digital → falha**.

**Nova-2 — EVIDÊNCIA FÍSICA do handoff não especificada.** A v2 promoveu o handoff a
fail point central (ótimo), mas **não diz o que o cidadão vê/ouve** nessa transição
(ex.: a frase do atendente "ligue para a Caixa", a ausência de protocolo único). Sem
evidência física, a etapa fica abstrata no blueprint.

## (c) Pontos que permanecem em aberto

- **Numeração da resolução do CODEFAT** [c] — segue não confirmada. Aceitável como
  pendência, mas deve aparecer como "lacuna declarada", não sumir.
- **Operadora/BPO do 158** [c] — a v2 mantém a lacuna da v1. Correto declará-la; o
  **achado** é a própria opacidade (não há contrato público facilmente localizável).

## Veredito

A v2 endereçou as cinco falhas substantivas da audit_v1 — avanço real. Mas
introduziu uma **inconsistência de altitude** (Nova-1: upstream contado como etapa
do cidadão) e deixou a **evidência física do handoff** sem descrição (Nova-2). A v3
deve: (1) retirar o upstream da contagem de etapas do cidadão, mantendo-o como
backstage/suporte; (2) descrever a evidência física do handoff; (3) consolidar as
lacunas [c] em uma seção única de "lacunas declaradas".
