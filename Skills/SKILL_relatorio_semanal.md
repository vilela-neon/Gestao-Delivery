---
name: relatorio-semanal-consignado
description: >
  Use esta skill sempre que o usuário pedir para gerar o relatório semanal
  da BU Consignado. O relatório cobre o período de quinta a quinta, cruza
  dados do Jira com o roadmap Q2, ingere o contexto das syncs anteriores
  e gera um .docx pronto para o Google Docs.
---

# Skill: Relatório Semanal — BU Consignado

## Quando usar
- "Gera o relatório semanal"
- "Relatório da semana"
- "Report semanal do consignado"

## Princípios de eficiência (seguir sempre)
- **Sessão dedicada:** usar esta skill em uma sessão nova, sem histórico de iterações anteriores acumulado
- **Campos mínimos no Jira:** sempre especificar `fields` explicitamente — nunca usar os defaults do endpoint
- **Sem buscas históricas de calibração:** throughput de Q1 está fixado na skill; não buscar issues de Q1 para recalcular
- **Sem busca de epics separada:** classificação é feita via match com `roadmap_iniciativas.md` (fonte primária) + `customfield_10014` como índice de apoio
- **responseContentFormat: "markdown"** em todas as chamadas Jira — JSON ADF é 3–4x maior

---

## Passo 1 — Definir o período

Sempre os **7 dias corridos anteriores ao dia em que o relatório é solicitado**, incluindo o próprio dia.
Exemplo: solicitado em 15/abr → período 09/abr → 15/abr.

DATA_INICIO = data_solicitacao − 7 dias
DATA_FIM    = data_solicitacao

---

## Passo 2 — Verificar inputs do usuário

Antes de buscar o Jira, verificar se o usuário subiu arquivos de contexto:

### 2a. Documento de sync (opcional — feedback loop)
Se o usuário subiu o `Sync_Semanal_de_Consignado_2026.docx` ou trecho novo da sync:
- Identificar a **seção de data mais recente** no documento (cabeçalho de data)
- Extrair apenas o conteúdo dessa seção mais nova
- Identificar: decisões tomadas, iniciativas mencionadas como em andamento ou bloqueadas, riscos levantados, ações definidas
- Usar esse contexto para **recalibrar o status de risco** das iniciativas e enriquecer as seções de Desvios, Riscos e Próximos Passos
- Se uma decisão da sync contradiz o roadmap planejado (ex: "priorizamos Corban em detrimento de WhatsApp"), registrar isso como desvio deliberado, não como risco

### 2b. Transcrição da reunião (opcional — feedback loop adicional)
Se o usuário subiu transcrição da reunião semanal:
- Extrair decisões explícitas de priorização ("decidimos X", "paramos Y")
- Extrair riscos mencionados com impacto financeiro
- Extrair iniciativas que foram discutidas mas não aparecem no Jira

---

## Passo 3 — Buscar dados no Jira

Cloud ID: `205a88c9-5c07-4637-91bd-c4c6626b1b06`

**Campos obrigatórios em todas as buscas (e apenas estes):**
```
fields: ["summary", "issuetype", "status", "customfield_10014", "labels", "created"]
```
Nunca solicitar campos adicionais. O campo `customfield_10014` traz o epic link para classificação. `created` permite calcular tempo em andamento. Nenhum outro campo é necessário para gerar o relatório.

### 3a. Issues ativas
```jql
project in (NC, LPV) AND statusCategory = "In Progress"
AND updated >= "DATA_INICIO" ORDER BY updated DESC
```
Campos: `["summary", "issuetype", "status", "customfield_10014", "labels", "created"]`
Formato: `responseContentFormat: "markdown"`

### 3b. Issues concluídas na semana
```jql
project in (NC, LPV) AND statusCategory = Done
AND updated >= "DATA_INICIO" AND updated <= "DATA_FIM"
AND status != "Descartado"
ORDER BY updated DESC
```
Campos: `["summary", "issuetype", "status", "customfield_10014", "labels"]`
Formato: `responseContentFormat: "markdown"`
(`created` não é necessário para concluídas)

### 3c. Projetos por squad
| Squad | Projeto |
|:---|:---|
| In-App | NC |
| Pós-Vendas | LPV |
| Out-App | PDN (solicitar acesso se indisponível) |

**Nota:** Não buscar epics separadamente. A classificação por categoria é feita via o mapa de épicos hardcoded no Passo 4 + o campo `customfield_10014` das próprias issues. A busca de epics é redundante e consome tokens sem utilidade.

---

## Passo 4 — Classificar issues por categoria

Cada issue é classificada em **duas dimensões independentes**.

