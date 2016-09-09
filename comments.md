[К оглавлению](https://github.com/vir-mir/test_comment/blob/master/README.md)

# Комментарии

## Описание

## Получение списка

### Получение комментарий первого уровня с пагинацией

Запрос 
```
GET /comments
first_level=1
limit=10
page=1
entity_id=1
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
  }
]
```

### Получение дерева комментарий предка

Запрос 
```
GET /comments
parent_id=1
entity_id=1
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
    "children": [
      {
        "date_created": "2016-09-09T00:51:03Z",
        "user_id": 1,
        "entity_id": 1,
        "id": 3,
        "parent_id": 1,
        "children": [],
        "text": "test",
        "level": 1,
        "date_update": "2016-09-09T00:51:03Z"
      }
    ],
    "text": "Проверка",
    "level": 0,
    "date_update": "2016-09-09T01:07:07Z"
  }
]
```

### Получение дерева комментарий сущности
Запрос 
```
GET /comments
entity_id=1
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
    "children": [
      {
        "date_created": "2016-09-09T00:51:03Z",
        "user_id": 1,
        "entity_id": 1,
        "id": 3,
        "parent_id": 1,
        "children": [],
        "text": "test",
        "level": 1,
        "date_update": "2016-09-09T00:51:03Z"
      },
    ],
    "text": "Проверка",
    "level": 0,
    "date_update": "2016-09-09T01:07:07Z"
  },
  {
    "date_created": "2016-09-09T01:07:06Z",
    "user_id": 1,
    "entity_id": 1,
    "id": 30,
    "parent_id": null,
    "children": [],
    "text": "test",
    "level": 0,
    "date_update": "2016-09-09T01:07:06Z"
  }
]
```

## Создание
Запрос 
```
POST /comments
```
```json
{
	"user_id": 1,
	"entity_id": 1,
	"parent_id": 0,
	"text": "asd ad"
}
```
Ответ

`response http status 201`
```json
{
  "user_id": 1,
  "date_created": "2016-09-09T15:07:23Z",
  "entity_id": 1,
  "id": 33,
  "parent_id": 0,
  "text": "asd ad",
  "level": 0,
  "date_update": "2016-09-09T15:07:23Z"
}
```