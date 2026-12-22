# sb-pack-templates

Набор из пяти Markdown-шаблонов для типовых сценариев: встречи, исследования, архитектурные решения (ADR), постмортемы и эксперименты.

Это заготовки для заметок, а не готовые `verified`-записи. Скопируйте нужный шаблон, заполните поля и укажите источники в `src`.

## Что установится

- `plugins/surfaces/sb-pack-templates/` — манифест и правила;
- `templates/sb-pack-templates/meeting.md` — встреча;
- `templates/sb-pack-templates/research.md` — исследование;
- `templates/sb-pack-templates/adr.md` — архитектурное решение;
- `templates/sb-pack-templates/postmortem.md` — постмортем;
- `templates/sb-pack-templates/experiment.md` — эксперимент.

## Установка

Из официального реестра SBP:

```bash
sb install alrevion/sb-pack-templates /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

Можно установить локальный каталог вместо реестра:

```bash
sb install /path/to/sb-pack-templates /path/to/vault
```

Release-архив также поддерживается через `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Как пользоваться

1. Выберите шаблон под задачу и скопируйте его в новую заметку.
2. Заполните только нужные поля; для встречи укажите участника, решения и задачи с `due`.
3. Для ADR укажите контекст, альтернативы, последствия и `supersedes`, если решение заменяет старое.

Подробные правила и поля шаблонов: `plugins/**/USAGE.md`.

## Важно

- Meeting: участники, дата, решения и action items с `due`.
- Research: вопрос, источники, наблюдения и открытые вопросы.
- ADR: контекст, решение, альтернативы, consequences и `supersedes`.
- Postmortem: влияние, timeline, root cause и follow-ups.
- Experiment: гипотеза, метод, данные, результат и следующий шаг.

## Лицензия

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Коммерческая лицензия: `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
