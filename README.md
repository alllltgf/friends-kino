# FRIENDS KINO

Совместный просмотр YouTube в Telegram мини‑приложении: комнаты, синхронизированный плеер и чат. VK будет добавлен отдельным адаптером.

## Быстрый старт
1) Скопируйте `.env.example` → `.env` и задайте переменные:
   - BOT_TOKEN={{TELEGRAM_BOT_TOKEN}}
   - PORT=8080
   - WEB_APP_URL=http://localhost:8080/app
2) Установите зависимости:
   npm i
3) Запуск разработки (сервер + бот):
   npm run dev
4) Откройте веб‑приложение:
   http://localhost:8080/app?room=test

### Бот
- В BotFather создайте бота (например, FRIENDS KINO), вставьте токен в `.env`.
- Команда /start открывает мини‑приложение с комнатой, /newroom создаёт новую.

### Деплой в Telegram WebApp
- Нужен HTTPS‑домен. Для локального теста используйте ngrok и поставьте WEB_APP_URL на https‑ссылку.
- В BotFather укажите WebApp URL для инлайн‑кнопки.

### Деплой на Render
1) Загрузите проект в новый GitHub репозиторий.
2) На render.com: New → Web Service → выберите репозиторий. Render увидит Dockerfile.
3) В Variables добавьте:
   - BOT_TOKEN — токен бота
   - WEB_APP_URL — https://<YOUR_RENDER_DOMAIN>/app
4) Дождитесь деплоя. Проверьте /health и откройте WebApp по WEB_APP_URL.
5) В Telegram /start — кнопка откроет мини‑приложение.

### План VK
- Добавить второй источник через IFrame/SDK VK и переключатель источников. После подтверждения домена и CORS реализуем синхронизацию по тем же событиям Socket.IO.
