# Exercício 3.1 — Service Blueprint AS-IS de um Serviço Público

**Aluno:** Alex Lopes Pereira
**Disciplina:** IDP-TD 2026
**Serviço escolhido:** Atendimento ao **Seguro-Desemprego pelo canal telefônico** —
URA 158 "Alô Trabalho" (MTE / concessão) ↔ 0800 726 0207 (Caixa / pagamento).

> Continuação do exercício 2.1 (mesmo serviço): o mapa de atores de lá é a
> matéria-prima do blueprint AS-IS aqui.

---

## Índice dos entregáveis

### Parte A — Meta-prompt
- [A_meta_prompt.md](A_meta_prompt.md) — meta-prompt que iniciou a deep research da operação atual

### Parte B — Deep research adversarial (v1 → audit_v1 → v2 → audit_v2 → v3)
- [B_relatorio_assistente_v1.md](B_relatorio_assistente_v1.md) — pesquisa da operação atual (assistente 1 · Gemini)
- [B_relatorio_auditoria_v1.md](B_relatorio_auditoria_v1.md) — auditoria da v1 (assistente 2 · ChatGPT)
- [B_relatorio_assistente_v2.md](B_relatorio_assistente_v2.md) — revisão após audit_v1 (assistente 1)
- [B_relatorio_auditoria_v2.md](B_relatorio_auditoria_v2.md) — segunda auditoria, sobre a v2 (assistente 2)
- [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) — versão final após audit_v2 (assistente 1)

### Parte C — Service Blueprint AS-IS via `/grill-me`
- [C_grill_transcript.md](C_grill_transcript.md) — transcript integral da sessão `/grill-me`
- [C_blueprint_asis.md](C_blueprint_asis.md) — Service Blueprint **AS-IS** (5 camadas + linhas + fail points)

### Parte D — Diagrama
- [D_diagrama_asis.md](D_diagrama_asis.md) — diagrama da jornada (mermaid) a partir da Parte C

---

## Configuração do autograder

- Marcador presente: [`.autograde-exercise`](.autograde-exercise) (conteúdo: `3.1`)

Para validar localmente:

```bash
autograde validar 3.1
```
