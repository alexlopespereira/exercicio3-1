# Diagrama AS-IS — Seguro-Desemprego pelo canal telefônico (158 ↔ 0800 Caixa)

> Diagrama da jornada a partir do `C_blueprint_asis.md`. As **relações explícitas**
> (setas) tornam visíveis os handoffs e o fluxo de dados — não é uma lista de caixas.
> Os nós refletem as etapas (E1–E7) e os atores decididos na Parte C. Handoffs
> críticos em destaque; governança e fluxo de dados a montante em setas tracejadas.

```mermaid
flowchart TB
    subgraph SUP["🛠 Processos de Suporte — upstream (gera o motivo de ligar)"]
        EMP["Empregador → e-Social"]
        DTP["Dataprev<br/>motor CNIS · CAGED · BGSD"]
        MTEC["MTE — concessão<br/>habilita / indefere"]
    end

    subgraph FRONT["📞 Frontstage — o que o cidadão vê/ouve"]
        CID(["Cidadão / trabalhador<br/>demitido sem justa causa"])
        APP["App CTPS Digital /<br/>Emprega Brasil"]
        URA["URA/IVR 158<br/>(Alô Trabalho)"]
        ATD["Atendente humano 158"]
        CX["Caixa — central 0800 726 0207"]
        TEM["App CAIXA Tem"]
        SINE["SINE / SRTE (presencial)"]
    end

    subgraph BACK["⚙ Backstage (oculto ao cidadão)"]
        ROT["Roteador / discador 158"]
        CXRET["Retaguarda Caixa<br/>libera / bloqueia crédito"]
    end

    subgraph GOV["🏛 Governança"]
        OUV["Ouvidoria-Geral do MTE"]
        CODEFAT["CODEFAT (norma)"]
        TCU["TCU (controle)"]
    end

    %% Fluxo de dados a montante (tracejado) — gera a notificação
    EMP -.->|dispensa| DTP
    DTP -.->|cruzamento / BGSD| MTEC
    MTEC -.->|pendência / indeferimento| APP

    %% Jornada do cidadão (E1 → E7)
    CID -->|E1: tenta requerer| APP
    APP -->|E1: falha / pendência → liga| URA
    URA -->|E2: navega menu| ROT
    ROT -->|E3: valida identidade| DTP
    URA -->|E4: transbordo| ATD
    ATD -->|E4: orienta concessão| CID

    %% Handoff crítico E5 (feito pelo próprio cidadão)
    ATD ==>|"E5: 'ligue para a Caixa'<br/>HANDOFF feito pelo CIDADÃO"| CX
    CX -.->|"E5: 'MTE liberou,<br/>Caixa não recebeu'"| CID
    CX -->|E6: libera pagamento| CXRET
    CXRET -->|E6: crédito| TEM
    TEM -.->|E6: crédito bloqueado| CID

    %% Beco-sem-saída E7
    URA ==>|"E7: 'agende no posto'<br/>BECO-SEM-SAÍDA"| SINE
    SINE -.->|E7: reencaminha| MTEC

    %% Governança (tracejado)
    OUV -.->|gere o 158| URA
    CODEFAT -.->|normatiza concessão| MTEC
    TCU -.->|"audita (Acórdão 135/2024)"| DTP

    classDef fail stroke:#cc3333,stroke-width:3px,color:#cc3333;
    class CX,SINE fail;
```

## Legenda das relações

- **Seta cheia (`-->`)** — passo da jornada na ótica do cidadão (E1→E7).
- **Seta grossa (`==>`)** — **handoff crítico**: E5 (158→Caixa, feito pelo cidadão) e
  E7 (URA→presencial, beco-sem-saída).
- **Seta tracejada (`-.->`)** — fluxo de dados a montante, retorno de falha ao cidadão
  e governança (Ouvidoria, CODEFAT, TCU).

> **Por que é relação e não lista:** o diagrama mostra **quem se conecta com quem** —
> que o handoff E5 atravessa a fronteira MTE↔Caixa sem nó de continuidade, e que a
> ligação (E1→E2) é **consequência** do fluxo de dados a montante (e-Social →
> Dataprev/BGSD → MTE). Os nós são exatamente as etapas/atores do `C_blueprint_asis.md`.
