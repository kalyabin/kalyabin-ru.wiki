**1. Установить пакеты**

Сначала скачать GPG ключ и установить его в систему:

```console
apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
```

После чего добавить репозиторий:

```console
echo "deb http://repo.mongodb.org/apt/debian wheezy/mongodb-org/3.0 main" | tee /etc/apt/sources.list.d/mongodb-org-3.0.list
```

Обновить список пакетов и установить необходимые пакеты:

```console
apt-get update && apt-get install -y mongodb-org
```

**Примечание**

Далее идут настройки в конфигурации. Начиная с версии 3.0 в MongoDB принят формат конфигов YaML, в этой документации описан формат ini, тем не менее, адаптировать их не так сложно используя официальную документацию.

**2. Забиндить локальный адрес**

В файле `/etc/mongod.conf` раскомментировать строку:

```ini
bind_ip = 127.0.0.1
```

**3. Создать суперпользователя**

Запустить консоль mongo:

```console
mongo
```
```js
> use admin
> db.createUser({
    "user": "<имя_супер_пользователя>",
    "pwd": "<пароль_супер_пользователя>",
    "roles": [{"role": "root", "db": "admin"}]
});
```

После этих действий в файле `/etc/mongod.conf` раскомментировать строку:

Для YAML правим:

```yaml
  security:
    authorization: enabled
```

Для ini правим:
```ini
auth = true
```

Более подробно про конфигурацию читать на официальном сайте: 

[https://docs.mongodb.org/manual/reference/configuration-options/](https://docs.mongodb.org/manual/reference/configuration-options/)

Перезапустить mongo:
```console
service mongod restart
```

Зайти от суперпользователя:
```console
mongo admin -u <имя_супер_пользователя> -p <пароль_супер_пользователя>
```

**4. Создать БД и пользователя**

Выполнять в консоли mongo от суперпользователя

```js
use <название_базы_данных>
> db.createUser({
    "user": "<имя_пользователя>",
    "pwd": "<пароль>",
    "roles": [{"role": "readWrite", "db": "<название_базы_данных>"}]
});
```
