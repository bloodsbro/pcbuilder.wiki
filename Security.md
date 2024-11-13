[Главная](Home) | [Обзор](Overview) | [Разработка](Development) | [Развертывание](Deployment) | [База данных](Database) | [API](API) | [Аутентификация](Authentication) | [Nuxt Setup](Nuxt-Setup)

---

# Безопасность

## Аутентификация

- JWT токены для сессий
- Bcrypt для хеширования паролей
- Валидация email и пароля через class-validator
- Проверка сложности пароля

## Авторизация

- Проверка прав доступа
- Middleware для защищенных routes
- Система ролей (ROLE_USER, ROLE_ADMIN)
- Rate limiting middleware

## Валидация данных

- Class-validator для проверки входных данных
- Типизация через TypeScript
- Санитизация входных данных
- Валидация через DTO
- Обработка ошибок через neverthrow

## Rate Limiting

- Ограничение количества запросов
- Настраиваемые параметры:
  - perTime: период в миллисекундах
  - maxRequests: максимальное количество запросов
- IP-based ограничение

## TODO

- CSRF защита
- XSS защита
- SQL injection protection
- Улучшенное логирование