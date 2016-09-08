[К оглавлению](https://github.com/vir-mir/exness_comment/blob/master/README.md)

# Как работают тесты

Все тесты находятся в директории (*именно в директории не в пакете python*) `tests`

Это нужно для того, что-бы не было конфликтов с сторонними пакетами. *все мы знаем как python импортирует пакеты* :smile:

Запустить тесты можно командой `py.test`

## Структура тестов
Файл `conftest.py` отвечает за конфигурацию тестов, в нем-же мы подключаем все наши `fixture/plugins..`

Все fixture находятся в пакете `fixture`

### модуль `app` 
Это модуль где располагаются, основные fixture

* **fixture settings** - позволяет мокать, наши настройки
* **fixture cli** - Возвращает пропеченный клиент, для написание функциональных тестов

## Настройка тестов
Аргументы для py.test находятся в файле `pytest.ini`

Аргументы для покрытия в файле `.coveragerc` сейчас покрытие 86% :smiley_cat: 

## Travis 
Все тесты гоняться на travis

### push master
Когда мы делаем push/merge в master, travis собирает bild
и в случае успешных тестов, travis делает push в docker hub [virmir49/exness_comment](https://hub.docker.com/r/virmir49/exness_comment/)

### push в другие ветки
Когда мы делаем push/merge в другие ветки, travis просто гоняет тесты и проставляет статус коммиту на github  