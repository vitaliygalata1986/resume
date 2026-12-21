# Віталій Галата · сайт-резюме

Двомовне резюме та портфоліо Full-Stack Web Developer. Українська версія міститься в [index.html](index.html), англійська — в [en/index.html](en/index.html). Обидві сторінки використовують спільні стилі та локальні зображення. Основний шрифт — Arial із резервним Helvetica. Файли JetBrains Mono для латиниці й кирилиці та [ліцензія SIL OFL](assets/fonts/OFL-JetBrains-Mono.txt) зберігаються в `assets/fonts/`.

## Локальний перегляд

1. Відкрийте `index.html` у браузері.
2. Перейдіть на англійську версію через перемикач **EN**. Посилання, стилі й зображення працюють також через `file://`.

Для перегляду через HTTP можна запустити в корені репозиторію сервер зі стандартної бібліотеки Python:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Відкрийте [українську сторінку](http://127.0.0.1:8000/) або [англійську сторінку](http://127.0.0.1:8000/en/). Для `http://resume.loc/` локальний вебсервер має розпізнавати цей домен і використовувати `/var/www/resume.loc` як корінь сайту.

## Публікація на GitHub Pages

Опубліковані версії сайту · [Українська](https://vitaliygalata1986.github.io/resume/) · [English](https://vitaliygalata1986.github.io/resume/en/)

1. Завантажте файли проєкту в корінь потрібної гілки репозиторію GitHub.
2. У **Settings → Pages → Build and deployment → Source** виберіть **Deploy from a branch**.
3. Виберіть гілку з файлами сайту, папку **/(root)** і натисніть **Save**.
4. Відкрийте адресу, яку покаже GitHub Pages. Англійська версія доступна за шляхом `en/` від цієї адреси. Відносні посилання підтримують публікацію в підкаталозі репозиторію.

[Налаштування джерела публікації GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Публікація на Vercel

1. Створіть Deployment через **Add New → Project** та імпортуйте Git-репозиторій.
2. Залиште корінь репозиторію в **Root Directory** і виберіть **Other** у **Framework Preset**.
3. Для **Build Command** увімкніть **Override** і залиште поле порожнім. **Output Directory** має вказувати на корінь `.`. Проєкт відкривається як статичні файли без встановлення залежностей.
4. Натисніть **Deploy**. Відкрийте видану адресу та перевірте українську версію й підкаталог `en/`.

[Налаштування статичного проєкту Vercel](https://vercel.com/docs/builds/configure-a-build#skip-build-step)

## Друк і PDF

Відкрийте потрібну мовну версію та натисніть **Ctrl+P** (на macOS **⌘P**). Виберіть формат **A4** і за потреби **Зберегти як PDF**. Стилі друку в `assets/css/print.css` залишають контакти, навички, досвід, освіту та вибрані власні проєкти. Для чистого макета вимкніть браузерні колонтитули в діалозі друку.

## Оновлення резюме

- Оновлюйте інформацію в обох HTML-файлах, зберігаючи спільні ідентифікатори секцій і відносні шляхи.
- [Портрет](assets/images/avatar.webp) і [сертифікат ШАГ](assets/images/serteficat.jpg) зберігаються в `assets/images/`, а [свідоцтва про підвищення кваліфікації](assets/documents/professional-development-certificates.pdf) — в `assets/documents/`. Щоб раніше надіслані посилання працювали, під час заміни PDF оновлюйте також [копію за старою адресою](foto/professional-development-certificates.pdf).
- Перелік питань до джерел і матеріалів для публікації міститься в [TODO.md](TODO.md).