### Dimensão 1 — Camada de capacity (sustentação vs. útil)

Separar todas as issues ativas antes de qualquer cálculo:

| Camada | Critério | Uso no cálculo |
|:---|:---|:---|
| **Sustentação Operacional (30% reservado)** | Labels: `sustentacao_vendas_eConsignado`, `kpis-engenharia`, `hero`; ou issue tipo `Manual Process` sem épico planejado | Não entra no cálculo de categoria |
| **Capacity útil (70% restante)** | Todas as demais issues ativas | Base para calcular % por categoria |

Issues sem label e sem épico mapeado → tratar como Sustentação Operacional.

### Dimensão 2 — Categoria estratégica

A fonte primária de verdade é o **`roadmap_iniciativas.md`**. O mapa de épicos é apenas um índice de apoio para resolver a vinculação Jira → iniciativa. Aplicar as regras na ordem abaixo — parar na primeira que der match.

#### Regra 1 — Planejada Q2: match com o roadmap_iniciativas.md (fonte primária)

Para cada issue, verificar se o épico pai (`customfield_10014`) ou o título da issue tem correspondência semântica com alguma das 59 iniciativas listadas em `roadmap_iniciativas.md`.

- Se houver match → **Planejada Q2**, com a subcategoria herdada do tipo de iniciativa no roadmap:

| Tipo de iniciativa no roadmap | Subcategoria |
|:---|:---|
| Impacto direto em N1/N2 (Produção, Conversão, Reconsignação, Carteira em dia) | Criação de Valor |
| Foco em experiência do cliente — Research, UX, Surveys, Onboardings | Melhoria UX |
| Obrigatórias: licença, BACEN, risco de crédito/fraude, autoregulação | Risco / Regulatório |
| Automações operacionais, débito técnico (SGN, Back, SLO, Mixpanel) | Eficiência Técnica |

**Mapa de épicos como índice de apoio para a Regra 1**
*(atualizar sempre que novos épicos forem abertos)*

| Épico | Squad | Iniciativa correspondente no roadmap | Subcategoria |
|:---|:---|:---|:---|
| NC-2706 — Optin no onboarding | In-App | [Elegibilidade] Incluir optin de consignado no onboarding | Criação de Valor |
| NC-2745 — Flag is CLT | In-App | [Elegibilidade] Melhorar eficiência da flag is CLT | Criação de Valor |
| NC-2758 — Simulador | In-App | Testes de usabilidade do novo Simulador / Rever conceito de best offer | Melhoria UX |
| NC-2684 — SLOs Engenharia Q2 | In-App | [SLO] Global home / [SLO] Offer Decision | Eficiência Técnica |
| NC-2695 — Tags FinOps | In-App | — (sem correspondência no roadmap Q2) | ver Regra 2 |
| NC-1091 — Sustentação Jornada de vendas | In-App | — (sustentação) | Sustentação Operacional |
| NC-2594 — Sustentação / KPIs Engenharia | In-App | — (sustentação) | Sustentação Operacional |
| NC-2625 — Carry-over Q1 vendas | In-App | — (sem correspondência no roadmap Q2) | ver Regra 2 |
| LPV-8 — Reconsignação | Pós-Vendas | [Recon] Ajustar cálculo / [Recon] 2 vínculos | Criação de Valor |
| LPV-392 — Prorrogação | Pós-Vendas | [Prorrog] Prorrogar contratos impedidos Dataprev | Criação de Valor |
| LPV-395 — Jornada listagem parcelas e pagamento | Pós-Vendas | — (sem correspondência no roadmap Q2) | ver Regra 2 |
| LPV-20 — Automatização do Reembolso | Pós-Vendas | Utilizar desconto indevido no refin | Eficiência Técnica |
| LPV-496 — Code Yellow / Conciliação Financeira | Pós-Vendas | — (sem correspondência no roadmap Q2) | ver Regra 2 |
| LPV-13 — Sustentação Pós Vendas | Pós-Vendas | — (sustentação) | Sustentação Operacional |
| LPV-408 — Chamados Q1 | Pós-Vendas | — (sustentação / chamados) | Sustentação Operacional |

#### Regra 2 — Carry-over Q1: épico com trabalho iniciado antes de Q2

Se a issue **não** tem match com o roadmap Q2 (Regra 1 não se aplicou), verificar:
- O épico pai tem pelo menos uma issue filha com `created < 2026-04-01`?
  - **Sim** → **Carry-over Q1** (trabalho herdado do trimestre anterior, não replanejado)
  - **Não** → ir para Regra 3

