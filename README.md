# YouTalk — вeрстка блога

Статический макет блога YouTalk: список публикаций и страница статьи.

## Макет

[Figma — YouTalk Blog (Копия)](https://www.figma.com/design/UncjBBRX8fM6ToqUgJlAF0/Youtalk---Blog--Copy-?node-id=0-1&t=l3TPuJ6E939RfPgl-1)

## Страницы

- `index.html` — лента блога с фильтрами по темам
- `post.html` — развeрнутая статья с боковой колонкой

## Стек

- HTML5
- CSS3: кастомные свойства, Flexbox, Grid, media queries
- SVG и PNG из макета

## Запуск

Откройте `index.html` в браузере — сборка не нужна.

## Файлы стилей

```
css/
  core.css         — сброс, палитра, layout-wrap, кнопки cta
  topbar.css       — верхняя панель и мобильное меню
  blog.css         — лента и карточки post-card
  site-footer.css  — подвал и форма подписки
  post.css         — страница статьи, виджеты sidebar
icons/
images/
```

## Брейкпоинты

| Ширина | Режим |
|--------|-------|
| ≥ 1200px | Desktop |
| 768–1199px | Tablet |
| ≤ 767px | Mobile |
