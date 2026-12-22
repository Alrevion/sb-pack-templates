# sb-pack-templates

Five Markdown templates for common workflows: meetings, research, architectural decision records (ADRs), postmortems, and experiments.

## Rules

- Meeting: participants, date, decisions, and action items with `due`.
- Research: question, sources, observations, and open questions.
- ADR: context, decision, alternatives, consequences, and `supersedes`.
- Postmortem: impact, timeline, root cause, and follow-ups.
- Experiment: hypothesis, method, data, result, and next step.

## Files

- `plugins/surfaces/sb-pack-templates/` — plugin manifest and rules;
- `templates/sb-pack-templates/meeting.md` — meeting;
- `templates/sb-pack-templates/research.md` — research;
- `templates/sb-pack-templates/adr.md` — architectural decision record;
- `templates/sb-pack-templates/postmortem.md` — postmortem;
- `templates/sb-pack-templates/experiment.md` — experiment.

This is a declarative pack with no executable code. Users or agents apply the templates and rules; there are no automatic writes to `memory/`.
