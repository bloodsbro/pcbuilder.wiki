# Руководство разработчика

## Установка

- Клонировать репозиторий
- Установить зависимости: `bun install` или `npm install`
- Настроить переменные окружения
- Запустить миграции: `bun run migration:run`

## Конфигурация

Основные настройки находятся в:
- .env - переменные окружения
- nuxt.config.ts - конфигурация Nuxt
- server/tsconfig.json - конфигурация TypeScript

## Rate Limiting

Настройка в nuxt.config.ts: