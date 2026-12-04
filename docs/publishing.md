# Публикация статей

Статья хранится в `src/content/blog` и должна содержать `title`, `description` и `pubDate`:

```yaml
---
title: "Название статьи"
description: "Краткое описание"
pubDate: 2026-12-10
draft: false
---
```

Статья публикуется только если `draft` не равен `true` и её `pubDate` уже наступил на момент сборки. Будущая статья не попадёт в список, RSS, sitemap или статический маршрут.

GitHub Actions собирает и размещает сайт после push в `main`, вручную через `workflow_dispatch`, а также ежедневно в 03:00 UTC (06:00 по Москве). Scheduled-запуски GitHub могут выполняться с задержкой. Само поле `pubDate` не запускает сборку — публикация происходит после очередной пересборки.

Для локальной проверки используйте `npm run build`. Имя Markdown-файла определяет URL статьи: например, `react-architecture.md` становится `/articles/react-architecture`.
