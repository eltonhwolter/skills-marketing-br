# Skills de Marketing BR para Claude Code

Skills abertas para o [Claude Code](https://claude.com/claude-code), escritas em português, para quem trabalha com marketing digital no Brasil e não programa. Cada skill ensina o Claude a fazer uma tarefa do dia a dia do jeito que funciona no mercado brasileiro.

> **English:** Open-source Claude Code skills written in Brazilian Portuguese for marketers who don't code: high-converting sales pages and a UI/UX design guide for web and mobile (accessibility, responsive layout, typography, color, motion). Most open agent tooling is English-only; this fills that gap for Portuguese speakers.

## Skills

| Skill | O que faz |
|---|---|
| [`pagina-de-vendas`](skills/pagina-de-vendas/SKILL.md) | Cria páginas de vendas e de captura completas: briefing, estrutura em 10 blocos (hero, problema, solução, prova social, oferta, garantia, FAQ, CTA), design, copy persuasivo e HTML responsivo pronto para publicar. |
| [`ux`](skills/ux/SKILL.md) | Guia de UI/UX para web e mobile: acessibilidade (WCAG 2.2), responsividade mobile-first, tipografia, paletas, espaçamento, animações, formulários e navegação. |

## Instalar

1. Instale o [Claude Code](https://claude.com/claude-code).
2. Baixe o repositório:

```bash
git clone https://github.com/eltonhwolter/skills-marketing-br.git
```

3. Copie as skills que quiser para `~/.claude/skills/`:

```bash
cp -R skills-marketing-br/skills/* ~/.claude/skills/
```

No Windows, a pasta é `C:\Users\SEU_USUARIO\.claude\skills\`.

4. No Claude Code, peça pelo assunto, por exemplo: *"cria uma página de vendas para o meu curso de confeitaria"* ou *"revisa a acessibilidade desta landing page"*.

## Contribuir

Issues e pull requests são bem-vindos, principalmente:
- exemplos de páginas por nicho (saúde, finanças, educação, serviços locais);
- melhorias de acessibilidade e performance no HTML gerado;
- novas skills de marketing em português.

## Licença

[MIT](LICENSE) © Elton Wolter
