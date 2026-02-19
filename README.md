# Tolstoy Landing

## Deploy на Vercel

### Вариант 1: через Dashboard
1. Загрузите репозиторий в GitHub/GitLab/Bitbucket.
2. В Vercel нажмите `Add New...` -> `Project`.
3. Импортируйте репозиторий и нажмите `Deploy`.

Для этого проекта не нужны `Build Command` и `Output Directory`: это статический HTML.

### Вариант 2: через CLI
```bash
npm i -g vercel
vercel
vercel --prod
```

## Что уже настроено
- `vercel.json`: корневой путь `/` автоматически отдает страницу `tolstoy.html`.
