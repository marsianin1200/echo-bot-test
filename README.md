
# Telegram Bot — Hardcoded Token (Railway)

Простейший echo-бот на `python-telegram-bot` для деплоя через Railway.

## Деплой на Railway
1. Создай новый репозиторий на GitHub и залей все файлы из этого архива.
2. На Railway: **New Project → Deploy from GitHub repo → выбери репо**.
3. В настройках сервиса:
   - **Service Type:** `Worker` (важно).
   - Переменные окружения не нужны, токен уже вшит в `bot.py`.
   - **Start Command:** `python bot.py` (или оставь `Procfile`).
4. Нажми Deploy. Как задеплоится — открой Телеграм и напиши боту `/start`.

### Замечания
- Токен уже захардкожен в `bot.py`. Этот вариант небезопасный, подходит только для теста.
- Используется long polling — никаких вебхуков/доменов не нужно.
