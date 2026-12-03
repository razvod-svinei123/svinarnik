# Часть 2. Чек-лист «Проверка внутренней оптимизации»

Домен `remont-nb.example.ru` — условный, замените на свой во всех файлах.

| № | Пункт | Статус | Как проверено |
|---|---|---|---|
| 1 | Валидный HTML5, семантические теги (`header`, `nav`, `main`, `section`, `article`, `address`, `footer`) | ✅ локально / ⏳ онлайн | Структура проверена скриптом; прогоните `index.html` через https://validator.w3.org/ |
| 2 | Один `h1`, иерархия h2 → h3 без пропусков (1 × h1, 8 × h2, 17 × h3) | ✅ | Подсчёт тегов |
| 3 | Метаданные: `title` 64 симв., `description` 152 симв., `keywords` 8 фраз / 220 симв. | ✅ | Подсчёт длины |
| 4 | `robots.txt` в корне; (1) лежит в `/robots.txt`, (2) синтаксис без опечаток, (3) основное открыто, `/admin/ /temp/ /cache/` закрыты, указан Sitemap | ✅ | Визуально + Яндекс.Вебмастер → «Анализ robots.txt» |
| 5 | `sitemap.xml`: 7 страниц (главная, услуги, цены, гарантии, контакты, бренды, срочный ремонт) | ✅ well-formed | Разобран XML-парсером; онлайн: https://www.xml-sitemaps.com/validate-xml-sitemap.html |
| 6 | Изображения: WebP, quality 80, 2–4 КБ (плейсхолдеры), `alt` с ключами без спама, `width/height`, `loading="lazy"` (кроме hero) | ✅ | `alt` у всех `img` |
| 7 | Адаптивность: mobile-first, `rem`/`em`, `clamp()`, `max-width:100%`, `viewport` | ✅ | CSS; проверьте DevTools (320–1440 px) |
| 8 | Доступность: skip-link, `:focus-visible`, `aria-label`, `scope` в таблице, контраст, светлая/тёмная тема, `prefers-reduced-motion` | ✅ | CSS/HTML; проверьте Lighthouse → Accessibility |
| 9 | Производительность: нет JS и внешних ресурсов, preload hero, один CSS | ✅ | Lighthouse → Performance |
| 10 | Canonical, robots meta, `lang="ru"` | ✅ | `<head>` |

**Список изображений:** `img/hero-remont-noutbukov.webp` (1200×630), `img/garantiya-na-remont.webp` (800×400), `img/chistka-noutbuka.webp` (800×400) — WebP, q=80. Это заглушки: замените реальными фото и пересожмите (`cwebp -q 80`).
