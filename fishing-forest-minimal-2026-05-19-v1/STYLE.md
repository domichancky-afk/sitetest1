# fishing-forest-minimal — стиль v1

> Тишина у воды — магазин снастей, где каждый элемент передаёт спокойствие раннего утра на реке, а не агрессию распродажи

**Signature Feature:** Hover на карточке товара — box-shadow расходится кольцами как круги на воде, scale 1.02, 300ms ease-out

## Изначальный запрос пользователя

```
смотри стиль для сайта по продажи предметов для рыбалки минимализм в цветах леса шрифты толстые и все окруленно
```

## Что собрано в рецепт

### custom_motion

- **Custom motion для «магазин товаров для рыбалки»** (ANIMATION)
- **Custom motion для «магазин товаров для рыбалки»** (ANIMATION)

### primary_palette

- **Veranda Color** (PALETTE) — Базовая палитра: #0D1F17 тёмная вода (фон), #1C3A2A лесной зелёный (поверхности), #3D6B4F мох (акцентные блоки), #F2EDE4 туманный крем (текст/светлые секции), #C8873A янтарь (CTA-акцент). Контраст крем на тёмной воде — 12:1.

### headline_font

- **The League of Moveable Type** (FONT) — Display / headline: Nunito ExtraBold 900 — максимально округлый, жирный, без острых углов. Размер заголовков от 64px. Letter-spacing -0.02em.

### body_font

- **Sidebar** (FONT) — Body: Nunito Regular 400 / SemiBold 600 — та же гарнитура, единая округлая система. 16-18px, line-height 1.6.

### gradient

- **WebGradients** (GRADIENT) — Hero-градиент: linear-gradient(160deg, #0D1F17 0%, #1C3A2A 60%, #2A4D38 100%) — глубина леса уходящего в темноту. Поверх — тонкий noise-texture 4% opacity для органики.

### icon

- **ICON9** (ICON) — Иконки снастей, удочек, крючков — монолинейные, stroke 2px, с закруглёнными концами (linecap: round). Цвет #F2EDE4 на тёмном фоне, #0D1F17 на светлом.

### ui_block

- **Lettering challenge for typism on ocassion of women's day 2026** (UI_BLOCK) — Карточка товара: border-radius 24px, фон #1C3A2A, padding 24px. Фото товара занимает 60% высоты карточки с object-fit: cover и border-radius 16px. Название — Nunito 900, 20px, крем. Цена — янтарь #C8873A, 18px semibold. Кнопка «В корзину» — pill-форма (border-radius 999px), фон янтарь, текст тёмный.

### copywriting

- **Tony Chan** (COPYWRITING) — Тон голоса: спокойный, знающий, без суеты. Hero H1: «Всё для тишины у воды». Подзаголовок: «Снасти, которые не подводят — ни на рассвете, ни в шторм». CTA: «Смотреть снаряжение». Карточка товара: короткое описание в 1 строку — факт о применении, без прилагательных-пустышек.

## Как использовать

1. Скопируй содержимое `claude-design-snippet.md` в свой промпт для нового сайта в Claude Code.
2. Используй `palette.css` / `palette.json` в Tailwind config или CSS-переменных.
3. Превью референсов лежат в `inspiration/`.