**Importante:** Carry-over Q1 é definido pelo histórico do épico, não pelo conteúdo da issue. Uma issue aberta agora dentro de um épico que já tinha trabalho em Q1 é carry-over — mesmo que pareça nova funcionalidade.

#### Regra 3 — Q2 não planejada: nova em Q2, sem correspondência no roadmap

Issue aberta em Q2 (`created >= 2026-04-01`), sem match no roadmap e cujo épico não tem histórico de Q1:
- Classificar como **Q2 não planejada**
- Registrar na Seção 4 (Desvios & demandas não planejadas) — é uma entrada de trabalho fora do processo de priorização

#### Regra 4 — Sustentação Operacional: demandas reativas e processos manuais

Aplicar independentemente das regras anteriores se qualquer um dos critérios abaixo for verdadeiro:
- Label: `sustentacao_vendas_eConsignado`, `kpis-engenharia` ou `hero`
- Tipo: `Manual Process`
- Épico: NC-1091, NC-2594, LPV-13 ou LPV-408

Issues sem label, sem épico e sem match em nenhuma regra anterior → Sustentação Operacional.

### Definições de categoria

| Categoria | Definição |
|:---|:---|
| **Criação de Valor** | Iniciativa do roadmap Q2 com impacto direto em métricas N1/N2 |
| **Melhoria UX** | Iniciativa do roadmap Q2 com foco em experiência — pode impactar N1/N2 mas não é o objetivo principal |
| **Risco / Regulatório** | Iniciativa do roadmap Q2 obrigatória: BACEN, licença, mitigação de risco |
| **Eficiência Técnica** | Iniciativa do roadmap Q2: automações operacionais, débito técnico, infraestrutura planejada |
| **Carry-over Q1** | Épico com trabalho iniciado antes de 01/04/2026 e sem correspondência no roadmap Q2 |
| **Q2 não planejada** | Issue aberta em Q2 sem correspondência no roadmap e sem histórico de Q1 — entrada fora do processo de priorização |
| **Sustentação Operacional** | Buffer de 30% — bugs reativos, demandas ad-hoc, processos manuais recorrentes, chamados |

---

## Passo 5 — Calcular alocação de capacity

### Dois trilhos de medição: trabalho decidido × volume operacional

As issues do Jira desta BU se dividem em dois tipos fundamentalmente diferentes, que **não devem ser misturados** no cálculo de capacity:

**Trilho 1 — Trabalho decidido (entra no cálculo de capacity)**
Issues que representam uma escolha de priorização: Stories, Tasks, Bugs, Technical Debt, Design Discovery e Sub-tasks filhas de épico planejado — independente do épico a que pertencem.

**Trilho 2 — Volume operacional (medido separadamente, não entra no mix de categorias)**
- Issues do tipo `Manual Process` (qualquer, independente de épico)
- Issues com label `sustentacao_vendas_eConsignado`, `hero` ou `kpis-engenharia` do tipo Bug/Task reativo (investigações ad-hoc sem épico planejado)

O volume operacional é reportado como um indicador separado de carga — alto é sinal de alerta, redução via automação é o objetivo — mas não distorce o mix de categorias do trabalho planejado.

### Throughput calibrado pelo Q1 histórico (apenas trabalho decidido)

| Squad | Throughput Q (trabalho decidido) | Volume operacional Q1 (referência) |
|:---|:---|:---|
| In-App (NC) | 45 issues/quarter | ~85 issues de sustentação |
| Pós-Vendas (LPV) | 70 issues/quarter | ~130 issues de sustentação |
| Out-App (PDN) | A definir quando PDN estiver acessível | — |

**Estes valores são fixos — não buscar issues históricas de Q1 para recalibrar.** Só recalibrar quando houver instrução explícita do usuário.

### Duas visões obrigatórias

**Visão A — Em andamento (semana atual)**
- Issues `statusCategory = "In Progress"` atualizadas no período, **apenas trabalho decidido**
- % de cada categoria sobre o total de issues ativas de trabalho decidido

**Visão C — Saldo de capacity acumulado no trimestre**
Acompanha se a squad está "no crédito" ou "no débito" em cada categoria ao longo do Q2.

```
orçamento_quarter   = meta% × throughput_quarter
semanas_decorridas  = dias corridos desde 01/04 ÷ 7  (Q2 = 12 semanas: 01/abr → 30/jun)
orçamento_até_hoje  = orçamento_quarter × (semanas_decorridas / 12)
gasto_acumulado     = issues Done desde 01/04 nessa categoria (trabalho decidido)
saldo               = gasto_acumulado − orçamento_até_hoje
```

- **Saldo positivo (+)** = gastou mais do que o proporcional ao tempo → adiantado nessa categoria
- **Saldo negativo (−)** = gastou menos → crédito disponível; só é risco real nas últimas 3 semanas do quarter

