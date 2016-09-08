[К оглавлению](https://github.com/vir-mir/exness_comment/blob/master/README.md)

# Деплой
Будем использовать докер :smiling_imp: это модно, молодежно, быстро.

## Распределенная БД
Иногда/скорей всего база данных подвергается масштабированию, шардированиею или вообще лежит на другой машине.

### Пример для Ubuntu
Предположим что наша БД лежит, на отдельном сервере с ip адресом **127.0.0.16**

А докер крутиться на машине с ip адресом **127.0.0.1**

На машине с докером(**127.0.0.1**) выполняем команду
```bash
$ ip a | grep docker0

3: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
    inet 172.17.0.1/16 scope global docker0
109: vethc52d11b@if108: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP group default 
131: vethac28c3e@if130: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP group default 
```

Можно понаблюдать, что api адрес для докера **172.17.0.1** но если мы перезагрузим докер машину, то он измениться по этому выбираем нам нужна подсеть, из документации узнаем что подсеть **172.17.0.0/16**

Идем на машину с БД(**127.0.0.16**) и говорим и в файле **pg_hba.conf** добавляем `host all all 172.17.0.0/16 md5`, а также убедимся что в файле **postgresql.conf** прописана `listen_addresses = '*'`

И последним открываем порт, для докера `ufw allow from 172.17.0.0/16 to any port 5432`

И только теперь запускаем наш пакет
```bash
$ docker pull virmir49/exness_comment:latest
$ docker run -d --name exness_comment -p 0.0.0.0:80:8888 \
-e DB_NAME=comments -e DB_PWD=qweqweqwe -e DB_USER=postgres -e DB_HOST=postgres \
--restart=always --add-host=postgres:127.0.0.16 virmir49/exness_comment:latest
```


## Не распределенная БД
Давайте запустим нашу БД, в докере.
Но вот проблема, если мы остановим пакет с БД, то данные пропадут, нам этого точно не нужно :smile:

Монтировать папку с хостовой машины, это не выход, так как это замедляет контейнер.

Давайте создадим легковесный контейнер **busybox** с volume для хранения данных.   
```bash
$ docker create -v /var/lib/postgresql/data --name postgres-data busybox
```
Теперь смело можем запускать докер контейнер с postgres
```bash
$ docker run --name pg -e POSTGRES_PASSWORD=qweqweqwe -e POSTGRES_DB=comments \
-d --volumes-from postgres-data --restart=always postgres:latest
```
И теперь запускаем наш контейнер с проектом и линкуем с докером
```bash
$ docker pull virmir49/exness_comment:latest
$ docker run -d --name exness_comment -p 0.0.0.0:80:8888 -e DB_NAME=comments -e DB_PWD=qweqweqwe \
-e DB_USER=postgres -e DB_HOST=postgres \
--restart=always --link pg:postgres virmir49/exness_comment:latest
```

