# unionstores-design.github.io

Сайт инструментов **Asstellaris** — инструменты для малого бизнеса (статический сайт на GitHub Pages).

## Страницы

- `/` — лендинг инструментов: https://unionstores-design.github.io/
- `/kalkulyator-dohoda-za-smeny/` — калькулятор дохода за смену (бесплатно, анонимно, расчёт в браузере)
- `/tools/template.html` — шаблон новой страницы инструмента

## Связанное

- Витрина инструментов в Telegram: https://t.me/g_union_store_bot
- Канал с разборами: https://t.me/asstellaris_n

## Обновления

Файлы публикуются через GitHub Contents API (утилита `github_api.py` в
`developer/tools/004-site/` проекта): каждый файл — коммит в `main`, Pages
пересобирает сайт автоматически (~1 минута). Инструкция по добавлению
инструмента — в `developer/tools/004-site/README.md` проекта.
