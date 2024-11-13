# Система аутентификации

## JWT Authentication

### Создание токена

createToken(user: User): string

- Создает JWT токен с данными пользователя
- Срок действия определяется в конфигурации (tokenExpiration)

### Верификация токена

verifyToken(token: string): Promise<User | null>

- Проверяет валидность JWT токена
- Возвращает данные пользователя или null

### Middleware

user.ts

- Проверяет наличие токена в cookies
- Добавляет данные пользователя в context