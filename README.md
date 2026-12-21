# GHOSTLINE — Деплой на Vercel

## Файлы в архиве
- `vercel.json` — маршрутизация `/api/*` на Serverless-функцию и статики на `/public/*`
- `package.json` — конфигурация проекта
- `api/index.js` — REST API (регистрация/вход, профиль, корзина, заказы, поддержка, админ-панель)
- `api/_store.js` — файловое хранилище с шифрованием `AES-256-GCM`, хешированием `scrypt` и автосидом 420 пользователей
- `public/index.html` — фронтенд магазина

## Загрузка на Vercel
1. Распакуйте `ghostline_vercel.zip` в папку проекта.
2. Залейте папку в репозиторий GitHub/GitLab или установите Vercel CLI:
   ```bash
   npm i -g vercel
   vercel
   ```
3. В **Vercel Dashboard → Project → Settings → Environment Variables** добавьте:
   - `GL_MASTER_KEY` — длинный случайный ключ шифрования БД (обязательно для продакшена)
   - `GL_ADMIN_CODE` — `179653`
4. Нажмите **Deploy**.

> Важно: на бесплатном/стандартном Vercel каталоги вне внешнего хранилища эфемерны между холодными стартами. Для постоянного хранения 400+ пользователей и заказов в продакшене подключите внешнюю БД (например, Supabase/Postgres или Vercel Blob) в `api/_store.js`.
