# AGENTS.md — Таблиця відвідувань гуртка з залишком занять

Завдання DevGuide: https://devguide.com.ua/practice/attendance-subscription-sheet · starter v1.0.0 · категорія: automation

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- journal: Є 20 навчальних ID і 12 дат занять.
- balance: Залишок рахується з усіх підтверджених оплат та відміток.
- colors: Жовтий при 1–2 заняттях, червоний при нулі або від’ємному залишку.
- attention: Окремий список показує лише тих, кому потрібна увага.
- new-payment: Нова оплата додає 8 занять без зміни формул і не дублюється.

Паспорт: `task.slug` = `attendance-subscription-sheet`, `task.version` = `1.0.0`.