Reportar também o **volume operacional acumulado** (Manual Process + issues reativas) como número absoluto vs. referência de Q1, sem cor semântica — é contexto, não desvio.

### Metas por squad (% sobre o trabalho decidido)

| Categoria | In-App | Out-App | Pós-Vendas |
|:---|:---|:---|:---|
| Criação de Valor | 52,5% | 44,1% | 14,7% |
| Melhoria UX | 10,5% | 9,1% | 8,4% |
| Risco / Regulatório | 3,5% | 0% | 0% |
| Eficiência Técnica | 3,5% | 16,8% | 46,9% |
| Carry-over Q1 | — | — | — |
| **Total** | **100%** | **100%** | **100%** |

**Nota:** Carry-over Q1 não tem meta — é registrado como categoria informativa na Visão A mas não entra no denominador de % nem no cálculo da Visão C.

### Critério de status (por categoria) — aplicado à Visão A

| Status | Critério |
|:---|:---|
| Saudável | Realizado entre 90%–110% da meta |
| Atenção | Realizado entre 75%–89% da meta |
| Crítico | Realizado abaixo de 75% da meta |

### Regra de exibição das linhas da tabela

Mostrar a linha somente se: meta > 0% **OU** realizado > 0 issues.
Omitir linhas onde meta = 0% e realizado = 0.

---

## Passo 6 — Alerta de Roadmap

Esta seção identifica as **iniciativas com maior risco de não sair do papel em Q2**.

### Critério de alerta
Cruzar todas as 59 iniciativas do `roadmap_iniciativas.md` com o Jira e o contexto das syncs:

| Situação | Classificação |
|:---|:---|
| Iniciativa sem nenhuma issue vinculada no Jira | 🔴 Sem cobertura |
| Iniciativa com issue vinculada mas sem movimentação nos últimos 14 dias | 🟡 Parada |
| Iniciativa mencionada na sync como bloqueada ou despriorizada | 🟠 Bloqueada |
| Iniciativa com issue ativa e movimentação recente | ✅ Em andamento |

### O que reportar
Para cada iniciativa em alerta (🔴 ou 🟡):
- Descrever o que é a iniciativa e o impacto esperado (em R$/mês quando disponível no roadmap)
- Classificar o nível: Crítico (R$ > 3M/mês ou iniciativa estratégica sem substituto) / Atenção (demais)
- Sugerir ação: quem deveria destravar, o que está bloqueando

### Nota sobre iniciativas de outras áreas
Se a sync mencionar iniciativas relevantes de CRM, Crédito ou Growth que não estão no roadmap de engenharia mas têm impacto direto em N1/N2, incluir como contexto adicional — sem classificar como gap de roadmap de engenharia.

---

## Passo 7 — Montar o relatório (4 seções)

Estrutura fixa em português, 4 seções, com quebra por squad (In-App → Pós-Vendas → Out-App).

### Regra de linguagem — válida para todas as seções narrativas (2 a 4)

Nunca usar títulos técnicos de issues ou códigos Jira. Cada item deve explicar **o que é a iniciativa e qual o impacto esperado**, em linguagem que um stakeholder executivo entende sem contexto adicional.

| ❌ Errado | ✅ Certo |
|:---|:---|
| NC-2758 — Simulador | Revisão do simulador de ofertas para reduzir abandono na tela de revisão (50% de drop atual) |
| [Recon] Ajustar cálculo esticar parcelas | Correção no cálculo de reconsignação que desbloqueava ~1.200 contratos — potencial de reverter R$3,5M/mês em PDD |
| Bug Dataprev averbação | Instabilidade na averbação Dataprev impactou conversão pós-oferta: queda de 96% para <70%, estimativa de R$4–6M/mês em risco |
| Implementar endpoint suspensão | Automação de processo manual de suspensão de contrato — reduz esforço operacional do time técnico |

### Seção 1 — Alocação de capacity

O relatório abre com esta seção. A ordem dentro de cada squad é: primeiro o **gráfico de saldo do trimestre**, depois a **tabela de em andamento**.

**Gráfico de saldo do trimestre (abre a seção)**

Widget visual HTML com barras horizontais e linha vertical de meta. Lógica de leitura:

- **Barra horizontal** = realizado acumulado desde 01/04 (onde estamos)
- **Linha vertical** = orçamento proporcional ao tempo decorrido (meta de hoje)
- Se a barra **não chegou** à linha → crédito disponível → **verde** (`#1D9E75`)
- Se a barra **passou** da linha → adiantado → **âmbar** (`#EF9F27`)

