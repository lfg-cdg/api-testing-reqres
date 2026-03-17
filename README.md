# API Testing — reqres.in

Практиковался на тестировании REST API через Postman.
Сайт reqres.in — бесплатный тестовый API, очень удобно.

Что внутри:
- коллекция с ~35 запросами (GET, POST, PUT, PATCH, DELETE)
- позитивные и негативные сценарии
- pm.test() проверки на статус и тело ответа
- environment файл (просто меняешь base_url и всё работает)

Запускал через Postman + немного через Newman в консоли.

## Как использовать

1. Открыть Postman
2. Import → папка `postman/`
3. Выбрать environment `reqres_environment`
4. Запускать запросы или через Collection Runner

## Структура

```
├── postman/
│   ├── reqres_collection.json    — коллекция запросов
│   └── reqres_environment.json  — переменные окружения
└── docs/
    ├── endpoints.md              — карта всех эндпоинтов
    └── test-cases.md             — что и зачем проверяется
```

## API

https://reqres.in
