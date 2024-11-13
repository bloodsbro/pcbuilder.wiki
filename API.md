# API Documentation

## Аутентификация

### POST /api/auth

* Аутентификация пользователя

``` json
interface AuthData {
	email: string;
	password: string;
}
```
### POST /api/auth/register

* Регистрация нового пользователя

``` json
interface RegisterData {
	email: string;
	password: string;
	username: string;
}
```
## Пользователи

### GET /api/users/[userId]

* Получение информации о пользователе

### PUT /api/users/[userId]

* Обновление профиля пользователя

### DELETE /api/users/[userId]

* Удаление профиля пользователя

## Компоненты

### GET /api/component

* Получение списка всех компонентов

### POST /api/component

Создание нового компонента

``` json
interface ComponentQuery {
	category: 'processor' | 'gpu' | 'ram' | 'hdd' | 'ssd';
	name: string;
	brand?: string;
	model?: string;
}
```
## Спецификации

### GET /api/specification

* Получение списка всех спецификаций

### POST /api/specification

* Создание новой спецификации

``` json
interface SpecificationQuery {
	name: string;
	applicableTypes: string[];
	unit: string;
}
```