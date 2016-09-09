[К оглавлению](https://github.com/vir-mir/test_comment/blob/master/README.md)

# Коментарии пользователя

## Получение списка комментарий пользователя
Запрос 
```
GET /comments/users/{user_id}
```
Ответ

`response http status 200`
```json
[
  {
    "date_created": "2016-09-09T00:51:03Z",
    "user_id": 1,
    "entity_id": 1,
    "id": 1,
    "parent_id": null,
    "text": "Проверка",
    "level": 0,
    "date_update": "2016-09-09T01:07:07Z"
  },
  {
    "date_created": "2016-09-09T00:51:03Z",
    "user_id": 1,
    "entity_id": 1,
    "id": 2,
    "parent_id": null,
    "text": "test",
    "level": 0,
    "date_update": "2016-09-09T00:51:03Z"
  }
]
```

## Экспорт комментарий пользователя (json, xml)
Запрос
```
GET /comments/users/{user_id}/export.{format}
```
Ответ
редирект на файл 

## Получение списка/истории экспорта комментарий
Запрос
```
GET /exports
```
Ответ

`response http status 200`
```json
[
  {
    "user_id": 1,
    "date_create": "2016-09-09T00:51:05Z",
    "format": "json",
    "id": 1,
    "url": "/media/exports/export-user-1-2016_09_09_00_51_05.json",
    "date_end": null,
    "date_start": null
  },
  {
    "user_id": 1,
    "date_create": "2016-09-09T00:51:05Z",
    "format": "xml",
    "id": 2,
    "url": "/media/exports/export-user-1-2016_09_09_00_51_05.xml",
    "date_end": null,
    "date_start": null
  }
]
```