**Categorias exibidas no gráfico — ordem de cima para baixo:**

1. Categorias com meta (trabalho decidido planejado): Criação de Valor, Melhoria UX, Eficiência Técnica, Risco/Regulatório
2. Faixas informativas sem meta (cinza neutro `#B0ADA6`, sem linha de referência):
   - **Carry-over Q1** — trabalho herdado do trimestre anterior sem correspondência no roadmap Q2
   - **Q2 não planejada** — trabalho iniciado em Q2 fora do processo de priorização
3. Faixa de **Volume Operacional** (sustentação) — separada visualmente por um divisor; vermelho (`#E24B4A`) se acima do ritmo proporcional de Q1, cinza se dentro

```javascript
// CORRETO — ancora no quarter completo para escala consistente
const maxRef = Math.max(...cats.map(d => Math.max((d.meta/100)*d.tp, d.gasto)), 1) * 1.08;

// ERRADO — marcador distorcido quando gasto=0
// const maxRef = Math.max(...cats.map(d => Math.max(orcHoje, d.gasto)), 1) * 1.15;
```

**Carry-over Q1 e Q2 não planejada no gráfico:**
- Renderizar como faixas com barra cinza (`#B0ADA6`) representando o gasto acumulado
- **Sem linha vertical de meta** (não têm orçamento planejado)
- Badge mostrando apenas o número absoluto de entregas (sem sinal +/−)
- Label com prefixo visual: `↩ Carry-over Q1` e `⚠ Q2 não planejado`

**Geração do widget como imagem (obrigatório):**

O widget não pode ser renderizado como HTML dentro do .docx. O fluxo correto é:

1. Renderizar o HTML do widget com Playwright (headless Chromium)
2. Capturar como PNG via `page.screenshot(full_page=True, scale='device')`
3. Medir as dimensões reais com `page.evaluate` para ajustar o viewport
4. Embalar o PNG no .docx com `ImageRun` (transformation width≈780, height proporcional)

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    page.set_content(html_widget, wait_until='networkidle')
    page.wait_for_timeout(300)
    dims = page.evaluate("() => ({ w: document.body.scrollWidth, h: document.body.scrollHeight })")
    page.set_viewport_size({ 'width': dims['w'] + 4, 'height': dims['h'] + 4 })
    page.screenshot(path='/home/claude/visao_c.png', full_page=True, scale='device')
    browser.close()
```

```javascript
// No .docx (docx-js):
new Paragraph({
  children: [new ImageRun({
    type: "png",
    data: fs.readFileSync("/home/claude/visao_c.png"),
    transformation: { width: 780, height: Math.round(780 * (h_px / w_px)) },
    altText: { title: "Visão C", description: "Saldo de capacity por squad", name: "visao_c" }
  })]
})
```

Após a imagem: parágrafo de interpretação (2–3 linhas por squad, cobrindo saldo e volume operacional).

**Regra de interpretação — ritmo de entregas planejadas Q2:**

Se o gasto acumulado em todas as categorias planejadas (Criação de Valor + Melhoria UX + Eficiência Técnica + Risco/Regulatório) for zero ou próximo de zero após a semana 3, o parágrafo de interpretação deve nomear isso diretamente e de forma objetiva:

> "X% do quarter decorrido sem nenhuma entrega planejada Q2 concluída. O carry-over do trimestre anterior ainda ocupa [N] das [total] atividades ativas — enquanto esse trabalho não for encerrado, o espaço para as iniciativas do roadmap Q2 permanece comprimido."

Não suavizar esse ponto. A ausência de entregas planejadas após 3+ semanas é um sinal que o relatório deve tornar visível para os stakeholders.

**O que está em andamento agora (após o gráfico de saldo)**

Tabela de distribuição com duas dimensões: **linhas = categorias de capacity**, **colunas = iniciativas em andamento**. O valor em cada célula é a quantidade de itens de trabalho ativos naquela combinação.

**Regras para os cabeçalhos de coluna (iniciativas):**
- Nomear em linguagem de negócio — nunca usar códigos de épico
- Iniciativas **planejadas Q2**: cabeçalho com fundo navy (`#2D4762`, texto branco) — sem tag adicional
- Iniciativas **carry-over Q1**: cabeçalho com fundo âmbar escuro (`#7A5200`, texto branco) + prefixo `↩` antes do nome
- Iniciativas **Q2 não planejadas**: cabeçalho com fundo vermelho escuro (`#7A1F1F`, texto branco) + prefixo `⚠` antes do nome

