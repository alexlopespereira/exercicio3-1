# Auditoria da v1 — operação do Seguro-Desemprego (canal telefônico)

> **Assistente 2 (ChatGPT).** Auditoria rigorosa da `B_relatorio_assistente_v1.md`.
> Foco em erros factuais, backstage omitido, normativos/evidências ausentes e fail
> points não identificados. Questões cosméticas foram ignoradas conforme instruído.

## Falha 1 — ERRO FACTUAL: "a central 158 é operada pela Caixa"

Trecho auditado: *"A central 158 é operada pela Caixa Econômica Federal, que também
é responsável pelo pagamento do benefício."* Isto está **incorreto e funde dois
canais distintos**. O **158 "Alô Trabalho"** é a central do **Ministério do Trabalho
e Emprego (MTE)**, sob gestão da Ouvidoria-Geral do Ministério — ligada à
**concessão** e à informação sobre o benefício. O **pagamento** é responsabilidade da
**Caixa**, acionada por uma central **própria e diferente (0800 726 0207)**. A v1
colapsou a fronteira mais importante do serviço. Esse erro contamina toda a jornada,
porque esconde o **handoff** entre dois donos do canal.

## Falha 2 — BACKSTAGE OMITIDO: o handoff MTE → Caixa feito pelo cidadão

A v1 trata a jornada como se um único atendimento resolvesse tudo. Na prática, há
uma transição crítica: o cidadão que liga ao 158 (concessão) é frequentemente
orientado a procurar a **Caixa (0800)** para tratar do pagamento — e **não existe
transferência automática nem prontuário compartilhado entre as duas centrais**. O
próprio cidadão executa o handoff, repetindo o caso do zero. A reclamação-assinatura
desse fail point ("**o MTE liberou, mas a Caixa não recebeu**") sequer aparece na v1.

## Falha 3 — ORIGEM DO DADO (upstream) ausente

A v1 começa a jornada na "tentativa digital", mas **não explica por que o cidadão
liga**. A causa-raiz está a montante: o **empregador lança a dispensa no e-Social**,
a **Dataprev** processa o cruzamento (CNIS / CAGED / BGSD) e o MTE habilita ou
indefere. Uma inconsistência nesse motor gera a notificação que o cidadão não
entende — e é isso que dispara a ligação. Sem o upstream, o blueprint não tem
"Processos de Suporte" reais.

## Falha 4 — NORMATIVOS FRACOS

Citar apenas a Lei 7.998/1990 "em tese" é insuficiente. Faltam: a **Lei 13.460/2017**
(Código de Defesa do Usuário do Serviço Público, que rege ouvidoria e carta de
serviços), as **resoluções do CODEFAT** que normatizam concessão e habilitação, e a
base do **e-Social**. Sem normativos por etapa, o AS-IS não tem ancoragem.

## Falha 5 — FAIL POINTS RASOS

A v1 só identifica "fila" e "menu confuso". Faltam pelo menos três: (a) o **handoff
158→Caixa** (Falha 2); (b) a **base de validação fora do ar** (Dataprev/BGSD), que
trava a autenticação; (c) o **beco-sem-saída** em que a URA empurra o cidadão para o
presencial (SINE/SRTE) sem agendamento, gerando nova fila. São os fail points que o
TCU (Acórdão 135/2024) e os registros do Reclame Aqui evidenciam.

## Síntese

A v1 é factualmente comprometida (Falha 1) e estruturalmente rasa (Falhas 2, 3, 5).
Recomenda-se: corrigir a atribuição 158/Caixa, inserir o handoff e o upstream como
backstage, ancorar normativos por etapa e expandir os fail points para refletir a
bipartição do canal.
