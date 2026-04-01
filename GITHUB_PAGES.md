# Публикация HTML-дашборда через GitHub Pages

## Что публикуем

Публикуется папка `docs`, в которой должны лежать:

- `index.html`
- `dashboard_data.js`
- `.nojekyll`

## Подготовка папки docs

В проекте есть скрипт:

```powershell
python .\publish_dashboard_to_docs.py
```

Он копирует актуальные файлы из `dashboard` в `docs`.

## Что делать дальше

### 1. Создай репозиторий на GitHub
Например: `tamasha-dashboard`

### 2. Загрузи содержимое проекта на GitHub
Важно, чтобы в репозитории была папка `docs`.

### 3. Включи GitHub Pages
На GitHub:

- `Settings`
- `Pages`
- `Build and deployment`
- `Source` = `Deploy from a branch`
- `Branch` = `main`
- `Folder` = `/docs`
- `Save`

### 4. Получи ссылку
GitHub выдаст ссылку вида:

```text
https://USERNAME.github.io/REPOSITORY/
```

## Как обновлять дашборд

Каждый раз после пересчёта данных:

```powershell
python .\build_dashboard_data.py
python .\publish_dashboard_to_docs.py
```

После этого закоммить обновлённые файлы в GitHub — сайт обновится.

## Если Git не установлен локально
Можно:

- установить Git и отправлять изменения обычными командами,
- или загрузить папку/файлы через веб-интерфейс GitHub вручную.