**Regras para as linhas:**
- Mostrar apenas linhas com pelo menos 1 item em qualquer coluna
- Última linha sempre: **Vol. Operacional** em cinza, separada visualmente do restante
- Ordem das linhas: Criação de Valor → Melhoria UX → Eficiência Técnica → Risco/Regulatório → Vol. Operacional

Esta matriz responde: "em qual iniciativa cada categoria de esforço está sendo consumida?" e sinaliza visualmente o que é planejado vs. herdado vs. surpresa — sem quebrar a estrutura linhas × colunas.

**Nota:** Evitar todo vocabulário de Jira no relatório — não usar "task", "subtask", "epic", "story", "issue". Usar: "itens de trabalho", "entregas", "iniciativa", "atividade".

**Nota geral:**
O gráfico de saldo é o "extrato bancário" do quarter — barra que não chega à linha no início é normal; barra que não chega à linha nas últimas semanas é risco.
A tabela de em andamento complementa mostrando onde a squad está focada agora.

### Seção 2 — Entregas & novidades
Por squad, dividido em **dois grandes grupos** — omitir grupos sem conteúdo:

**(1) Planejado Q2** — inclui todas as iniciativas com correspondência no `roadmap_iniciativas.md`, independente da subcategoria (Criação de Valor, Melhoria UX, Eficiência Técnica). Ordenar por subcategoria dentro do grupo: Criação de Valor → Melhoria UX → Eficiência Técnica. Dentro de cada subcategoria: em desenvolvimento → concluído.

**(2) Não planejado** — inclui Carry-over Q1 e Q2 não planejada juntos, com label discreto ao lado do nome da iniciativa indicando qual é qual (`↩ carry-over` ou `⚠ Q2 não planejado`). Ordenar por iniciativa. Dentro de cada iniciativa: em desenvolvimento → concluído.

Para cada iniciativa em desenvolvimento, incluir quando disponível:
- O que é e qual problema resolve ou oportunidade captura (1–2 frases)
- Impacto esperado em R$ ou % quando disponível no roadmap
- Há quanto tempo está em andamento — sinalizar se está acima das semanas estimadas no roadmap
- Algum risco de entrega? (dependência externa, bloqueio técnico, prazo apertado)
- Previsão de conclusão se identificável pelo status atual

Para cada item concluído: descrever o que foi entregue e o que habilita.

Nunca usar termos de Jira — usar "iniciativa", "entrega", "atividade", "trabalho". Jamais "task", "subtask", "story", "epic".

### Seção 3 — Iniciativas que ainda não estão sendo trabalhadas

Iniciativas priorizadas no roadmap Q2 sem atividade visível — listadas com **leitura de viabilidade** para o restante do quarter.

**Para cada iniciativa sem atividade visível, calcular e reportar:**

```
semanas_restantes   = 12 − semanas_decorridas
esforco_estimado    = valor em semanas do roadmap_iniciativas.md (coluna Esforço)
janela_disponivel   = semanas_restantes − esforco_estimado
```

Classificar a viabilidade com base na janela disponível:

| Janela disponível | Classificação | O que reportar |
|:---|:---|:---|
| ≥ 4 semanas | **Viável** | Ainda confortável, mas monitorar |
| 1–3 semanas | **Janela apertada** — precisa começar em breve | Nomear a semana-limite para início |
| ≤ 0 semanas | **Em risco real** — já não cabe no quarter | Sinalizar claramente; sugerir decisão explícita de adiar ou reduzir escopo |

**Tom:** direto e factual. Se uma iniciativa já não cabe no quarter dado o tempo restante e o esforço estimado, dizer isso claramente — não suavizar. O relatório serve para que os deciders tomem decisões, não para tranquilizá-los.

**Ordenação:** primeiro as iniciativas em risco real (não cabem mais), depois janela apertada, depois viáveis. Dentro de cada grupo, ordenar por impacto (maior R$/mês primeiro).

**Iniciativas sem esforço estimado no roadmap** (marcadas com "–sem"): reportar como "esforço não estimado — viabilidade não calculável; avaliar na sync".

Listar por squad. Se a sync ou transcrição esclarecer o status de alguma iniciativa (ex: "decidido não fazer em Q2"), registrar isso em vez da análise de viabilidade.

Nunca usar termos de Jira — usar "trabalho", "atividade", "iniciativa". Jamais "task", "issue", "epic".

### Seção 4 — Desvios & demandas não planejadas
Por squad: o que consumiu capacity fora do planejado esta semana.
- Descrever o desvio em prosa: o que aconteceu, quanto capacity consumiu e qual o efeito esperado no quarter
- Incluir desvios capturados pela sync (ex: demanda ad-hoc de parceiro, bug operacional relevante)
- Tom neutro e factual — sem labels de severidade em caps lock
- Foco no efeito no negócio, não nos detalhes técnicos
- Se não houver desvios relevantes na semana, registrar isso em uma linha



