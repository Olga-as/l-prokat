# Прокат горных лыж — Прокат Любимый

Статичная страница «Прокат горных лыж» для показа клиенту. Утверждённый макет
страницы «Услуга» бренда «Прокат Любимый».

## Состав

- `index.html` — разметка страницы
- `style.css` — стили (токены + компоненты)
- `images.jpg`, `gl.jpg`, `gornye-lizy-clienty-3.jpg` — фотографии

Страница самодостаточна: все файлы лежат в одной папке. Единственные внешние
зависимости — шрифты Google Fonts (Geologica, PT Serif) и карта Яндекс в блоке
контактов, для их загрузки нужен интернет.

## Как посмотреть локально

Открыть `index.html` двойным кликом в любом браузере.

## Как показать клиенту через GitHub Pages

### Вариант 1 — через Actions (рекомендуется, папка остаётся как есть)

1. Загрузите репозиторий на GitHub (папка `gornye-lyzhy` пусть останется на
   своём месте).
2. В настройках репозитория: **Settings → Pages → Source → GitHub Actions**.
3. Добавьте в репозиторий файл `.github/workflows/pages.yml`:

```yaml
name: Deploy preview to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: gornye-lyzhy

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

После первого запуска Actions страница будет доступна по адресу вида
`https://<user>.github.io/<repo>/`.

### Вариант 2 — Deploy from a branch (папка `/docs`)

1. Переместите содержимое этой папки в `docs/` в корне репозитория
   (файл `index.html` должен оказаться в `docs/index.html`).
2. **Settings → Pages → Source → Deploy from a branch → branch: main → folder:
   `/docs` → Save**.
3. Страница появится по адресу `https://<user>.github.io/<repo>/`.

## Примечание

Это вёрстка для показа клиенту, а не готовая интеграция в WordPress.
Реальные данные (цены, фото, телефон, карта, меню) подставляются при
интеграции. Полные правила стиля — в `AGENTS.md`, раздел 17, и в
`design-export/README.md`.
