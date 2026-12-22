# sb-pack-templates

Five Markdown templates for common workflows: meetings, research, architectural decision records (ADRs), postmortems, and experiments.

These are starting points for notes, not verified records. Copy the needed template, fill in the fields, and keep sources in `src`.

## What gets installed

- `plugins/surfaces/sb-pack-templates/` — plugin manifest and rules;
- `templates/sb-pack-templates/meeting.md` — meeting;
- `templates/sb-pack-templates/research.md` — research;
- `templates/sb-pack-templates/adr.md` — architectural decision record;
- `templates/sb-pack-templates/postmortem.md` — postmortem;
- `templates/sb-pack-templates/experiment.md` — experiment.

## Installation

From the official SBP registry:

```bash
sb install alrevion/sb-pack-templates /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

You can also install a local directory instead of the registry:

```bash
sb install /path/to/sb-pack-templates /path/to/vault
```

A release archive is also supported through `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Usage

1. Choose a template for the task and copy it into a new note.
2. Fill in only the fields you need; for a meeting, include participants, decisions, and action items with `due`.
3. For an ADR, include context, alternatives, consequences, and `supersedes` when it replaces an earlier decision.

Detailed rules and template fields: `plugins/**/USAGE.md`.

## Important

- Meeting: participants, date, decisions, and action items with `due`.
- Research: question, sources, observations, and open questions.
- ADR: context, decision, alternatives, consequences, and `supersedes`.
- Postmortem: impact, timeline, root cause, and follow-ups.
- Experiment: hypothesis, method, data, result, and next step.

## License

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Commercial licensing: see `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