---

## Passo 8 — Gerar o .docx

Salvar em `/mnt/user-data/outputs/relatorio_semanal_DDMMAAAA.docx`.

### Paleta e configurações visuais

A paleta segue o brand da Neon, extraída do arquivo de referência DeepDive_Payroll_Q1_26.pptx.

```javascript
const C = {
  // Neon brand — extraído do PPTX de referência
  navyDark:  "181F3C",   // fundo escuro principal (slide título)
  navy:      "2D4762",   // azul navy (cabeçalhos de tabela, elementos primários)
  navyLight: "E0E4E4",   // cinza azulado claro (linhas alt de tabela)
  gold:      "FFC800",   // amarelo Neon (accent, destaques, ↩ carry-over)
  blue:      "4472C4",   // azul médio (links, valores informativos)
  blueLight: "CEE8FE",   // azul muito claro (backgrounds de highlight)
  green:     "22C55E",   // verde (positivo, crédito disponível)
  red:       "E24B4A",   // vermelho (alerta, volume operacional acima)
  amber:     "FFC800",   // âmbar/gold (adiantado — mesma cor do gold Neon)
  gray:      "ABB6C1",   // cinza neutro (textos secundários, carry-over info)
  grayLight: "F5F7F8",   // cinza muito claro (rowAlt de tabelas)
  white:     "FFFFFF",
  black:     "000000",

  // Cabeçalhos de coluna na tabela de em andamento
  headerPlan: "2D4762",  // planejado Q2 — navy
  headerQ1:   "7A5200",  // carry-over Q1 — âmbar escuro
  headerNP:   "7A1F1F",  // Q2 não planejado — vermelho escuro
  headerRow:  "2D4762",  // cabeçalho de linha (categorias)
};

// FONTE: DM Sans em todos os elementos sem exceção (confirmado como fonte do brand Neon).

// COR DO TEXTO:
// 1. Texto de conteúdo (body, bullets, células de dados): "181F3C" (navy escuro — mais brand que preto puro)
// 2. Indicadores de status:
//      verde  (C.green)  → crédito disponível / dentro do orçamento
//      âmbar  (C.gold)   → adiantado / atenção
//      vermelho (C.red)  → volume operacional acima do limite / risco
//      azul   (C.blue)   → valores informativos neutros
// NUNCA aplicar cor semântica em texto narrativo.

// Página A4, margens 1,2cm: width:11906, height:16838, margins all:1200
// Body: 10pt (size:20). H1: 14pt bold + borda inferior navy. H2: 11pt bold cor navy.
// H1 border color: C.navy. H2 color: C.navy.
// Tabelas: WidthType.DXA. ShadingType.CLEAR. Linhas alternadas grayLight.
// Cabeçalho de linha de tabela: fundo navy, texto branco.
// Divisor de seção (Planejado / Não planejado): linha em C.navyLight, label em C.navy bold.
```

### Regra de capacidade — os 30% de sustentação (impacta Seção 1 e Seção 4)

O capacity total da squad é dividido em dois blocos:
- **70% — Trabalho decidido:** Criação de Valor + Melhoria UX + Eficiência Técnica + Risco/Regulatório
- **30% — Buffer de sustentação:** Carry-over Q1 + Q2 não planejada + Vol. Operacional (sustentação reativa)

**No gráfico (Seção 1):**
As faixas de Carry-over Q1, Q2 não planejada e Vol. Operacional devem ser exibidas dentro de um bloco visual compartilhado de 30% do throughput total. Mostrar cada faixa individualmente, mas com nota indicando que o conjunto deve caber nos 30%.

```
budget_sustentacao = 0.30 × throughput_quarter
proporcional_hoje  = budget_sustentacao × (semanas_decorridas / 12)
total_nao_planejado = carry_over_done + q2_np_done + vol_op_acumulado
saldo_sustentacao   = total_nao_planejado − proporcional_hoje
```

Sinalizar se o total dos três está consumindo mais do que o proporcional dos 30%.

**Na Seção 4 (Desvios):**
Só reportar como desvio relevante se o conjunto (carry-over + Q2 não planejada + vol. operacional) ultrapassar os 30% de capacity da squad. Se estiver dentro do buffer, registrar apenas como nota informativa sem alarme. O sinal de alerta aparece quando o trabalho não planejado começa a competir com o trabalho decidido dos 70%.

---

## Checklist antes de entregar

