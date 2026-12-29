# Agent Skills — Operations

Operations skills that work from files you already have: measure a support queue from a ticket export, audit a spreadsheet without destroying its formulas, and handle PDFs without leaking what you meant to remove. Each skill is a self-contained `SKILL.md`.

## Skills

| Skill | What it does |
| --- | --- |
| [support-queue-numbers](skills/support-queue-numbers/SKILL.md) | SLA attainment and breach risk, staffing per interval, and topic routing from a helpdesk export |
| [spreadsheet-audit-trail](skills/spreadsheet-audit-trail/SKILL.md) | Profile, clean, reconcile and analyse workbooks on a copy, with a change log |
| [pdf-safe-handling](skills/pdf-safe-handling/SKILL.md) | Extract, merge, split, redact and verify PDFs with visual and structural checks |

## Install

```bash
npx skills add 2873928369s-wq/agent-skills-operations
```

Or copy any folder under `skills/` into your agent's skills directory.

## License

MIT. See [LICENSE](LICENSE).
