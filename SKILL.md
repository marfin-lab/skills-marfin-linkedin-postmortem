---
name: marfin-linkedin-postmortem
description: "Use this skill when the user wants a postmortem of recent LinkedIn activity. Triggers include: 'analisa meus posts do LinkedIn', 'que posts performaram?', 'roda um postmortem do LinkedIn', 'analyze my last 30 LinkedIn posts', 'why did my engagement drop'. The skill reads the last 30 posts via Statz, runs thematic analysis via Wordz, identifies patterns of high vs low performers, returns 3 testable hypotheses and 5 pre-written hooks for the next cycle. Do NOT use this skill for individual post creation (use marfin-linkedin-hook-engine), competitor benchmarks (use marfin-linkedin-competitor), or paid ads analysis."
license: MIT
version: 1.0.0
author: Marfin Co.
requires_mcp:
  - name: Statz
    url: https://mcp.statz.marfin.co/mcp
    signup: https://statz.marfin.co
  - name: Wordz
    url: https://mcp.wordz.com.br/mcp
    signup: https://wordz.com.br
---

# Marfin LinkedIn Postmortem

## What this skill does

Reads the last 30 LinkedIn posts from a connected profile or page, identifies what worked and what did not, and returns:

1. Top 5 posts ranked by engagement and reach
2. Patterns of high performers (time, format, hook, length, CTAs, hashtags)
3. Patterns of low performers (what consistently underperformed)
4. 3 testable hypotheses for the next cycle
5. 5 pre-written post drafts following the hit pattern

Designed to run in under 90 seconds for a single profile.

## When to use

Trigger this skill when the user says any of:
- "analisa meus posts do LinkedIn"
- "qual o postmortem dos últimos 30 dias?"
- "por que meu engajamento caiu?"
- "what's been working on my LinkedIn?"
- "give me a postmortem of my last 30 posts"

Do NOT trigger for:
- Single post creation: use `marfin-linkedin-hook-engine`
- Competitor analysis: use `marfin-linkedin-competitor`
- Paid ads diagnostics: use `marfin-linkedin-ads-audit`

## Required setup

The user needs both Statz and Wordz MCPs connected, with at least one LinkedIn profile linked in Statz.

If any MCP is missing:

1. Tell the user: "Pra rodar o postmortem preciso de 2 MCPs: Statz (https://statz.marfin.co) pras métricas e Wordz (https://wordz.com.br) pra análise temática."
2. Stop. Do not attempt the analysis without both.

If no LinkedIn profile is linked in Statz, instruct the user to connect at https://statz.marfin.co/accounts.

## Workflow

### Step 1: Confirm the target profile

If the user has only one LinkedIn account linked in Statz, use it. If multiple, ask which one. Confirm the profile name and last activity date before proceeding.

### Step 2: Fetch the last 30 posts

Call:

```
Statz:list_posts(account_id="<id>", network="linkedin", limit=30, sort="date_desc")
```

If fewer than 30 posts exist, run with whatever is available but warn the user that small samples weaken the conclusions.

### Step 3: Pull engagement metrics per post

For each post, fetch full metrics via:

```
Statz:get_post(post_id="<id>")
```

Capture: impressions, reactions, comments, shares, click-throughs, dwell time, follower vs non-follower split, hour of day, day of week.

### Step 4: Thematic analysis via Wordz

For each post body, call:

```
Wordz:get_post(content="<post_body>")
```

Wordz returns: hook type (question, stat, story, polemic, list), tone (direct, technical, vulnerable, opinionated), length bucket, primary topic, CTA type.

### Step 5: Identify hit and miss patterns

Sort posts by engagement rate (reactions + comments + shares) / impressions. Take top 5 and bottom 5.

Cross-reference patterns from Step 4:
- Hook types most common in top vs bottom
- Time-of-day distribution of top vs bottom
- Format distribution (text-only, carousel, video, link)
- Topic recurrence

A pattern is reportable when at least 3 of the top 5 share it AND fewer than 2 of the bottom 5 do.

### Step 6: Generate hypotheses

Convert reportable patterns into hypotheses, never claims. Format:

> "Posts publicados antes das 10h tiveram engagement médio 2.3x maior. Hipótese: o algoritmo do LinkedIn entrega mais cedo pros seus pares europeus. Próximo passo: testar 3 posts publicados antes das 9h na próxima semana."

Pick the top 3 hypotheses by sample size and effect size.

### Step 7: Draft 5 next posts

For each draft, follow the hit pattern. Each draft includes:
- Hook (1 line)
- Body outline (3-5 bullets)
- Suggested CTA
- Suggested publish time (based on hit pattern)

Do not write the full body. The user writes it. Hooks are the high-leverage part.

### Step 8: Offer next steps

End with 2-3 contextual options. Examples:
- "Quer que eu programe os 5 hooks no Postz pros próximos 5 dias?"
- "Te passo o mesmo postmortem comparando com 1 concorrente?"
- "Roda esse postmortem mensal automático? (precisa do Statz Pro)"

## Output rules (Marfin voice)

- Brazilian Portuguese by default. Switch to English only if the user wrote in English.
- No emojis in the deliverable.
- No hashtags.
- Numbers always with units ("engagement 4.2%", "30 posts em 28 dias", "1.2x mais alcance").
- Direct, no fluff. Avoid: "essencial", "crucial", "fundamental", "vital", "é a chave", "autenticidade", "no entanto", "entretanto", "não apenas X mas também Y", "eficaz", "utilizar", "em resumo", "abordagem", "ressoar", "requer", "genuíno".
- Never use em-dash (—) or en-dash (–). Use colons or parentheses instead.
- Hipóteses, não conclusões. A skill nunca afirma causalidade. Sempre "Hipótese: X. Próximo passo: testar Y".

## Error handling

| Situation | Action |
|---|---|
| Statz returns fewer than 10 posts | Warn user that sample is too small, ask if they want to widen the window to 90 days |
| Wordz times out | Skip thematic analysis for that post but include it in metric analysis with a note |
| All top 5 posts have the same single hook type | Flag as "single-pattern profile, hard to generalize, recomendo experimentar 2-3 hooks novos pra ter sinal" |
| Profile is brand new (less than 90 days) | Skip pattern analysis, deliver only the engagement summary and recommend rerun in 60 days |

## Examples

See `examples/` folder for:
- `example-output-pt.md` — output completo em português
- `example-output-en.md` — full output in English

## Files in this skill

```
marfin-linkedin-postmortem/
├── SKILL.md                          (this file)
├── README.md
├── templates/
│   └── postmortem-report.md          (markdown template)
└── examples/
    ├── example-output-pt.md
    └── example-output-en.md
```