- [ ] Paleta Neon aplicada: navy (#2D4762) para cabeçalhos de tabela e H2, gold (#FFC800) para âmbar/adiantado, green (#22C55E) para crédito disponível, texto body em #181F3C, DM Sans em tudo
- [ ] Regra dos 30%: carry-over Q1 + Q2 não planejada + vol. operacional cabem no buffer de 30% — exibir como bloco compartilhado no gráfico com orçamento proporcional (0.30 × tp × semanas/12)
- [ ] Seção 4: desvio relevante apenas se o conjunto (carry-over + Q2 np + vol. op.) ultrapassar os 30% de capacity; se dentro do buffer, registrar como nota informativa sem alarme
- [ ] Contexto de sync e transcrição ingeridos e refletidos nas seções
- [ ] Classificação aplicada na ordem correta: (1) match com roadmap_iniciativas.md → Planejada Q2; (2) épico com issue filha created < 2026-04-01 → Carry-over Q1; (3) issue aberta em Q2 sem match e sem histórico Q1 → Q2 não planejada; (4) labels/tipos reativos → Sustentação Operacional
- [ ] Antecipação de parcelas e outros épicos sem correspondência no roadmap Q2 classificados como Carry-over Q1 (se épico tem histórico de Q1) ou Q2 não planejada (se não tem)
- [ ] Atividades operacionais recorrentes de Reconsignação (processamento de vínculos, rodadas manuais) classificadas como Sustentação Operacional — separadas das melhorias planejadas do roadmap
- [ ] Metas aplicadas sobre o total de issues, comparadas em % — todas as categorias somam 100%
- [ ] Linhas da tabela filtradas (meta=0 e realizado=0 → omitir)
- [ ] Seção 1: gráfico de saldo (Playwright → PNG → ImageRun), seguido da tabela de em andamento
- [ ] Gráfico de saldo: barra horizontal = realizado, linha vertical = meta proporcional de hoje
- [ ] Gráfico de saldo: verde se barra < linha (crédito), âmbar se barra > linha (adiantado)
- [ ] Gráfico de saldo: faixas carry-over Q1 (↩) e Q2 não planejada (⚠) em cinza neutro, sem linha de meta, com badge de contagem absoluta
- [ ] Gráfico de saldo: volume operacional em faixa separada, vermelho se acima do ritmo proporcional
- [ ] Gráfico de saldo: maxRef ancorado em orcQ (quarter inteiro), não em orcHoje
- [ ] Tabela de em andamento: linhas = categorias, colunas = iniciativas, células = quantidade de itens ativos
- [ ] Tabela de em andamento: colunas planejadas Q2 com cabeçalho escuro padrão (#2E2E2E)
- [ ] Tabela de em andamento: colunas carry-over Q1 com cabeçalho âmbar escuro (#7A5200) + prefixo ↩
- [ ] Tabela de em andamento: colunas Q2 não planejada com cabeçalho vermelho escuro (#7A1F1F) + prefixo ⚠
- [ ] Tabela de em andamento: última linha Vol. Operacional em cinza, separada visualmente
- [ ] Seção 2 agrupada em 2 grupos: (1) Planejado Q2 → (2) Não planejado (carry-over + Q2 não planejada com label ↩ ou ⚠); cada iniciativa com sinal de tempo em andamento e risco de entrega quando identificável
- [ ] Visão B removida — não incluir entregues acumulados como tabela separada
- [ ] Seção 3 sem labels CRITICO/ATENCAO — tom informativo, descreve situação e impacto potencial
- [ ] Seção 4 sem labels de severidade em caps lock — prosa neutra e factual
- [ ] Seções 5 e 6 não existem — relatório termina na Seção 4
- [ ] Seção 1: parágrafo de interpretação nomeia diretamente se gasto acumulado em categorias planejadas Q2 é zero após semana 3+ — não suavizar
- [ ] Seção 3 nomeada "Iniciativas que ainda não estão sendo trabalhadas"
- [ ] Seção 3: cada iniciativa inclui cálculo de viabilidade (semanas_restantes − esforço_estimado) com classificação Viável / Janela apertada / Em risco real
- [ ] Seção 3: ordenação por risco primeiro (em risco real → janela apertada → viável), depois por impacto dentro de cada grupo
- [ ] Seção 3: tom direto — se não cabe no quarter, dizer claramente; não suavizar
- [ ] Zero termos de Jira em todo o relatório — sem "task", "subtask", "epic", "story", "issue"
- [ ] Imagem da Visão C com width=780 (mais larga para legibilidade)
- [ ] Seções 2–4 sem termos de Jira — cada item descreve o que é e qual impacto tem
- [ ] .docx salvo com data no nome
- [ ] Download disponibilizado
