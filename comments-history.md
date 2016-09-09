[К оглавлению](https://github.com/vir-mir/test_comment/blob/master/README.md)

# История комментария
## Список редактирование/удаление/создание комментария
Запрос 
```
GET /comments/history/{comment_id}
```
Ответ

`response http status 200`
```json
[
  {
    "user_id": 1,
    "date_created": "2016-09-09T01:00:34Z",
    "event_id": 26,
    "id": 21,
    "parent_id": 0,
    "event_user": 1,
    "event_date": "2016-09-09T01:00:34Z",
    "text": "test",
    "event_type": "add",
    "entity_id": 1
  }
]