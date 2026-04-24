---
name: radar-semanal-consignado
description: >
  Use esta skill sempre que o usuário pedir para gerar o Radar Semanal de
  Engenharia da BU Consignado. O Radar é o resumo executivo do relatório
  detalhado — cabe em uma mensagem Slack, vai direto ao ponto e inclui os
  tópicos de discussão da sync já formatados no nome do GPM.
---

# Skill: Radar Semanal de Engenharia — BU Consignado

## Quando usar
- "Gera o radar semanal"
- "Radar da semana"
- "Resumo executivo do consignado"
- "Slack do consignado"

## Relação com o relatório detalhado
O Radar **não substitui** o relatório detalhado — ele é a entrada para a sync e o
canal de comunicação com a BU. Quem quiser o detalhe clica no link do relatório.
Gerar sempre após o relatório detalhado, pois os dados do Radar vêm dele.

---

## Passo 1 — Definir o período

Mesmo período do relatório detalhado: os 7 dias corridos anteriores ao dia em que
o Radar é solicitado.

```
semanas_decorridas = dias corridos desde 01/04 ÷ 7
semanas_restantes  = 12 − semanas_decorridas
```

---

## Passo 2 — Extrair os dados do relatório detalhado

O Radar não busca dados novos no Jira — usa o que já foi calculado no relatório
detalhado da mesma semana. Extrair:

| Dado | Origem |
|:---|:---|
| Status de cada squad (🟢 🟡 🔴) | Seção 1 — interpretação do gráfico |
| Número de entregas planejadas Q2 concluídas | Visão C — gasto acumulado por categoria |
| Número total de demandas no buffer de sustentação | Carry-over + Q2 não planejado + vol. op. acumulado |
| Orçamento proporcional do buffer hoje | 0.30 × throughput × (semanas_decorridas / 12) |
| Iniciativas planejadas Q2 sem atividade visível | Seção 3 do relatório detalhado |
| Iniciativas ativas por squad | Seção 2 do relatório detalhado |

### Critério de status por squad

| Status | Critério |
|:---|:---|
| 🟢 Saudável | Entregas planejadas Q2 em curso, buffer dentro do orçamento |
| 🟡 Atenção | Zero entregas planejadas Q2 concluídas após semana 3+, OU buffer levemente acima |
| 🔴 Crítico | Buffer de sustentação claramente acima do orçamento do quarter |
| ⚪ Sem dados | Sem acesso ao projeto (ex: PDN) |

---

## Passo 3 — Calcular viabilidade das iniciativas sem atividade

Para cada iniciativa sem atividade visível (Seção 3 do relatório detalhado):

```
janela_disponivel = semanas_restantes − esforco_estimado
```

| Janela disponível | Classificação |
|:---|:---|
| ≥ 4 semanas | Viável — monitorar |
| 1–3 semanas | Janela apertada — nomear semana-limite de início |
| ≤ 0 semanas | Em risco real — não cabe mais no quarter |

**Regra da semana-limite de início:**
```
semana_limite_inicio = semanas_decorridas + janela_disponivel
```
Só mencionar a semana-limite quando a janela for apertada (1–3 semanas).
Quando a janela for ≥ 4, dizer apenas "ainda viável, mas monitorar".
Nunca dizer "precisa começar até a semana X" quando a janela ainda é confortável.

**Frase de capacity agregado (quando total de esforço > capacity útil restante):**
```
capacity_util_restante = throughput_quarter × (semanas_restantes / 12) × 0.70
```
Se a soma dos esforços estimados das iniciativas sem atividade superar
`capacity_util_restante`, usar a frase:
> "O roadmap tem mais iniciativas do que o capacity restante do quarter comporta.
> A squad precisará decidir explicitamente o que fica de fora."

Nunca misturar unidades diferentes (semanas de esforço vs. itens de throughput)
na mesma frase sem explicar a relação.

---

## Passo 4 — Selecionar os tópicos de discussão

Listar os tópicos de discussão agrupados por squad — sem formato de owner/label,
sem nome de decider. Máximo 2 tópicos por squad, priorizados por impacto financeiro.

