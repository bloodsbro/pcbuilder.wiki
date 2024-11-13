[Главная](Home) | [Разработка](Development) | [Развертывание](Deployment) | [База данных](Database) | [API](API) | [Безопасность](Security) | [Аутентификация](Authentication) | [Nuxt Setup](Nuxt-Setup)

--- 

# Документация проекта PC Builder

## Описание
PC Builder - это система подбора комплектующих для персональных компьютеров. Проект построен на Nuxt.js с использованием TypeORM для работы с базой данных.

## Технический стек

### Frontend
- Nuxt.js 3.14+
- TypeScript 5.6+
- @nuxt/ui
- @nuxt/ui-pro
- Pinia для управления состоянием

### Backend
- Node.js 18+
- TypeORM
- class-validator
- neverthrow для обработки ошибок

### Database
- MySQL 8+

### Security
- JWT для авторизации
- bcrypt для хеширования
- Rate limiting
- Role-based access control

## Структура проекта

/server
    /api           # API endpoints
    /dto           # Data Transfer Objects
    /entities      # TypeORM entities
    /middleware    # Middleware functions
    /migrations    # Database migrations
    /utils         # Utility functions

--- 

[Главная](Home) | [Разработка](Development) | [Развертывание](Deployment) | [База данных](Database) | [API](API) | [Безопасность](Security) | [Аутентификация](Authentication) | [Nuxt Setup](Nuxt-Setup)