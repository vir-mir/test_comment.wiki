[К оглавлению](https://github.com/vir-mir/test_comment/blob/master/README.md)

# Подписка на уведомление комментарий для сущности

## Описание

PUSH уведомления приходят в сокет.

```javascript
var protocol_one = document.location.protocol == 'http:' ? 'ws' : 'wss',
    port = document.location.port,
    url_one = protocol_one + "://" + document.location.hostname + (port ? ":" + port : "") + "/ws",
    socket = window['MozWebSocket'] ? new MozWebSocket(url_one) : new WebSocket(url_one);

socket.onopen = function() {this.send('open-{user_id}')};

socket.onmessage = function(e) {
    console.log(e.data);
};
```

## Подписка
Запрос 
```
POST /notifications
```
```json
{
	"entity_id": 1,
	"user_id": 1
}
```
Ответ

`response http status 202`


## Отписка
Запрос 
```
DELETE /notifications/{notification_id}
```
```json
{
	"entity_id": 1
}
```
Ответ

`response http status 201`
