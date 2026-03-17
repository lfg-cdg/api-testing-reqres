# Карта API — reqres.in

| Метод | Эндпоинт | Что делает | Статус |
|---|---|---|---|
| GET | `/api/users?page=2` | Список пользователей (страница 2) | 200 |
| GET | `/api/users/2` | Получить одного пользователя | 200 |
| GET | `/api/users/23` | Несуществующий пользователь | 404 |
| POST | `/api/users` | Создать пользователя | 201 |
| PUT | `/api/users/2` | Полное обновление пользователя | 200 |
| PATCH | `/api/users/2` | Частичное обновление | 200 |
| DELETE | `/api/users/2` | Удалить пользователя | 204 |
| POST | `/api/register` | Регистрация | 200 / 400 |
| POST | `/api/login` | Логин | 200 / 400 |

## Примеры ответов

### GET /api/users/2 → 200
```json
{
  "data": {
    "id": 2,
    "email": "janet.weaver@reqres.in",
    "first_name": "Janet",
    "last_name": "Weaver",
    "avatar": "https://reqres.in/img/faces/2-image.jpg"
  }
}
```

### POST /api/users → 201
```json
{
  "name": "morpheus",
  "job": "leader",
  "id": "123",
  "createdAt": "2024-01-15T10:30:00.000Z"
}
```

### POST /api/login → 200
```json
{
  "token": "QpwL5tpe83ilfN2"
}
```

### POST /api/login → 400 (без пароля)
```json
{
  "error": "Missing password"
}
```

### GET /api/users/23 → 404
```json
{}
```
