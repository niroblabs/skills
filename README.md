# niroblabs

Claude Code / agent skills by **Saifur Rahman Nirob** ([@snirob786](https://github.com/snirob786)).

Each skill is a self-contained [agent skill](https://agentskills.io/specification) in its own repository.

## Skills

| Skill | Use it when… |
|-------|--------------|
| [**go-to-market**](https://github.com/niroblabs/go-to-market) | You have a product or idea and need branding or marketing — naming, visual identity, positioning against a competitor, cheap growth tactics, or a full go-to-market plan. Runs as a senior CMO orchestrating 12 specialist roles through a gated pipeline. |
| [**viral-idea-generator**](https://github.com/niroblabs/viral-idea-generator) | You want viral product ideas for a market (game or app/site), or want to research *why* something went viral and find trending content to borrow. |
| [**viral-feature-advisor**](https://github.com/niroblabs/viral-feature-advisor) | You have an existing product and want improvements plus new features that make it spread — viral loops, shareable artifacts, referral, network effects. |
| [**phase-reorganizer**](https://github.com/niroblabs/phase-reorganizer) | A project's PRD/roadmap has drifted from reality and you want the phases re-bucketed: pull everything done into one pile, re-divide the rest by priority. |
| [**ad-hunter**](https://github.com/niroblabs/ad-hunter) | You have a URL (a landing page, redirect, or "pay" link) and want to find the paid ads pointing at it and where they run — Google, Meta, TikTok, LinkedIn. Traces redirects, reads click-IDs and tracking pixels, then searches public ad-transparency libraries and pulls the creatives. |
| [**app-design-director**](https://github.com/niroblabs/app-design-director) | You want to design, review or redesign a mobile app screen. Chooses a design mode for the app and its users, checks the current market, then builds a studio to compare old and new versions, palettes, photos, motion and screen sizes, with a prompt to continue. |
| [**marvel-illuminati**](https://github.com/niroblabs/marvel-illuminati) | A project is in active development and you want every change watched for collateral damage: other people's modules, regressions, undone fixes, duplicate code, admin and frontend using different tables. Alerts with evidence; an optional hook keeps watch and asks before a push. |

## Install

Clone the skill you want into your personal skills directory:

```bash
git clone https://github.com/niroblabs/go-to-market.git ~/.claude/skills/go-to-market
```

It then loads automatically, or you can invoke it with `/go-to-market`.

## License

MIT — see [LICENSE](LICENSE).
