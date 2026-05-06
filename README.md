# marfin-linkedin-postmortem

Diagnóstico dos seus últimos 30 posts no LinkedIn em 90 segundos, dentro do Claude.

## O que essa Skill faz

- Lê os últimos 30 posts via Statz (alcance, reações, comentários, dwell)
- Roda análise temática via Wordz em cada post
- Identifica padrões dos hits e dos misses
- Devolve 3 hipóteses testáveis (não conclusões)
- Sugere 5 próximos posts com hooks pré-escritos seguindo o padrão dos hits

## Demo

Pergunta no Claude: *"roda um postmortem do meu LinkedIn"*

Resposta em ~90s: top 5 posts, padrões cruzados, 3 hipóteses, 5 hooks pro próximo ciclo.

## Como instalar

### Opção 1: Claude.ai (web/desktop)

1. Conecte os MCPs Statz e Wordz nas suas integrações
2. Suba esse repo como skill personalizada na sua conta
3. Pergunte "analisa meus últimos 30 posts do LinkedIn"

### Opção 2: Claude Code

```bash
git clone https://github.com/marfin-lab/skills-marfin-linkedin-postmortem.git ~/.claude/skills/marfin-linkedin-postmortem
```

E configure os MCPs Statz e Wordz no seu `~/.claude/mcp.json`.

## Pré-requisitos

- Conta Statz (free funciona pra 1 análise/mês): https://statz.marfin.co
- Conta Wordz (free funciona pra 1 análise/mês): https://wordz.com.br
- Pelo menos 1 perfil LinkedIn linkado no Statz
- 30+ posts publicados no perfil ou página

## Roadmap

- [x] V1: postmortem 30 posts + padrões + hipóteses + hooks
- [ ] V2: comparação com 2 concorrentes na mesma execução
- [ ] V3: agendamento automático dos hooks no Postz

## Licença

MIT. Use, modifique, redistribua. Cite a Marfin se publicar derivada.

## Outras Skills da Marfin

| Skill | O que faz |
|---|---|
| [marfin-seo-quickaudit](https://github.com/marfin-lab/skills-marfin-seo-quickaudit) | Auditoria SEO de qualquer URL em 60s |
| [marfin-cnpj-dossie](https://github.com/marfin-lab/skills-marfin-cnpj-dossie) | Dossiê completo de qualquer CNPJ brasileiro |
| [marfin-keyword-opportunity](https://github.com/marfin-lab/skills-marfin-keyword-opportunity) | Encontra keywords em posição 8-20 (quick wins) |

Catálogo completo: https://marfin.co/skills

---

Feito por [Marfin Co.](https://marfin.co) — venture builder de produtos com IA.
