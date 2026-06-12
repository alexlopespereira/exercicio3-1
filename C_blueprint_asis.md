# Service Blueprint AS-IS — Seguro-Desemprego pelo canal telefônico (158 ↔ 0800 Caixa)

> Blueprint **decidido** na sessão `/grill-me` (ver `C_grill_transcript.md`) a partir
> da pesquisa adversária v3 (`B_relatorio_assistente_v3.md`). Método de G. Lynn
> Shostack: 5 camadas (swim lanes), 3 linhas divisórias e os **fail points**. Jornada
> na **ótica do cidadão**, 7 etapas (E1–E7). O upstream (e-Social/Dataprev) é
> **Processo de Suporte**, não etapa do cidadão.

---

## Tabela (swim lanes × etapas)

| Camada \ Etapa | E1. Tenta digital | E2. Liga 158 | E3. Autentica na URA | E4. Aguarda fila / atendente | E5. Handoff → Caixa 0800 | E6. Saque / contestação | E7. Recurso presencial |
|---|---|---|---|---|---|---|---|
| **Evidências Físicas** | tela de erro/pendência no app | gravação "Alô Trabalho"; menu de voz | sem retorno visível; bipe de validação | música de espera; "todos os atendentes ocupados" | frase "ligue para a Caixa 0800 726 0207"; **sem protocolo único** | SMS; telas do CAIXA Tem; comprovante | senha de atendimento; balcão do posto |
| **Ações do Cidadão** | tenta requerer no app CTPS Digital / Emprega Brasil | disca 158; navega o menu | informa CPF / NIS | espera; reexplica o caso | **desliga e liga para a Caixa**; repete CPF/NIS do zero | tenta sacar / contesta bloqueio | desloca-se ao SINE/SRTE |
| — *Linha de Interação* — | | | | | | | |
| **Frontstage** (visível) | app CTPS Digital / Emprega Brasil | URA/IVR 158 (Alô Trabalho) | URA valida identidade | atendente humano 158 | central 0800 da Caixa (URA + atendente) | app CAIXA Tem | atendente SINE/SRTE |
| — *Linha de Visibilidade* — | | | | | | | |
| **Backstage** (invisível) | regra de elegibilidade aplicada à pendência | roteador de chamadas | consulta ao motor CNIS/CAGED/**BGSD** (Dataprev) | discador/transbordo; orientação de concessão | abertura de chamado na Caixa; **nenhuma transferência automática** | retaguarda Caixa libera/bloqueia crédito | registro do recurso; reencaminhamento ao MTE |
| — *Linha de Interação Interna* — | | | | | | | |
| **Processos de Suporte** | **upstream:** empregador → e-Social → Dataprev/BGSD → habilitação MTE-concessão | telefonia/STFC; URA/IVR | base CNIS/CAGED/BGSD (Dataprev) | dimensionamento da força de trabalho; Ouvidoria-Geral do MTE | CRM/retaguarda Caixa; ausência de prontuário compartilhado 158↔0800 | poupança social digital; sistema de pagamento Caixa | capilaridade SINE/SRTE; CODEFAT (norma); TCU (controle) |
| **⚠ Fail points** | | **menu confuso** | **base de validação fora do ar** | **fila > 20 min / abandono** | **handoff sem protocolo — "MTE liberou, Caixa não recebeu"** *(central)* | **crédito bloqueado no CAIXA Tem** | **beco-sem-saída → nova fila** |

---

## Leitura do blueprint

- **A Linha de Visibilidade** separa o que o cidadão ouve (URA 158, atendente, Caixa
  0800, app CAIXA Tem) do que opera oculto (validação Dataprev/BGSD, habilitação
  MTE-concessão, discador, chamado Caixa). Decidir onde ela passa foi a escolha
  central da sessão (grill R2).
- **O fail point central é E5 (handoff 158→Caixa).** A bipartição entre **MTE
  (concessão)** e **Caixa (pagamento)**, sem transferência automática nem protocolo
  único, transfere ao **cidadão** o trabalho de costurar dois serviços. É a "demanda
  falha" que o blueprint torna visível.
- **A causa-raiz mora no Suporte/Backstage (upstream).** A ligação só existe porque um
  dado a montante (empregador → e-Social → Dataprev/BGSD → MTE) gerou uma
  notificação/indeferimento que o cidadão não entende — por isso o upstream é
  **Processo de Suporte** de E1, não uma etapa que ele vivencia (grill R1).

## Lacunas declaradas (do v3)

1. Resolução vigente do CODEFAT que disciplina o canal telefônico — **não confirmada**.
2. Operadora/BPO do 158 e SLA contratual — **não confirmados**; a opacidade é o achado.

> **Mínimos atendidos:** 7 etapas na ótica do cidadão (≥5); 5 camadas distinguíveis +
> 3 linhas divisórias; 6 fail points marcados (≥1). Cada etapa/ator aparece nominalmente
> em `C_grill_transcript.md`.
