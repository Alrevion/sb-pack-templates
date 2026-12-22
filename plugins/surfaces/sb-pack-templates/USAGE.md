# sb-pack-templates

Набор из пяти Markdown-шаблонов для типовых сценариев: встречи, исследования, архитектурные решения (ADR), постмортемы и эксперименты.

## Правила

- Meeting: участники, дата, решения и action items с `due`.
- Research: вопрос, источники, наблюдения и открытые вопросы.
- ADR: контекст, решение, альтернативы, consequences и `supersedes`.
- Postmortem: влияние, timeline, root cause и follow-ups.
- Experiment: гипотеза, метод, данные, результат и следующий шаг.

## Файлы

- `plugins/surfaces/sb-pack-templates/` — манифест и правила;
- `templates/sb-pack-templates/meeting.md` — встреча;
- `templates/sb-pack-templates/research.md` — исследование;
- `templates/sb-pack-templates/adr.md` — архитектурное решение;
- `templates/sb-pack-templates/postmortem.md` — постмортем;
- `templates/sb-pack-templates/experiment.md` — эксперимент.

Пак декларативный: без исполняемого кода. Шаблоны и правила используются пользователем или агентом; автоматических записей в `memory/` нет.
