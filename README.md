# ФранкоБот — офіційний сайт

Статичний лендинг сервісу **ФранкоБот** (розклад занять ЖДУ ім. Івана Франка та НЛІФ у Telegram) з адаптивною світлою і темною темою Liquid Glass. Не потребує збірки (чисті HTML/CSS/JS).

- Бот: [@NLIF_UA_BOT](https://t.me/NLIF_UA_BOT)
- Офіційний канал: [@frankobot_zt](https://t.me/frankobot_zt)
- Підтримка: [@NLIF_Support](https://t.me/NLIF_Support)
- За підтримки команди [ІнфоЧек](https://t.me/infochek_zt)

## Структура

```text
frankobot-site/
├── index.html   # Головна сторінка (адаптивна світла/темна тема)
├── img/         # Аватарки, скріншоти бота і Mini App, QR-код
├── _headers     # Заголовки безпеки (CSP) і кеш для Cloudflare Pages
├── _redirects   # Короткі посилання (/bot, /channel, /support)
└── robots.txt   # Індексація пошуковиками
```

## Як завантажити на GitHub

```bash
cd frankobot-site
git init
git add .
git commit -m "Initial commit: FrankoBot site"
git branch -M main
git remote add origin https://github.com/<твій-юзернейм>/frankobot-site.git
git push -u origin main
```

## Як підключити до Cloudflare Pages

1. Відкрий **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**.
2. Обери репозиторій `frankobot-site`.
3. Налаштування збірки:
   - **Framework preset:** `None`
   - **Build command:** *(залишити порожнім)*
   - **Build output directory:** `/` (або порожньо)
4. Натисни **Save and Deploy** — сайт задеплоїться автоматично за ~20 секунд.
5. За потреби підключи власний домен у вкладці **Custom domains** (SSL видається автоматично).
