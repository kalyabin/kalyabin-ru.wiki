**1. Установить RabbitMQ сервер**

```console
sudo apt-get install rabbitmq-server
```

**2. Добавить пользователя**

```console
rabbitmqctl add_user <имя_пользователя> <пароль_пользователя>
```

**3. Добавить виртуальный хост**

```console
rabbitmqctl add_vhost <название_виртуального_хоста>
```

**4. Добавить пользователя к виртуальному хосту**

```console
rabbitmqctl set_permissions -p <название_виртуального_хоста> <имя_пользователя> ".*" ".*" ".*"
```

Далее в настройках проекта не забываем прописывать эти доступы. 

Актуальная документация по rabbitmqctl всегда расположена по адресу: 

[https://www.rabbitmq.com/man/rabbitmqctl.1.man.html](https://www.rabbitmq.com/man/rabbitmqctl.1.man.html)