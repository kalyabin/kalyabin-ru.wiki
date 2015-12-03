**1. Установить PostgreSQL**

При установке выбрать наиболее современную версию:

```console
apt-get install postgresql-9.4
```

**2. Создать пользователя и базы данных**

Супер пользователем PostgreSQL является системный пользователь postgres. Для этого сначала логинимся в него:

```console
su postgres
```

Потом подключаемся к Postgres:
```console
psql
```

Либо если установлен sudo:

```console
sudo -u postgres psql
```

Создание пользователя:
```psql
postgres=# CREATE USER <имя_пользователя> WITH encrypted password '<пароль_пользователя>';
```

Создание базы данных:
```psql
postgres=# CREATE DATABASE <имя_базы_данных> OWNER <владелец_базы_данных> ENCODING 'UNICODE';
```

В некоторых случаях треубется задать пароль для пользователя postgres:
```psql
postgres=# ALTER USER postgres WITH encrypted password '<пароль>';
```

**3. Настройка доступа с других машин**

В файле `/etc/postgresql/9.4/main/pg_hba.conf` в зависимости от доступов прописать в колонках TYPE, DATABASE, USER, ADDRESS, METHOD соответствующие опции:

```csv
# Database administrative login by Unix domain socket
local   all             postgres                                peer

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
# IPv6 local connections:
host    all             all             ::1/128                 md5
```


