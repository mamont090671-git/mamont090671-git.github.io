# Заметки соло-разработчика

Статический блог на Jekyll + GitHub Pages: https://mamont090671-git.github.io

## Структура

- `_posts/` — статьи. Русская версия — без суффикса, английская — с `-en`.
- `_layouts/` — шаблоны (`default`, `post`).
- `index.html` — главная со списком статей.
- `_config.yml` — настройки сайта.
- `.github/workflows/jekyll.yml` — сборка и деплой через GitHub Actions.

## Как добавить статью

1. Создать в `_posts/` файл `YYYY-MM-DD-slug.md` (русская версия) и `YYYY-MM-DD-slug-en.md` (английская).
2. В frontmatter указать:
   - `layout: post`
   - `title: "Заголовок"`
   - `date: YYYY-MM-DD HH:MM:SS +0500`
   - `lang: ru` или `en`, `lang_label: RU` / `EN`
   - `group: <ключ>` — общий для языковых версий одной статьи (даёт переключатель языка под заголовком)
3. Запушить в `main` — сайт пересоберётся автоматически.

## Комментарии (опционально)

Для комментариев можно подключить giscus (на базе GitHub Discussions): включить Discussions в настройках репозитория, установить GitHub App giscus и добавить скрипт виджета в `_layouts/post.html`.