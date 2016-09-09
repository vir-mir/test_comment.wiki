[К оглавлению](https://github.com/vir-mir/test_comment/blob/master/README.md)

# Сущности (посты, блоги...)

Коментарии принадлежат какой-то сущности, блог, пост...

## Получение списка
Запрос 
```
GET /entities
```
Ответ

`response http status 200`
```json
[
  {
    "name": "Блог",
    "id": 1
  },
  {
    "name": "Пост",
    "id": 2
  }
]
```

## Создание

Запрос 
```
POST /entities
```
```json
{
	"name": "Первая сушность124"
}
```
Ответ

`response http status 201`
```json
{
  "entity_id": 11
}
```