Critérios de seleção (em ordem de prioridade):
1. Iniciativa de alto impacto (> R$ 3M/mês) sem atividade visível após semana 3+
2. Buffer de sustentação claramente acima do orçamento, com iniciativas de valor bloqueadas
3. Decisão de priorização necessária (ex: o que fica de fora do quarter)

Cada tópico deve:
- Ter uma pergunta clara e acionável
- Mencionar o impacto financeiro quando disponível
- Ser curto — máximo 2 linhas
- **NÃO mencionar nomes de pessoas**
- **NÃO usar formato `[owner][label]`** — só o tópico em si

---

## Passo 5 — Montar o Radar

### Formato Slack (mrkdwn) — saída padrão

```
🗺️ *Radar Semanal de Engenharia — BU Consignado*
*Semana [N] de 12 · Q2 2026 · [DATA_INICIO]/[MES] a [DATA_FIM]/[MES] · [PCT]% do quarter decorrido*
━━━━━━━━━━━━━━━━━━━━━━━━

[EMOJI_STATUS] *In-App* · [LABEL_STATUS]
> [LINHA_DIAGNOSTICO]
> • [BULLET status/entrega 1]
> • [BULLET status/entrega 2]
> • ⚠️ [BULLET risco ou destaque negativo]
> • ✅ [BULLET positivo quando houver]
> • 💬 [TOPICO DE DISCUSSAO — pergunta acionável]
> • 💬 [TOPICO DE DISCUSSAO 2 — omitir se não houver]

[EMOJI_STATUS] *Pós-Vendas* · [LABEL_STATUS]
> [LINHA_DIAGNOSTICO]
> • [BULLET 1]
> • [BULLET 2]
> • ⚠️ [BULLET risco]
> • ✅ [BULLET positivo quando houver]
> • 💬 [TOPICO DE DISCUSSAO]

⚪ *Out-App* · [LABEL_STATUS]
> [LINHA_DIAGNOSTICO]

━━━━━━━━━━━━━━━━━━━━━━━━
📄 _→ Relatório detalhado completo: [LINK]_
```

### Regras de formatação

**Linha de diagnóstico (primeira linha de cada squad, em blockquote):**
- Máximo 1 linha
- Inclui o número-chave em negrito quando houver (ex: `*0* entregas planejadas Q2 concluídas`)
- Tom direto — não suavizar

**Bullets de status (sem prefixo, ⚠️ ou ✅):**
- Informações neutras: sem prefixo
- Riscos ativos: prefixo ⚠️
- Pontos positivos: prefixo ✅
- Nunca usar termos de Jira (task, epic, issue, story)
- Linguagem de negócio — o que é a iniciativa e qual o impacto

**Bullets de discussão (prefixo 💬):**
- Sempre ao final dos bullets de cada squad
- Pergunta direta e acionável, com impacto financeiro quando disponível
- Máximo 2 por squad
- Sem nome de pessoas

**Link do relatório:**
- Sempre na última linha, após o separador
- Substituir `[LINK]` pela URL do .docx quando disponível

### Instrução de colagem no Slack
Sempre incluir ao final, após entregar o texto:
> *Dica: use Ctrl+Shift+V (Cmd+Shift+V no Mac) para colar no Slack — preserva a formatação mrkdwn corretamente.*

---

## Checklist antes de entregar

- [ ] Dados extraídos do relatório detalhado da mesma semana — sem busca nova no Jira
- [ ] Status de cada squad com critério correto (🟢 🟡 🔴 ⚪)
- [ ] Linha de diagnóstico com número-chave em negrito
- [ ] Bullets de status (sem prefixo, ⚠️, ✅) antes dos bullets de discussão
- [ ] Bullets de discussão (💬) ao final dos bullets de cada squad — máximo 2 por squad
- [ ] Tópicos de discussão sem nome de pessoas, com pergunta acionável
- [ ] Viabilidade calculada com fórmula correta: `janela = semanas_restantes − esforço`
- [ ] Semana-limite de início mencionada APENAS quando janela ≤ 3 semanas
- [ ] Frase de capacity agrupado sem misturar unidades diferentes
- [ ] Link do relatório detalhado no rodapé
- [ ] Dica de colagem incluída após o texto
- [ ] Zero termos de Jira em todo o Radar
