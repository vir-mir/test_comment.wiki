[К оглавлению](https://github.com/vir-mir/exness_comment/blob/master/README.md)
## Настройки

Настройки проекта расположены в файле `exness_comment/configs/settings.py`

Параметр `PORT` используется только если мы запускаем локально в режиме разработке `python exness_comment/server.py`

Параметры для соединение c БД, передаются из переменных окружения 
```bash
$ export DB_NAME=test_database
$ export DB_PWD=qwerty
$ export DB_USER=test_user
$ export DB_HOST=localhost
```