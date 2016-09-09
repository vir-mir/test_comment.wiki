[К оглавлению](https://github.com/vir-mir/test_comment/blob/master/README.md)

# Комментарий

## Удаление
Запрос 
```
DELETE /comments/{comment_id}
```
Ответ

`response http status 202`
```json
{
  "user_id": 1,
  "date_created": "2016-09-09T01:00:41Z",
  "entity_id": 1,
  "id": 25,
  "parent_id": 0,
  "text": "test",
  "date_update": "2016-09-09T01:00:41Z"
}
```
## Редактирование
Запрос 
```
PUT /comments/{comment_id}
```
Ответ

`response http status 202`
```json
{
  "user_id": 1,
  "date_created": "2016-09-09T01:00:41Z",
  "entity_id": 1,
  "id": 25,
  "parent_id": 0,
  "text": "test",
  "date_update": "2016-09-09T01:00:41Z"
}
```